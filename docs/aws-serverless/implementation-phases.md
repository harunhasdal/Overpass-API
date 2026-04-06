# Implementation Phases

## Sequencing Rationale

Each phase builds on the previous and has a clear validation milestone before proceeding.
The highest-risk work (C++ offline mode and EFS read performance) is front-loaded so
blockers are discovered early.

```
Stage 0  VPC + EFS (blue-green) + ECR + DynamoDB   foundation, no application risk
Stage 1  Docker build pipeline                       validates ubuntu:24.04-slim binary build
         C++ offline mode patch                      validates interpreter runs without dispatcher
Stage 2  Initial planet load                         populates both EFS slots via temporary EC2
Stage 3  Lambda query function                       validates offline mode with real database ← key milestone
Stage 4  Daily sync pipeline                         validates blue-green rotation end-to-end
Stage 5  CloudFront + API GW                         adds CDN after compute layer is stable
Stage 6  Monitoring                                  formalises dashboards and alerts
```

---

## Phase 0 — Foundation

### 0.1 AWS Account Baseline
- Enable Cost Anomaly Detection with $500 threshold alert
- Enable CloudTrail (all regions) and AWS Config
- Create S3 bucket: `overpass-planet-dumps-{account}` — versioned, private, for initial
  planet import

### 0.2 VPC
- Create VPC `overpass-vpc` CIDR `10.0.0.0/16`
- Create three private subnets (one per AZ): `10.0.1.0/24`, `10.0.2.0/24`, `10.0.3.0/24`
- Create NAT Gateway in AZ-a; associate route table with all private subnets
  (needed for sync tasks to reach planet.osm.org)
- Create VPC Endpoints (see [architecture.md](architecture.md) for full list, including
  the DynamoDB interface endpoint)
- Create Security Groups: `sg-lambda`, `sg-fargate`, `sg-efs`

### 0.3 EFS
- Create EFS `overpass-db-efs`:
  - Performance Mode: `generalPurpose`
  - Throughput Mode: `provisioned`, 250 MiB/s (increase after load testing)
  - Encryption: AWS KMS CMK
  - Lifecycle policy: **disabled** (all files must stay on SSD tier; never enable IA)
- Create Mount Targets in all three private subnets with `sg-efs`
- Create one Access Point:
  - `/db` — posix uid=1000, gid=1000, mode 0755
  - Used by Lambda (read) and sync task (read + write)
- **Note on container UID:** The EFS access point enforces uid=1000/gid=1000 regardless
  of the container's process UID. No `USER` directive is required in the Dockerfile for
  EFS access, but `RUN useradd -u 1000 overpass && USER 1000` is recommended as a
  security hardening measure.
- The blue-green subdirectories (`db-a/`, `db-b/`) are created during the initial planet
  load (Phase 2), not here.

### 0.4 ECR Repository
- Create single repository `overpass` (two image tags: `lambda`, `sync`)

### 0.5 DynamoDB Table
- Create table `overpass-sync-state`:
  - Partition key: `pk` (String)
  - Billing mode: PAY_PER_REQUEST
  - Point-in-time recovery: enabled
- Create initial CONFIG item:
  ```json
  {
    "pk":           { "S": "CONFIG" },
    "active_slot":  { "S": "a" },
    "replicate_id": { "S": "000000000" },
    "status":       { "S": "ready" },
    "last_sync_at": { "S": "1970-01-01T00:00:00Z" }
  }
  ```
  (Will be updated after initial planet load in Phase 2.)

### Validation
- EFS is mountable from a test EC2 instance in the VPC
- DynamoDB table is readable from a test Lambda in the VPC via the DynamoDB endpoint
- NAT Gateway is reachable from private subnets (`curl https://checkip.amazonaws.com`)

---

## Phase 1 — Docker Build Pipeline and C++ Patch

All runtime environments (Lambda, sync) are built from a single multi-stage
`docker/Dockerfile` using `ubuntu:24.04-slim` throughout.

Lambda functions are deployed as **ECR container images**, not zip layers. The Go binary
embeds the Lambda runtime — no separate Lambda Runtime Interface Client is needed.

### 1.1 C++ Offline Mode Patch

**Modified file: `src/overpass_api/dispatch/web_query.cc`**

```diff
-  Dispatcher_Stub dispatcher("", &error_output,
-      global_settings.get_input_params().find("data")->second,
-      area_level, max_allowed_time, max_allowed_space, global_settings);
+  const char* standalone_db = getenv("OVERPASS_DB_DIR");
+  Dispatcher_Stub dispatcher(standalone_db ? standalone_db : "", &error_output,
+      global_settings.get_input_params().find("data")->second,
+      area_level, max_allowed_time, max_allowed_space, global_settings);
```

When `OVERPASS_DB_DIR` is set, `Dispatcher_Stub` enters offline mode: no socket
connection, no `shm_open`, direct file access from the given path. Area queries work
identically in offline mode.

**Local validation before building the Docker image:**

```bash
# Build interpreter with patch applied
cd src && autoreconf -fi && ./configure --enable-lz4 && make -j$(nproc)

# Create a test database or copy an existing one
export OVERPASS_DB_DIR=/path/to/test/db/

# Run a query — should work without any dispatcher running
echo '[out:json];node(1);out;' | ./bin/interpreter
# Expected: JSON response (or empty elements if node 1 is not in test DB)
# Must NOT produce: "dispatcher is turned off" or socket errors
```

### 1.2 Unified Dockerfile

**New file: `docker/Dockerfile`**

```dockerfile
# ── Stage: builder ────────────────────────────────────────────────────────────
FROM ubuntu:24.04-slim AS builder

RUN apt-get update && apt-get install -y --no-install-recommends \
    g++ make autoconf automake libtool \
    libexpat1-dev zlib1g-dev liblz4-dev \
    curl ca-certificates \
    && rm -rf /var/lib/apt/lists/*

COPY . /build
WORKDIR /build/src
RUN autoreconf -fi \
    && ./configure --enable-lz4 --prefix=/opt/overpass \
    && make -j$(nproc) \
    && make install

# ── Stage: lambda ─────────────────────────────────────────────────────────────
FROM ubuntu:24.04-slim AS lambda

RUN apt-get update && apt-get install -y --no-install-recommends \
    libexpat1 zlib1g liblz4-1 ca-certificates \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/overpass/bin/interpreter  /usr/local/bin/interpreter
COPY --from=builder /opt/overpass/bin/osm3s_query  /usr/local/bin/osm3s_query
COPY lambda/handler/overpass-handler               /var/runtime/bootstrap
RUN chmod +x /var/runtime/bootstrap
ENTRYPOINT ["/var/runtime/bootstrap"]

# ── Stage: sync ───────────────────────────────────────────────────────────────
FROM ubuntu:24.04-slim AS sync

RUN apt-get update && apt-get install -y --no-install-recommends \
    libexpat1 zlib1g liblz4-1 curl ca-certificates rsync \
    awscli jq \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/overpass/bin/dispatcher        /usr/local/bin/dispatcher
COPY --from=builder /opt/overpass/bin/migrate_database  /usr/local/bin/migrate_database
COPY --from=builder /opt/overpass/bin/update_from_dir   /usr/local/bin/update_from_dir
COPY --from=builder /opt/overpass/bin/osm3s_query       /usr/local/bin/osm3s_query
COPY src/bin/fetch_osc.sh                               /usr/local/bin/fetch_osc.sh
COPY src/bin/apply_osc_to_db.sh                         /usr/local/bin/apply_osc_to_db.sh
COPY docker/sync-entrypoint.sh                          /entrypoint.sh
RUN chmod +x /usr/local/bin/fetch_osc.sh \
             /usr/local/bin/apply_osc_to_db.sh \
             /entrypoint.sh
ENTRYPOINT ["/entrypoint.sh"]
```

### 1.3 Lambda Handler

**New file: `lambda/handler/main.go`** — Go Lambda handler with DynamoDB slot resolution
at cold start. See [code-changes.md](code-changes.md) for the full implementation.

Build the handler binary before building the Docker image:
```bash
cd lambda/handler && GOOS=linux GOARCH=amd64 go build -o overpass-handler .
```

### 1.4 Sync Entrypoint

**New file: `docker/sync-entrypoint.sh`** — blue-green rsync, local dispatcher
start/stop, OSC apply, DynamoDB slot switch.
See [code-changes.md](code-changes.md) for the full script.

### 1.5 CI Pipeline

**New file: `.github/workflows/build.yml`**

```yaml
name: Build and Deploy

on:
  push:
    branches: [master]
    paths: ['src/**', 'docker/**', 'lambda/**']

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read

    steps:
      - uses: actions/checkout@v4

      - name: Set up Go
        uses: actions/setup-go@v5
        with:
          go-version: '1.22'

      - name: Build Lambda handler binary
        run: |
          cd lambda/handler
          GOOS=linux GOARCH=amd64 go build -o overpass-handler .

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::${{ vars.AWS_ACCOUNT_ID }}:role/github-actions-overpass
          aws-region: ${{ vars.AWS_REGION }}

      - name: Login to ECR
        run: |
          aws ecr get-login-password | docker login --username AWS \
            --password-stdin ${{ vars.AWS_ACCOUNT_ID }}.dkr.ecr.${{ vars.AWS_REGION }}.amazonaws.com

      - name: Build and push images
        env:
          REPO: ${{ vars.AWS_ACCOUNT_ID }}.dkr.ecr.${{ vars.AWS_REGION }}.amazonaws.com/overpass
          SHA: ${{ github.sha }}
        run: |
          docker build --target builder -t overpass:builder -f docker/Dockerfile .
          docker build --target lambda -t ${REPO}:lambda-${SHA} -t ${REPO}:lambda -f docker/Dockerfile .
          docker build --target sync   -t ${REPO}:sync-${SHA}   -t ${REPO}:sync   -f docker/Dockerfile .
          docker push ${REPO}:lambda-${SHA} && docker push ${REPO}:lambda
          docker push ${REPO}:sync-${SHA}   && docker push ${REPO}:sync

      - name: Smoke test Lambda image
        run: |
          # Verify interpreter binary loads and is linked correctly
          docker run --rm \
            ${{ vars.AWS_ACCOUNT_ID }}.dkr.ecr.${{ vars.AWS_REGION }}.amazonaws.com/overpass:lambda \
            ldd /usr/local/bin/interpreter

      - name: Update Lambda function image
        run: |
          aws lambda update-function-code \
            --function-name overpass-query \
            --image-uri ${{ vars.AWS_ACCOUNT_ID }}.dkr.ecr.${{ vars.AWS_REGION }}.amazonaws.com/overpass:lambda-${{ github.sha }}
```

Note: The pipeline no longer force-redeploys any always-on Fargate services. The sync
task picks up the new image at its next EventBridge trigger.

### Validation
- `docker build --target lambda` completes without errors
- `ldd /usr/local/bin/interpreter` inside the lambda image shows no unresolved libraries
- Offline mode smoke test: `OVERPASS_DB_DIR=/test/db/ echo '[out:json];node(1);out;' | interpreter`
  returns without "dispatcher is turned off" error
- Both images pushed to ECR

---

## Phase 2 — Initial Planet Load

The Overpass database must be populated on EFS before Lambda can serve queries.
Both blue-green slots are populated here so the first sync cycle can proceed without
a full import.

### 2.1 Import to Slot A

```
1. Launch EC2 r6i.4xlarge (128 GB RAM, 250 GB gp3 EBS) in overpass-vpc private subnet
   - Install AWS CLI, rsync, and Overpass binaries
     (copy from sync Docker image or build from source)
2. Mount EFS:
   sudo mount -t nfs4 <efs-id>.efs.<region>.amazonaws.com:/ /mnt/overpass
   mkdir -p /mnt/overpass/db-a /mnt/overpass/db-b
3. Download planet (no attic, no meta unless required):
   curl -O https://planet.osm.org/pbf/planet-latest.osm.pbf
4. Import into db-a/:
   bin/update_database \
     --db-dir=/mnt/overpass/db-a/ \
     --osm-file=planet-latest.osm.pbf \
     --version=$(date +%Y-%m-%dT00:00:00Z) \
     --flush-size=0
   (takes 12–24 hours for full planet)
   Alternative: bin/download_clone.sh from an existing Overpass instance (much faster)
5. Start a temporary local dispatcher and run area derivation:
   migrate_database --migrate --db-dir=/mnt/overpass/db-a/
   dispatcher --osm-base --db-dir=/mnt/overpass/db-a/ --socket-dir=/tmp/ &
   dispatcher --areas    --db-dir=/mnt/overpass/db-a/ --socket-dir=/tmp/ &
   OVERPASS_SOCKET_DIR=/tmp/ osm3s_query --rules --db-dir=/mnt/overpass/db-a/
   kill %1 %2
```

### 2.2 Copy Slot A to Slot B

```
rsync -a --progress /mnt/overpass/db-a/ /mnt/overpass/db-b/
```

Both slots are now at the same `replicate_id`. The sync task will always write to the
inactive slot, so both copies stay within one sync cycle of each other after the first run.

### 2.3 Update DynamoDB

```bash
aws dynamodb update-item \
  --table-name overpass-sync-state \
  --key '{"pk":{"S":"CONFIG"}}' \
  --update-expression \
    "SET active_slot = :a, replicate_id = :r, #s = :ready, last_sync_at = :t" \
  --expression-attribute-names '{"#s":"status"}' \
  --expression-attribute-values \
    "{\":a\":{\"S\":\"a\"},\":r\":{\"S\":\"$(cat /mnt/overpass/db-a/replicate_id)\"},\":ready\":{\"S\":\"ready\"},\":t\":{\"S\":\"$(date -u +%Y-%m-%dT%H:%M:%SZ)\"}}"
```

### 2.4 Terminate EC2

The EC2 instance is only needed for the initial import. Terminate it when complete.

### Validation
- Both `/mnt/overpass/db-a/` and `/mnt/overpass/db-b/` contain complete database files
- DynamoDB `CONFIG` item: `active_slot="a"`, `status="ready"`, `replicate_id` is non-zero
- Database files readable from a test EC2 (or Lambda invocation in Phase 3)

---

## Phase 3 — Lambda Query Function

### 3.1 Lambda Function Configuration

```
Name:                    overpass-query
Package type:            Image
Image URI:               ACCOUNT.dkr.ecr.REGION.amazonaws.com/overpass:lambda
Architecture:            x86_64
Timeout:                 900 s
Memory:                  3008 MB
Ephemeral storage:       512 MB

VPC:
  VPC:            overpass-vpc
  Subnets:        [private-subnet-a, private-subnet-b, private-subnet-c]
  Security Group: sg-lambda

EFS:
  File System:    overpass-db-efs
  Access Point:   fsap-XXXXXXXX  (/db)
  Local path:     /mnt/overpass

Environment:
  (OVERPASS_DB_DIR is set dynamically by the Go handler at cold start from DynamoDB)
  DYNAMODB_TABLE:   overpass-sync-state
  AWS_DEFAULT_REGION: REGION

Provisioned Concurrency: 5  (adjust based on CloudWatch p99 cold start metrics)
```

Deploy `overpass-status` and `overpass-timestamp` as separate Lambda functions using
the same image. Use the `HANDLER_MODE` environment variable to switch behaviour:

| `HANDLER_MODE` | Behaviour |
|---|---|
| `query` (default) | Full CGI proxy — execs interpreter in offline mode |
| `status` | Reads DynamoDB CONFIG + EFS `osm_base_version`; returns status response |
| `timestamp` | Reads EFS `{active_slot}/osm_base_version`; returns timestamp |

For `status` and `timestamp`, the Go handler constructs the response directly without
exec'ing a C++ binary. This avoids the interpreter's dispatcher-mode check for these
lightweight operations.

### 3.2 First Integration Test

Before wiring up API Gateway, invoke Lambda directly:

```bash
aws lambda invoke \
  --function-name overpass-query \
  --payload '{"requestContext":{"http":{"method":"GET","sourceIp":"1.2.3.4"}},"rawQueryString":"data=[out:json];node(1);out;"}' \
  --log-type Tail \
  response.json
cat response.json
```

Expected: `{"statusCode":200,"body":"{\"elements\":[...]}","headers":{...}}`

Check CloudWatch logs for the cold start: confirm `OVERPASS_DB_DIR` is set to
`/mnt/overpass/db-a/` (or the current active slot).

### 3.3 API Gateway HTTP API

```
Type:     HTTP API (v2) — lower latency and cost than REST API
Stage:    $default (auto-deployed)
CORS:     enabled, allow all origins

Routes:
  ANY  /api/interpreter   → overpass-query     timeout 30000 ms (HTTP API hard limit)
  GET  /api/status        → overpass-status    timeout 5000 ms
  GET  /api/timestamp     → overpass-timestamp timeout 5000 ms

Payload format version: 2.0
```

### Validation
- Lambda cold start log shows DynamoDB GetItem call and `OVERPASS_DB_DIR` set correctly
- Lambda returns correct JSON for `node(1);out;`
- API Gateway endpoint reachable and returns correct response
- CloudWatch shows Lambda p50 duration < 5 s for simple queries
- No "dispatcher is turned off" errors in Lambda logs

---

## Phase 4 — Daily Sync Pipeline

### 4.1 Sync Task Definition

```json
{
  "family": "overpass-sync",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "1024",
  "memory": "4096",
  "taskRoleArn": "arn:aws:iam::ACCOUNT:role/overpass-sync-task",
  "executionRoleArn": "arn:aws:iam::ACCOUNT:role/overpass-fargate-execution",
  "volumes": [{
    "name": "overpass-efs",
    "efsVolumeConfiguration": {
      "fileSystemId": "fs-XXXXXXXX",
      "transitEncryption": "ENABLED",
      "authorizationConfig": { "accessPointId": "fsap-XXXXXXXX", "iam": "ENABLED" }
    }
  }],
  "containerDefinitions": [{
    "name": "sync",
    "image": "ACCOUNT.dkr.ecr.REGION.amazonaws.com/overpass:sync",
    "mountPoints": [{ "sourceVolume": "overpass-efs", "containerPath": "/mnt/overpass" }],
    "environment": [
      { "name": "EFS_ROOT",            "value": "/mnt/overpass" },
      { "name": "DYNAMODB_TABLE",      "value": "overpass-sync-state" },
      { "name": "AWS_DEFAULT_REGION",  "value": "REGION" },
      { "name": "DIFF_URL",            "value": "https://planet.osm.org/replication/day/" }
    ],
    "logConfiguration": {
      "logDriver": "awslogs",
      "options": {
        "awslogs-group": "/ecs/overpass-sync",
        "awslogs-region": "REGION",
        "awslogs-stream-prefix": "sync"
      }
    }
  }]
}
```

### 4.2 EventBridge Scheduled Rule

```
Rule: overpass-sync-daily
  Schedule:       cron(0 2 * * ? *)   ← 02:00 UTC daily
  Target:         ECS RunTask
  Task def:       overpass-sync (latest revision)
  Launch:         FARGATE_SPOT
  Subnets:        [private-subnet-a, private-subnet-b, private-subnet-c]
  Security group: sg-fargate
  Scheduler role: overpass-eventbridge-scheduler
  Flexible window: OFF
```

The `overpass-eventbridge-scheduler` IAM role must have `ecs:RunTask` on the task
definition ARN **and** `iam:PassRole` (with `iam:PassedToService: ecs-tasks.amazonaws.com`)
for both `overpass-fargate-execution` and `overpass-sync-task`. Without `iam:PassRole`
for both roles, EventBridge Scheduler will receive an AccessDenied error from ECS.
See [aws-resources.md](aws-resources.md) for the full policy.

### 4.3 Sync Flow Summary

The sync task (`sync-entrypoint.sh`):

1. Reads `active_slot` from DynamoDB — determines which slot to write to
2. Claims sync lock (conditional DynamoDB write — exits if already syncing)
3. `rsync db-{active}/ → db-{next}/` — brings inactive slot to current state
4. Starts local osm-base and areas dispatchers bound to `/tmp/`
5. `fetch_osc.sh` — downloads daily OSC diff to `db-{next}/tmp/`
6. `apply_osc_to_db.sh` with `OVERPASS_SOCKET_DIR=/tmp/` — applies diff to `db-{next}/`
7. `osm3s_query --rules` with `OVERPASS_SOCKET_DIR=/tmp/` — rebuilds area data
8. Terminates local dispatchers
9. Atomic DynamoDB update: `active_slot = {next}`, `status = "ready"`, `replicate_id = ...`

### 4.4 Failure Alerting

Configure the EventBridge Scheduler target with an SQS dead-letter queue. A CloudWatch
Alarm on `ApproximateNumberOfMessagesVisible > 0` fires an SNS notification when the
sync task fails or doesn't run.

A separate CloudWatch alarm monitors sync staleness via a daily Lambda (triggered at
04:00 UTC) that reads `last_sync_at` from DynamoDB and publishes a `HoursSinceLastSync`
metric. Alarm threshold: > 26 hours.

### Validation
- Trigger sync task manually (`aws ecs run-task ...`) and confirm it runs to completion
- Confirm DynamoDB `active_slot` switches after task completes (a → b or b → a)
- Confirm Lambda cold start on next invocation picks up the new active slot
- Confirm Lambda queries return data with an updated `osm_base_version` timestamp
- Confirm no "syncing" lock remains in DynamoDB after successful run

---

## Phase 5 — CloudFront + API Gateway

### 5.1 CloudFront Distribution

```
Origins:
  api-gateway:  https://<api-id>.execute-api.<region>.amazonaws.com
  lambda-url:   https://<url-id>.lambda-url.<region>.on.aws  (long queries)
                AuthType: AWS_IAM  ← required; NONE leaves URL publicly accessible

Cache Behaviors:
  /api/status      → api-gateway, TTL 30s
  /api/timestamp   → api-gateway, TTL 60s
  GET /api/interpreter  → api-gateway, cache on "data" param, respects Cache-Control
  POST /api/interpreter → api-gateway, no cache
  /query-extended  → lambda-url, OAC (type: lambda), no cache (POST, up to 900s)
  default *        → api-gateway, no cache

Viewer Protocol: redirect-to-https
SSL: ACM certificate (must be in us-east-1)
Price Class: PriceClass_All
```

**Lambda Function URL OAC** — required steps:

1. Create OAC: `OriginAccessControlOriginType=lambda`, `SigningProtocol=sigv4`,
   `SigningBehavior=always`.
2. Add two statements to the Lambda resource-based policy (both scoped to the
   CloudFront distribution ARN via `aws:SourceArn`):
   - `lambda:InvokeFunctionUrl` for `Principal: cloudfront.amazonaws.com`
   - `lambda:InvokeFunction` for `Principal: cloudfront.amazonaws.com`
3. Lambda Function URL is set to `AuthType: AWS_IAM`.

Without step 2, CloudFront returns 403. Without `AuthType: AWS_IAM`, the Function URL
is reachable directly from the internet, bypassing CloudFront entirely.

### 5.2 Custom Domain

1. Request ACM certificate for `api.overpass.yourdomain.com` in us-east-1
2. Add CNAME: `api.overpass.yourdomain.com → <distrib>.cloudfront.net`
3. Set CloudFront alternate domain name

### Validation
- `curl https://api.overpass.yourdomain.com/api/timestamp` returns current timestamp
- `curl 'https://api.overpass.yourdomain.com/api/interpreter?data=...'` returns data
- Second request to `/api/status` hits CloudFront cache (`X-Cache: Hit from cloudfront`)

---

## Phase 6 — Monitoring and Observability

### 6.1 CloudWatch Log Groups
- `/aws/lambda/overpass-query` — structured JSON logs from Go handler
- `/ecs/overpass-sync` — daily sync task output (includes rsync progress, dispatcher start/stop, DynamoDB updates)

### 6.2 CloudWatch Alarms

| Alarm | Condition | Action |
|---|---|---|
| Lambda errors | Error rate > 1% over 5 min | SNS |
| Lambda p99 duration | > 25 s | SNS; review provisioned concurrency |
| Sync failed | SQS DLQ depth > 0 | SNS |
| Sync stale | `HoursSinceLastSync` > 26 | SNS |
| Sync stuck | DynamoDB `status = "syncing"` for > 6 hours | SNS; manual investigation |
| EFS throughput | `MeteredIOBytes / PermittedThroughput` > 80% | SNS; increase provisioned throughput |

### 6.3 X-Ray Tracing

Enable active X-Ray tracing on `overpass-query` Lambda. Instrument Go handler subsegments:
- `dynamodb-resolve` — DynamoDB GetItem at cold start (cold invocations only)
- `interpreter-exec` — C++ process execution time
- `response-parse` — CGI output parsing time

### 6.4 Synthetics Canary

```
Schedule: rate(5 minutes)
Script:   GET /api/interpreter?data=[out:json];node(1);out;
Asserts:  statusCode == 200, body contains "elements", duration < 10000 ms
Regions:  us-east-1, eu-west-1
```

### 6.5 DynamoDB Sync Monitor Lambda

A small Lambda triggered daily at 04:00 UTC:
```python
import boto3, time
ddb = boto3.resource('dynamodb')
table = ddb.Table('overpass-sync-state')
cw = boto3.client('cloudwatch')

def handler(event, context):
    item = table.get_item(Key={'pk': 'CONFIG'})['Item']
    last_sync = item.get('last_sync_at', '1970-01-01T00:00:00Z')
    age_hours = (time.time() - time.mktime(time.strptime(last_sync, '%Y-%m-%dT%H:%M:%SZ'))) / 3600
    cw.put_metric_data(
        Namespace='Overpass',
        MetricData=[{'MetricName': 'HoursSinceLastSync', 'Value': age_hours, 'Unit': 'Count'}]
    )
```
