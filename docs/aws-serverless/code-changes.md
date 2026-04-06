# Code Changes

## Summary

The C++ query path requires **one small change** to `web_query.cc` (2 lines) to enable
offline mode when `OVERPASS_DB_DIR` is set. All dispatcher IPC and shared memory code
already has an offline branch in `dispatcher_stub.cc` — no other C++ changes are needed.

All new code is infrastructure glue: a unified Docker build, a Go Lambda handler with
DynamoDB slot resolution, and an updated sync entrypoint that manages blue-green rotation.

---

## Modified Files

### `src/overpass_api/dispatch/web_query.cc`

The interpreter binary always passed an empty string as `db_dir` to `Dispatcher_Stub`,
unconditionally forcing dispatcher mode. This change makes it pass `OVERPASS_DB_DIR`
when set, which triggers `Dispatcher_Stub`'s existing offline mode.

```diff
-  Dispatcher_Stub dispatcher("", &error_output,
-      global_settings.get_input_params().find("data")->second,
-      area_level, max_allowed_time, max_allowed_space, global_settings);
+  const char* standalone_db = getenv("OVERPASS_DB_DIR");
+  Dispatcher_Stub dispatcher(standalone_db ? standalone_db : "", &error_output,
+      global_settings.get_input_params().find("data")->second,
+      area_level, max_allowed_time, max_allowed_space, global_settings);
```

**What offline mode does** (already implemented in `dispatcher_stub.cc`):
- Skips all Unix socket communication
- Skips all `shm_open` calls
- Opens database files directly via `Nonsynced_Transaction` from the given path
- Area queries work identically — area files are read from the same directory
- Guard: throws `Context_Error` if a dispatcher socket file is found at `db_dir`
  (not triggered in blue-green slots which contain no socket files)

### `src/bin/fetch_osc.sh`

Replace `wget` with `curl`. Ubuntu 24.04 slim includes `curl` but not `wget`.

```diff
-  wget -q -O "${OSC_FILE}" "${URL}"
+  curl -fsSL -o "${OSC_FILE}" "${URL}"
```

Apply the same substitution for every `wget` call in the file. Change default
replication URL from `minute` to `day`:

```diff
-  DIFF_URL="${DIFF_URL:-https://planet.osm.org/replication/minute/}"
+  DIFF_URL="${DIFF_URL:-https://planet.osm.org/replication/day/}"
```

---

## New Files

### Lambda Handler

| File | Description |
|---|---|
| `lambda/handler/main.go` | Go Lambda handler — DynamoDB slot resolution at cold start, CGI env mapping, execs interpreter |
| `lambda/handler/go.mod` | Go module definition |

**`lambda/handler/main.go`** — key additions vs the baseline CGI proxy:

```go
package main

import (
    "context"
    "fmt"
    "os"
    "strings"

    "github.com/aws/aws-lambda-go/events"
    "github.com/aws/aws-lambda-go/lambda"
    "github.com/aws/aws-sdk-go-v2/config"
    "github.com/aws/aws-sdk-go-v2/service/dynamodb"
    "github.com/aws/aws-sdk-go-v2/service/dynamodb/types"
)

const (
    apiGWTimeoutSeconds = 25
    dynamoTable         = "overpass-sync-state"
    efsRoot             = "/mnt/overpass"
)

// resolveActiveSlot is called once at cold start.
// It reads the active_slot from DynamoDB and sets OVERPASS_DB_DIR
// in the process environment for all subsequent exec calls.
func resolveActiveSlot(ctx context.Context) error {
    cfg, err := config.LoadDefaultConfig(ctx)
    if err != nil {
        return fmt.Errorf("load AWS config: %w", err)
    }
    client := dynamodb.NewFromConfig(cfg)
    out, err := client.GetItem(ctx, &dynamodb.GetItemInput{
        TableName: aws.String(dynamoTable),
        Key: map[string]types.AttributeValue{
            "pk": &types.AttributeValueMemberS{Value: "CONFIG"},
        },
    })
    if err != nil {
        return fmt.Errorf("DynamoDB GetItem: %w", err)
    }
    slot := "a" // safe default if DynamoDB is unavailable
    if v, ok := out.Item["active_slot"].(*types.AttributeValueMemberS); ok {
        slot = v.Value
    }
    dbDir := fmt.Sprintf("%s/db-%s/", efsRoot, slot)
    return os.Setenv("OVERPASS_DB_DIR", dbDir)
}

func init() {
    // init() runs once per cold start, before the first handler invocation.
    // Subsequent warm invocations reuse the cached OVERPASS_DB_DIR.
    ctx := context.Background()
    if err := resolveActiveSlot(ctx); err != nil {
        // Log and fall back to db-a/ rather than crashing the container.
        fmt.Fprintf(os.Stderr, "WARNING: failed to resolve active slot: %v; falling back to db-a/\n", err)
        os.Setenv("OVERPASS_DB_DIR", efsRoot+"/db-a/")
    }
}
```

The `OVERPASS_DB_DIR` value set in `init()` is inherited by every `exec.Command` call
within the handler. Warm invocations skip the DynamoDB call entirely.

**`lambda/handler/go.mod`**

```
module overpass-handler

go 1.22

require (
    github.com/aws/aws-lambda-go v1.47.0
    github.com/aws/aws-sdk-go-v2 v1.30.0
    github.com/aws/aws-sdk-go-v2/config v1.27.0
    github.com/aws/aws-sdk-go-v2/service/dynamodb v1.34.0
)
```

Run `go mod tidy` after creating the file to generate `go.sum`.

### Docker Build

| File | Description |
|---|---|
| `docker/Dockerfile` | Multi-stage build: `builder`, `lambda`, `sync` — all `ubuntu:24.04-slim` |
| `docker/sync-entrypoint.sh` | Blue-green rsync, local dispatcher start/stop, OSC apply, DynamoDB slot switch |

### CI/CD

| File | Description |
|---|---|
| `.github/workflows/build.yml` | Builds Go handler, builds lambda and sync Docker images, pushes to ECR, updates Lambda image URI |

Note: The CI pipeline no longer force-redeploys any Fargate services. The sync task
picks up the new image at its next EventBridge trigger (ECS RunTask always resolves
the latest tag at launch time).

---

## Container Image Strategy

```
ubuntu:24.04-slim
  └── builder stage
        gcc, g++, make, autoconf, automake, libtool
        libexpat1-dev, zlib1g-dev, liblz4-dev
        → /opt/overpass/bin/{interpreter,osm3s_query,dispatcher,
                              update_from_dir,migrate_database}
        ├── lambda stage
        │     libexpat1, zlib1g, liblz4-1 (runtime only)
        │     /usr/local/bin/interpreter  ← patched for offline mode
        │     /var/runtime/bootstrap  ← compiled Go handler
        │     ENTRYPOINT: /var/runtime/bootstrap
        │     (no dispatcher binary — offline mode requires none)
        │
        └── sync stage
              libexpat1, zlib1g, liblz4-1 (runtime only)
              curl, ca-certificates, rsync, awscli
              /usr/local/bin/dispatcher       ← used locally in /tmp/ only
              /usr/local/bin/migrate_database
              /usr/local/bin/update_from_dir
              /usr/local/bin/osm3s_query
              /usr/local/bin/fetch_osc.sh
              /usr/local/bin/apply_osc_to_db.sh
              ENTRYPOINT: /entrypoint.sh
```

The dispatcher binary is present in the sync image because `update_from_dir` and
`osm3s_query --rules` require it for write-lock coordination. It runs as a local
process bound to `/tmp/` for the duration of the sync task — no EFS socket is created.

---

## Sync Entrypoint: Blue-Green Rotation

**`docker/sync-entrypoint.sh`**

```bash
#!/bin/bash
set -euo pipefail

EFS_ROOT="${EFS_ROOT:-/mnt/overpass}"
DIFF_URL="${DIFF_URL:-https://planet.osm.org/replication/day/}"
DYNAMODB_TABLE="${DYNAMODB_TABLE:-overpass-sync-state}"
AWS_REGION="${AWS_DEFAULT_REGION:-us-east-1}"

# ── Step 1: Read current state ────────────────────────────────────────────────
CONFIG=$(aws dynamodb get-item \
  --table-name "$DYNAMODB_TABLE" \
  --key '{"pk":{"S":"CONFIG"}}' \
  --region "$AWS_REGION" --output json)

ACTIVE_SLOT=$(echo "$CONFIG" | jq -r '.Item.active_slot.S')

if   [ "$ACTIVE_SLOT" = "a" ]; then NEXT_SLOT="b"
elif [ "$ACTIVE_SLOT" = "b" ]; then NEXT_SLOT="a"
else echo "ERROR: unexpected active_slot='$ACTIVE_SLOT'"; exit 1
fi

ACTIVE_DIR="$EFS_ROOT/db-$ACTIVE_SLOT"
NEXT_DIR="$EFS_ROOT/db-$NEXT_SLOT"
echo "Active: $ACTIVE_DIR  →  Writing to: $NEXT_DIR"

# ── Step 2: Claim sync lock (prevents double-run) ────────────────────────────
aws dynamodb update-item \
  --table-name "$DYNAMODB_TABLE" \
  --key '{"pk":{"S":"CONFIG"}}' \
  --update-expression "SET #s = :syncing, syncing_slot = :next" \
  --condition-expression "#s = :ready" \
  --expression-attribute-names '{"#s":"status"}' \
  --expression-attribute-values \
    "{\":syncing\":{\"S\":\"syncing\"},\":ready\":{\"S\":\"ready\"},\":next\":{\"S\":\"$NEXT_SLOT\"}}" \
  --region "$AWS_REGION" \
  || { echo "ERROR: sync already in progress or status not ready"; exit 1; }

# ── Step 3: Bring inactive slot up to date ───────────────────────────────────
mkdir -p "$NEXT_DIR"
echo "rsyncing $ACTIVE_DIR/ → $NEXT_DIR/ ..."
rsync -a --delete "$ACTIVE_DIR/" "$NEXT_DIR/"

# ── Step 4: Run database migration check ─────────────────────────────────────
OVERPASS_DB_DIR="$NEXT_DIR/" \
  /usr/local/bin/migrate_database --migrate --db-dir="$NEXT_DIR/" || true

# ── Step 5: Start local dispatchers (socket in /tmp/, not EFS) ───────────────
OVERPASS_DB_DIR="$NEXT_DIR/" OVERPASS_SOCKET_DIR="/tmp/" \
  /usr/local/bin/dispatcher --osm-base --db-dir="$NEXT_DIR/" --socket-dir="/tmp/" &
OSM_DISPATCHER_PID=$!

OVERPASS_DB_DIR="$NEXT_DIR/" OVERPASS_SOCKET_DIR="/tmp/" \
  /usr/local/bin/dispatcher --areas --db-dir="$NEXT_DIR/" --socket-dir="/tmp/" &
AREAS_DISPATCHER_PID=$!

# Wait for sockets to appear
for i in $(seq 1 30); do
  [ -S "/tmp/osm3s_osm_base" ] && [ -S "/tmp/osm3s_areas" ] && break
  sleep 2
done
[ -S "/tmp/osm3s_osm_base" ] || { echo "ERROR: osm dispatcher socket not ready"; exit 1; }

# ── Step 6: Fetch and apply OSC diff ─────────────────────────────────────────
mkdir -p "$NEXT_DIR/tmp"
OVERPASS_DB_DIR="$NEXT_DIR/" DIFF_URL="$DIFF_URL" \
  /usr/local/bin/fetch_osc.sh

OVERPASS_DB_DIR="$NEXT_DIR/" OVERPASS_SOCKET_DIR="/tmp/" \
  /usr/local/bin/apply_osc_to_db.sh

# ── Step 7: Rebuild area data ─────────────────────────────────────────────────
[ -S "/tmp/osm3s_areas" ] || { echo "WARNING: areas dispatcher not ready; skipping area rebuild"; }
OVERPASS_DB_DIR="$NEXT_DIR/" OVERPASS_SOCKET_DIR="/tmp/" \
  /usr/local/bin/osm3s_query --rules --db-dir="$NEXT_DIR/"

# ── Step 8: Terminate local dispatchers ──────────────────────────────────────
kill "$OSM_DISPATCHER_PID" "$AREAS_DISPATCHER_PID" 2>/dev/null || true
wait "$OSM_DISPATCHER_PID" "$AREAS_DISPATCHER_PID" 2>/dev/null || true
rm -f /tmp/osm3s_osm_base /tmp/osm3s_areas

# ── Step 9: Atomic slot switch in DynamoDB ───────────────────────────────────
NEW_REPLICATE_ID=$(cat "$NEXT_DIR/replicate_id" 2>/dev/null || echo "unknown")
COMPLETED_AT=$(date -u +%Y-%m-%dT%H:%M:%SZ)

aws dynamodb update-item \
  --table-name "$DYNAMODB_TABLE" \
  --key '{"pk":{"S":"CONFIG"}}' \
  --update-expression \
    "SET active_slot = :slot, #s = :ready, replicate_id = :repid, last_sync_at = :ts" \
  --expression-attribute-names '{"#s":"status"}' \
  --expression-attribute-values \
    "{\":slot\":{\"S\":\"$NEXT_SLOT\"},\":ready\":{\"S\":\"ready\"},\":repid\":{\"S\":\"$NEW_REPLICATE_ID\"},\":ts\":{\"S\":\"$COMPLETED_AT\"}}" \
  --region "$AWS_REGION"

echo "Sync complete. Active slot is now '$NEXT_SLOT' (replicate_id: $NEW_REPLICATE_ID)"
```

---

## Lambda Handler: CGI Environment Mapping

The `interpreter` binary reads the following CGI environment variables.
The Go handler populates them from the API Gateway v2 event payload.

| CGI variable | API GW v2 source | Notes |
|---|---|---|
| `REQUEST_METHOD` | `requestContext.http.method` | `GET` or `POST` |
| `QUERY_STRING` | `rawQueryString` (GET) | Timeout injected if absent |
| `REMOTE_ADDR` | `requestContext.http.sourceIp` | Used for per-client rate limiting (dispatcher-side, no-op in offline mode) |
| `HTTP_ORIGIN` | `headers["origin"]` | CORS response headers |
| `HTTP_ACCESS_CONTROL_REQUEST_HEADERS` | `headers["access-control-request-headers"]` | CORS preflight |
| `CONTENT_LENGTH` | `len(body)` as string | POST only; computed after timeout injection |
| `OVERPASS_DB_DIR` | Set by `init()` from DynamoDB | Path to active database slot |

The interpreter writes a CGI-format response to stdout:
```
Content-Type: application/json
Cache-Control: no-cache
Access-Control-Allow-Origin: *

{"version":0.6,"elements":[...]}
```

The handler splits on `\r\n\r\n` (or `\n\n`) to separate headers from body,
parses `Status:` header for the HTTP status code (default 200), and returns an
`APIGatewayV2HTTPResponse`.

---

## Timeout Injection

For queries via API Gateway (30-second hard limit for HTTP API), the handler prepends
`[timeout:25]` if the query does not already contain a `[timeout:...]` setting:

```go
const apiGWTimeoutSeconds = 25

func injectTimeout(query string) string {
    if strings.Contains(query, "[timeout:") {
        return query
    }
    return fmt.Sprintf("[timeout:%d]", apiGWTimeoutSeconds) + query
}
```

For queries via Lambda Function URL (routed through the `/query-extended` CloudFront
behaviour), the injection is skipped. The interpreter's default maximum timeout
applies (up to 900 s Lambda timeout).
