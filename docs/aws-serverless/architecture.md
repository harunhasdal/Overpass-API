# Architecture

## System Diagram

```
Internet
    │
    ▼
[CloudFront CDN]
    │  Cache: /api/status (30s), /api/timestamp (60s)
    │  Cache: GET /api/interpreter on query hash (5 min, optional)
    │  No cache: POST /api/interpreter
    ▼
[API Gateway HTTP API]
    ├── ANY  /api/interpreter  → Lambda: overpass-query   (timeout: 30s)
    ├── GET  /api/status       → Lambda: overpass-status
    └── GET  /api/timestamp    → Lambda: overpass-timestamp

    [Lambda Function URL]  ← CloudFront alternate origin for long queries (>30s)
    └── POST /query-extended  → Lambda: overpass-query    (timeout: 900s)
         │
         │  (Lambda runs in VPC, EFS mounted at /mnt/overpass/)
         │  Cold start: reads active_slot from DynamoDB → sets OVERPASS_DB_DIR
         ▼
[Lambda: overpass-query]
  Packaging: ECR container image (ubuntu:24.04-slim base)
  Memory:    3008 MB
  Timeout:   900 s
  EFS mount: /mnt/overpass/
  Env vars (resolved at cold start from DynamoDB):
    OVERPASS_DB_DIR=/mnt/overpass/db-{active_slot}/
  Action:    Go handler execs /usr/local/bin/interpreter (offline mode — no socket)
         │
         │  Direct file access (no dispatcher socket)
         │  Reads from active slot only: /mnt/overpass/db-{active_slot}/
         ▼
[EFS: overpass-db-efs]
  Throughput: Provisioned, start at 250 MiB/s
  Performance mode: General Purpose
  Encryption: AWS KMS CMK
  Access Point: /db → mounted at /mnt/overpass/ (Lambda + sync task)

  Directory layout on EFS:
    /mnt/overpass/
      db-a/                   ← database slot A
        nodes.bin             ┐
        ways.bin              │
        relations.bin         │ Overpass database files
        node_tags_local.bin   │ (~60 GB for full planet, no attic)
        way_tags_local.bin    │
        areas.bin             ┘
        osm_base_version      ← timestamp of last applied diff
        replicate_id          ← last applied day sequence number
        transactions.log
      db-b/                   ← database slot B (identical structure)
        ...

         │
         └── [Fargate Spot Task: overpass-sync-daily]
               EventBridge: cron(0 2 * * ? *)  — 02:00 UTC daily
               Image: ubuntu:24.04-slim based
               1 vCPU / 4 GB, FARGATE_SPOT
               1. Reads active_slot from DynamoDB
               2. rsync /mnt/overpass/db-{active}/ → /mnt/overpass/db-{next}/
               3. Starts local dispatcher at /tmp/ (write coordination for update_from_dir)
               4. fetch_osc.sh + apply_osc_to_db.sh → writes to db-{next}/
               5. rules_loop.sh (area derivation) → writes to db-{next}/
               6. Kills local dispatcher
               7. DynamoDB atomic write: active_slot = {next}

[DynamoDB: overpass-sync-state]
  PK="CONFIG":  active_slot, replicate_id, status, last_sync_at

[S3: overpass-planet-dumps]      ← Planet PBF for initial load, versioned

[ECR: overpass]  ← Single repository, tagged by component:
  overpass:lambda      ← Lambda container image (ubuntu:24.04-slim)
  overpass:sync        ← Fargate sync image (includes dispatcher binary for local use)
```

---

## Dispatcher-Free Query Execution

Lambda functions execute queries entirely without a running dispatcher service. This is
possible because `dispatcher_stub.cc` already implements an "offline mode": when the
`db_dir` parameter passed to the `Dispatcher_Stub` constructor is non-empty, it skips
all socket communication and shared memory operations and opens the database files
directly via `Nonsynced_Transaction`.

A two-line change to `web_query.cc` enables this mode when `OVERPASS_DB_DIR` is set:

```cpp
// Before: always passed empty string, always forced dispatcher mode
Dispatcher_Stub dispatcher("", &error_output, xml_raw, area_level, ...);

// After: non-empty db_dir triggers offline mode
const char* standalone_db = getenv("OVERPASS_DB_DIR");
Dispatcher_Stub dispatcher(standalone_db ? standalone_db : "", &error_output, xml_raw, area_level, ...);
```

In offline mode:
- No Unix socket connection is made
- No `shm_open` call is made
- Database files are opened directly from the `OVERPASS_DB_DIR` path
- Area queries work identically — the area transaction opens area database files from
  the same directory
- The offline mode guard (`file_present(db_dir + shared_name)`) ensures no dispatcher
  socket file is present at the path — satisfied because blue-green slots are clean
  directories with no socket files

### Why the Dispatcher Is Still Used (for Sync Only)

`update_from_dir` (the C++ binary that applies OSC diffs) uses `Dispatcher_Client`
directly for write-lock coordination. This ensures atomic multi-file commits: the
dispatcher sequences write transactions so file renames are consistent.

In the sync task, a **local ephemeral dispatcher** is started within the Fargate
container, bound to `/tmp/` (not EFS). It serves `update_from_dir`'s write-lock
protocol for the duration of the sync run, then exits with the container. No EFS socket
is created. No always-on dispatcher service is needed.

---

## Blue-Green Database Rotation

Write safety without read locks is achieved by never writing to the directory that
Lambda is currently reading.

```
Sync cycle N:
  active_slot = "a"   Lambda reads from /mnt/overpass/db-a/
  sync writes to      /mnt/overpass/db-b/   (no readers here)
  after full write:   DynamoDB active_slot → "b"

Sync cycle N+1:
  active_slot = "b"   Lambda reads from /mnt/overpass/db-b/
  sync writes to      /mnt/overpass/db-a/   (no readers here)
  after full write:   DynamoDB active_slot → "a"
```

**Safety invariant:** A Lambda container reads `active_slot` from DynamoDB at cold start
and caches it for the container's lifetime. Slot reuse interval (how long before a slot
is overwritten again) is at minimum one full sync cycle — 24 hours for daily sync.
Lambda's maximum runtime is 15 minutes. The margin is 96×.

**DynamoDB concurrency guard:** The sync task uses a conditional write to claim the
"syncing" status:

```
ConditionExpression: #status = :ready
```

If a second sync task fires (e.g., EventBridge overlap), it fails the condition and
exits cleanly, leaving the in-progress sync undisturbed.

---

## Networking and VPC Design

```
Region: us-east-1  (or eu-west-1 for European-primary deployments)

VPC: overpass-vpc  CIDR 10.0.0.0/16
  Private Subnet A  (us-east-1a)  10.0.1.0/24  ← Lambda, Fargate, EFS
  Private Subnet B  (us-east-1b)  10.0.2.0/24  ← Lambda, Fargate, EFS
  Private Subnet C  (us-east-1c)  10.0.3.0/24  ← Lambda, Fargate, EFS
  (No public subnets needed for compute)

NAT Gateway: 1 in AZ-a attached to private subnet route tables
  Used for: sync tasks reaching planet.osm.org/replication/day/
  For HA: add one per AZ (adds ~$65/month each)

VPC Endpoints (no NAT cost for AWS traffic):
  Gateway endpoint:   com.amazonaws.REGION.s3
  Interface endpoint: com.amazonaws.REGION.ecr.api
  Interface endpoint: com.amazonaws.REGION.ecr.dkr
  Interface endpoint: com.amazonaws.REGION.logs
  Interface endpoint: com.amazonaws.REGION.monitoring
  Interface endpoint: com.amazonaws.REGION.xray
  Interface endpoint: com.amazonaws.REGION.dynamodb  ← for Lambda + sync DynamoDB calls
```

### Security Groups

| Group | Inbound | Outbound |
|---|---|---|
| `sg-lambda` | none | 2049/tcp → `sg-efs`; 443/tcp → VPC endpoints |
| `sg-fargate` | none | 2049/tcp → `sg-efs`; 443/tcp → internet (OSM replication, ECR) |
| `sg-efs` | 2049/tcp ← `sg-lambda`; 2049/tcp ← `sg-fargate` | none |

Note: `sg-fargate` no longer needs inbound rules from Lambda because there is no
dispatcher socket. Lambda reads EFS directly.

---

## Container Image Strategy

Two runtime environments (Lambda, sync) share the same builder stage. The dispatcher
stage is removed. The sync image retains the `dispatcher` binary for use as a
local-only ephemeral process during the sync run.

```
docker/Dockerfile  (multi-stage, ubuntu:24.04-slim throughout)

  Stage: builder
    Base: ubuntu:24.04-slim
    Installs: gcc, g++, make, autoconf, automake, libtool,
              libexpat1-dev, zlib1g-dev, liblz4-dev, curl
    Builds: all Overpass binaries with --enable-lz4
    Output: /opt/overpass/bin/

  Stage: lambda
    Base: ubuntu:24.04-slim
    Copies: interpreter (patched for offline mode), osm3s_query, Go handler binary
    Entry:  Go Lambda handler (cold start reads DynamoDB slot, sets OVERPASS_DB_DIR)
    No dispatcher binary — offline mode requires none

  Stage: sync
    Base: ubuntu:24.04-slim
    Copies: dispatcher, migrate_database, update_from_dir, osm3s_query, shell scripts
    Entry:  sync-entrypoint.sh
    Note:   dispatcher is started locally in /tmp/ for write coordination only;
            it never creates an EFS socket and exits with the container
```

---

## Data Flow: Query Execution

```
1. Client sends HTTP request to CloudFront
2. CloudFront forwards to API Gateway (cache miss)
3. API Gateway triggers Lambda: overpass-query
4. Lambda Go handler (cold start only):
   a. GetItem from DynamoDB: PK="CONFIG" → active_slot = "a"
   b. Set OVERPASS_DB_DIR = /mnt/overpass/db-a/
   c. Cache active_slot for container lifetime
5. Lambda Go handler (all invocations):
   a. Parses API GW event → sets CGI env vars:
      REQUEST_METHOD, QUERY_STRING, REMOTE_ADDR,
      HTTP_ORIGIN, CONTENT_LENGTH, OVERPASS_DB_DIR
   b. Injects [timeout:25] if no timeout in query (API GW route only)
   c. exec /usr/local/bin/interpreter
6. interpreter (C++, offline mode):
   a. Reads CGI input, parses Overpass QL
   b. Dispatcher_Stub detects non-empty OVERPASS_DB_DIR → offline mode
   c. Opens database files directly from /mnt/overpass/db-a/
   d. Executes statement tree
   e. Writes CGI response (headers + body) to stdout
7. Lambda handler parses CGI stdout → APIGatewayV2HTTPResponse
8. API Gateway returns HTTP response to CloudFront
9. CloudFront caches if applicable and returns to client
```

## Data Flow: Daily Sync

```
1. EventBridge cron fires at 02:00 UTC
2. ECS RunTask launches overpass-sync-daily Fargate Spot task
3. Sync container (sync-entrypoint.sh):
   a. DynamoDB GetItem PK="CONFIG": active_slot="a", replicate_id="005123456"
   b. DynamoDB conditional UpdateItem: status="syncing"
      (fails and exits if status != "ready" — prevents double-run)
   c. rsync /mnt/overpass/db-a/ → /mnt/overpass/db-b/
      (copies only changed files; inactive slot brought to current state)
   d. migrate_database --db-dir=/mnt/overpass/db-b/
   e. Start local osm-base dispatcher: --db-dir=/mnt/overpass/db-b/ --socket-dir=/tmp/
   f. Start local areas dispatcher:    --db-dir=/mnt/overpass/db-b/ --socket-dir=/tmp/
   g. fetch_osc.sh: curl planet.osm.org/replication/day/<seq>.osc.gz
      → /mnt/overpass/db-b/tmp/
   h. OVERPASS_SOCKET_DIR=/tmp/ apply_osc_to_db.sh
      → update_from_dir connects to /tmp/osm3s_osm_base (local dispatcher)
      → Applies OSC changes to /mnt/overpass/db-b/ database files
      → Dispatcher performs atomic write commit (file rename)
   i. OVERPASS_SOCKET_DIR=/tmp/ rules_loop.sh (area derivation)
      → osm3s_query --rules connects to /tmp/osm3s_areas (local dispatcher)
      → Rebuilds area data in /mnt/overpass/db-b/
   j. Send TERMINATE to both local dispatchers; wait for exit
   k. DynamoDB UpdateItem: active_slot="b", replicate_id="005123457",
      status="ready", last_sync_at=<now>
4. Fargate task exits. Lambda containers on next cold start resolve active_slot="b".
   Warm Lambda containers continue reading db-a/ for their remaining lifetime (safe —
   db-a/ will not be overwritten for another 24 hours).
```

---

## API Gateway Timeout Constraint

API Gateway HTTP API has a hard **30-second** maximum integration timeout (not configurable).
REST API has a 29-second configurable maximum. Neither is suitable for long-running
Overpass queries.

| Tier | Route | Timeout | Use case |
|---|---|---|---|
| Standard | API GW HTTP API → Lambda | 30 s (25 s injected) | Most queries |
| Extended | Lambda Function URL → CloudFront | 900 s | Large exports, complex queries |

The Go Lambda handler injects `[timeout:25]` into queries arriving via the API GW route.
Clients needing longer execution use the `/query-extended` CloudFront behaviour, which
routes to the Lambda Function URL directly, bypassing API Gateway.

## Lambda Function URL: Authentication and OAC

The Lambda Function URL **must** use `AuthType: AWS_IAM` (not `NONE`). When `AuthType: NONE`
is used, the Function URL is publicly reachable by anyone — CloudFront provides no
enforcement barrier, bypassing WAF, rate limiting, and caching.

With `AuthType: AWS_IAM`, restrict invocations to the CloudFront distribution only using
Origin Access Control (OAC):

```
OAC configuration:
  OriginAccessControlOriginType: lambda
  SigningProtocol:               sigv4
  SigningBehavior:               always

Lambda resource-based policy — two statements required:
  Principal: cloudfront.amazonaws.com
  Action:    lambda:InvokeFunctionUrl
  Condition: StringEquals aws:SourceArn = arn:aws:cloudfront::ACCOUNT:distribution/DIST_ID

  Principal: cloudfront.amazonaws.com
  Action:    lambda:InvokeFunction
  Condition: StringEquals aws:SourceArn = arn:aws:cloudfront::ACCOUNT:distribution/DIST_ID
```

### WAF and Rate Limiting

The `/query-extended` path bypasses API Gateway entirely, so any WAF rules attached to
API Gateway do not apply. To enforce rate limiting and abuse prevention on all paths
(including extended queries), attach a WAF WebACL to the **CloudFront distribution**
rather than (or in addition to) API Gateway.
