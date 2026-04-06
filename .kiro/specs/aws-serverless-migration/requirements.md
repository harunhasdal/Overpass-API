# Requirements Document

## Introduction

Migrate Overpass API from a traditional Linux server deployment (CGI + daemon on a single machine) to AWS serverless infrastructure. The migration preserves the existing C++ query engine while replacing the hosting layer with CloudFront, API Gateway, Lambda (ECR container images), EFS (shared database with blue-green slots), Fargate Spot (daily sync only), DynamoDB (sync state coordination), and S3 (planet dumps). A 2-line C++ patch enables dispatcher-free offline mode for Lambda query execution. All always-on Fargate dispatcher services are eliminated. New code is infrastructure glue: a Go Lambda handler with DynamoDB slot resolution, a unified 2-stage Dockerfile, a blue-green sync entrypoint, a CI/CD pipeline, and Infrastructure as Code definitions.

## Glossary

- **Lambda_Handler**: The Go binary (`lambda/handler/main.go`) that runs inside the Lambda container; at cold start reads `active_slot` from DynamoDB_State_Table and sets `OVERPASS_DB_DIR`, translates API Gateway v2 HTTP events into CGI environment variables, execs the C++ `interpreter` binary in offline mode, parses its CGI stdout output, and returns an `APIGatewayV2HTTPResponse`
- **Interpreter**: The existing C++ CGI binary (`cgi-bin/interpreter`) that parses Overpass QL queries, opens database files directly via `Dispatcher_Stub` offline mode (when `OVERPASS_DB_DIR` is set), executes queries, and writes CGI-formatted output to stdout
- **Dispatcher**: The existing C++ binary (`bin/dispatcher`) that manages read/write token coordination via a Unix domain socket and shared memory; used only locally within the sync task container bound to `/tmp/` for write coordination during `update_from_dir` and area rebuild — no always-on Fargate service
- **Sync_Task**: The Fargate Spot scheduled task that runs daily at 02:00 UTC to perform Blue_Green_Rotation: rsync the active slot to the inactive slot, start local ephemeral dispatchers, apply OSC diffs, rebuild areas, kill dispatchers, and atomically switch the active slot in DynamoDB_State_Table
- **EFS_Database**: The EFS file system (`overpass-db-efs`) mounted at `/mnt/overpass/` containing two blue-green database slots (`db-a/` and `db-b/`), each holding a complete copy of the Overpass database files (~65 GB without attic data); no dispatcher sockets on EFS
- **DynamoDB_State_Table**: The DynamoDB table `overpass-sync-state` (PAY_PER_REQUEST, PITR enabled) that stores the active slot identifier, replication state, sync lock status, and an append-only sync audit log; read by Lambda at cold start and updated by the Sync_Task
- **Blue_Green_Rotation**: The mechanism by which the Sync_Task writes to the inactive EFS slot while Lambda reads from the active slot, then atomically switches the active slot in DynamoDB_State_Table after sync completes — ensuring Lambda never reads from a directory being written to
- **API_Gateway**: The AWS HTTP API (v2) that routes incoming HTTP requests to Lambda functions with a 30-second integration timeout
- **CloudFront_Distribution**: The CloudFront CDN distribution that provides edge caching, TLS termination, and routes requests to either the API_Gateway origin or the Lambda Function URL origin
- **Lambda_Function_URL**: The Lambda Function URL endpoint (AuthType: AWS_IAM, OAC-protected) used by CloudFront for long-running queries that exceed the API_Gateway 30-second timeout, supporting up to 900 seconds
- **Dockerfile**: The unified multi-stage Docker build file (`docker/Dockerfile`) based on `ubuntu:24.04-slim` that produces two container images (`overpass:lambda` and `overpass:sync`) from a single build
- **CI_Pipeline**: The GitHub Actions workflow (`.github/workflows/build.yml`) that builds the Go handler, builds both Docker images (lambda, sync), pushes them to ECR, and updates the Lambda function image URI
- **Sync_Entrypoint**: The shell script (`docker/sync-entrypoint.sh`) that performs blue-green rotation: reads DynamoDB state, claims sync lock, rsyncs active to inactive slot, starts local dispatchers in `/tmp/`, fetches and applies OSC diffs, rebuilds areas, kills dispatchers, and atomically switches the active slot in DynamoDB_State_Table

## Requirements

### Requirement 1: C++ Offline Mode Patch

**User Story:** As a system operator, I want the Interpreter to read database files directly without connecting to a dispatcher socket, so that Lambda can execute queries without any always-on dispatcher service.

#### Acceptance Criteria

1. WHEN the `OVERPASS_DB_DIR` environment variable is set, THE Interpreter SHALL pass its value as the `db_dir` parameter to the `Dispatcher_Stub` constructor in `src/overpass_api/dispatch/web_query.cc`
2. WHEN `OVERPASS_DB_DIR` is not set, THE Interpreter SHALL pass an empty string to the `Dispatcher_Stub` constructor, preserving the existing dispatcher-connected behavior
3. WHEN `Dispatcher_Stub` receives a non-empty `db_dir`, THE Interpreter SHALL open database files directly via `Nonsynced_Transaction` without making Unix socket or `shm_open` calls
4. WHEN `Dispatcher_Stub` is in offline mode, THE Interpreter SHALL support area queries by reading area database files from the same `OVERPASS_DB_DIR` path

### Requirement 2: Go Lambda Handler — DynamoDB Active Slot Resolution

**User Story:** As a system operator, I want the Lambda handler to resolve the active database slot from DynamoDB at cold start, so that queries are routed to the correct blue-green EFS slot without static environment configuration.

#### Acceptance Criteria

1. WHEN a Lambda container cold-starts, THE Lambda_Handler `init()` function SHALL call DynamoDB GetItem on the DynamoDB_State_Table with PK=`CONFIG` to read the `active_slot` attribute
2. WHEN the DynamoDB GetItem succeeds, THE Lambda_Handler SHALL set the `OVERPASS_DB_DIR` process environment variable to `/mnt/overpass/db-{active_slot}/`
3. IF the DynamoDB GetItem fails or the `active_slot` attribute is missing, THEN THE Lambda_Handler SHALL fall back to `/mnt/overpass/db-a/` and log a warning to stderr
4. WHILE a Lambda container is warm, THE Lambda_Handler SHALL reuse the cached `OVERPASS_DB_DIR` value from the cold start without making additional DynamoDB calls

### Requirement 3: Go Lambda Handler — CGI Environment Translation

**User Story:** As a query client, I want HTTP requests to be translated into CGI environment variables for the Interpreter, so that the existing C++ query engine works unmodified inside Lambda.

#### Acceptance Criteria

1. WHEN an API Gateway v2 HTTP event is received, THE Lambda_Handler SHALL set the `REQUEST_METHOD` CGI variable to the value of `requestContext.http.method`
2. WHEN a GET request is received, THE Lambda_Handler SHALL set the `QUERY_STRING` CGI variable to the value of `rawQueryString`
3. WHEN a POST request is received, THE Lambda_Handler SHALL pass the request body to the Interpreter via stdin and set `CONTENT_LENGTH` to the byte length of the body after timeout injection
4. WHEN the event contains an `origin` header, THE Lambda_Handler SHALL set the `HTTP_ORIGIN` CGI variable to that header value
5. WHEN the event contains an `access-control-request-headers` header, THE Lambda_Handler SHALL set the `HTTP_ACCESS_CONTROL_REQUEST_HEADERS` CGI variable to that header value
6. THE Lambda_Handler SHALL set `REMOTE_ADDR` to the value of `requestContext.http.sourceIp`
7. THE Lambda_Handler SHALL pass the `OVERPASS_DB_DIR` environment variable (resolved from DynamoDB at cold start) to the Interpreter process environment

### Requirement 4: Go Lambda Handler — CGI Response Parsing

**User Story:** As a query client, I want the Lambda handler to parse CGI output from the Interpreter into a valid HTTP response, so that I receive correct status codes, headers, and body content.

#### Acceptance Criteria

1. WHEN the Interpreter writes CGI output to stdout, THE Lambda_Handler SHALL split the output on the first blank line (`\r\n\r\n` or `\n\n`) to separate headers from body
2. WHEN the CGI output contains a `Status:` header, THE Lambda_Handler SHALL use the numeric value as the HTTP status code
3. WHEN the CGI output does not contain a `Status:` header, THE Lambda_Handler SHALL return HTTP status code 200
4. THE Lambda_Handler SHALL map all CGI response headers (excluding `Status:`) to the `APIGatewayV2HTTPResponse` headers map
5. WHEN the Interpreter process exits with a non-zero exit code, THE Lambda_Handler SHALL return HTTP status code 500

### Requirement 5: Go Lambda Handler — Timeout Injection

**User Story:** As a system operator, I want the Lambda handler to inject a timeout setting into queries arriving via API Gateway, so that queries terminate before the 30-second API Gateway hard timeout.

#### Acceptance Criteria

1. WHEN a query arrives via the API Gateway route and does not contain a `[timeout:]` setting, THE Lambda_Handler SHALL prepend `[timeout:25]` to the query string
2. WHEN a query arrives via the API Gateway route and already contains a `[timeout:]` setting, THE Lambda_Handler SHALL leave the query unmodified
3. WHEN a POST request has timeout injected, THE Lambda_Handler SHALL compute `CONTENT_LENGTH` from the modified body length (after injection)

### Requirement 6: Go Lambda Handler — Handler Mode Switching

**User Story:** As a system operator, I want a single Lambda container image to serve query, status, and timestamp endpoints by switching on an environment variable, so that deployment and image management are simplified.

#### Acceptance Criteria

1. WHEN `HANDLER_MODE` is set to `query` or is unset, THE Lambda_Handler SHALL execute the full CGI proxy flow (translate event, exec Interpreter, parse response)
2. WHEN `HANDLER_MODE` is set to `status`, THE Lambda_Handler SHALL exec `osm3s_query --status` and return its output as the response body
3. WHEN `HANDLER_MODE` is set to `timestamp`, THE Lambda_Handler SHALL read the file at `$OVERPASS_DB_DIR/osm_base_timestamp` and return its contents as the response body

### Requirement 7: Unified Multi-Stage Dockerfile

**User Story:** As a developer, I want a single Dockerfile that produces two container images (lambda, sync) from the same `ubuntu:24.04-slim` base, so that the build pipeline is unified and runtime library versions are consistent.

#### Acceptance Criteria

1. THE Dockerfile SHALL use `ubuntu:24.04-slim` as the base image for all stages (builder, lambda, sync)
2. THE Dockerfile builder stage SHALL compile all Overpass C++ binaries with `--enable-lz4` and install them to `/opt/overpass/`
3. THE Dockerfile lambda stage SHALL copy the compiled `interpreter` (with offline mode patch) and `osm3s_query` binaries and the pre-built Go handler binary, and set the entrypoint to `/var/runtime/bootstrap`
4. THE Dockerfile lambda stage SHALL NOT include the `dispatcher` binary, as offline mode requires no dispatcher
5. THE Dockerfile sync stage SHALL copy `dispatcher`, `migrate_database`, `update_from_dir`, `osm3s_query`, `fetch_osc.sh`, and `apply_osc_to_db.sh`, and set the entrypoint to `/entrypoint.sh`
6. THE Dockerfile sync stage SHALL install `curl`, `ca-certificates`, `rsync`, `awscli`, and `jq` via `apt-get`
7. THE Dockerfile final stages SHALL install runtime shared libraries (`libexpat1`, `zlib1g`, `liblz4-1`) via `apt-get` rather than manual bundling

### Requirement 8: Sync Entrypoint — Blue-Green Database Rotation

**User Story:** As a system operator, I want the daily sync task to perform blue-green database rotation using DynamoDB for state coordination, so that Lambda never reads from a directory being written to and the database stays current.

#### Acceptance Criteria

1. THE Sync_Entrypoint SHALL read the current `active_slot` and `replicate_id` from the DynamoDB_State_Table (PK=`CONFIG`)
2. THE Sync_Entrypoint SHALL claim a sync lock by performing a DynamoDB conditional UpdateItem setting `status` to `syncing`, with condition expression `status = "ready"`
3. IF the conditional write fails, THEN THE Sync_Entrypoint SHALL exit with a non-zero exit code and log that a sync is already in progress
4. WHEN the sync lock is acquired, THE Sync_Entrypoint SHALL rsync the active slot directory to the inactive slot directory using `rsync -a --delete`
5. THE Sync_Entrypoint SHALL run `migrate_database --migrate --db-dir=<inactive_slot>` before starting dispatchers, tolerating a non-zero exit code
6. THE Sync_Entrypoint SHALL start two local ephemeral Dispatcher processes bound to `/tmp/` (osm-base and areas) for write coordination
7. THE Sync_Entrypoint SHALL wait up to 60 seconds for both dispatcher socket files (`/tmp/osm3s_osm_base` and `/tmp/osm3s_areas`) to appear
8. IF either dispatcher socket does not appear within the timeout, THEN THE Sync_Entrypoint SHALL exit with a non-zero exit code
9. WHEN local dispatchers are running, THE Sync_Entrypoint SHALL invoke `fetch_osc.sh` and `apply_osc_to_db.sh` with `OVERPASS_SOCKET_DIR=/tmp/` to apply OSC diffs to the inactive slot
10. WHEN diffs are applied, THE Sync_Entrypoint SHALL invoke `osm3s_query --rules` with `OVERPASS_SOCKET_DIR=/tmp/` to rebuild area data on the inactive slot
11. WHEN area rebuild completes, THE Sync_Entrypoint SHALL send SIGTERM to both local dispatcher processes and wait for them to exit
12. THE Sync_Entrypoint SHALL atomically switch the active slot by performing a DynamoDB UpdateItem setting `active_slot` to the inactive slot value, `status` to `ready`, `replicate_id` to the new value, and `last_sync_at` to the current ISO-8601 timestamp

### Requirement 9: fetch_osc.sh Compatibility Fix

**User Story:** As a developer, I want `fetch_osc.sh` to use `curl` instead of `wget` and default to daily replication, so that the script works inside the `ubuntu:24.04-slim` container image which includes `curl` but not `wget`.

#### Acceptance Criteria

1. THE `fetch_osc.sh` script SHALL use `curl -fsSL -o` instead of `wget -q -O` for all HTTP downloads
2. THE `fetch_osc.sh` script SHALL default `DIFF_URL` to `https://planet.osm.org/replication/day/` instead of the minute replication URL

### Requirement 10: DynamoDB Sync State Table

**User Story:** As a system operator, I want a DynamoDB table to store the active database slot, sync status, and audit log, so that Lambda and the sync task can coordinate blue-green rotation without shared file locks.

#### Acceptance Criteria

1. THE Infrastructure SHALL create a DynamoDB table named `overpass-sync-state` with partition key `pk` (String type) and billing mode PAY_PER_REQUEST
2. THE Infrastructure SHALL enable Point-in-Time Recovery (PITR) on the DynamoDB_State_Table
3. THE DynamoDB_State_Table SHALL store a CONFIG item (PK=`CONFIG`) with attributes: `active_slot` (S: `a` or `b`), `replicate_id` (S), `status` (S: `ready` or `syncing`), and `last_sync_at` (S, ISO-8601)
4. THE DynamoDB_State_Table SHALL support append-only audit log items with PK=`LOG#<ISO-timestamp>` containing `slot`, `replicate_from`, `replicate_to`, `duration_s`, `outcome`, and `error` attributes

### Requirement 11: AWS Foundation Infrastructure

**User Story:** As a system operator, I want the foundational AWS resources (VPC, EFS, ECR, DynamoDB, S3) provisioned via Infrastructure as Code, so that the environment is reproducible and auditable.

#### Acceptance Criteria

1. THE Infrastructure SHALL create a VPC with CIDR `10.0.0.0/16` containing three private subnets (one per Availability Zone)
2. THE Infrastructure SHALL create a NAT Gateway in one AZ with route table entries for all private subnets
3. THE Infrastructure SHALL create VPC Gateway Endpoint for S3 and Interface Endpoints for ECR API, ECR DKR, CloudWatch Logs, CloudWatch Monitoring, X-Ray, and DynamoDB
4. THE Infrastructure SHALL create three Security Groups: `sg-lambda` (outbound to EFS and VPC endpoints), `sg-fargate` (outbound to EFS and internet), and `sg-efs` (inbound NFS from `sg-lambda` and `sg-fargate`)
5. THE Infrastructure SHALL NOT configure inbound rules on `sg-fargate` from `sg-lambda`, as Lambda reads EFS directly without dispatcher socket connections
6. THE Infrastructure SHALL create an EFS file system with General Purpose performance mode, provisioned throughput at 250 MiB/s, KMS encryption at rest, and lifecycle policy disabled
7. THE Infrastructure SHALL create EFS mount targets in all three private subnets attached to `sg-efs`
8. THE Infrastructure SHALL create one EFS Access Point at path `/db` with POSIX uid=1000, gid=1000, mode 0755
9. THE Infrastructure SHALL create a single ECR repository named `overpass`
10. THE Infrastructure SHALL create a versioned private S3 bucket for planet PBF dumps

### Requirement 12: Blue-Green EFS Database Layout

**User Story:** As a system operator, I want the EFS file system to contain two complete database slots, so that the sync task can write to one slot while Lambda reads from the other without file contention.

#### Acceptance Criteria

1. THE EFS_Database SHALL contain two directory slots: `/mnt/overpass/db-a/` and `/mnt/overpass/db-b/`, each holding a complete copy of the Overpass database files
2. THE EFS_Database SHALL NOT contain any dispatcher Unix socket files, as all query execution uses offline mode and all dispatcher processes run locally in `/tmp/`
3. WHILE Lambda reads from the active slot, THE Sync_Task SHALL write only to the inactive slot as determined by the DynamoDB_State_Table `active_slot` value

### Requirement 13: Lambda Query Function

**User Story:** As a system operator, I want the Lambda query function deployed as an ECR container image with EFS mounted and provisioned concurrency, so that queries execute against the shared database with acceptable cold start latency.

#### Acceptance Criteria

1. THE Infrastructure SHALL create a Lambda function `overpass-query` with package type Image, 3008 MB memory, 900-second timeout, and the `overpass:lambda` ECR image
2. THE Infrastructure SHALL configure the Lambda function in the VPC with all three private subnets and `sg-lambda` security group
3. THE Infrastructure SHALL mount the EFS_Database Access Point at `/mnt/overpass` on the Lambda function
4. THE Infrastructure SHALL NOT set `OVERPASS_DB_DIR` as a static Lambda environment variable, as the Lambda_Handler resolves the active slot dynamically from DynamoDB at cold start
5. THE Infrastructure SHALL configure provisioned concurrency of 5 on the `overpass-query` function
6. THE Infrastructure SHALL create additional Lambda functions `overpass-status` (512 MB, 10s timeout) and `overpass-timestamp` (512 MB, 10s timeout) using the same image with appropriate `HANDLER_MODE` environment variables

### Requirement 14: API Gateway HTTP API

**User Story:** As a query client, I want an HTTP API that routes Overpass query, status, and timestamp requests to the appropriate Lambda functions, so that the service is accessible over HTTP.

#### Acceptance Criteria

1. THE Infrastructure SHALL create an HTTP API (v2) with auto-deployed `$default` stage and CORS enabled
2. THE Infrastructure SHALL create route `ANY /api/interpreter` integrated with `overpass-query` Lambda with 30000 ms timeout
3. THE Infrastructure SHALL create route `GET /api/status` integrated with `overpass-status` Lambda with 5000 ms timeout
4. THE Infrastructure SHALL create route `GET /api/timestamp` integrated with `overpass-timestamp` Lambda with 5000 ms timeout

### Requirement 15: CloudFront Distribution with Dual Origin

**User Story:** As a query client, I want a CloudFront distribution that caches status and timestamp responses and routes long-running queries to a Lambda Function URL, so that I get low-latency responses for common requests and can run queries longer than 30 seconds.

#### Acceptance Criteria

1. THE Infrastructure SHALL create a CloudFront distribution with the API_Gateway as the default origin
2. THE Infrastructure SHALL create a Lambda Function URL for `overpass-query` with `AuthType: AWS_IAM` and configure it as a second CloudFront origin with OAC (type: lambda, sigv4, always sign)
3. THE Infrastructure SHALL add two Lambda resource-based policy statements granting `lambda:InvokeFunctionUrl` and `lambda:InvokeFunction` to `cloudfront.amazonaws.com` scoped to the distribution ARN
4. THE Infrastructure SHALL configure cache behavior for `/api/status` with TTL 30 seconds and `/api/timestamp` with TTL 60 seconds
5. THE Infrastructure SHALL configure cache behavior for `/query-extended` routed to the Lambda_Function_URL origin with no caching
6. THE Infrastructure SHALL enforce HTTPS viewer protocol, TLSv1.2 minimum, and enable HTTP/2

### Requirement 16: Daily Sync Scheduled Task

**User Story:** As a system operator, I want an EventBridge-scheduled Fargate Spot task that runs the daily blue-green sync at 02:00 UTC, so that the database is updated once per day with minimal cost.

#### Acceptance Criteria

1. THE Infrastructure SHALL create an EventBridge Scheduler rule with schedule `cron(0 2 * * ? *)` targeting an ECS RunTask action for the `overpass-sync` task definition
2. THE Infrastructure SHALL configure the sync task as FARGATE_SPOT with 1 vCPU, 4 GB memory, mounting the EFS_Database at `/mnt/overpass`
3. THE Infrastructure SHALL create an `overpass-eventbridge-scheduler` IAM role with `ecs:RunTask` permission on the sync task definition and `iam:PassRole` for both the task execution role and the sync task role
4. THE Infrastructure SHALL configure an SQS dead-letter queue on the EventBridge Scheduler target for failed task invocations

### Requirement 17: IAM Roles — Least Privilege

**User Story:** As a security engineer, I want each component to have a dedicated IAM role with minimal permissions, so that the blast radius of a compromised component is limited.

#### Acceptance Criteria

1. THE Infrastructure SHALL create an `overpass-lambda-execution` role with permissions for CloudWatch Logs, EFS ClientMount (scoped to the access point ARN), VPC networking, X-Ray, and DynamoDB GetItem on the `overpass-sync-state` table
2. THE Infrastructure SHALL create an `overpass-fargate-execution` task execution role with the `AmazonECSTaskExecutionRolePolicy` managed policy
3. THE Infrastructure SHALL create an `overpass-sync-task` role with permissions for EFS ClientMount and ClientWrite, CloudWatch Logs, and DynamoDB GetItem, UpdateItem, and PutItem on the `overpass-sync-state` table
4. THE Infrastructure SHALL create a `github-actions-overpass` OIDC role with permissions for ECR push and Lambda UpdateFunctionCode scoped to overpass resources
5. THE Infrastructure SHALL NOT create an `overpass-fargate-dispatcher` role, as no always-on dispatcher services exist
6. THE `github-actions-overpass` role SHALL NOT include `ecs:UpdateService` permission, as no always-on Fargate services require redeployment

### Requirement 18: CI/CD Pipeline

**User Story:** As a developer, I want a GitHub Actions workflow that builds and deploys container images on push to master, so that code changes are automatically deployed.

#### Acceptance Criteria

1. WHEN code is pushed to the `master` branch with changes in `src/`, `docker/`, or `lambda/` paths, THE CI_Pipeline SHALL trigger a build
2. THE CI_Pipeline SHALL build the Go Lambda handler binary for `linux/amd64`
3. THE CI_Pipeline SHALL build both Docker image targets (lambda, sync) and push them to ECR with both a commit-SHA tag and a `latest` tag
4. THE CI_Pipeline SHALL update the `overpass-query` Lambda function image URI to the newly pushed commit-SHA-tagged image
5. THE CI_Pipeline SHALL NOT force-redeploy any Fargate services, as the sync task picks up the new image at its next EventBridge trigger

### Requirement 19: Monitoring and Alerting

**User Story:** As a system operator, I want CloudWatch alarms and dashboards covering Lambda errors, sync freshness, DynamoDB health, and EFS throughput, so that I am alerted to operational issues promptly.

#### Acceptance Criteria

1. THE Infrastructure SHALL create a CloudWatch alarm that fires when the Lambda `overpass-query` error rate exceeds 1% over a 5-minute period
2. THE Infrastructure SHALL create a CloudWatch alarm on the sync SQS dead-letter queue when `ApproximateNumberOfMessagesVisible` exceeds 0
3. THE Infrastructure SHALL create a CloudWatch alarm that fires when EFS `MeteredIOBytes` exceeds 80% of `PermittedThroughput`
4. THE Infrastructure SHALL enable X-Ray active tracing on the `overpass-query` Lambda function
5. THE Infrastructure SHALL create a CloudWatch alarm that fires when the DynamoDB_State_Table `status` attribute remains `syncing` for longer than 6 hours, indicating a stuck sync

### Requirement 20: Lambda Handler — Error Handling

**User Story:** As a query client, I want the Lambda handler to return meaningful errors when the database is inaccessible or the Interpreter fails, so that transient issues produce actionable error responses.

#### Acceptance Criteria

1. WHEN the Interpreter exits with a non-zero exit code indicating a database file access error, THE Lambda_Handler SHALL return HTTP 503 with a `Retry-After: 5` header
2. IF the Interpreter process fails to start or crashes, THEN THE Lambda_Handler SHALL return HTTP 500 with a JSON body containing an error description
3. IF the DynamoDB_State_Table is unreachable at cold start and the fallback slot is used, THE Lambda_Handler SHALL log a warning but continue serving queries from the fallback slot

### Requirement 21: WAF Rate Limiting

**User Story:** As a system operator, I want a WAF WebACL attached to the CloudFront distribution with rate-based rules, so that abuse of both the standard and extended query endpoints is prevented.

#### Acceptance Criteria

1. THE Infrastructure SHALL attach a WAF WebACL to the CloudFront_Distribution
2. THE Infrastructure SHALL configure a rate-based rule limiting requests per source IP across all paths including `/query-extended`
