# Design Document: AWS Serverless Migration

## Overview

This design migrates the Overpass API from a traditional single-server CGI+daemon deployment to AWS serverless infrastructure. The core C++ query engine is preserved unmodified (except for a 2-line patch enabling dispatcher-free offline mode). The hosting layer is replaced with Lambda (ECR container images), EFS (blue-green database slots), API Gateway, CloudFront, Fargate Spot (daily sync only), and DynamoDB (state coordination).

The key architectural insight is that `Dispatcher_Stub` in `dispatcher_stub.cc` already implements a complete offline mode: when `db_dir` is non-empty, it skips all Unix socket and shared memory operations, opening database files directly via `Nonsynced_Transaction`. The migration exploits this by passing `OVERPASS_DB_DIR` from the environment, enabling Lambda to execute queries without any running dispatcher process.

Write safety is achieved through blue-green database rotation: two complete database copies on EFS (`db-a/`, `db-b/`), with Lambda always reading from the active slot while the daily sync task writes to the inactive slot. DynamoDB provides atomic slot switching and sync locking.

```mermaid
graph TB
    Client[Internet Client] --> CF[CloudFront CDN]
    CF -->|Standard queries ≤30s| APIGW[API Gateway HTTP API]
    CF -->|Long queries ≤900s| FURL[Lambda Function URL<br/>OAC + AWS_IAM]
    APIGW --> LQ[Lambda: overpass-query<br/>3008MB / 900s / PC:5]
    APIGW --> LS[Lambda: overpass-status]
    APIGW --> LT[Lambda: overpass-timestamp]
    FURL --> LQ
    LQ -->|Cold start: GetItem| DDB[(DynamoDB<br/>overpass-sync-state)]
    LQ -->|Direct file read<br/>offline mode| EFS[(EFS: overpass-db-efs<br/>db-a/ + db-b/)]
    LS --> DDB
    LS --> EFS
    LT --> EFS
    EB[EventBridge<br/>cron 02:00 UTC] -->|RunTask| FG[Fargate Spot<br/>overpass-sync-daily]
    FG -->|rsync + apply diffs| EFS
    FG -->|Lock/switch slot| DDB
    FG -->|Local dispatchers<br/>in /tmp/| FG
    CI[GitHub Actions] -->|Push images| ECR[ECR: overpass]
    CI -->|UpdateFunctionCode| LQ
    ECR --> LQ
    ECR --> FG
```

## Architecture

### Dispatcher-Free Query Execution

The existing `Dispatcher_Stub` constructor (in `src/overpass_api/dispatch/dispatcher_stub.cc`) branches on `db_dir`:

- **`db_dir == ""`** (current behavior): Creates `Dispatcher_Client`, connects to Unix socket, acquires read lock via shared memory, opens `Nonsynced_Transaction` from the dispatcher's directory.
- **`db_dir != ""`** (offline mode): Checks for dispatcher socket file presence (guard against accidental use alongside a running dispatcher), then directly creates `Nonsynced_Transaction` from `db_dir`. No socket, no `shm_open`, no dispatcher process needed. Area queries work identically — `area_transaction` is created from the same `db_dir`.

The 2-line patch to `web_query.cc` (line ~89) changes the `Dispatcher_Stub` constructor call from always passing `""` to passing `getenv("OVERPASS_DB_DIR")` when set:

```cpp
const char* standalone_db = getenv("OVERPASS_DB_DIR");
Dispatcher_Stub dispatcher(standalone_db ? standalone_db : "", &error_output, ...);
```

This is safe because:
1. Blue-green EFS slots contain no dispatcher socket files, so the `file_present()` guard in offline mode never triggers.
2. `Nonsynced_Transaction` with `Access_Mode::readonly` requires no write coordination.
3. The existing offline mode code path is already used by `osm3s_query --db-dir=...` and is well-tested.

### Blue-Green Database Rotation

```mermaid
sequenceDiagram
    participant Lambda
    participant DDB as DynamoDB
    participant EFS_A as EFS db-a/
    participant EFS_B as EFS db-b/
    participant Sync as Fargate Sync

    Note over DDB: active_slot = "a", status = "ready"
    Lambda->>DDB: GetItem(CONFIG) [cold start]
    DDB-->>Lambda: active_slot = "a"
    Lambda->>EFS_A: Read queries (offline mode)

    Sync->>DDB: GetItem(CONFIG)
    DDB-->>Sync: active_slot = "a"
    Sync->>DDB: UpdateItem(status="syncing") [conditional: status="ready"]
    Sync->>EFS_A: rsync db-a/ → db-b/
    Sync->>EFS_B: Apply OSC diffs (local dispatcher in /tmp/)
    Sync->>EFS_B: Rebuild areas (local dispatcher in /tmp/)
    Sync->>DDB: UpdateItem(active_slot="b", status="ready")

    Note over DDB: active_slot = "b", status = "ready"
    Lambda->>DDB: GetItem(CONFIG) [next cold start]
    DDB-->>Lambda: active_slot = "b"
    Lambda->>EFS_B: Read queries (offline mode)
```

Safety invariants:
- Lambda reads from the active slot; sync writes only to the inactive slot. No concurrent read/write on the same directory.
- Warm Lambda containers cache `active_slot` for their lifetime. The previous slot remains unmodified for 24 hours (next sync cycle), providing a 96× safety margin over Lambda's 15-minute max runtime.
- DynamoDB conditional write (`status = "ready"`) prevents concurrent sync runs.

### Networking

```
VPC: 10.0.0.0/16
├── Private Subnet A (AZ-a): 10.0.1.0/24
├── Private Subnet B (AZ-b): 10.0.2.0/24
├── Private Subnet C (AZ-c): 10.0.3.0/24
├── NAT Gateway (AZ-a) — for sync task internet access
├── VPC Gateway Endpoint: S3
└── VPC Interface Endpoints: ECR API, ECR DKR, CloudWatch Logs,
    CloudWatch Monitoring, X-Ray, DynamoDB
```

Security groups enforce least-privilege network access:
- `sg-lambda`: outbound NFS (2049) to `sg-efs`, outbound HTTPS (443) to VPC endpoints. No inbound.
- `sg-fargate`: outbound NFS (2049) to `sg-efs`, outbound HTTPS (443) to internet. No inbound.
- `sg-efs`: inbound NFS (2049) from `sg-lambda` and `sg-fargate`. No outbound.

No inbound rules from Lambda to Fargate — Lambda reads EFS directly in offline mode, no dispatcher socket connection.


## Components and Interfaces

### Component 1: C++ Offline Mode Patch (`web_query.cc`)

**Modified file:** `src/overpass_api/dispatch/web_query.cc`

A 2-line change to the `main()` function. Before the `Dispatcher_Stub` constructor call (~line 89), read `OVERPASS_DB_DIR` from the environment:

```cpp
const char* standalone_db = getenv("OVERPASS_DB_DIR");
Dispatcher_Stub dispatcher(standalone_db ? standalone_db : "", &error_output,
    global_settings.get_input_params().find("data")->second,
    area_level, max_allowed_time, max_allowed_space, global_settings);
```

No changes to `dispatcher_stub.cc` — the offline mode branch (lines ~260–290) already handles non-empty `db_dir` correctly:
- Creates `Nonsynced_Transaction(readonly, false, db_dir, "")`
- Creates `area_transaction` from the same `db_dir` when `area_level > 0`
- Reads `osm_base_version` and `area_version` from `db_dir`
- Guards against accidental use with a running dispatcher via `file_present(db_dir + shared_name)`

### Component 2: Go Lambda Handler (`lambda/handler/main.go`)

**Interface:** AWS Lambda Runtime API (via `aws-lambda-go`)

**Input:** `events.APIGatewayV2HTTPRequest`
**Output:** `events.APIGatewayV2HTTPResponse`

Key responsibilities:

1. **Cold-start slot resolution** (`init()` → `resolveActiveSlot()`):
   - DynamoDB `GetItem(overpass-sync-state, PK=CONFIG)` → reads `active_slot`
   - Sets `OVERPASS_DB_DIR=/mnt/overpass/db-{slot}/` in process environment
   - Fallback to `db-a/` on DynamoDB failure with stderr warning
   - Cached for container lifetime (no DynamoDB calls on warm invocations)

2. **Handler mode switching** (based on `HANDLER_MODE` env var):
   - `query` (default): Full CGI proxy flow
   - `status`: Exec `osm3s_query --status`, return output
   - `timestamp`: Read `$OVERPASS_DB_DIR/osm_base_timestamp`, return contents

3. **CGI environment translation** (query mode):

   | CGI Variable | Source |
   |---|---|
   | `REQUEST_METHOD` | `requestContext.http.method` |
   | `QUERY_STRING` | `rawQueryString` (GET) |
   | `CONTENT_LENGTH` | `len(body)` after timeout injection (POST) |
   | `REMOTE_ADDR` | `requestContext.http.sourceIp` |
   | `HTTP_ORIGIN` | `headers["origin"]` |
   | `HTTP_ACCESS_CONTROL_REQUEST_HEADERS` | `headers["access-control-request-headers"]` |
   | `OVERPASS_DB_DIR` | From `init()` DynamoDB resolution |

4. **Timeout injection** (API Gateway route only):
   - If query does not contain `[timeout:]`, prepend `[timeout:25]`
   - Recompute `CONTENT_LENGTH` for POST after injection

5. **CGI response parsing**:
   - Split interpreter stdout on first `\r\n\r\n` or `\n\n`
   - Parse `Status:` header for HTTP status code (default 200)
   - Map remaining CGI headers to response headers
   - Non-zero interpreter exit code → HTTP 500

6. **Error handling**:
   - Database file access error (exit code) → HTTP 503 + `Retry-After: 5`
   - Interpreter crash/start failure → HTTP 500 + JSON error body
   - DynamoDB unreachable at cold start → fallback slot + warning log

**Dependencies:** `aws-lambda-go`, `aws-sdk-go-v2` (config, dynamodb)

### Component 3: Unified Dockerfile (`docker/Dockerfile`)

Multi-stage build from `ubuntu:24.04-slim`:

```
Stage: builder
  ├── gcc, g++, make, autoconf, automake, libtool
  ├── libexpat1-dev, zlib1g-dev, liblz4-dev
  └── Builds all C++ binaries with --enable-lz4 to /opt/overpass/

Stage: lambda (FROM ubuntu:24.04-slim)
  ├── Runtime libs: libexpat1, zlib1g, liblz4-1, ca-certificates
  ├── /usr/local/bin/interpreter (patched offline mode)
  ├── /usr/local/bin/osm3s_query
  ├── /var/runtime/bootstrap (Go handler binary)
  └── ENTRYPOINT: /var/runtime/bootstrap
  NOTE: No dispatcher binary

Stage: sync (FROM ubuntu:24.04-slim)
  ├── Runtime libs + curl, ca-certificates, rsync, awscli, jq
  ├── /usr/local/bin/dispatcher (local use in /tmp/ only)
  ├── /usr/local/bin/migrate_database, update_from_dir, osm3s_query
  ├── /usr/local/bin/fetch_osc.sh, apply_osc_to_db.sh
  ├── /entrypoint.sh (sync-entrypoint.sh)
  └── ENTRYPOINT: /entrypoint.sh
```

### Component 4: Sync Entrypoint (`docker/sync-entrypoint.sh`)

**Interface:** Fargate container entrypoint, invoked by EventBridge → ECS RunTask

**Flow:**
1. Read `active_slot` and `replicate_id` from DynamoDB (`PK=CONFIG`)
2. Claim sync lock: conditional `UpdateItem(status="syncing")` where `status="ready"`
3. `rsync -a --delete` active slot → inactive slot
4. `migrate_database --migrate --db-dir=<inactive>/` (tolerate non-zero exit)
5. Start 2 local dispatchers bound to `/tmp/` (osm-base + areas)
6. Wait ≤60s for socket files `/tmp/osm3s_osm_base` and `/tmp/osm3s_areas`
7. `fetch_osc.sh` + `apply_osc_to_db.sh` with `OVERPASS_SOCKET_DIR=/tmp/`
8. `osm3s_query --rules` with `OVERPASS_SOCKET_DIR=/tmp/` (area rebuild)
9. SIGTERM both dispatchers, wait for exit
10. Atomic DynamoDB `UpdateItem`: `active_slot=<next>`, `status="ready"`, `replicate_id=<new>`, `last_sync_at=<now>`

**Error handling:**
- Conditional write failure (step 2) → exit non-zero, log "sync already in progress"
- Dispatcher socket timeout (step 6) → exit non-zero
- SIGTERM trap for Fargate Spot reclamation → cleanup dispatchers, set DynamoDB `status="failed"`

### Component 5: fetch_osc.sh Compatibility Fix

**Modified file:** `src/bin/fetch_osc.sh`

Two changes:
1. Replace `wget -nv -O` with `curl -fsSL -o` in the `fetch_file()` function (ubuntu:24.04-slim includes curl but not wget)
2. Default `DIFF_URL` changed from minute replication to `https://planet.osm.org/replication/day/`

### Component 6: CI/CD Pipeline (`.github/workflows/build.yml`)

**Trigger:** Push to `master` with changes in `src/`, `docker/`, or `lambda/`

**Steps:**
1. Build Go handler binary (`GOOS=linux GOARCH=amd64`)
2. Configure AWS credentials (OIDC → `github-actions-overpass` role)
3. Build both Docker targets (lambda, sync)
4. Push to ECR with commit-SHA and `latest` tags
5. Smoke test: `ldd /usr/local/bin/interpreter` in lambda image
6. `aws lambda update-function-code` for `overpass-query` with commit-SHA image

No Fargate service redeployment — sync task picks up new image at next EventBridge trigger.

### Component 7: CloudFront Distribution

**Dual origin architecture:**

| Origin | Backend | Use Case |
|---|---|---|
| `api-gateway` | API Gateway HTTP API | Standard queries (≤30s), status, timestamp |
| `lambda-url` | Lambda Function URL (OAC, AWS_IAM) | Long queries (≤900s) |

**Cache behaviors:**

| Path | Origin | Cache TTL |
|---|---|---|
| `/api/status` | api-gateway | 30s |
| `/api/timestamp` | api-gateway | 60s |
| `GET /api/interpreter` | api-gateway | Respect Cache-Control |
| `POST /api/interpreter` | api-gateway | No cache |
| `/query-extended` | lambda-url | No cache |
| `*` (default) | api-gateway | No cache |

Lambda Function URL requires `AuthType: AWS_IAM` + OAC (`sigv4`, `always` sign) + two resource-based policy statements (`lambda:InvokeFunctionUrl` and `lambda:InvokeFunction` scoped to distribution ARN).

### Component 8: WAF WebACL

Attached to CloudFront distribution (not API Gateway) to cover all paths including `/query-extended`.
Rate-based rule limiting requests per source IP across all endpoints.


## Data Models

### DynamoDB Table: `overpass-sync-state`

**Table configuration:** Partition key `pk` (String), PAY_PER_REQUEST, PITR enabled.

**CONFIG Item (PK=`CONFIG`):**

| Attribute | Type | Values | Description |
|---|---|---|---|
| `pk` | S | `"CONFIG"` | Partition key |
| `active_slot` | S | `"a"` or `"b"` | Which EFS slot Lambda reads from |
| `replicate_id` | S | e.g. `"005123456"` | Last applied OSC sequence number |
| `status` | S | `"ready"` or `"syncing"` | Sync lock state |
| `last_sync_at` | S | ISO-8601 | Timestamp of last successful sync |

**Audit Log Items (PK=`LOG#<ISO-timestamp>`):**

| Attribute | Type | Description |
|---|---|---|
| `pk` | S | `"LOG#2025-01-15T02:45:00Z"` |
| `slot` | S | Slot that was written to |
| `replicate_from` | S | Starting replicate_id |
| `replicate_to` | S | Ending replicate_id |
| `duration_s` | N | Sync duration in seconds |
| `outcome` | S | `"success"` or `"failure"` |
| `error` | S | Error message (if failed) |

### EFS Directory Layout

```
/mnt/overpass/           (EFS Access Point: /db, uid=1000, gid=1000, mode 0755)
├── db-a/                (Blue-green slot A)
│   ├── nodes.bin
│   ├── ways.bin
│   ├── relations.bin
│   ├── node_tags_local.bin
│   ├── way_tags_local.bin
│   ├── areas.bin
│   ├── osm_base_version
│   ├── area_version
│   ├── replicate_id
│   ├── transactions.log
│   └── tmp/             (working directory for OSC apply)
└── db-b/                (Blue-green slot B — identical structure)
    └── ...
```

No dispatcher socket files exist in either slot. The `file_present()` guard in `Dispatcher_Stub` offline mode is satisfied.

### ECR Image Tags

| Tag Pattern | Used By | Contents |
|---|---|---|
| `overpass:lambda-{sha}` | Lambda functions | Go handler + interpreter (offline) + osm3s_query |
| `overpass:lambda` | Lambda (latest) | Same as above |
| `overpass:sync-{sha}` | Fargate sync task | dispatcher + update tools + shell scripts |
| `overpass:sync` | Fargate (latest) | Same as above |

### Lambda Function Configuration

| Function | Memory | Timeout | PC | HANDLER_MODE | Purpose |
|---|---|---|---|---|---|
| `overpass-query` | 3008 MB | 900s | 5 | `query` (default) | CGI proxy → interpreter |
| `overpass-status` | 512 MB | 10s | 1 | `status` | Database status |
| `overpass-timestamp` | 512 MB | 10s | 1 | `timestamp` | Last sync timestamp |

### IAM Roles

| Role | Attached To | Key Permissions |
|---|---|---|
| `overpass-lambda-execution` | Lambda functions | CloudWatch Logs, EFS ClientMount (scoped to AP), DynamoDB GetItem, VPC networking, X-Ray |
| `overpass-fargate-execution` | Fargate task execution | `AmazonECSTaskExecutionRolePolicy` (ECR pull, logs) |
| `overpass-sync-task` | Fargate task role | EFS ClientMount+ClientWrite, DynamoDB Get/Update/PutItem, CloudWatch Logs |
| `overpass-eventbridge-scheduler` | EventBridge Scheduler | `ecs:RunTask`, `iam:PassRole` for both Fargate roles |
| `github-actions-overpass` | GitHub Actions OIDC | ECR push, Lambda UpdateFunctionCode. No `ecs:UpdateService`. |

### CloudWatch Alarms

| Alarm | Condition | Severity |
|---|---|---|
| Lambda error rate | `overpass-query` errors > 1% / 5min | High |
| Sync DLQ depth | SQS `ApproximateNumberOfMessagesVisible` > 0 | High |
| EFS throughput | `MeteredIOBytes` > 80% of `PermittedThroughput` | Medium |
| Sync stuck | DynamoDB `status = "syncing"` > 6 hours | High |
| Lambda p99 duration | > 25s | Medium |


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

This feature spans IaC, shell scripts, a C++ patch, and a Go Lambda handler. PBT applies to the Go Lambda handler's pure functions (CGI translation, response parsing, timeout injection). IaC requirements (10–17, 19, 21) are tested via snapshot/smoke tests. Shell scripts (8, 9) and C++ integration (1) are tested via integration tests. The properties below target the Go handler logic.

### Property 1: CGI Environment Translation Preserves All Event Fields

*For any* valid API Gateway v2 HTTP event with arbitrary method, query string, body, source IP, origin header, and access-control-request-headers, the CGI environment variables produced by the handler SHALL correctly map: `REQUEST_METHOD` = `requestContext.http.method`, `QUERY_STRING` = `rawQueryString` (GET), `CONTENT_LENGTH` = byte length of the body passed to the interpreter (after any timeout injection), `REMOTE_ADDR` = `requestContext.http.sourceIp`, `HTTP_ORIGIN` = `headers["origin"]` (when present), and `HTTP_ACCESS_CONTROL_REQUEST_HEADERS` = `headers["access-control-request-headers"]` (when present).

**Validates: Requirements 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 5.3**

### Property 2: CGI Response Parsing Round-Trip

*For any* CGI output consisting of a header block (with or without a `Status:` line, and zero or more other headers) followed by a blank line separator (`\r\n\r\n` or `\n\n`) followed by an arbitrary body, the handler's response parser SHALL: extract the numeric status code from the `Status:` header (or default to 200 if absent), map all non-`Status:` headers to the response headers map, and return the body content unmodified.

**Validates: Requirements 4.1, 4.2, 4.3, 4.4**

### Property 3: Timeout Injection Idempotence and Correctness

*For any* Overpass QL query string, if the string does not contain `[timeout:]`, the handler SHALL prepend `[timeout:25]` to produce a modified string that contains exactly one `[timeout:25]` prefix. If the string already contains `[timeout:]`, the handler SHALL return the string unmodified. In both cases, applying timeout injection twice SHALL produce the same result as applying it once (idempotence).

**Validates: Requirements 5.1, 5.2**

## Error Handling

### Lambda Handler Errors

| Condition | HTTP Status | Headers | Body | Requirement |
|---|---|---|---|---|
| Interpreter exits non-zero (general) | 500 | — | JSON `{"error": "<description>"}` | 4.5, 20.2 |
| Interpreter exits with file access error (errno 2 on DB files) | 503 | `Retry-After: 5` | JSON `{"error": "database temporarily unavailable"}` | 20.1 |
| Interpreter fails to start / crashes | 500 | — | JSON `{"error": "interpreter process failed: <detail>"}` | 20.2 |
| DynamoDB unreachable at cold start | N/A (fallback) | — | Queries served from `db-a/` | 2.3, 20.3 |
| DynamoDB returns unexpected `active_slot` value | N/A (fallback) | — | Fall back to `db-a/`, log warning | 2.3 |

### Sync Entrypoint Errors

| Condition | Behavior | Recovery |
|---|---|---|
| DynamoDB conditional write fails (sync already running) | Exit non-zero, log message | Next EventBridge trigger retries |
| Dispatcher socket timeout (60s) | Exit non-zero | DynamoDB `status` remains `"syncing"`, alarm fires after 6h |
| Fargate Spot reclamation (SIGTERM) | Trap SIGTERM, kill dispatchers, set DynamoDB `status="failed"` | Next trigger detects stale `syncing` status, resets and retries |
| rsync failure | Exit non-zero (set -e) | Same as socket timeout |
| fetch_osc.sh / apply_osc_to_db.sh failure | Exit non-zero | Same as socket timeout |
| Slot switch never completes | `active_slot` unchanged in DynamoDB | Lambda continues reading previous valid slot indefinitely |

### Infrastructure Resilience

- **EFS throughput exhaustion:** CloudWatch alarm at 80% utilization. Live increase of provisioned throughput (no downtime).
- **Lambda cold start with EFS:** Provisioned concurrency (5) eliminates cold starts for most traffic. Monitor `Init Duration` metric.
- **Concurrent sync prevention:** DynamoDB conditional write (`status = "ready"`) ensures single-writer. EventBridge `flexibleTimeWindow: OFF`.

## Testing Strategy

### Unit Tests (Go Lambda Handler)

Focus on specific examples and edge cases for the Go handler:

- **Slot resolution:** Mock DynamoDB returning "a", "b", error, missing attribute → verify `OVERPASS_DB_DIR` and fallback behavior
- **Handler mode switching:** Verify `HANDLER_MODE` = "query", "status", "timestamp", unset → correct execution path
- **Error responses:** Interpreter exit codes → correct HTTP status, headers, JSON body
- **CGI edge cases:** Empty body, missing headers, malformed `Status:` line, binary body content

### Property-Based Tests (Go Lambda Handler)

Use `pgregory.net/rapid` (Go property-based testing library). Minimum 100 iterations per property.

Each test references its design property:

```go
// Feature: aws-serverless-migration, Property 1: CGI Environment Translation Preserves All Event Fields
func TestProperty1_CGITranslation(t *testing.T) { ... }

// Feature: aws-serverless-migration, Property 2: CGI Response Parsing Round-Trip
func TestProperty2_CGIResponseParsing(t *testing.T) { ... }

// Feature: aws-serverless-migration, Property 3: Timeout Injection Idempotence and Correctness
func TestProperty3_TimeoutInjection(t *testing.T) { ... }
```

**Generators needed:**
- Random API Gateway v2 HTTP events (method, query string, body, headers, source IP)
- Random CGI output (header block + blank line + body, with/without `Status:` header)
- Random Overpass QL query strings (with/without `[timeout:N]` settings)

### Integration Tests

- **C++ offline mode (Req 1):** Run interpreter with `OVERPASS_DB_DIR` set against a test database. Verify query results, area queries, and absence of dispatcher errors.
- **Sync entrypoint (Req 8):** End-to-end test with mock DynamoDB and test EFS directory. Verify rsync, dispatcher lifecycle, slot switch.
- **Lambda → DynamoDB → EFS (Req 2):** Deploy Lambda in test VPC, verify cold start resolves slot correctly.

### Smoke Tests (IaC and Configuration)

All infrastructure requirements (10–17, 19, 21) are validated via IaC snapshot tests or deployment verification:

- Verify DynamoDB table exists with correct schema and PITR
- Verify VPC, subnets, security groups, endpoints
- Verify EFS configuration (throughput, encryption, access point)
- Verify Lambda function configuration (memory, timeout, VPC, EFS mount)
- Verify API Gateway routes and timeouts
- Verify CloudFront origins, cache behaviors, OAC
- Verify IAM role policies match least-privilege specifications
- Verify WAF WebACL attached to CloudFront with rate-based rule
- Verify CI workflow trigger paths and steps

### Dockerfile Smoke Tests (Req 7)

Run in CI after image build:
- `ldd /usr/local/bin/interpreter` — verify all shared libraries resolve
- Verify `dispatcher` binary absent in lambda image, present in sync image
- Verify `curl`, `rsync`, `jq`, `aws` present in sync image
- Run interpreter with `--help` or small test query in lambda image

### Shell Script Tests (Req 9)

- Verify `fetch_osc.sh` contains `curl` and no `wget` calls
- Verify default `DIFF_URL` is daily replication URL
