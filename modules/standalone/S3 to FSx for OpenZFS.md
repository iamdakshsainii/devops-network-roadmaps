---
title: "S3 to FSx for OpenZFS"
slug: "s3-to-fsx-migration"
tags: "AWS-S3, FSX, EVENTBRIDGE, MIGRATION, EVENT-NOTIFICATIONS, AWS-STORAGE"
description: "Automate file transfer from Amazon S3 to FSx for OpenZFS so that every file uploaded to a specific S3 path automatically appears on FSx - no manual commands needed after setup."
primaryKeyword: "s3 to fsx for openzfs"
---

## S3 to FSx for OpenZFS  - Complete Automated Transfer Guide

Automate file transfer from Amazon S3 to FSx for OpenZFS so that every file uploaded to a specific S3 path automatically appears on FSx - no manual commands needed after setup.

---

### What You Will Learn

* What dummy values are used throughout this guide and where to replace them
* Why EventBridge + DataSync is the best approach for FSx OpenZFS
* How to compare all available solutions so you can make an informed choice
* How to set up the full pipeline using Terraform (infrastructure as code)
* How to verify the setup using AWS Console and CLI
* How to test that a file uploaded to S3 automatically lands on FSx

---

### Why This Matters

In real DevOps and data engineering workflows, teams store raw files in S3 (cheap, durable, scalable) but applications and compute clusters need those files on a fast, POSIX-compliant file system like FSx for OpenZFS. Manually copying files every time is error-prone and does not scale. This guide eliminates that manual step entirely using a fully automated, event-driven AWS-native pipeline.

---

## Dummy Values Reference Table

> 📌 **Remember:** Every value in the table below is a placeholder. Before running any command or applying any Terraform code, replace each dummy value with your real one.

| What | Dummy Value Used | Where to Find / Replace |
|---|---|---|
| AWS Account ID | `123456789012` | AWS Console top-right corner |
| AWS Region | `us-east-1` | Your preferred AWS region |
| S3 Bucket Name | `mycompany-data-bucket` | You choose this name |
| S3 Folder/Prefix | `uploads/incoming/` | The folder you upload files to in S3 |
| FSx File System ID | `fs-0abc1234def56789` | Auto-generated when FSx is created |
| FSx Volume Path | `/fsx/incoming` | Mount path on the FSx volume |
| FSx Subnet ID | `subnet-0a1b2c3d4e5f` | Your VPC subnet (same AZ as FSx) |
| VPC ID | `vpc-0123456789abcdef0` | Your existing VPC |
| Security Group ID | `sg-0abc123456def7890` | Created during setup |
| DataSync S3 Location ARN | `arn:aws:datasync:us-east-1:123456789012:location/loc-src` | Auto-generated |
| DataSync FSx Location ARN | `arn:aws:datasync:us-east-1:123456789012:location/loc-dst` | Auto-generated |
| DataSync Task ARN | `arn:aws:datasync:us-east-1:123456789012:task/task-abc123` | Auto-generated |
| IAM Role — DataSync S3 | `datasync-s3-access-role` | Created during setup |
| IAM Role — EventBridge | `eventbridge-datasync-role` | Created during setup |
| Terraform State Bucket | `mycompany-tf-state` | You choose this name |
| Project Tag | `data-pipeline` | Your project name |
| Environment Tag | `production` | Your environment label |

---

## Solution Comparison - All Options for FSx OpenZFS

> 📌 **Remember:** FSx Lustre has a native S3 link feature — but that only works for Lustre. Since we are using OpenZFS, we need a different approach.

| Solution | Works with OpenZFS | Auto on S3 Upload | No Lambda | Production Ready | Verdict |
|---|---|---|---|---|---|
| EventBridge + DataSync | Yes | Yes | Yes | Yes | **Best — Use This** |
| FSx Lustre S3 Native Link | No — Lustre only | Yes | Yes | Yes | Not for OpenZFS |
| DataSync Scheduled Only | Yes | No — runs on a timer | Yes | Yes | OK but adds delay |
| Lambda + S3 Trigger | Yes | Yes | No | Limited by 15 min timeout | Not recommended |
| EC2 Cron Job | Yes | No — scheduled only | Yes | Fragile | Manual effort |
| rclone on EC2 | Yes | Needs extra setup | No — EC2 always on | Self-managed | High maintenance |
| AWS Transfer Family | Indirect only | No | Yes | Yes | Overkill for this |

**Winner: EventBridge + DataSync** — natively supported, no Lambda, no EC2, real-time trigger on every S3 upload, handles retries and failures automatically.

---

## How the Pipeline Works

You upload a file to S3
              |
              v
    S3 fires an Object Created event
              |
              v
    Amazon EventBridge receives the event
    and matches it to your rule
              |
              v
    EventBridge triggers DataSync
    task execution automatically
              |
              v
    DataSync copies the file from
    S3 path --> FSx for OpenZFS path
              |
              v
    File is available on FSx
    No manual step needed

---

## Full Setup - Terraform (Recommended)

> 📌 **Remember:** Terraform manages all infrastructure as code. Run this once and everything is created automatically. You never need to click through the console for setup.

### Prerequisites

Before running Terraform, make sure you have:

* AWS CLI installed and configured (`aws configure`)
* Terraform installed (v1.5 or above)
* An existing VPC and subnet in `us-east-1`
* FSx for OpenZFS file system already created (or use the Terraform block below to create it)

---

### Project Folder Structure

```bash
s3-to-fsx-pipeline/
├── main.tf
├── variables.tf
├── outputs.tf
├── iam.tf
├── datasync.tf
├── eventbridge.tf
└── terraform.tfvars
```

---

### variables.tf

```hcl
variable "aws_region" {
  default = "us-east-1"
}

variable "account_id" {
  default = "123456789012"
}

variable "s3_bucket_name" {
  default = "mycompany-data-bucket"
}

variable "s3_prefix" {
  default = "/uploads/incoming/"
}

variable "fsx_subnet_id" {
  default = "subnet-0a1b2c3d4e5f"
}

variable "vpc_id" {
  default = "vpc-0123456789abcdef0"
}

variable "fsx_storage_capacity" {
  default = 64
}

variable "project" {
  default = "data-pipeline"
}

variable "environment" {
  default = "production"
}
```

---

### main.tf

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }

  backend "s3" {
    bucket = "mycompany-tf-state"
    key    = "s3-to-fsx/terraform.tfstate"
    region = "us-east-1"
  }
}

provider "aws" {
  region = var.aws_region
}

resource "aws_s3_bucket" "data_bucket" {
  bucket = var.s3_bucket_name

  tags = {
    Project     = var.project
    Environment = var.environment
  }
}

resource "aws_s3_bucket_notification" "bucket_eventbridge" {
  bucket      = aws_s3_bucket.data_bucket.id
  eventbridge = true
}

resource "aws_security_group" "fsx_sg" {
  name        = "fsx-openzfs-sg"
  description = "Allow NFS traffic to FSx OpenZFS"
  vpc_id      = var.vpc_id

  ingress {
    description = "NFS TCP"
    from_port   = 2049
    to_port     = 2049
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/8"]
  }

  ingress {
    description = "NFS UDP"
    from_port   = 2049
    to_port     = 2049
    protocol    = "udp"
    cidr_blocks = ["10.0.0.0/8"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Project     = var.project
    Environment = var.environment
  }
}

resource "aws_fsx_openzfs_file_system" "main" {
  storage_capacity    = var.fsx_storage_capacity
  subnet_ids          = [var.fsx_subnet_id]
  deployment_type     = "SINGLE_AZ_1"
  throughput_capacity = 64
  security_group_ids  = [aws_security_group.fsx_sg.id]

  root_volume_configuration {
    data_compression_type = "LZ4"
  }

  tags = {
    Name        = "fsx-openzfs-main"
    Project     = var.project
    Environment = var.environment
  }
}
```

---

### iam.tf

```hcl
resource "aws_iam_role" "datasync_s3_role" {
  name = "datasync-s3-access-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "datasync.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy" "datasync_s3_policy" {
  name = "datasync-s3-policy"
  role = aws_iam_role.datasync_s3_role.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "s3:GetBucketLocation",
          "s3:ListBucket",
          "s3:ListBucketMultipartUploads",
          "s3:GetObject",
          "s3:GetObjectTagging",
          "s3:GetObjectVersion"
        ]
        Resource = [
          "arn:aws:s3:::${var.s3_bucket_name}",
          "arn:aws:s3:::${var.s3_bucket_name}/*"
        ]
      }
    ]
  })
}

resource "aws_iam_role" "eventbridge_datasync_role" {
  name = "eventbridge-datasync-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "events.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy" "eventbridge_datasync_policy" {
  name = "eventbridge-datasync-policy"
  role = aws_iam_role.eventbridge_datasync_role.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = "datasync:StartTaskExecution"
      Resource = aws_datasync_task.s3_to_fsx.arn
    }]
  })
}
```

---

### datasync.tf

```hcl
resource "aws_datasync_location_s3" "source" {
  s3_bucket_arn = aws_s3_bucket.data_bucket.arn
  subdirectory  = var.s3_prefix

  s3_config {
    bucket_access_role_arn = aws_iam_role.datasync_s3_role.arn
  }

  tags = {
    Project     = var.project
    Environment = var.environment
  }
}

resource "aws_datasync_location_fsx_openzfs_file_system" "destination" {
  fsx_filesystem_arn  = aws_fsx_openzfs_file_system.main.arn
  security_group_arns = [aws_security_group.fsx_sg.arn]

  protocol {
    nfs {
      mount_options {
        version = "AUTOMATIC"
      }
    }
  }

  tags = {
    Project     = var.project
    Environment = var.environment
  }
}

resource "aws_datasync_task" "s3_to_fsx" {
  name                     = "s3-to-fsx-openzfs-task"
  source_location_arn      = aws_datasync_location_s3.source.arn
  destination_location_arn = aws_datasync_location_fsx_openzfs_file_system.destination.arn

  options {
    overwrite_mode         = "ALWAYS"
    transfer_mode          = "CHANGED"
    preserve_deleted_files = "REMOVE"
    verify_mode            = "ONLY_FILES_TRANSFERRED"
    log_level              = "TRANSFER"
  }

  tags = {
    Project     = var.project
    Environment = var.environment
  }
}
```

---

### eventbridge.tf

```hcl
resource "aws_cloudwatch_event_rule" "s3_upload_trigger" {
  name        = "s3-upload-trigger-datasync"
  description = "Fires when a file is uploaded to the S3 incoming prefix"

  event_pattern = jsonencode({
    source      = ["aws.s3"]
    detail-type = ["Object Created"]
    detail = {
      bucket = {
        name = [var.s3_bucket_name]
      }
      object = {
        key = [{
          prefix = "uploads/incoming/"
        }]
      }
    }
  })

  tags = {
    Project     = var.project
    Environment = var.environment
  }
}

resource "aws_cloudwatch_event_target" "datasync_target" {
  rule     = aws_cloudwatch_event_rule.s3_upload_trigger.name
  arn      = aws_datasync_task.s3_to_fsx.arn
  role_arn = aws_iam_role.eventbridge_datasync_role.arn
}
```

---

### outputs.tf

```hcl
output "s3_bucket_name" {
  value = aws_s3_bucket.data_bucket.id
}

output "fsx_filesystem_id" {
  value = aws_fsx_openzfs_file_system.main.id
}

output "fsx_filesystem_arn" {
  value = aws_fsx_openzfs_file_system.main.arn
}

output "datasync_task_arn" {
  value = aws_datasync_task.s3_to_fsx.arn
}

output "eventbridge_rule_name" {
  value = aws_cloudwatch_event_rule.s3_upload_trigger.name
}
```

---

### terraform.tfvars

```hcl
aws_region           = "us-east-1"
account_id           = "123456789012"
s3_bucket_name       = "mycompany-data-bucket"
s3_prefix            = "/uploads/incoming/"
fsx_subnet_id        = "subnet-0a1b2c3d4e5f"
vpc_id               = "vpc-0123456789abcdef0"
fsx_storage_capacity = 64
project              = "data-pipeline"
environment          = "production"
```

---

### Run Terraform

```bash
cd s3-to-fsx-pipeline

terraform init

terraform plan

terraform apply
```

> 💡 **Tip:** Always run `terraform plan` before `terraform apply` to review exactly what AWS resources will be created, changed, or destroyed.

---

## Full Setup - AWS Console (Click-Through)

Use this if you prefer the visual interface over Terraform.

### Step 1 — Create S3 Bucket

* Go to **S3 Console** → Click **Create bucket**
* Bucket name: `mycompany-data-bucket`
* Region: `us-east-1`
* Leave all other settings default → Click **Create bucket**
* Inside the bucket, create a folder called `uploads/incoming/`

### Step 2 — Enable EventBridge on S3

* Open your bucket → Go to **Properties** tab
* Scroll to **Amazon EventBridge** section
* Click **Edit** → Toggle **Send notifications to Amazon EventBridge** to **On**
* Click **Save changes**

> 📌 **Remember:** Without this step, S3 upload events will never reach EventBridge and the automation will not work.

### Step 3 — Create FSx for OpenZFS

* Go to **FSx Console** → Click **Create file system**
* Choose **Amazon FSx for OpenZFS** → Click **Next**
* Deployment type: **Single-AZ**
* Storage capacity: **64 GiB**
* VPC: select `vpc-0123456789abcdef0`
* Subnet: select `subnet-0a1b2c3d4e5f`
* Security group: create or select one that allows NFS port 2049
* Click **Next** → Review → **Create file system**
* Wait 5-10 minutes for status to become **Available**

### Step 4 — Create DataSync Locations

**Source — S3:**

* Go to **DataSync Console** → **Locations** → **Create location**
* Location type: **Amazon S3**
* S3 bucket: `mycompany-data-bucket`
* S3 folder: `uploads/incoming/`
* IAM role: select `datasync-s3-access-role`
* Click **Create location**

**Destination — FSx OpenZFS:**

* Click **Create location** again
* Location type: **Amazon FSx for OpenZFS**
* File system: select your FSx file system
* Mount path: `/fsx/incoming`
* Security groups: select your FSx security group
* Protocol: **NFS** → Version: **Automatic**
* Click **Create location**

### Step 5 — Create DataSync Task

* Go to **DataSync Console** → **Tasks** → **Create task**
* Source: select the S3 location you just created
* Destination: select the FSx OpenZFS location
* Task name: `s3-to-fsx-openzfs-task`
* Transfer mode: **Transfer only changed files**
* Overwrite mode: **Always**
* Deleted files: **Remove from destination**
* Click **Create task** and copy the **Task ARN**

### Step 6 — Create EventBridge Rule

* Go to **EventBridge Console** → **Rules** → **Create rule**
* Name: `s3-upload-trigger-datasync`
* Event bus: **default**
* Rule type: **Rule with an event pattern**
* AWS service: **S3** → Event type: **Object Created**
* Specific bucket: `mycompany-data-bucket`
* Prefix filter: `uploads/incoming/`
* Click **Next**
* Target: **AWS service** → **DataSync**
* DataSync task ARN: paste the Task ARN from Step 5
* IAM role: select `eventbridge-datasync-role`
* Click **Create rule**

> 💡 **Tip:** The prefix filter on the EventBridge rule ensures only files uploaded to `uploads/incoming/` trigger DataSync — not every upload to the entire bucket.

---

## Full Setup - AWS CLI Only

Use this if you want to set things up without Terraform and without the console.

### Step 1 — Create S3 Bucket

```bash
aws s3api create-bucket \
  --bucket mycompany-data-bucket \
  --region us-east-1 \
  --create-bucket-configuration LocationConstraint=us-east-1
```

### Step 2 — Enable EventBridge on S3

```bash
aws s3api put-bucket-notification-configuration \
  --bucket mycompany-data-bucket \
  --notification-configuration '{"EventBridgeConfiguration": {}}'
```

### Step 3 — Create IAM Role for DataSync

```bash
aws iam create-role \
  --role-name datasync-s3-access-role \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": { "Service": "datasync.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }]
  }'

aws iam put-role-policy \
  --role-name datasync-s3-access-role \
  --policy-name datasync-s3-read \
  --policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Action": [
        "s3:GetBucketLocation",
        "s3:ListBucket",
        "s3:GetObject"
      ],
      "Resource": [
        "arn:aws:s3:::mycompany-data-bucket",
        "arn:aws:s3:::mycompany-data-bucket/*"
      ]
    }]
  }'
```

### Step 4 — Create DataSync S3 Location

```bash
aws datasync create-location-s3 \
  --s3-bucket-arn arn:aws:s3:::mycompany-data-bucket \
  --subdirectory /uploads/incoming/ \
  --s3-config BucketAccessRoleArn=arn:aws:iam::123456789012:role/datasync-s3-access-role
```

> 📌 **Remember:** Copy the `LocationArn` from the output — you need it in the next step.

### Step 5 — Create DataSync FSx OpenZFS Location

```bash
aws datasync create-location-fsx-open-zfs \
  --fsx-filesystem-arn arn:aws:fsx:us-east-1:123456789012:file-system/fs-0abc1234def56789 \
  --security-group-arns arn:aws:ec2:us-east-1:123456789012:security-group/sg-0abc123456def7890 \
  --protocol '{"NFS": {"MountOptions": {"Version": "AUTOMATIC"}}}'
```

> 📌 **Remember:** Copy the `LocationArn` from the output — you need it in the next step.

### Step 6 — Create DataSync Task

```bash
aws datasync create-task \
  --name s3-to-fsx-openzfs-task \
  --source-location-arn arn:aws:datasync:us-east-1:123456789012:location/loc-src \
  --destination-location-arn arn:aws:datasync:us-east-1:123456789012:location/loc-dst \
  --options '{
    "OverwriteMode": "ALWAYS",
    "TransferMode": "CHANGED",
    "PreserveDeletedFiles": "REMOVE",
    "VerifyMode": "ONLY_FILES_TRANSFERRED",
    "LogLevel": "TRANSFER"
  }'
```

> 📌 **Remember:** Copy the `TaskArn` from the output — you need it for the EventBridge step below.

### Step 7 — Create IAM Role for EventBridge

```bash
aws iam create-role \
  --role-name eventbridge-datasync-role \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": { "Service": "events.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }]
  }'

aws iam put-role-policy \
  --role-name eventbridge-datasync-role \
  --policy-name trigger-datasync \
  --policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Action": "datasync:StartTaskExecution",
      "Resource": "arn:aws:datasync:us-east-1:123456789012:task/task-abc123"
    }]
  }'
```

### Step 8 — Create EventBridge Rule and Target

```bash
aws events put-rule \
  --name s3-upload-trigger-datasync \
  --event-pattern '{
    "source": ["aws.s3"],
    "detail-type": ["Object Created"],
    "detail": {
      "bucket": { "name": ["mycompany-data-bucket"] },
      "object": { "key": [{"prefix": "uploads/incoming/"}] }
    }
  }' \
  --state ENABLED

aws events put-targets \
  --rule s3-upload-trigger-datasync \
  --targets '[{
    "Id": "DataSyncTarget",
    "Arn": "arn:aws:datasync:us-east-1:123456789012:task/task-abc123",
    "RoleArn": "arn:aws:iam::123456789012:role/eventbridge-datasync-role"
  }]'
```

---

## Command Reference

| Command | What It Does |
|---|---|
| `terraform init` | Downloads providers and sets up Terraform backend |
| `terraform plan` | Shows what will be created or changed — dry run only |
| `terraform apply` | Creates all AWS resources defined in your .tf files |
| `terraform destroy` | Deletes everything Terraform created |
| `aws s3 cp file.txt s3://bucket/prefix/` | Upload a single file to S3 to test the trigger |
| `aws datasync list-tasks` | Lists all DataSync tasks in your account |
| `aws datasync list-task-executions --task-arn <arn>` | Shows all past executions of a task |
| `aws datasync describe-task-execution --task-execution-arn <arn>` | Shows status and stats of a single execution |
| `aws events list-rules` | Lists all EventBridge rules |
| `aws events list-targets-by-rule --rule <name>` | Shows what a rule triggers |
| `aws s3api get-bucket-notification-configuration --bucket <name>` | Confirms EventBridge is enabled on S3 |

---

## Common Mistakes

* **EventBridge not enabled on S3** — You create the EventBridge rule but forget to turn on EventBridge notifications on the S3 bucket itself. Fix: go to S3 bucket → Properties → Amazon EventBridge → Enable.

* **Wrong prefix format in EventBridge rule** — Using `uploads/incoming` instead of `uploads/incoming/` (missing trailing slash). Fix: always include the trailing slash so the prefix matches correctly.

* **DataSync IAM role missing permissions** — DataSync cannot read from S3 if the role does not have `s3:GetObject` and `s3:ListBucket`. Fix: check the role policy in IAM console and ensure both permissions are present.

* **FSx and S3 in different regions** — DataSync transfers between regions incur extra charges and higher latency. Fix: always keep S3 bucket and FSx file system in the same AWS region.

* **Security group blocking NFS** — DataSync cannot reach FSx if port 2049 (NFS) is not open in the security group. Fix: add an inbound rule for TCP and UDP port 2049 from your VPC CIDR range.

* **Terraform apply fails on FSx creation** — FSx requires the subnet to be in the same Availability Zone as the deployment. Fix: double check that `fsx_subnet_id` is in the correct AZ for your region.

---

## Hands-on Lab - End to End Test

Follow these steps after setup to confirm everything is working.

1. Upload a test file to the S3 incoming path:

```bash
echo "hello from s3" > testfile.txt
aws s3 cp testfile.txt s3://mycompany-data-bucket/uploads/incoming/testfile.txt
```

2. Go to **EventBridge Console** → **Rules** → click `s3-upload-trigger-datasync` → check the **Monitoring** tab. You should see an invocation within a few seconds.

3. Go to **DataSync Console** → **Tasks** → click your task → click the **History** tab. You should see a new task execution in **Queued** or **Running** status.

4. Wait for the task execution to show **Success** status (usually 1-3 minutes for a small file).

5. SSH into an EC2 instance in the same VPC and verify the file landed on FSx:

```bash
sudo mount -t nfs fs-0abc1234def56789.fsx.us-east-1.amazonaws.com:/fsx /mnt/fsx

ls /mnt/fsx/incoming/

cat /mnt/fsx/incoming/testfile.txt
```

**Expected Result:** You should see `testfile.txt` in `/mnt/fsx/incoming/` and the content should read `hello from s3`.

> 💡 **Tip:** If the file does not appear, check the DataSync task execution logs in CloudWatch under the log group `/aws/datasync`. The logs will show exactly what went wrong.

> ⚠️ **Security:** Never use overly broad IAM policies like `s3:*` or `*`. Always scope permissions to the exact bucket and prefix your DataSync role needs to access.

---

## Cost Summary

| Service | What You Pay For | Estimated Cost |
|---|---|---|
| AWS DataSync | $0.0125 per GB transferred | 1 TB = $12.50 |
| Amazon S3 | $0.023 per GB per month storage | 1 TB = $23/month |
| Amazon EventBridge | $1.00 per million events | First million free |
| FSx for OpenZFS | $0.09 per GB per month SSD storage | 64 GiB = $5.76/month |
| FSx Throughput | $0.13 per MB/s per month | 64 MB/s = $8.32/month |
| Data Transfer | Free if S3 and FSx are in same region | $0 |

> 💡 **Tip:** DataSync only charges when it actively transfers data. Creating tasks, locations, and EventBridge rules costs nothing. The biggest ongoing cost is FSx storage — right-size it to your actual needs.

---

