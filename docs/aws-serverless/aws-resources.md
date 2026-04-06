# AWS Resources

## Resource Specifications

### EFS

| Setting | Value | Notes |
|---|---|---|
| Performance Mode | General Purpose | Max I/O trades latency for throughput; benchmark before switching |
| Throughput Mode | Provisioned | Burst mode insufficient for concurrent reads |
| Provisioned Throughput | 250 MiB/s (start) | ~150 USD/month; increase if queries are slow |
| Storage class | Standard (SSD) only | Never enable Infrequent Access — random block reads require low latency |
| Encryption | KMS CMK | Encrypt at rest |
| Lifecycle policy | None | |
| Access Point: `/db` | uid=1000, gid=1000, mode 0755 | Lambda and sync task share this point |

**Blue-green directory layout under the `/db` access point:**

| Path | Purpose |
|---|---|
| `/mnt/overpass/db-a/` | Database slot A — full copy of Overpass DB files |
| `/mnt/overpass/db-b/` | Database slot B — full copy of Overpass DB files |

The active slot (which Lambda reads from) is tracked in DynamoDB. The sync task always
writes to the inactive slot, then atomically updates DynamoDB to switch the active slot.

### DynamoDB

| Setting | Value |
|---|---|
| Table name | `overpass-sync-state` |
| Billing mode | PAY_PER_REQUEST |
| Point-in-time recovery | Enabled |
| Encryption | AWS owned key (default) |

**Items:**

| PK | Attributes | Purpose |
|---|---|---|
| `CONFIG` | `active_slot` (S: "a"\|"b"), `replicate_id` (S), `status` (S: "ready"\|"syncing"), `last_sync_at` (S, ISO-8601) | Single config item — read by Lambda at cold start, updated by sync task |
| `LOG#<ISO-timestamp>` | `slot`, `replicate_from`, `replicate_to`, `duration_s`, `outcome`, `error` | Append-only sync audit log |

### Lambda

Lambda functions are deployed as **ECR container images** (not zip layers). This allows
using `ubuntu:24.04-slim` as the base, consistent with the Fargate sync container. The Go
Lambda runtime is embedded in the binary — no separate Lambda Runtime Interface Client
is needed.

| Function | Memory | Timeout | Provisioned Concurrency |
|---|---|---|---|
| `overpass-query` | 3008 MB | 900 s | 5 (adjust based on p99 cold starts) |
| `overpass-status` | 512 MB | 10 s | 1 |
| `overpass-timestamp` | 512 MB | 10 s | 1 |

`OVERPASS_DB_DIR` is **not** set as a static Lambda environment variable. The Go handler
resolves the active slot from DynamoDB at container cold start and sets `OVERPASS_DB_DIR`
in the process environment before exec'ing the interpreter.

### Fargate

Only one Fargate task definition is needed: the daily sync task. The always-on dispatcher
services have been eliminated. The sync task runs on FARGATE_SPOT for cost efficiency.

| Service / Task | vCPU | Memory | Count | Launch Type | Notes |
|---|---|---|---|---|---|
| `overpass-sync-daily` | 1 | 4 GB | 1 (per run) | FARGATE_SPOT | Scheduled task, ~2-4 hrs/day |

The sync task starts a **local ephemeral dispatcher** bound to `/tmp/` for write
coordination during the `update_from_dir` and `rules_loop` steps. This dispatcher process
never creates an EFS socket and exits with the container when the task completes.

### API Gateway

Type: HTTP API (v2). No capacity planning needed — fully managed and pay-per-request.

| Route | Integration timeout |
|---|---|
| `ANY /api/interpreter` | 30000 ms (hard HTTP API limit; cannot be increased) |
| `GET /api/status` | 5000 ms |
| `GET /api/timestamp` | 5000 ms |

### CloudFront

| Setting | Value |
|---|---|
| Price Class | PriceClass_All |
| SSL | ACM certificate (us-east-1) |
| Minimum TLS | TLSv1.2_2021 |
| HTTP/2 | Enabled |
| IPv6 | Enabled |

### ECR

Single repository `overpass` with two image tags:

| Tag | Used by | Description |
|---|---|---|
| `overpass:lambda` | Lambda functions | Go handler + C++ interpreter binary (offline mode) |
| `overpass:sync` | Fargate sync task | update_from_dir + dispatcher (local use) + shell scripts |

All images share the same multi-stage `docker/Dockerfile` using `ubuntu:24.04-slim`.
A single CI build job produces both tags.

---

## IAM Roles

### `overpass-lambda-execution`

Attached to: Lambda functions

**Recommended approach**: Attach the `AWSLambdaVPCAccessExecutionRole` AWS managed
policy instead of the inline VPC networking statement below. It contains the correct
6 EC2 actions plus CloudWatch Logs permissions. Use the inline `EFSMount` and
`DynamoDBRead` statements in addition to control scope.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Logs",
      "Effect": "Allow",
      "Action": ["logs:CreateLogGroup", "logs:CreateLogStream", "logs:PutLogEvents"],
      "Resource": "arn:aws:logs:REGION:ACCOUNT:log-group:/aws/lambda/overpass-*"
    },
    {
      "Sid": "EFSMount",
      "Effect": "Allow",
      "Action": ["elasticfilesystem:ClientMount"],
      "Resource": "arn:aws:elasticfilesystem:REGION:ACCOUNT:file-system/fs-XXXXXXXX",
      "Condition": {
        "StringEquals": {
          "elasticfilesystem:AccessPointArn":
            "arn:aws:elasticfilesystem:REGION:ACCOUNT:access-point/fsap-XXXXXXXX"
        }
      }
    },
    {
      "Sid": "DynamoDBRead",
      "Effect": "Allow",
      "Action": ["dynamodb:GetItem"],
      "Resource": "arn:aws:dynamodb:REGION:ACCOUNT:table/overpass-sync-state"
    },
    {
      "Sid": "VPCNetworking",
      "Effect": "Allow",
      "Action": [
        "ec2:CreateNetworkInterface",
        "ec2:DescribeNetworkInterfaces",
        "ec2:DescribeSubnets",
        "ec2:DeleteNetworkInterface",
        "ec2:AssignPrivateIpAddresses",
        "ec2:UnassignPrivateIpAddresses"
      ],
      "Resource": "*"
    },
    {
      "Sid": "XRay",
      "Effect": "Allow",
      "Action": ["xray:PutTraceSegments", "xray:PutTelemetryRecords"],
      "Resource": "*"
    }
  ]
}
```

### `overpass-fargate-execution`

Attached to: Fargate sync task as the **task execution role** (used by the ECS agent,
not the container application — for ECR image pull, CloudWatch Logs setup).

- AWS managed policy: `arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy`
  (covers ECR pull, CloudWatch Logs, and Secrets Manager read for environment injection)

ECR pull permissions (`ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer`,
`ecr:GetAuthorizationToken`) belong here, not in the task role.

### `overpass-sync-task`

Attached to: Fargate sync ECS task (task role — used by the container application at runtime)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EFSReadWrite",
      "Effect": "Allow",
      "Action": [
        "elasticfilesystem:ClientMount",
        "elasticfilesystem:ClientWrite"
      ],
      "Resource": "arn:aws:elasticfilesystem:REGION:ACCOUNT:file-system/fs-XXXXXXXX"
    },
    {
      "Sid": "DynamoDB",
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:UpdateItem",
        "dynamodb:PutItem"
      ],
      "Resource": "arn:aws:dynamodb:REGION:ACCOUNT:table/overpass-sync-state"
    },
    {
      "Sid": "Logs",
      "Effect": "Allow",
      "Action": ["logs:CreateLogStream", "logs:PutLogEvents"],
      "Resource": "arn:aws:logs:REGION:ACCOUNT:log-group:/ecs/overpass-sync*"
    }
  ]
}
```

### `overpass-eventbridge-scheduler`

Attached to: EventBridge Scheduler execution role

EventBridge Scheduler needs `ecs:RunTask` plus `iam:PassRole` for **both** the task
execution role and the task role referenced in the `RunTask` call.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "RunTask",
      "Effect": "Allow",
      "Action": "ecs:RunTask",
      "Resource": "arn:aws:ecs:REGION:ACCOUNT:task-definition/overpass-sync:*"
    },
    {
      "Sid": "PassRoles",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": [
        "arn:aws:iam::ACCOUNT:role/overpass-fargate-execution",
        "arn:aws:iam::ACCOUNT:role/overpass-sync-task"
      ],
      "Condition": {
        "StringLike": {
          "iam:PassedToService": "ecs-tasks.amazonaws.com"
        }
      }
    }
  ]
}
```

### `github-actions-overpass`

Attached to: GitHub Actions OIDC role

```json
{
  "Statement": [
    {
      "Sid": "ECRAuth",
      "Effect": "Allow",
      "Action": ["ecr:GetAuthorizationToken"],
      "Resource": "*"
    },
    {
      "Sid": "ECRPush",
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability", "ecr:InitiateLayerUpload",
        "ecr:UploadLayerPart", "ecr:CompleteLayerUpload", "ecr:PutImage"
      ],
      "Resource": "arn:aws:ecr:REGION:ACCOUNT:repository/overpass"
    },
    {
      "Sid": "LambdaDeploy",
      "Effect": "Allow",
      "Action": ["lambda:UpdateFunctionCode"],
      "Resource": "arn:aws:lambda:REGION:ACCOUNT:function:overpass-*"
    }
  ]
}
```

Note: `ecs:UpdateService` is no longer needed in CI — there are no always-on Fargate
services to redeploy. The sync task picks up the new image at its next EventBridge
trigger automatically (ECS RunTask always pulls the latest tag).

---

## Cost Estimates

Estimated monthly costs for a moderate-traffic deployment (us-east-1 pricing, Apr 2026).

| Component | Configuration | Est. Monthly Cost |
|---|---|---|
| EFS storage | ~65 GB × 2 slots @ $0.30/GB-month | $40 |
| EFS provisioned throughput | 250 MiB/s @ $0.60/MiB-s | $150 |
| DynamoDB | PAY_PER_REQUEST, minimal traffic | $1 |
| Fargate Spot (daily sync) | 1 vCPU, 4 GB, ~3 hrs/day | $3 |
| Lambda compute | 3008 MB, avg 5 s, 10K req/day | $15 |
| Lambda provisioned concurrency | 5 × 3008 MB | $50 |
| API Gateway HTTP API | 300K req/month | $1 |
| CloudFront | 1 TB/month transfer | $85 |
| NAT Gateway | $0.045/hr + data | $35 |
| VPC Interface Endpoints | 5 × $0.01/hr (added DynamoDB) | $36 |
| ECR storage + transfer | 2 images ~500 MB each | $4 |
| CloudWatch Logs + metrics | moderate | $20 |
| **Total** | | **~$440/month** |

Compared to the dispatcher-based design: the two always-on Fargate dispatcher services
(~$30/month) are eliminated. EFS storage increases slightly (~$20/month) due to storing
two complete database copies. Net saving: ~$10/month, with significantly reduced
operational complexity.

### Cost Reduction Options

| Option | Savings | Trade-off |
|---|---|---|
| Reduce EFS throughput to 100 MiB/s | −$90/mo | Higher query latency; benchmark first |
| VPC Endpoints instead of NAT Gateway | −$20/mo | Requires endpoint for every AWS service used |
| Reduce Lambda provisioned concurrency to 2 | −$20/mo | Higher p99 cold start rate |
| **Total potential savings** | **~−$130/mo** | |
