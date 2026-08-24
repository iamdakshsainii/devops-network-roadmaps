---
title: "IAM - Identity and Access Management for Cloud Engineers"
slug: "iam-cloud-engineering"
tags: "IAM,AWS,SECURITY,CLOUD,PERMISSIONS"
description: "Master AWS IAM - users, groups, roles, policies, and the principle of least privilege to secure every cloud resource you deploy."
primaryKeyword: "aws iam cloud engineers"
---

## Understanding Why IAM Exists

A startup's AWS account was compromised because a developer committed access keys to a public GitHub repository. Within four hours, attackers spun up hundreds of GPU instances in six regions for crypto mining. The AWS bill hit $50,000 before anyone noticed. The root cause was not the committed key - it was that the key had `AdministratorAccess` policy attached. One key, unlimited damage.

**IAM (Identity and Access Management)** is AWS's answer to the question: who can do what, to which resources, under what conditions? Every API call to AWS - whether from the console, CLI, or your application code - goes through IAM. IAM either approves or denies the call before anything happens.

### The IAM principle: deny by default

IAM starts from a position of zero trust. By default, no identity (user, role, or service) has permission to do anything in AWS. You explicitly grant permissions. You cannot grant more than what you have. This is called the **principle of least privilege** - give exactly the permissions needed, nothing more.

    New IAM User created:
      Can access the AWS console? NO (no login configured)
      Can list S3 buckets? NO (no policy attached)
      Can launch EC2 instances? NO (no policy attached)
      Can do ANYTHING? NO
    
    After attaching a policy with s3:ListBucket:
      Can list S3 buckets? YES (explicitly granted)
      Can delete S3 buckets? NO (not granted)
      Can do anything else? NO

> 📌 **Remember:** In IAM, silence means deny. If there is no explicit Allow for an action, it is denied. The only exception is if there is an explicit Deny - an explicit Deny can never be overridden by any Allow.

---

## Managing IAM Users and Groups

Your team of three cloud engineers should not each have root account access. Root access cannot be restricted - it can do everything including deleting the account. IAM Users are the correct model for people who need AWS access.

**IAM Users** are identities for humans (or applications) that need long-term credentials. Each user gets a username + password (for console access) and optionally access keys (for CLI/API access).

**IAM Groups** are collections of users. You attach policies to groups, not individual users. When a new engineer joins, you add them to the right groups and they get the right permissions automatically.

### Creating users and groups with AWS CLI

```bash
## Create a group for cloud engineers
aws iam create-group --group-name CloudEngineers

## Attach a managed policy to the group
aws iam attach-group-policy \
    --group-name CloudEngineers \
    --policy-arn arn:aws:iam::aws:policy/PowerUserAccess

## Create a new IAM user
aws iam create-user --user-name daksh.saini

## Add user to the group
aws iam add-user-to-group \
    --user-name daksh.saini \
    --group-name CloudEngineers

## Create console login profile (sets initial password)
aws iam create-login-profile \
    --user-name daksh.saini \
    --password "TempPass@2026!" \
    --password-reset-required  ## forces password change on first login

## Create access keys for CLI use (store the output securely - shown only once)
aws iam create-access-key --user-name daksh.saini
```

> ⚠️ **Security:** Access keys are long-term credentials that never expire on their own. If leaked, they provide API access until manually deactivated. Prefer IAM Roles over long-term access keys whenever possible. For human users, use temporary credentials via IAM Identity Center (SSO). For applications on EC2, use instance roles.

### Enforcing MFA on IAM users

```bash
## List virtual MFA devices (unassigned)
aws iam list-virtual-mfa-devices --assignment-status Unassigned

## Create a virtual MFA device for a user
aws iam create-virtual-mfa-device \
    --virtual-mfa-device-name daksh.saini-mfa \
    --outfile /tmp/mfa-qr.png \
    --bootstrap-method QRCodePNG

## Scan /tmp/mfa-qr.png with Google Authenticator, then enable with two codes
aws iam enable-mfa-device \
    --user-name daksh.saini \
    --serial-number arn:aws:iam::123456789012:mfa/daksh.saini-mfa \
    --authentication-code1 123456 \
    --authentication-code2 234567
```

> 📌 **Remember:** The root account must always have MFA enabled. Create an IAM user for daily work immediately after creating an AWS account. The root account should only be used for billing and account-level operations that cannot be done any other way.

---

## Reading and Writing IAM Policies

Every permission in IAM is defined as a **policy** - a JSON document that specifies what actions are allowed or denied on which resources. Reading policies fluently is a core skill. Writing them precisely is what separates engineers who secure their systems from those who leave backdoors open.

### IAM policy structure

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::razorpay-uploads/*",
      "Condition": {
        "StringEquals": {
          "s3:prefix": "invoices/"
        }
      }
    },
    {
      "Effect": "Deny",
      "Action": "s3:DeleteObject",
      "Resource": "*"
    }
  ]
}
```

> **Note:** The `Version` must be `"2012-10-17"` - this is not a date you update. It specifies the IAM policy language version. Using an older version or omitting it disables policy variables like `${aws:username}`.

### The five elements of an IAM statement

* `Effect` - either `"Allow"` or `"Deny"`. Deny always wins.
* `Action` - the API action. Wildcards work: `"s3:*"` means all S3 actions. `"s3:Get*"` means all Get actions.
* `Resource` - the ARN of the resource this applies to. `"*"` means all resources.
* `Principal` - who this policy applies to (used in resource-based policies like S3 bucket policies, not identity policies).
* `Condition` - optional constraints. Common: IP range, MFA required, time-of-day, specific tags.

### Managed policies vs inline policies

| Type | :--- | Stored | Reusable | Best for |
|:---|:---|:---|:---|:---|
| AWS Managed | In AWS account | Yes | Standard permissions |
| Customer Managed | In your account | Yes | Custom policies you maintain |
| Inline | Embedded in user/role | No | One-off permissions |

> 🔴 **Common Mistake:** Using `"Resource": "*"` and `"Action": "*"` together is equivalent to `AdministratorAccess`. Engineers sometimes do this during debugging and forget to tighten it before going to production. Always scope both Action and Resource to the minimum needed.

### Common useful policies to know

```json
## Read-only access to a specific S3 bucket and its contents:
{
  "Effect": "Allow",
  "Action": ["s3:GetObject", "s3:ListBucket"],
  "Resource": [
    "arn:aws:s3:::prod-mumbai-data",
    "arn:aws:s3:::prod-mumbai-data/*"
  ]
}
```

> **Note:** S3 requires two separate resource ARNs for bucket access - `arn:aws:s3:::bucketname` grants `ListBucket` (bucket-level), and `arn:aws:s3:::bucketname/*` grants `GetObject`/`PutObject` (object-level). Forgetting one of the two causes confusing permission errors.

```bash
## Simulate whether an identity has a specific permission (IAM Policy Simulator via CLI)
aws iam simulate-principal-policy \
    --policy-source-arn arn:aws:iam::123456789012:user/daksh.saini \
    --action-names s3:DeleteObject \
    --resource-arns "arn:aws:s3:::prod-mumbai-data/invoices/inv-001.pdf"
```

---

## IAM Roles - How AWS Services Get Permissions

Your EC2 instance needs to read from S3 and write to DynamoDB. You could create an IAM user, generate access keys, and embed them in the app. But what happens when the key expires? When you rotate it? When the instance is replaced? IAM Roles solve all of this.

**IAM Roles** are identities without long-term credentials. Instead of a username/password or access key, a role is assumed temporarily. When an EC2 instance has a role attached, the AWS SDK automatically fetches temporary credentials (valid for 1 hour) from the instance metadata endpoint and rotates them automatically.

    EC2 instance boots
          |
          v
    AWS assigns temporary credentials from the attached IAM Role
          |
          v
    App uses boto3/SDK - no credentials configured in code
          |
          v
    SDK reads credentials from http://169.254.169.254/latest/meta-data/iam/security-credentials/<role-name>
          |
          v
    AWS API call succeeds with the role's permissions

### Creating and attaching an EC2 instance role

```bash
## Step 1: Create a trust policy (who can assume this role)
cat > ec2-trust-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF

## Step 2: Create the role with the trust policy
aws iam create-role \
    --role-name AppServerRole \
    --assume-role-policy-document file://ec2-trust-policy.json

## Step 3: Attach permissions policy to the role
aws iam attach-role-policy \
    --role-name AppServerRole \
    --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

## Step 4: Create an instance profile (required to attach roles to EC2)
aws iam create-instance-profile --instance-profile-name AppServerProfile
aws iam add-role-to-instance-profile \
    --instance-profile-name AppServerProfile \
    --role-name AppServerRole

## Step 5: Attach the profile to an EC2 instance
aws ec2 associate-iam-instance-profile \
    --instance-id i-0abc123def456 \
    --iam-instance-profile Name=AppServerProfile \
    --region ap-south-1
```

### Verify credentials from inside the instance

```bash
## Check which role credentials are active on the instance
curl -s http://169.254.169.254/latest/meta-data/iam/info
## Returns the role name and expiration time of current credentials

## See the actual temporary credentials
curl -s http://169.254.169.254/latest/meta-data/iam/security-credentials/AppServerRole

## Test that the permissions work
aws s3 ls s3://prod-mumbai-data/ --region ap-south-1
```

> ⚠️ **Security:** Never put AWS access keys in application code, environment variables in EC2, or any source control. If a role is attached to the instance, `boto3` and every AWS SDK finds the credentials automatically - no configuration needed. Any access key in code is a security incident waiting to happen.

### Lambda execution roles

Lambda functions also use IAM Roles. Every Lambda function has an **execution role** that defines what AWS services it can call:

```bash
## Create a role for a Lambda that reads from SQS and writes to DynamoDB
cat > lambda-trust.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Service": "lambda.amazonaws.com"},
    "Action": "sts:AssumeRole"
  }]
}
EOF

aws iam create-role \
    --role-name OrderProcessorLambdaRole \
    --assume-role-policy-document file://lambda-trust.json

## Attach managed policies
aws iam attach-role-policy \
    --role-name OrderProcessorLambdaRole \
    --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaSQSQueueExecutionRole

aws iam attach-role-policy \
    --role-name OrderProcessorLambdaRole \
    --policy-arn arn:aws:iam::aws:policy/AmazonDynamoDBFullAccess
```

---

## Implementing Least Privilege in Practice

Theory says "use least privilege." Practice means reducing a wildcard policy to the exact set of API actions your application actually calls. The IAM Access Analyzer and CloudTrail make this possible without guessing.

### Using CloudTrail to discover what your app actually calls

```bash
## Look at the last 24 hours of API calls from a specific role
aws cloudtrail lookup-events \
    --region ap-south-1 \
    --lookup-attributes AttributeKey=Username,AttributeValue=AppServerRole \
    --start-time 2026-08-12T00:00:00 \
    --end-time 2026-08-13T00:00:00 \
    --query 'Events[*].{Time:EventTime,Action:EventName,Resource:Resources[0].ResourceName}' \
    --output table
```

### IAM Access Analyzer - detect overly permissive policies

**IAM Access Analyzer** scans your IAM policies and resource-based policies to find any that grant access to external principals (accounts, public, or organizations outside your own).

```bash
## Create an Access Analyzer for your account (one-time setup)
aws accessanalyzer create-analyzer \
    --analyzer-name account-analyzer \
    --type ACCOUNT \
    --region ap-south-1

## List findings (external access to your resources)
aws accessanalyzer list-findings \
    --analyzer-name account-analyzer \
    --region ap-south-1

## Generate a least-privilege policy from CloudTrail history (60-90 days)
aws accessanalyzer start-policy-generation \
    --policy-generation-details '{"principalArn": "arn:aws:iam::123456789012:role/AppServerRole"}' \
    --cloud-trail-details '{
        "accessRole": "arn:aws:iam::123456789012:role/AccessAnalyzerServiceRole",
        "trailArn": "arn:aws:cloudtrail:ap-south-1:123456789012:trail/management-trail",
        "startTime": "2026-06-01T00:00:00Z",
        "endTime": "2026-08-13T00:00:00Z"
    }'
```

> 💡 **Tip:** Use `aws iam generate-service-last-accessed-details` for users and roles to see which services were actually accessed (and when). Services never accessed in 90 days should have their permissions removed. This is the simplest form of automated least-privilege enforcement.

---

## Hands-on Lab - Secure a Multi-Tier App with IAM Roles

Work through these steps to replace hard-coded credentials with IAM roles in a simulated two-tier app (web server + S3 storage).

1. Create an S3 bucket for app data:
```bash
aws s3 mb s3://cloud-lab-app-$(date +%s) --region ap-south-1
## Save the bucket name shown in output
BUCKET_NAME="cloud-lab-app-XXXXXXXX"
```

2. Upload a test file:
```bash
echo '{"status": "healthy", "version": "1.0.0"}' > health.json
aws s3 cp health.json s3://${BUCKET_NAME}/health.json
```

3. Create an IAM role for EC2 with S3 read access:
```bash
cat > ec2-trust.json << 'EOF'
{"Version": "2012-10-17", "Statement": [{"Effect": "Allow", "Principal": {"Service": "ec2.amazonaws.com"}, "Action": "sts:AssumeRole"}]}
EOF

aws iam create-role --role-name LabAppRole --assume-role-policy-document file://ec2-trust.json

## Create a scoped policy (read only from our specific bucket)
cat > lab-s3-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:GetObject", "s3:ListBucket"],
    "Resource": ["arn:aws:s3:::${BUCKET_NAME}", "arn:aws:s3:::${BUCKET_NAME}/*"]
  }]
}
EOF

aws iam put-role-policy --role-name LabAppRole --policy-name LabS3Access --policy-document file://lab-s3-policy.json

aws iam create-instance-profile --instance-profile-name LabAppProfile
aws iam add-role-to-instance-profile --instance-profile-name LabAppProfile --role-name LabAppRole
```

4. Attach the instance profile to your EC2 instance:
```bash
aws ec2 associate-iam-instance-profile \
    --instance-id <your-instance-id> \
    --iam-instance-profile Name=LabAppProfile \
    --region ap-south-1
```

5. SSH into the EC2 instance and verify credentials work without any key configuration:
```bash
ssh prod-app

## On the EC2 instance - no aws configure needed!
aws s3 ls s3://${BUCKET_NAME}/
## Expected: 2026-08-13 10:00:00        42 health.json

aws s3 cp s3://${BUCKET_NAME}/health.json -
## Expected: {"status": "healthy", "version": "1.0.0"}

## Confirm this fails (write not allowed)
aws s3 cp /etc/hostname s3://${BUCKET_NAME}/hostname
## Expected: An error occurred (AccessDenied) - correct!
```

**Expected result:** The EC2 instance can read from S3 without any configured credentials. Write operations are denied because the policy only allows `GetObject` and `ListBucket`.

---

## Quick Reference and Common Mistakes

| Concept | :--- | Key fact |
|:---|:---|:---|
| Users | Long-term credentials for humans | Use Groups, not individual policies |
| Groups | Collection of users | Attach policies to groups |
| Roles | Temporary credentials for services | No access keys - auto-rotated |
| Managed Policies | Standalone, reusable | AWS-managed or customer-managed |
| Trust Policy | Who can assume a role | Required on every role |
| Explicit Deny | Cannot be overridden | Beats any Allow |

**Attaching `AdministratorAccess` to everything.** It is the fastest way to get something working and the most dangerous habit to form. Instead, start with no permissions, attempt the operation, read the exact error message (it tells you the exact action and resource it needs), and add only that.

**Using root account for daily work.** Root cannot be restricted - it can modify billing, close the account, and override IAM. Create an IAM admin user on day one and never log in as root again except for tasks explicitly requiring it (changing account details, enabling IAM).

**Forgetting the instance profile layer.** Roles cannot be attached directly to EC2 instances. You need to create an instance profile, add the role to it, and attach the profile. Forgetting the instance profile causes a confusing error when the role exists but the EC2 instance cannot use it.

**Hardcoding access keys in application code.** Keys committed to code are leaked, even in private repos with restricted access. Use instance roles for EC2, Lambda execution roles for Lambda, and IAM Identity Center for human users. Keys in code are always wrong.

**Not enabling CloudTrail.** Without CloudTrail, you have no audit log of who did what. When a resource is deleted or a security event occurs, you cannot investigate. Enable CloudTrail in all regions (the multi-region option) on day one of any AWS account.

**Giving S3 permissions without specifying both the bucket and object ARNs.** `s3:ListBucket` applies to the bucket ARN. `s3:GetObject` applies to the object ARN (bucket/\*). Missing either one produces confusing access denied errors that appear inconsistent.

