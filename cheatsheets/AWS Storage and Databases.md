---
title: "AWS Storage and Databases"
slug: "aws-storage-and-databases"
category: "AWS"
difficulty: "INTERMEDIATE"
readTime: 12
tags: "aws, s3, rds, dynamodb, storage"
status: "PUBLISHED"
accentColor: "#FF9900"
description: "S3, RDS, Aurora, DynamoDB, and ElastiCache commands for production AWS storage and database management."
---

S3, RDS, Aurora, DynamoDB, and ElastiCache commands for production AWS storage and database management.

---

## AWS Storage and Databases

### S3 — Bucket Operations

Create a production S3 bucket with versioning and lifecycle.

```bash
## Create bucket with versioning enabled
aws s3api create-bucket \
  --bucket prod-app-assets-ap-south-1 \
  --region ap-south-1 \
  --create-bucket-configuration LocationConstraint=ap-south-1

aws s3api put-bucket-versioning \
  --bucket prod-app-assets-ap-south-1 \
  --versioning-configuration Status=Enabled

## Block all public access (default should already be on)
aws s3api put-public-access-block \
  --bucket prod-app-assets-ap-south-1 \
  --public-access-block-configuration \
    BlockPublicAcls=true,IgnorePublicAcls=true,\
BlockPublicPolicy=true,RestrictPublicBuckets=true

## Enable server-side encryption by default
aws s3api put-bucket-encryption \
  --bucket prod-app-assets-ap-south-1 \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "aws:kms",
        "KMSMasterKeyID": "arn:aws:kms:ap-south-1:123456789012:key/KEY-ID"
      }
    }]
  }'
```

**Parameter Breakdown:**
* Versioning protects against accidental overwrites and deletes
* Block Public Access overrides bucket policies — must be off for public static sites
* SSE-KMS gives CloudTrail audit trail on every access — use for sensitive data

### S3 — Lifecycle Rules

Automatically tier data to reduce storage cost.

```bash
aws s3api put-bucket-lifecycle-configuration \
  --bucket prod-app-logs \
  --lifecycle-configuration '{
    "Rules": [{
      "ID": "archive-logs-auto",
      "Status": "Enabled",
      "Transitions": [
        {"Days": 30, "StorageClass": "STANDARD_IA"},
        {"Days": 90, "StorageClass": "GLACIER_FLEXIBLE_RETRIEVAL"}
      ],
      "Expiration": {"Days": 365},
      "AbortIncompleteMultipartUpload": {
        "DaysAfterInitiation": 7
      }
    }]
  }' \
  --region ap-south-1

## Generate pre-signed URL (time-limited access)
aws s3 presign s3://prod-invoices/INV-2024-001.pdf \
  --expires-in 3600 \
  --region ap-south-1
```

**Parameter Breakdown:**
* `STANDARD_IA`: 46% cheaper than Standard, per-GB retrieval fee applies
* `GLACIER_FLEXIBLE_RETRIEVAL`: 83% cheaper, 3-5 hours retrieval time
* `AbortIncompleteMultipartUpload 7`: Cleans orphaned parts from failed uploads
* `--expires-in 3600`: Pre-signed URL valid for 1 hour — for private file downloads

### RDS — Launch and Connect

Launch an RDS PostgreSQL instance with Multi-AZ.

```bash
## Create DB Subnet Group first
aws rds create-db-subnet-group \
  --db-subnet-group-name prod-db-subnet-group \
  --db-subnet-group-description "Production RDS subnets" \
  --subnet-ids subnet-data-1a subnet-data-1b \
  --region ap-south-1

## Create RDS instance with Multi-AZ
aws rds create-db-instance \
  --db-instance-identifier prod-postgres-primary \
  --db-instance-class db.t3.medium \
  --engine postgres \
  --engine-version 15.4 \
  --master-username dbadmin \
  --master-user-password "$(aws secretsmanager get-secret-value \
    --secret-id prod/db/master-password \
    --query SecretString --output text)" \
  --allocated-storage 100 \
  --storage-type gp3 \
  --storage-encrypted \
  --multi-az \
  --no-publicly-accessible \
  --db-subnet-group-name prod-db-subnet-group \
  --vpc-security-group-ids sg-rds-prod \
  --backup-retention-period 35 \
  --enable-performance-insights \
  --region ap-south-1
```

**Parameter Breakdown:**
* `--multi-az`: Keeps synchronous standby in another AZ — 60-120s automatic failover
* `--no-publicly-accessible`: RDS must never be in a public subnet
* `--backup-retention-period 35`: Max retention — enables PITR to any second for 35 days
* `--storage-encrypted`: Encrypts at rest with KMS — must be set at creation

### RDS — Read Replica and Failover

Create a Read Replica and trigger manual failover.

```bash
## Create Read Replica in same region
aws rds create-db-instance-read-replica \
  --db-instance-identifier prod-postgres-replica-1 \
  --source-db-instance-identifier prod-postgres-primary \
  --db-instance-class db.t3.medium \
  --availability-zone ap-south-1b \
  --region ap-south-1

## Create cross-region Read Replica for DR
aws rds create-db-instance-read-replica \
  --db-instance-identifier prod-postgres-replica-sg \
  --source-db-instance-identifier \
    arn:aws:rds:ap-south-1:123456789012:db:prod-postgres-primary \
  --db-instance-class db.t3.medium \
  --region ap-southeast-1

## Trigger Multi-AZ failover (reboot with failover)
aws rds reboot-db-instance \
  --db-instance-identifier prod-postgres-primary \
  --force-failover \
  --region ap-south-1
```

**Parameter Breakdown:**
* Read Replica uses ASYNC replication — may be seconds behind, serves read traffic
* Multi-AZ standby uses SYNC replication — always identical, serves no traffic until failover
* `--force-failover`: Tests your Multi-AZ failover — verifies app reconnects correctly

### DynamoDB — Table and Item Operations

Create a DynamoDB table with TTL, streams, and PITR.

```bash
## Create table with composite key
aws dynamodb create-table \
  --table-name prod-sessions \
  --attribute-definitions \
    AttributeName=UserId,AttributeType=S \
    AttributeName=SessionId,AttributeType=S \
  --key-schema \
    AttributeName=UserId,KeyType=HASH \
    AttributeName=SessionId,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST \
  --stream-specification \
    StreamEnabled=true,StreamViewType=NEW_AND_OLD_IMAGES \
  --region ap-south-1

## Enable TTL for auto-expiry of sessions
aws dynamodb update-time-to-live \
  --table-name prod-sessions \
  --time-to-live-specification \
    Enabled=true,AttributeName=ExpTime \
  --region ap-south-1

## Enable PITR (restore to any second in last 35 days)
aws dynamodb update-continuous-backups \
  --table-name prod-sessions \
  --point-in-time-recovery-specification \
    PointInTimeRecoveryEnabled=true \
  --region ap-south-1

## Put item with TTL (expires in 24 hours)
aws dynamodb put-item \
  --table-name prod-sessions \
  --item '{
    "UserId": {"S": "user-98765"},
    "SessionId": {"S": "sess-abc123xyz"},
    "Token": {"S": "eyJhbGciOiJIUzI1NiJ9..."},
    "ExpTime": {"N": "'$(date -d "+24 hours" +%s)'"}
  }' \
  --region ap-south-1
```

**Parameter Breakdown:**
* `PAY_PER_REQUEST`: On-Demand mode — auto-scales, no capacity planning needed
* `StreamViewType NEW_AND_OLD_IMAGES`: Stream shows before and after state of each change
* `ExpTime`: TTL attribute — DynamoDB deletes automatically after this Unix timestamp

### DynamoDB — Query and Global Tables

Query with filters and enable Global Tables.

```bash
## Query all sessions for a user
aws dynamodb query \
  --table-name prod-sessions \
  --key-condition-expression "UserId = :uid" \
  --expression-attribute-values '{":uid": {"S": "user-98765"}}' \
  --region ap-south-1

## Enable Global Tables (requires Streams)
aws dynamodb create-global-table \
  --global-table-name prod-sessions \
  --replication-group \
    RegionName=ap-south-1 \
    RegionName=ap-southeast-1 \
  --region ap-south-1
```

**Parameter Breakdown:**
* Query uses partition key — always faster than Scan which reads every item
* Never use Scan in production code — it reads every item regardless of table size
* Global Tables: active-active across regions, sub-second replication, write to any region

### ElastiCache Redis — Create Cluster

Deploy a Redis cluster for session caching.

```bash
## Create Redis replication group with Multi-AZ
aws elasticache create-replication-group \
  --replication-group-id prod-redis-sessions \
  --replication-group-description "Session cache prod" \
  --cache-node-type cache.t3.medium \
  --engine redis \
  --engine-version 7.0 \
  --num-cache-clusters 2 \
  --multi-az-enabled \
  --automatic-failover-enabled \
  --cache-subnet-group-name prod-cache-subnet-group \
  --security-group-ids sg-redis-prod \
  --at-rest-encryption-enabled \
  --transit-encryption-enabled \
  --region ap-south-1

## Set a key with expiry (session token)
redis-cli \
  -h prod-redis-sessions.abc123.cache.amazonaws.com \
  -p 6379 --tls \
  SET "session:user-98765" '{"uid":"98765","role":"user"}' \
  EX 86400  ## expire in 24 hours
```

**Parameter Breakdown:**
* `--num-cache-clusters 2`: Primary + one replica — failover in ~30 seconds
* `--at-rest-encryption-enabled`: Encrypt Redis data on disk
* `EX 86400`: Key expires after 86,400 seconds (24 hours) — perfect for sessions

### Storage — Class Cost Reference

| Storage Class | Cost per GB/month | Min duration | Retrieval |
|---|---|---|---|
| S3 Standard | $0.023 | None | Free |
| S3 Standard-IA | $0.0125 | 30 days | $0.01/GB |
| S3 Glacier Flexible | $0.004 | 90 days | $0.01/GB, hours |
| S3 Deep Archive | $0.00099 | 180 days | $0.02/GB, 12hrs |
| EBS gp3 | $0.08 | None | Instant (block) |
| EBS io2 | $0.125 | None | Instant (block) |

