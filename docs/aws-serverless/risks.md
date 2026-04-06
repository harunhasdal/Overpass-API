# Risks and Mitigations

## Risk Register

### R1 — EFS Random I/O Latency

**Severity:** High  
**Probability:** High (will definitely occur; question is how much it matters)

**Description:**  
The Overpass database uses random block access patterns for index traversal. EFS NFS
latency is 1–3 ms per operation vs < 0.1 ms for local NVMe. A complex query that
traverses thousands of index blocks could be 10–30× slower than on bare metal.

**Mitigation:**
- Benchmark against baseline *before* committing to EFS. Run 50 representative queries
  (simple bbox, tag filter, area query, large export) on both bare metal and EFS.
  If p99 latency is unacceptable, evaluate alternatives.
- Use EFS Provisioned Throughput generously — start at 250 MiB/s and increase.
- Pre-warm Lambda provisioned concurrency instances by running a warm-up query on
  container init. OS page cache will retain hot index blocks between invocations
  on the same container.
- The small `.idx` index files fit in page cache after the first read; only large
  `.bin` data files require repeated EFS access.
- If EFS latency is a hard blocker: consider EBS-backed EC2 with custom AMI +
  API GW Lambda proxy only for routing, keeping compute on EC2. This is a fallback,
  not the primary plan.

**Fallback:**  
Run the database on an EC2 instance (r6i or r7i family) with local NVMe, keep Lambda
as a thin HTTP proxy that execs the interpreter with a local database path. Loses the
"no EC2 to manage" benefit but retains API GW and CloudFront.

---

### R2 — C++ Build or Runtime Failures in Container Image

**Severity:** Medium  
**Probability:** Low

**Description:**  
The C++ binaries are built and run inside the same `ubuntu:24.04-slim` base image,
which eliminates cross-compilation issues. The remaining risk is that Ubuntu package
updates (e.g., a new glibc or libexpat minor version) could introduce subtle runtime
differences between the builder stage and the final stage if the base image tag is
not pinned.

**Mitigation:**
- Pin the `ubuntu:24.04-slim` base image by SHA digest in the Dockerfile to ensure
  reproducible builds. Update the digest deliberately, not implicitly.
- The multi-stage Dockerfile installs runtime libraries (`libexpat1`, `zlib1g`,
  `liblz4-1`) via `apt-get` in the final stages, so shared library versions are
  always consistent with the build-time `-dev` packages.
- Smoke test the built image in CI: run `interpreter` with a small test query against
  a known database (not just `--help`). A binary that exits cleanly with `--help` may
  still crash on file open in offline mode.
- Use `ldd /usr/local/bin/interpreter` in CI to verify all shared libraries resolve.

---

### R3 — Lambda Container Serving Stale Database Slot

**Severity:** Low  
**Probability:** Certain (affects every warm container across a slot switch)

**Description:**  
Lambda resolves `active_slot` from DynamoDB once at cold start and caches it for the
container's lifetime. A warm container that started before a slot switch continues
reading from the previous slot until it is recycled. For daily sync, the previous slot
remains valid (unmodified) for 24 hours after the switch — well beyond Lambda's 15-minute
maximum runtime. However, stale containers will serve data that is one sync cycle old
until they are recycled.

**Mitigation:**
- The 24-hour slot reuse window provides a 96× safety margin over Lambda's 15-minute
  maximum runtime. No in-flight query can read a partially-written database.
- Staleness is bounded: a warm container serves at most one day of stale data. For
  a daily sync deployment this matches the existing data currency guarantee.
- If fresher cache propagation is required, reduce provisioned concurrency (faster
  container turnover) or add a DynamoDB TTL-based re-check in the handler's `init()`
  on a configurable interval (e.g., re-read if `OVERPASS_DB_DIR` was set more than
  30 minutes ago).
- Monitor `last_sync_at` from DynamoDB in the canary synthetic check — alert if
  `active_slot` data age exceeds 26 hours.

---

### R4 — Sync Interrupted Leaving Inactive Slot Inconsistent

**Severity:** Medium  
**Probability:** Low (FARGATE_SPOT can be interrupted; task failures possible)

**Description:**  
The sync Fargate Spot task can be interrupted mid-run by a Spot reclamation or a task
failure (OOM, network error, etc.). If interrupted after the rsync but before the
DynamoDB slot switch, the inactive slot contains a partially-applied database. The
DynamoDB `status` field remains `"syncing"`.

**Mitigation:**
- DynamoDB status `"syncing"` acts as a dead-man's switch: the next EventBridge trigger
  checks `status == "ready"` before proceeding. If it finds `"syncing"` with a
  `last_sync_at` older than 6 hours, it assumes failure, sets `status = "ready"`, and
  re-runs the full rsync + apply cycle from scratch on the inactive slot.
- FARGATE_SPOT interruption typically provides a 2-minute warning signal. The sync
  entrypoint traps `SIGTERM` to clean up local dispatcher processes and update DynamoDB
  `status = "failed"` before exiting.
- If the slot switch never completes, `active_slot` in DynamoDB is unchanged — Lambda
  continues reading the previous (valid) slot indefinitely. No data corruption is
  possible for readers.
- Alert on DynamoDB `status = "failed"` or `status = "syncing"` for more than 6 hours.
- Consider switching to `FARGATE` (on-demand) if Spot interruptions are frequent.

---

### R5 — API Gateway 30-Second Hard Timeout

**Severity:** Medium  
**Probability:** Certain for some queries

**Description:**  
API Gateway HTTP API has a non-configurable 30-second maximum integration timeout.
Complex Overpass queries (large exports, global queries) can run for minutes.

**Mitigation:**
- Handler injects `[timeout:25]` for API GW route so queries self-terminate cleanly
  before the 30-second limit. The user gets a partial result or an error with
  `"remark": "Query run out of memory or time."`.
- Lambda Function URL (no API GW) is provided as a second endpoint for clients that
  need longer execution (up to 900 s). CloudFront routes `/query-extended` to it.
- Document the two tiers clearly in the API documentation.

---

### R6 — Concurrent Sync Runs

**Severity:** Medium  
**Probability:** Low

**Description:**  
Two sync tasks running concurrently would both write to the same inactive slot,
corrupting the database. This could happen if: EventBridge fires a second invocation
before the first completes, a manual trigger overlaps with the scheduled trigger, or
a failed task is retried while a restart is already running.

**Mitigation:**
- DynamoDB conditional write at sync start (`ConditionExpression: #status = :ready`)
  ensures only one task can transition to `"syncing"` at a time. The second task fails
  the condition and exits with a non-zero code before touching EFS.
- EventBridge Scheduler's `flexibleTimeWindow` is set to `OFF` (exact schedule) to
  avoid overlap with burst triggers.
- Manual sync runs must check DynamoDB status before proceeding — document this
  in the runbook.

---

### R7 — EFS Throughput Exhaustion

**Severity:** Medium  
**Probability:** Medium under heavy load

**Description:**  
If provisioned throughput is insufficient, EFS will throttle I/O. This manifests as
dramatically increased query latency or Lambda timeouts.

**Mitigation:**
- Monitor `PermittedThroughput` vs `MeteredIOBytes` CloudWatch EFS metrics.
- Set CloudWatch Alarm when `MeteredIOBytes / PermittedThroughput > 80%`.
- Increase provisioned throughput without downtime (EFS allows live adjustment).
- Provisioned concurrency on Lambda (default: 5) naturally caps peak concurrent reads.
- EFS bursting provides a credit buffer for traffic spikes above provisioned level.

---

### R8 — Lambda Cold Start Latency on EFS Mount

**Severity:** Low  
**Probability:** Medium (affects first invocation on a new Lambda container)

**Description:**  
Lambda cold starts with EFS mounts take 1–5 seconds longer than non-VPC Lambda due to
ENI creation and EFS mount setup. The additional DynamoDB `GetItem` call at cold start
adds ~10–50 ms. This is visible to users who hit a cold container.

**Mitigation:**
- Provisioned concurrency (5 instances) eliminates cold starts for most traffic.
- CloudWatch metric filter on `Init Duration` in Lambda logs tracks cold start frequency.
- If cold starts remain visible, increase provisioned concurrency.
- Lambda Snap Start is not available for container image packaging (only zip-based
  `java`, `python`, and `.NET` runtimes are supported).

---

### R9 — Initial Planet Load Duration

**Severity:** Low  
**Probability:** Certain

**Description:**  
Importing the full OSM planet file into both EFS slots takes 12–24 hours per slot
(or use `download_clone.sh` for a faster file copy). Both slots must be populated
before the service can go live.

**Mitigation:**
- Populate slot A first via a temporary EC2 instance mounting EFS.
- Set DynamoDB `active_slot = "a"`, `status = "ready"`.
- Copy slot A to slot B (`rsync -a db-a/ db-b/`) before starting the first sync cycle.
- Use `bin/download_clone.sh` to clone from an existing Overpass instance rather
  than running a full import — essentially a file copy at network speed.
- Plan the initial load during a maintenance window.

---

## Open Questions

1. **Region selection:** `us-east-1` (lowest AWS cost, US-primary) vs `eu-west-1`
   (closer to OSM planet replication servers in Europe).

2. **Infrastructure as Code tool:** Terraform vs AWS CDK. CDK is preferred if the team
   is TypeScript/Python-fluent; Terraform if multi-cloud or existing Terraform state.

3. **Long-query endpoint access control:** Should the Lambda Function URL (via
   `/query-extended`) require an API key? Unlimited query time is a potential abuse
   vector. Consider WAF rate-based rules on the CloudFront distribution.

4. **Meta data:** The `--meta` flag enables author/timestamp metadata. Confirm whether
   this is needed; it adds ~20% to database size (and therefore ~20% to EFS costs,
   since two slots are stored).

5. **Slot staleness tolerance:** Warm Lambda containers serve up to one sync cycle of
   stale data. For daily sync this is acceptable. If stricter freshness is required,
   document an interval-based DynamoDB re-check in the Lambda handler.
