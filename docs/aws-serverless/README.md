# Overpass API — AWS Serverless Migration

This directory contains the architecture plan and implementation guide for migrating
Overpass API from a traditional Linux server deployment to AWS serverless infrastructure.

## Documents

| File | Description |
|---|---|
| [architecture.md](architecture.md) | System architecture, component diagram, networking/VPC design |
| [implementation-phases.md](implementation-phases.md) | Phase-by-phase implementation steps |
| [aws-resources.md](aws-resources.md) | AWS resource specifications, IAM roles, cost estimates |
| [code-changes.md](code-changes.md) | Required code changes, new files, build pipeline |
| [risks.md](risks.md) | Risk register and mitigation strategies |

## Summary

The migration replaces a CGI + daemon deployment with:

- **CloudFront** — CDN and edge caching
- **API Gateway** — HTTP routing (30-second queries) + Lambda Function URL (long queries)
- **Lambda** — Query execution in offline mode; packaged as ECR container images (`ubuntu:24.04-slim`)
- **EFS** — Shared database storage with blue-green rotation (`db-a/`, `db-b/`); mounted by Lambda and sync task
- **Fargate Spot** — One daily scheduled sync task (no always-on services)
- **DynamoDB** — Sync state coordination (active slot, replicate_id, status)
- **S3** — Planet PBF dumps for initial database load

## Design Decisions

### Dispatcher-free query execution

`dispatcher_stub.cc` already implements an "offline mode" when `db_dir` is passed as a
non-empty string: it skips all socket communication and `shm_open` calls and reads
database files directly. A two-line change to `web_query.cc` enables this when
`OVERPASS_DB_DIR` is set. Lambda functions run the interpreter with no dispatcher
service required.

See [architecture.md § Dispatcher-Free Query Execution](architecture.md#dispatcher-free-query-execution).

### Blue-green database rotation instead of write locks

Write safety is achieved by the sync task always writing to the inactive EFS slot while
Lambda reads from the active slot. After a successful sync, DynamoDB is updated
atomically to switch the active slot. No reader/writer locking is needed because
readers and writers never touch the same directory at the same time.

See [architecture.md § Blue-Green Database Rotation](architecture.md#blue-green-database-rotation).

### Local ephemeral dispatcher in the sync container

`update_from_dir` (the OSC apply binary) requires a dispatcher for write-lock
coordination. The sync container starts a local dispatcher process bound to `/tmp/`
(not EFS) for the duration of the sync run. This dispatcher never creates an EFS socket
and exits with the container. No always-on Fargate dispatcher services are deployed.

### Ubuntu container images for Lambda

Lambda supports two packaging models: zip layers (must target Amazon Linux glibc) and
ECR container images (any Linux base). We use container images so that both runtimes
(Lambda, sync) share the same `ubuntu:24.04-slim` base and a single multi-stage
`docker/Dockerfile`.

### Daily updates, no attic data

- Updates are applied once per day at 02:00 UTC via a Fargate Spot scheduled task
- Attic (historical OSM data) is not stored, keeping each EFS slot at ~65 GB (~130 GB total)
- Minutely or hourly updates at full planet scale are not feasible on EFS due to NFS
  latency; daily is the appropriate sync frequency for this architecture

## Status

- [ ] Architecture review
- [ ] Phase 0: Foundation (VPC, EFS blue-green, ECR, DynamoDB)
- [ ] Phase 1: C++ offline mode patch + Docker build pipeline
- [ ] Phase 2: Initial planet load (both EFS slots)
- [ ] Phase 3: Lambda query function
- [ ] Phase 4: Daily sync pipeline
- [ ] Phase 5: CloudFront + API Gateway
- [ ] Phase 6: Monitoring and observability
