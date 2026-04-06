# S3-Backed Database Storage — Feasibility Analysis

## Executive Summary

Replacing EFS with S3 for database storage saves **~$175/month** (87% reduction on storage
costs) and — crucially — makes **hourly full-planet sync feasible** where EFS cannot support
it. The query-path performance challenge is real but tractable: Overpass's index files are
loaded entirely into memory at cold start, meaning only large data-block reads require S3
round-trips. With Mountpoint for S3 and provisioned concurrency keeping containers warm, query
latency is acceptable for most workloads.

| | EFS (current plan) | S3 + Mountpoint |
|---|---|---|
| Storage cost (130 GB × 2 slots) | ~$190/month | ~$3/month |
| Sync frequency (full planet) | Daily only | **Hourly feasible** |
| Query cold-start latency | 1–5 s (ENI + EFS mount) | 2–10 s (Mountpoint init + index download) |
| Query warm latency | Good (OS page cache) | Acceptable (index in RAM; hot blocks cached) |
| Code changes | Minimal (2-line C++ fix) | Moderate (Mountpoint layer + cold-start download) |
| Operational complexity | Medium (EFS provisioned throughput) | Low (no throughput setting) |

**Verdict:** S3 is the better long-term architecture. The cost saving is large, hourly sync
is a material improvement, and the engineering effort is bounded. Recommend implementing S3
as the primary path.

---

## Why S3 Instead of EFS?

### Cost

EFS costs break into two parts that both hurt:

| Component | Cost | Driver |
|---|---|---|
| EFS storage (~130 GB) | ~$40/month | Two full database slots |
| EFS provisioned throughput (250 MiB/s) | ~$150/month | Concurrent Lambda reads need guaranteed throughput |
| **EFS total** | **~$190/month** | |
| S3 Standard storage (~130 GB) | ~$3/month | Same data volume |
| S3 GET requests (estimated) | ~$2–10/month | Depends on query volume |
| **S3 total** | **~$5–13/month** | |

The $150/month EFS throughput charge exists because EFS burst credits are exhausted under
concurrent Lambda load. S3 has no equivalent — throughput scales automatically with no
reserved capacity.

### Sync frequency

EFS cannot support hourly full-planet sync:
- `rsync` of a 65 GB slot over NFS: 30+ minutes per cycle (exceeds 1-hour window)
- `apply_osc_to_db` on EFS: 2+ hours (NFS random I/O overhead)

S3 can support hourly sync because the sync task uses local Fargate ephemeral disk
(NVMe-speed), not NFS:
- Apply OSC diff locally: 5–15 minutes
- Upload only changed files back to S3: minutes (parallel, delta only)
- Total cycle: **15–30 minutes** — fits in a 1-hour window

---

## The Challenge: POSIX I/O vs Object Storage

The Overpass C++ database layer (`Nonsynced_Transaction`, `Random_File`, `File_Blocks`) uses
POSIX file I/O — `open()`, `lseek()`, `read()`, `write()` — on binary files in a directory.
S3 is an object store with an HTTP GET/PUT API. Bridging them requires one of:

1. **Mountpoint for S3** — a FUSE filesystem driver that presents an S3 bucket as a POSIX
   directory. No C++ changes needed; the kernel routes file operations to S3 range GETs.

2. **Manual download on cold start** — download the entire database to Lambda's ephemeral
   `/tmp` storage. Not viable: full planet DB is ~65 GB, Lambda `/tmp` max is 10 GB.

3. **C++ S3 SDK rewrite** — replace `Raw_File` I/O with AWS SDK calls. Major work;
   not recommended.

**Mountpoint for S3** is the right choice — transparent to C++, AWS-supported, available as
a Lambda Extension.

---

## I/O Pattern Analysis

Reading the source reveals a critical property that makes S3 viable:

### Index files are loaded entirely into memory at open time

`Random_File_Index` constructor ([src/template_db/random_file_index.h](../../../src/template_db/random_file_index.h)):

```cpp
Raw_File source_file(index_file_name, O_RDONLY, S_666, "Random_File:6");
uint32 index_size = source_file.size("Random_File:10");
Void_Pointer<uint8> index_buf(index_size);
source_file.read(index_buf.ptr, index_size, "Random_File:14");
// ... parses the entire file into blocks vector
```

The `.map.idx` (random file index) and `.bin.idx` (block file index) files are read once at
transaction open time and cached as `std::vector<Random_File_Index_Entry>` in RAM for the
lifetime of the `Nonsynced_Transaction`. All index lookups — the "find block position for
this OSM ID" step — are in-memory.

### Data reads are random-seek + small-read per block

`Random_File::move_cache_window()` ([src/template_db/random_file.h](../../../src/template_db/random_file.h)):

```cpp
val_file.seek((int64)(index->get_blocks()[pos].pos) * block_size, "Random_File:23");
val_file.read(cache.ptr, block_size * index->get_blocks()[pos].size, "Random_File:24");
```

Each call: seek to a block offset in the `.map` data file, read one compressed block
(typically 4–64 KB). Via Mountpoint for S3, this becomes a single S3 range GET:
`GET s3://bucket/db-a/nodes.map range=offset-offset+blocksize`.

### Implication for S3 latency

| Operation | In-memory (warm) | EFS | S3 Standard | S3 Express |
|---|---|---|---|---|
| Index lookup | < 0.1 µs | — | — | — |
| Data block read (first) | — | 1–3 ms | 10–50 ms | 2–5 ms |
| Data block read (cached) | < 0.1 µs | < 0.1 µs | < 0.1 µs | < 0.1 µs |

A typical simple query (small bbox, few results) accesses ~50–200 data blocks. With S3
Standard at 20 ms average:
- Cold container (no OS page cache): 50–200 blocks × 20 ms = 1–4 s added latency
- Warm container (hot blocks in OS page cache): near-zero added latency

For a complex query (large area, many results, 1000+ blocks): S3 Standard adds 20+ seconds,
which is unacceptable. S3 Express One Zone (2–5 ms) reduces this to 2–5 seconds.

---

## Option A: S3 + Mountpoint for S3 (Baseline)

### Architecture

Lambda mounts the S3 bucket via Mountpoint for S3 as a Lambda Extension. The C++ interpreter
accesses `/mnt/overpass/db-a/` transparently; Mountpoint converts POSIX I/O to S3 API calls.

```
Lambda cold start:
  1. Mountpoint Extension starts, mounts s3://overpass-db/db-a/ at /mnt/overpass/db-a/
  2. Go handler reads active_slot from DynamoDB → sets OVERPASS_DB_DIR
  3. Nonsynced_Transaction opens: reads all .idx files into memory (S3 GETs, one per file)

Lambda query (warm container):
  1. Index lookups: in-memory (fast)
  2. Data block reads: Mountpoint range GET per block (OS page cache after first access)
```

### Mountpoint for S3 Lambda Extension

AWS provides an official Lambda Extension for Mountpoint. It runs as a sidecar in the Lambda
execution environment and is added as a Lambda Layer:

```
Layer ARN: arn:aws:lambda:REGION:ACCOUNT:layer:mountpoint-s3:VERSION
```

The Lambda function configuration adds the layer and sets environment variables:
```
MOUNTPOINT_BUCKET=overpass-db
MOUNTPOINT_PREFIX=db-a/   # overridden at runtime by Go handler
MOUNTPOINT_MOUNT_POINT=/mnt/overpass/db-a
```

**Problem with static mount prefix:** The active slot changes after each sync. Mountpoint
is configured at cold start — the mount point is fixed. This requires one of:

- **Two always-mounted paths**: mount both `db-a/` and `db-b/` at cold start; Go handler
  points `OVERPASS_DB_DIR` at the correct one. Doubles S3 request overhead during warm-up.
- **Dynamic remount**: not supported by Mountpoint Extension without container restart.
- **Symlink**: create a symlink at runtime pointing `/mnt/overpass/db` → `/mnt/overpass/db-a/`
  or `/mnt/overpass/db-b/`. The C++ code follows the symlink transparently.

**Recommended:** Mount both `db-a/` and `db-b/` at cold start. Go handler sets
`OVERPASS_DB_DIR=/mnt/overpass/db-a/` or `/mnt/overpass/db-b/` based on DynamoDB.
Memory cost: index files for both slots both get loaded if two mounts are active — avoid
by mounting both but only opening one `Nonsynced_Transaction`.

### Performance profile

| Metric | Estimate |
|---|---|
| Cold start: Mountpoint init | ~500 ms |
| Cold start: read all `.idx` files (S3 GETs) | ~1–3 s (depends on file count and sizes) |
| Cold start: total | ~2–5 s (on top of normal Lambda cold start) |
| Warm query: simple (50 blocks, 80% cached) | ~200 ms added vs EFS |
| Warm query: complex (500 blocks, 50% cached) | ~2–5 s added vs EFS |
| Provisioned concurrency (5): OS page cache | Builds up over first 10–20 queries |

---

## Option B: Tiered — Pre-load Index Files to Lambda /tmp

Since index files are read once and cached in RAM, they can be downloaded to Lambda's
ephemeral `/tmp` storage at cold start (Lambda extended ephemeral storage: up to 10 GB).
This eliminates S3 round-trips for the index-loading step and puts index reads at local disk
speed.

### Index file size estimate (full planet, no attic)

| File group | Files | Estimated size |
|---|---|---|
| `.map.idx` (node/way/relation coord + tag indices) | ~15–20 files | ~500 MB–2 GB |
| `.bin.idx` (block data indices) | ~15–20 files | ~200 MB–1 GB |
| Area index files | ~5–10 files | ~50–200 MB |
| **Total index files** | ~40–50 files | **~1–3 GB** |

These are rough estimates. Actual sizes depend on the planet import and compression settings.
Run `find db-dir/ -name '*.idx' | xargs du -sh` on an existing Overpass instance to measure.

### Architecture

```
Lambda cold start:
  1. Go handler reads active_slot from DynamoDB
  2. Download all *.idx files from s3://overpass-db/db-{slot}/*.idx to /tmp/db/
  3. Set OVERPASS_DB_DIR=/tmp/db/ for .idx files
  4. Mountpoint mounts s3://overpass-db/db-{slot}/ at /mnt/s3/db-{slot}/
  5. Nonsynced_Transaction: reads index from /tmp/db/*.idx (fast, local)
                             reads data blocks from /mnt/s3/db-{slot}/*.{bin,map} (S3 range GET)
```

**Problem:** `Nonsynced_Transaction` constructs file paths as `db_dir + file_name`. It cannot
point index files and data files to different directories without modification.

**Solutions:**
1. **Bind mount (preferred):** At cold start, download `.idx` files to `/tmp/db/`, then
   `mount --bind /mnt/s3/db-a/ /tmp/db/` with `--bind-ro`. Individual `.idx` files in
   `/tmp/db/` shadow the S3 versions. The C++ code sees one unified directory.
   - Requires `CAP_SYS_ADMIN` in Lambda — **not available** in Lambda execution environment.

2. **Overlay filesystem (overlayfs):** Same problem — requires Linux capabilities not
   available in Lambda.

3. **Symlink per index file:** Create symlinks in a temp directory:
   ```
   /tmp/db/nodes.map.idx -> /tmp/downloaded/nodes.map.idx   (local fast file)
   /tmp/db/nodes.map     -> /mnt/s3/db-a/nodes.map          (S3 via Mountpoint)
   ```
   Requires knowing all filenames at cold start. Feasible: enumerate S3 objects by prefix
   and classify by suffix (`.idx` → local, else → S3).

4. **Preload into page cache:** Download `.idx` files to a temp path, then `mmap()` them
   or read them into a buffer and discard — ensures they're in OS page cache when Mountpoint
   reads them. Simpler but relies on OS not evicting them under memory pressure.

**Practical recommendation:** Start with Option A (Mountpoint only, no tiering). Benchmark
cold-start index load time. If index files are < 2 GB and load in < 3 s, tiering provides
marginal benefit given provisioned concurrency keeps containers warm. Only add tiering if
cold-start latency is unacceptable.

---

## Option C: S3 Express One Zone

S3 Express One Zone is a storage class in the same AWS availability zone as the compute,
with significantly lower latency:

| Metric | S3 Standard | S3 Express One Zone |
|---|---|---|
| First-byte latency | 10–50 ms | 2–5 ms (single-digit) |
| Storage price | $0.023/GB | $0.16/GB |
| Request price | $0.0004/1K GET | $0.003/1K GET |
| Monthly storage (130 GB) | ~$3 | ~$21 |

At 2–5 ms per block read, a complex 500-block query adds 1–2.5 s vs EFS's 0.5–1.5 s.
Express One Zone brings S3 latency close enough to EFS for most workloads.

**Consideration:** Express One Zone requires Lambda and S3 to be in the same AZ. Lambda
functions in a VPC can be configured to a specific AZ's subnet for this purpose. Reduces
Multi-AZ flexibility.

**Recommendation:** Use S3 Express One Zone if benchmarking shows S3 Standard adds
unacceptable latency for complex queries. The additional $18/month storage cost is minor
relative to EFS savings.

---

## Sync Architecture on S3

This is where S3 wins decisively. The Fargate sync task no longer needs NFS mounts.

### Flow (hourly or daily)

```
Fargate Spot task (2 vCPU, 8 GB RAM, 200 GB ephemeral EBS):

  1. Read DynamoDB: active_slot, replicate_id, status
  2. Conditional DynamoDB write: status = "syncing" (same guard as EFS design)
  3. Download active slot from S3 to local ephemeral disk:
       aws s3 sync s3://overpass-db/db-{active}/ /local/db/ --delete
       (only changed files on subsequent runs if keeping local cache between runs
        — not applicable for Fargate Spot which starts fresh each time)
       Full planet first run: 65 GB @ 1 Gbps = ~8–10 minutes
  4. Start local dispatcher at /tmp/ (same as EFS design)
  5. Apply OSC diff to /local/db/:
       fetch_osc.sh + apply_osc_to_db.sh  (local NVMe speed, ~5–15 min for daily diff)
  6. Rebuild area data: osm3s_query --rules (30–90 min)
  7. Kill local dispatcher
  8. Upload changed files to inactive S3 slot:
       aws s3 sync /local/db/ s3://overpass-db/db-{next}/ --delete
       Changed files only: probably 5–20 GB for a daily diff
       Upload: ~3–15 minutes
  9. DynamoDB atomic slot switch: active_slot = {next}
```

### Why hourly sync is feasible on S3 but not EFS

| Step | EFS | S3 |
|---|---|---|
| Copy active → inactive | `rsync` over NFS: 30+ min | `aws s3 sync` → download to local: 8–10 min |
| Apply OSC diff | On NFS (2+ hrs random I/O) | On local NVMe (5–15 min) |
| Area rebuild | On NFS (2–6 hrs) | On local NVMe (30–90 min) |
| Upload changes | N/A | Changed files only: 3–15 min |
| **Total** | **4–8+ hours (daily only)** | **50–130 min (hourly feasible)** |

For hourly updates with S3, the sync task must complete within 60 minutes. The area rebuild
(30–90 min) is the bottleneck — it may exceed the window for some runs. Options:

- **Skip area rebuild on hourly runs; run it daily.** Area data ages gracefully — Overpass
  serves area queries from the previous rebuild. This makes hourly element updates feasible
  without the area rebuild cost.
- **Use a larger Fargate task** (4 vCPU, 16 GB RAM) to speed up single-threaded area rebuild.
- **Profile area rebuild** — the bottleneck is `rules_loop` which may parallelize partially.

### S3 bucket layout

```
s3://overpass-db/
  db-a/           ← database slot A (all Overpass .bin, .map, .idx files)
    nodes.bin
    nodes.bin.idx
    nodes.map
    nodes.map.idx
    ways.bin
    ...
    replicate_id  ← last applied replication sequence number
  db-b/           ← database slot B (same structure)
```

Two complete copies: ~130 GB total. At S3 Standard pricing: ~$3/month.

---

## Cost Comparison

| Component | EFS design | S3 design | Delta |
|---|---|---|---|
| Database storage (130 GB) | $40/month | $3/month | −$37 |
| EFS provisioned throughput | $150/month | $0 | −$150 |
| S3 GET requests (10K queries/day) | — | ~$3/month | +$3 |
| Fargate Spot (sync, hourly) | $3/month (daily) | ~$24/month (hourly, 2 hrs/day) | +$21 |
| Fargate Spot (sync, daily) | $3/month | ~$3/month | $0 |
| **Storage + throughput subtotal** | **$190/month** | **~$6/month** | **−$184/month** |
| Lambda + CloudFront + API GW + NAT | ~$250/month | ~$250/month | $0 |
| **Total (daily sync)** | **~$440/month** | **~$256/month** | **−$184/month** |
| **Total (hourly sync)** | **Not feasible** | **~$277/month** | — |

Hourly sync adds ~$21/month in Fargate costs but provides 24× fresher data. This is
compelling value.

---

## Required Code Changes

### C++ (minimal)

The two-line `web_query.cc` change from the EFS design is **unchanged** — offline mode is
still triggered by `OVERPASS_DB_DIR`. No other C++ changes needed; Mountpoint presents S3
as a normal filesystem.

### Lambda handler additions

The Go handler requires two additions beyond the EFS design:

**1. Mountpoint extension configuration**

Add a Lambda layer referencing the Mountpoint for S3 extension. Configure via environment
variables or extension config file. Both S3 prefixes (`db-a/` and `db-b/`) must be
accessible; the handler points `OVERPASS_DB_DIR` at the correct one.

**2. Optional: index pre-download at cold start**

```go
// If benchmarking shows cold-start index reads are too slow via Mountpoint,
// add this to init() after resolveActiveSlot():
func downloadIndexFiles(ctx context.Context, bucket, slot string) error {
    s3Client := s3.NewFromConfig(cfg)
    paginator := s3.NewListObjectsV2Paginator(s3Client, &s3.ListObjectsV2Input{
        Bucket: aws.String(bucket),
        Prefix: aws.String("db-" + slot + "/"),
    })
    for paginator.HasMorePages() {
        page, _ := paginator.NextPage(ctx)
        for _, obj := range page.Contents {
            key := *obj.Key
            if strings.HasSuffix(key, ".idx") || strings.HasSuffix(key, ".osm_base") {
                // download to /tmp/db-{slot}/...
            }
        }
    }
    // Create symlinks: /tmp/db/ -> mix of /tmp/downloaded/ and /mnt/s3/db-{slot}/
    // ... or just let Mountpoint serve them and rely on OS page cache
}
```

Implement this only if benchmarking shows it's necessary.

### Dockerfile changes

**Lambda stage additions:**
- Add Mountpoint for S3 extension layer configuration
- No binary changes — Mountpoint is a Lambda Extension (sidecar), not compiled into the image

**Sync stage additions:**
- Add larger ephemeral storage configuration in ECS task definition (200 GB)
- Remove EFS mount configuration from task definition
- Add S3 sync commands in `sync-entrypoint.sh` (replace rsync to EFS with download from S3)

### `docker/sync-entrypoint.sh` key changes

Replace the EFS rsync step with S3 download:

```bash
# OLD (EFS):
# rsync -a --delete "$ACTIVE_DIR/" "$NEXT_DIR/"

# NEW (S3):
LOCAL_DB_DIR="/local/db"
mkdir -p "$LOCAL_DB_DIR"
echo "Downloading active slot db-${ACTIVE_SLOT} from S3..."
aws s3 sync "s3://${S3_BUCKET}/db-${ACTIVE_SLOT}/" "$LOCAL_DB_DIR/" \
    --delete --region "$AWS_REGION"

# ... apply OSC diff to $LOCAL_DB_DIR (same as before) ...

# Replace EFS slot switch with S3 upload:
echo "Uploading updated database to s3://${S3_BUCKET}/db-${NEXT_SLOT}/ ..."
aws s3 sync "$LOCAL_DB_DIR/" "s3://${S3_BUCKET}/db-${NEXT_SLOT}/" \
    --delete --region "$AWS_REGION"
```

### ECS task definition changes

Replace EFS volume configuration with ephemeral storage:

```json
{
  "ephemeralStorage": {
    "sizeInGiB": 200
  }
}
```

Remove `mountPoints` and `volumes` EFS configuration. Add `S3_BUCKET` environment variable.

### IAM changes

**Lambda execution role** (`overpass-lambda-execution`):
- Remove `elasticfilesystem:ClientMount`
- Add S3 read permissions:
  ```json
  {
    "Sid": "S3Read",
    "Effect": "Allow",
    "Action": ["s3:GetObject", "s3:ListBucket"],
    "Resource": [
      "arn:aws:s3:::overpass-db",
      "arn:aws:s3:::overpass-db/*"
    ]
  }
  ```
- Remove `VPCNetworking` statement (Lambda no longer needs VPC for EFS — can be public subnet
  or VPC endpoint for S3). **Important:** Lambda can exit the VPC entirely, eliminating the
  $35/month NAT Gateway cost and the $36/month VPC Interface Endpoints.

**Sync task role** (`overpass-sync-task`):
- Replace `elasticfilesystem:ClientMount/ClientWrite` with S3 read/write:
  ```json
  {
    "Sid": "S3ReadWrite",
    "Effect": "Allow",
    "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject", "s3:ListBucket"],
    "Resource": [
      "arn:aws:s3:::overpass-db",
      "arn:aws:s3:::overpass-db/*"
    ]
  }
  ```

### VPC changes (significant simplification)

With EFS removed, Lambda no longer requires VPC placement. VPC is only needed if:
- Private networking for other reasons (security policy)
- Using S3 VPC Gateway Endpoint to avoid NAT charges

If Lambda exits the VPC:
- Remove VPC configuration from Lambda function
- Remove NAT Gateway ($35/month saved)
- Remove VPC Interface Endpoints ($36/month saved, replaced by S3 Gateway Endpoint which is free)
- **Additional saving: $71/month**

Updated total saving vs EFS design: **~$255/month**

---

## Open Questions

1. **Mountpoint for S3 Lambda Extension stability**: Mountpoint is generally available but the
   Lambda Extension packaging requires validation. Test with a real Lambda function before
   committing to this path.

2. **Index file sizes**: Run `find /path/to/db -name '*.idx' | xargs du -sh` on an existing
   Overpass instance and report actual sizes. This determines whether cold-start index loading
   is fast enough without the tiered approach.

3. **Mountpoint read-ahead and caching behaviour**: Mountpoint has configurable read-ahead
   and an in-process cache. Measure whether the OS page cache on a warm Lambda container
   is sufficient for repeated queries, or whether Mountpoint's own cache needs tuning.

4. **Hourly area rebuild**: Profile `osm3s_query --rules` on a local test machine to determine
   actual runtime. If > 45 minutes, either skip on hourly runs or investigate parallelisation.

5. **S3 bucket region**: The S3 bucket, Lambda function, and Fargate task must all be in the
   same region to avoid inter-region data transfer charges (~$0.02/GB). If Lambda exits the
   VPC, use a VPC Gateway Endpoint for S3 (free) or ensure Lambda is in the same region as
   the bucket.

6. **Cold start with Mountpoint**: Test actual cold-start time with Mountpoint for S3
   Extension. Lambda Extension init adds to cold start before the function handler runs.
   With provisioned concurrency this is invisible to users.

---

## Implementation Path

If adopting S3, the EFS design documents change as follows. No phased migration is needed —
S3 replaces EFS from the start.

| Phase | EFS design | S3 change |
|---|---|---|
| Phase 0 | VPC + EFS + ECR + DynamoDB | VPC (simplified) + S3 bucket + ECR + DynamoDB |
| Phase 1 | C++ offline mode + Dockerfile | Same + Mountpoint layer config |
| Phase 2 | Initial planet load to EFS | Initial planet load to EC2/Fargate → upload to S3 |
| Phase 3 | Lambda + EFS mount | Lambda + Mountpoint for S3 (no VPC required) |
| Phase 4 | Fargate daily sync | Fargate hourly sync (local disk + S3 up/download) |
| Phase 5 | CloudFront + API GW | Unchanged |
| Phase 6 | Monitoring | Unchanged + S3 request metrics |

The C++ change (`web_query.cc`) and the DynamoDB slot-coordination design are identical
between EFS and S3. The Go Lambda handler change is minimal (DynamoDB `init()` unchanged;
only the Mountpoint layer is added). The largest change is `sync-entrypoint.sh` (S3 download
replaces rsync, S3 upload replaces no-op).
