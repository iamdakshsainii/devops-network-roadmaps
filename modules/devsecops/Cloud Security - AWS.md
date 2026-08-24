---
title: "Cloud Security - AWS"
slug: "cloud-security-aws"
tags: "AWS,IAM,GUARDDUTY,SECURITY-HUB,CLOUDTRAIL,KMS,S3-SECURITY,VPC,SCPs,SECRETS-MANAGER,DEVSECOPS,AWS-CLOUD-ENGINEERING"
description: "Learn how to secure AWS environments end to end - covering IAM least privilege, S3 public access blocking, CloudTrail audit logging, GuardDuty threat detection, Security Hub compliance, KMS encryption, Secrets Manager, VPC security groups, SCPs with AWS Organizations, and AWS Config compliance monitoring."
primaryKeyword: "AWS security best practices IAM GuardDuty CloudTrail Security Hub"
---

## The AWS Shared Responsibility Model

Before configuring any AWS security control, you need to understand where AWS's responsibility ends and yours begins.

AWS secures the infrastructure that runs all AWS services — the physical data centers, hardware, networking, and hypervisors. You are responsible for securing everything you put on that infrastructure.

```
AWS is responsible for:              You are responsible for:
├── Physical data centers            ├── Your IAM users, roles, and policies
├── Network hardware                 ├── Your application code
├── Hypervisors                      ├── Your data (encryption, access control)
├── Managed service infrastructure   ├── Your OS and network configuration
└── Global network backbone          ├── Your security group rules
                                     ├── Monitoring and threat detection
                                     └── Compliance with regulations
```

Most AWS security incidents are not caused by AWS infrastructure failures. They are caused by misconfigured IAM policies, exposed access keys, public S3 buckets, or missing encryption. All of these are within the customer's responsibility zone.

This module covers the controls that address the most common real-world AWS security failures.

---

## IAM Security — Least Privilege

IAM is the foundation of AWS security. Every breach that starts with "someone got access to our AWS account" almost always traces back to an IAM problem — static credentials exposed, overly permissive roles, or the root user with no MFA.

### Never Use Root User Credentials

```
Root user rules:
1. Enable MFA on the root user immediately after creating the account
2. Create an admin IAM user for daily operations — never use root
3. Delete root access keys if they exist (root should only use console)
4. Monitor for root user usage in CloudTrail — it should almost never happen
5. For multi-account organizations, use IAM Identity Center instead of root in each account
```

```bash
# Check if root access keys exist (run as root initially to set up)
aws iam get-account-summary | grep AccountAccessKeysPresent
# Should return 0 — if not, delete root access keys immediately

# List and delete root access keys
aws iam list-access-keys --user-name root
aws iam delete-access-key --access-key-id AKIAIOSFODNN7EXAMPLE
```

### IAM Least Privilege — Grant Only What Is Needed

```json
// BAD — wildcard everything
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "*",
    "Resource": "*"
  }]
}

// BAD — full service access
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "s3:*",
    "Resource": "*"
  }]
}

// GOOD — specific actions, specific resource, with conditions
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "s3:GetObject",
      "s3:PutObject",
      "s3:DeleteObject"
    ],
    "Resource": [
      "arn:aws:s3:::my-app-bucket-prod",
      "arn:aws:s3:::my-app-bucket-prod/*"
    ],
    "Condition": {
      "StringEquals": {
        "aws:RequestedRegion": "us-east-1"
      }
    }
  }]
}
```

### Use IAM Roles for EC2, Lambda, and ECS — Never Static Keys on Instances

```bash
# BAD — static keys in application code or environment variables on EC2
export AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE
export AWS_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY

# GOOD — attach an IAM role to the EC2 instance
# The application automatically picks up temporary credentials from the instance metadata service
# No credentials to rotate, no credentials to leak

# Create a role for EC2
aws iam create-role \
  --role-name my-app-ec2-role \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"Service": "ec2.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }]
  }'

# Attach only the permissions the application needs
aws iam attach-role-policy \
  --role-name my-app-ec2-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

# Create an instance profile and attach the role
aws iam create-instance-profile --instance-profile-name my-app-profile
aws iam add-role-to-instance-profile \
  --instance-profile-name my-app-profile \
  --role-name my-app-ec2-role

# Launch EC2 with the instance profile
aws ec2 run-instances \
  --image-id ami-0123456789abcdef0 \
  --instance-type t3.micro \
  --iam-instance-profile Name=my-app-profile
```

### Rotate and Audit Access Keys

```bash
# List all IAM users and their access key ages
aws iam list-users --query 'Users[*].UserName' --output text | \
  tr '\t' '\n' | \
  while read user; do
    aws iam list-access-keys \
      --user-name "$user" \
      --query "AccessKeyMetadata[*].{User:\"$user\",KeyId:AccessKeyId,Created:CreateDate,Status:Status}" \
      --output table
  done

# Keys older than 90 days should be rotated or deleted
# Check last used date to identify unused keys:
aws iam get-access-key-last-used --access-key-id AKIAIOSFODNN7EXAMPLE
```

### Enable MFA for All IAM Users

```bash
# Create a policy that requires MFA for all actions except MFA management
# Apply this to all human IAM users
cat > require-mfa-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyWithoutMFA",
      "Effect": "Deny",
      "NotAction": [
        "iam:CreateVirtualMFADevice",
        "iam:EnableMFADevice",
        "iam:GetUser",
        "iam:ListMFADevices",
        "iam:ListVirtualMFADevices",
        "sts:GetSessionToken"
      ],
      "Resource": "*",
      "Condition": {
        "BoolIfExists": {
          "aws:MultiFactorAuthPresent": "false"
        }
      }
    }
  ]
}
EOF
aws iam create-policy --policy-name RequireMFA --policy-document file://require-mfa-policy.json
```

---

## AWS Identity Center — Federation and SSO

IAM users with long-lived access keys are the old way. Modern AWS security uses AWS IAM Identity Center (formerly AWS SSO) to provide federated, short-lived credentials to all users — no static keys, no manual rotation, no shared passwords.

```
Traditional model:
  Developer → IAM user → Long-lived access key → AWS

Modern model:
  Developer → Corporate IdP (Okta, Entra ID) → IAM Identity Center → Temporary credentials → AWS
  Credentials expire after 1–8 hours. No keys to rotate. No keys to leak.
```

### Setting Up IAM Identity Center

```bash
# Enable IAM Identity Center (requires AWS Organizations)
# Done in the console: AWS Organizations → Enable IAM Identity Center
# Or via CloudFormation/CDK — not directly available via CLI for initial setup

# After enabling, create a permission set (equivalent of an IAM role)
aws sso-admin create-permission-set   --instance-arn arn:aws:sso:::instance/ssoins-abc123   --name "DeveloperReadOnly"   --description "Read-only access for developers"   --session-duration "PT4H"  # Credentials expire after 4 hours

# Attach a managed policy to the permission set
aws sso-admin attach-managed-policy-to-permission-set   --instance-arn arn:aws:sso:::instance/ssoins-abc123   --permission-set-arn arn:aws:sso:::permissionSet/ssoins-abc123/ps-abc123   --managed-policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess

# Assign the permission set to a user for a specific account
aws sso-admin create-account-assignment   --instance-arn arn:aws:sso:::instance/ssoins-abc123   --target-id 123456789012   --target-type AWS_ACCOUNT   --permission-set-arn arn:aws:sso:::permissionSet/ssoins-abc123/ps-abc123   --principal-type USER   --principal-id user-id-from-identity-store
```

### Developer Workflow with Identity Center

```bash
# Developer logs in via browser (SSO portal or CLI)
aws sso login --profile dev-readonly

# Or configure the AWS CLI to use SSO
cat >> ~/.aws/config << 'EOF'
[profile dev-readonly]
sso_start_url = https://mycompany.awsapps.com/start
sso_region = us-east-1
sso_account_id = 123456789012
sso_role_name = DeveloperReadOnly
region = us-east-1
EOF

# Authenticate — opens browser for IdP login
aws sso login --profile dev-readonly

# Use profile normally — temporary credentials are fetched automatically
aws s3 ls --profile dev-readonly
```

### Why Identity Center Beats IAM Users

```
IAM Users                           IAM Identity Center
────────────────────────────────────────────────────────
Static access keys (never expire)   Temporary tokens (1-8h)
Manual rotation required            Automatic expiry
One set of credentials per service  One login, multiple accounts
Hard to audit "who did what"        Full audit trail via CloudTrail
No federation without extra setup   Connects to Okta/Entra ID/Google
```

For new AWS environments, start with Identity Center from day one. For existing environments, migrate IAM users to Identity Center over time — it is the direction AWS is pushing and where enterprise security auditors focus their questions.

---

## IAM Access Analyzer — Detect Over-Permissive Access

IAM Access Analyzer continuously monitors your account and reports when resources are accessible from outside your account or from the public internet — before an incident exposes them.

```bash
# Enable IAM Access Analyzer (one per region)
aws accessanalyzer create-analyzer   --analyzer-name my-account-analyzer   --type ACCOUNT    # Monitors resources accessible outside this account

# For AWS Organizations: use ORGANIZATION type to cover all member accounts
aws accessanalyzer create-analyzer   --analyzer-name org-analyzer   --type ORGANIZATION   --region us-east-1   # Only needs to run in one region for org-wide coverage

# List all active findings (public or cross-account access)
aws accessanalyzer list-findings   --analyzer-arn arn:aws:access-analyzer:us-east-1:123456789012:analyzer/my-account-analyzer   --filter '{"status":{"eq":["ACTIVE"]}}'   --query 'findings[*].{Resource:resource,Type:resourceType,Status:status}'   --output table

# Validate an IAM policy for security issues BEFORE attaching it
aws accessanalyzer validate-policy   --policy-type IDENTITY_POLICY   --policy-document file://my-policy.json   --query 'findings[*].{Issue:issueCode,Type:findingType,Detail:learnMoreLink}'   --output table
```

Access Analyzer is free for the basic account analyzer. It catches things that are easy to miss:

```
Common findings:
- S3 bucket policy grants access to "Principal": "*" (public)
- KMS key policy allows cross-account decryption
- IAM role trust policy allows assume-role from an external account
- SQS queue policy allows public sends
- Lambda function has a resource-based policy allowing public invocation
```

The validate-policy feature is particularly valuable in CI/CD — run it on every new IAM policy before it is attached, the same way you run Checkov on Terraform:

```bash
# In CI: validate all IAM policies in the policies/ directory
for policy_file in policies/*.json; do
  echo "Validating $policy_file..."
  aws accessanalyzer validate-policy     --policy-type IDENTITY_POLICY     --policy-document "file://$policy_file"     --query 'findings[?findingType==`ERROR` || findingType==`SECURITY_WARNING`]'     --output json |     python3 -c "import sys,json; findings=json.load(sys.stdin); sys.exit(1) if findings else None"
done
```

---

## S3 Security — Block Public Access

Publicly accessible S3 buckets remain one of the most common causes of data breaches. Block public access at the account level as a foundational control:

```bash
# Block public access for ALL buckets in the account (account-level setting)
aws s3control put-public-access-block \
  --account-id 123456789012 \
  --public-access-block-configuration \
  "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"

# Verify the account-level setting
aws s3control get-public-access-block --account-id 123456789012
```

Apply per-bucket as well (defense in depth):

```bash
# Block public access on individual buckets
for bucket in $(aws s3api list-buckets --query 'Buckets[*].Name' --output text); do
  echo "Blocking public access for $bucket..."
  aws s3api put-public-access-block \
    --bucket "$bucket" \
    --public-access-block-configuration \
    "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
done

# Enable versioning and encryption on all buckets
for bucket in $(aws s3api list-buckets --query 'Buckets[*].Name' --output text); do
  # Enable versioning
  aws s3api put-bucket-versioning \
    --bucket "$bucket" \
    --versioning-configuration Status=Enabled

  # Enable encryption
  aws s3api put-bucket-encryption \
    --bucket "$bucket" \
    --server-side-encryption-configuration \
    '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"},"BucketKeyEnabled":true}]}'
done
```

### Enforce HTTPS-Only Access

```json
// Bucket policy that denies all non-HTTPS requests
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyNonHTTPS",
    "Effect": "Deny",
    "Principal": "*",
    "Action": "s3:*",
    "Resource": [
      "arn:aws:s3:::my-bucket",
      "arn:aws:s3:::my-bucket/*"
    ],
    "Condition": {
      "Bool": {
        "aws:SecureTransport": "false"
      }
    }
  }]
}
```

---

## CloudTrail — Audit Every API Call

CloudTrail records every API call made in your account. Without it, you have no forensic trail when an incident occurs. Enable it in all regions:

```bash
# Create a multi-region trail (covers all regions including future ones)
aws cloudtrail create-trail \
  --name org-security-trail \
  --s3-bucket-name my-cloudtrail-logs-bucket \
  --is-multi-region-trail \
  --enable-log-file-validation \
  --kms-key-id arn:aws:kms:us-east-1:123456789012:key/abc-123

# Start logging
aws cloudtrail start-logging --name org-security-trail

# Verify the trail is active
aws cloudtrail get-trail-status --name org-security-trail
```

```bash
# Also enable CloudTrail data events for S3 and Lambda
# (Management events are logged by default; data events need explicit configuration)
aws cloudtrail put-event-selectors \
  --trail-name org-security-trail \
  --event-selectors '[
    {
      "ReadWriteType": "All",
      "IncludeManagementEvents": true,
      "DataResources": [
        {
          "Type": "AWS::S3::Object",
          "Values": ["arn:aws:s3:::"]
        },
        {
          "Type": "AWS::Lambda::Function",
          "Values": ["arn:aws:lambda"]
        }
      ]
    }
  ]'
```

### Query CloudTrail with Athena

```sql
-- Find all console sign-ins to the root account
SELECT eventTime, userIdentity.type, sourceIPAddress, userAgent
FROM cloudtrail_logs
WHERE eventName = 'ConsoleLogin'
  AND userIdentity.type = 'Root'
  AND eventTime > '2026-01-01'
ORDER BY eventTime DESC;

-- Find all IAM changes in the last 30 days
SELECT eventTime, userIdentity.arn, eventName, requestParameters
FROM cloudtrail_logs
WHERE eventSource = 'iam.amazonaws.com'
  AND eventTime > date_add('day', -30, current_date)
ORDER BY eventTime DESC;

-- Find all S3 bucket policy changes
SELECT eventTime, userIdentity.arn, requestParameters
FROM cloudtrail_logs
WHERE eventSource = 's3.amazonaws.com'
  AND eventName IN ('PutBucketPolicy', 'DeleteBucketPolicy', 'PutBucketAcl')
ORDER BY eventTime DESC;
```

---

## GuardDuty — Automated Threat Detection

GuardDuty uses machine learning and threat intelligence to detect threats in CloudTrail, VPC Flow Logs, and DNS logs. Enable it in every region:

```bash
# Enable GuardDuty in the current region
DETECTOR_ID=$(aws guardduty create-detector \
  --enable \
  --finding-publishing-frequency FIFTEEN_MINUTES \
  --query 'DetectorId' \
  --output text)

echo "Detector ID: $DETECTOR_ID"

# Enable all protection plans
aws guardduty update-detector \
  --detector-id "$DETECTOR_ID" \
  --data-sources S3Logs={Enable=true} \
  --features '[
    {"Name":"EKS_AUDIT_LOGS","Status":"ENABLED"},
    {"Name":"EBS_MALWARE_PROTECTION","Status":"ENABLED"},
    {"Name":"RDS_LOGIN_EVENTS","Status":"ENABLED"},
    {"Name":"LAMBDA_NETWORK_LOGS","Status":"ENABLED"}
  ]'

# Enable GuardDuty in ALL regions
for region in $(aws ec2 describe-regions --query 'Regions[*].RegionName' --output text); do
  echo "Enabling GuardDuty in $region..."
  aws guardduty create-detector \
    --enable \
    --region "$region" 2>/dev/null || echo "Already enabled in $region"
done
```

### Set Up Alerts for High-Severity Findings

```bash
# Create SNS topic for security alerts
TOPIC_ARN=$(aws sns create-topic \
  --name guardduty-high-severity-alerts \
  --query 'TopicArn' \
  --output text)

# Subscribe your security team email
aws sns subscribe \
  --topic-arn "$TOPIC_ARN" \
  --protocol email \
  --notification-endpoint security-team@company.com

# Create EventBridge rule for HIGH and CRITICAL findings (severity >= 7)
aws events put-rule \
  --name guardduty-high-severity \
  --event-pattern '{
    "source": ["aws.guardduty"],
    "detail-type": ["GuardDuty Finding"],
    "detail": {
      "severity": [{"numeric": [">=", 7]}]
    }
  }'

# Route alerts to SNS
aws events put-targets \
  --rule guardduty-high-severity \
  --targets "Id=1,Arn=$TOPIC_ARN"
```

### GuardDuty Finding Types You Must Know

```
High-priority findings to respond to immediately:

UnauthorizedAccess:IAMUser/MaliciousIPCaller
  → Your IAM credentials are being used from a known malicious IP
  → Action: Disable the access key immediately, review all recent activity

Backdoor:EC2/C&CActivity.B
  → An EC2 instance is communicating with known command-and-control IPs
  → Action: Isolate the instance, capture memory, investigate

CryptoCurrency:EC2/BitcoinTool.B
  → An EC2 instance is mining cryptocurrency
  → Action: Terminate instance, investigate how it was compromised

Policy:IAMUser/RootCredentialUsage
  → Someone used root user credentials
  → Action: Investigate what was done, verify it was authorized

Stealth:IAMUser/CloudTrailLoggingDisabled
  → Someone disabled CloudTrail logging
  → Action: Re-enable immediately, investigate who and why
```

---

## Amazon Inspector — Continuous Vulnerability Scanning

GuardDuty detects threats at runtime. Inspector identifies vulnerabilities before they are exploited — scanning EC2 instances, ECR container images, and Lambda functions for known CVEs continuously.

```bash
# Enable Amazon Inspector v2 across all resource types
aws inspector2 enable   --resource-types EC2,ECR,LAMBDA,LAMBDA_CODE

# Verify Inspector is active
aws inspector2 list-coverage   --filter-criteria '{"resourceType":[{"comparison":"EQUALS","value":"AWS_EC2_INSTANCE"}]}'   --query 'coveredResources[*].{Resource:resourceId,Status:scanStatus.statusCode}'   --output table

# Get high and critical findings
aws inspector2 list-findings   --filter-criteria '{
    "severity":[
      {"comparison":"EQUALS","value":"HIGH"},
      {"comparison":"EQUALS","value":"CRITICAL"}
    ]
  }'   --query 'findings[*].{
    Title:title,
    Severity:severity,
    Resource:resources[0].id,
    CVE:packageVulnerabilityDetails.vulnerabilityId,
    FixAvailable:fixAvailable
  }'   --output table

# Get findings for a specific ECR repository
aws inspector2 list-findings   --filter-criteria '{
    "ecrImageRepositoryName":[{"comparison":"EQUALS","value":"my-app"}]
  }'   --query 'findings[*].{CVE:packageVulnerabilityDetails.vulnerabilityId,Severity:severity,Fixed:packageVulnerabilityDetails.fixedInVersion}'   --output table
```

### Inspector + ECR Integration

When enabled for ECR, Inspector automatically scans every image pushed to your registry and shows findings alongside the image in the ECR console. Images are rescanned when new CVEs are published — so a container that was clean yesterday may show findings today if a new vulnerability is disclosed.

```bash
# Check the vulnerability summary for a specific ECR image
aws inspector2 list-findings   --filter-criteria '{
    "ecrImageTags":[{"comparison":"EQUALS","value":"latest"}],
    "ecrImageRepositoryName":[{"comparison":"EQUALS","value":"my-app"}]
  }'   --query 'findings | length(@)'

# Block deployment of images with CRITICAL findings using ECR lifecycle + Inspector
# In your CI/CD pipeline, check Inspector findings before deploying:
CRITICAL_COUNT=$(aws inspector2 list-findings   --filter-criteria '{
    "ecrImageDigest":[{"comparison":"EQUALS","value":"sha256:abc123..."}],
    "severity":[{"comparison":"EQUALS","value":"CRITICAL"}],
    "fixAvailable":[{"comparison":"EQUALS","value":"YES"}]
  }'   --query 'length(findings)'   --output text)

if [ "$CRITICAL_COUNT" -gt 0 ]; then
  echo "BLOCKED: $CRITICAL_COUNT critical fixable CVEs found"
  exit 1
fi
```

Inspector is complementary to Trivy/Grype scanning in CI. Trivy catches CVEs at build time; Inspector catches them continuously after deployment, including for CVEs disclosed after the image was built.

---

## Security Hub — Centralized Compliance Dashboard

Security Hub aggregates findings from GuardDuty, Macie, Inspector, and other services, and runs automated compliance checks against CIS Benchmarks, AWS Foundational Security Best Practices, and PCI DSS:

```bash
# Enable Security Hub
aws securityhub enable-security-hub \
  --enable-default-standards   # Enables AWS Foundational Security Best Practices and CIS

# Enable specific standards
aws securityhub batch-enable-standards \
  --standards-subscription-requests '[
    {"StandardsArn": "arn:aws:securityhub:us-east-1::standards/aws-foundational-security-best-practices/v/1.0.0"},
    {"StandardsArn": "arn:aws:securityhub:us-east-1::standards/cis-aws-foundations-benchmark/v/3.0.0"},
    {"StandardsArn": "arn:aws:securityhub:us-east-1::standards/pci-dss/v/3.2.1"   # use latest available version in your region}
  ]'

# Get your security score
aws securityhub get-findings \
  --filters '{"ComplianceStatus":[{"Value":"FAILED","Comparison":"EQUALS"}]}' \
  --query 'Findings[*].{Title:Title,Severity:Severity.Label,Resource:Resources[0].Id}' \
  --output table

# Get a count of failed controls by severity
aws securityhub get-insight-results \
  --insight-arn "arn:aws:securityhub:us-east-1:123456789012:insight/123456789012/custom/abc123"
```

### Key Security Hub Controls to Fix First

```
CRITICAL controls (fix immediately):

S3.2 - S3 buckets should prohibit public read access
IAM.1 - IAM policies should not allow full administrative privileges
CloudTrail.1 - CloudTrail should be enabled and configured with log file validation
GuardDuty.1 - GuardDuty should be enabled
EC2.6 - VPC flow logging should be enabled in all VPCs

HIGH controls (fix within 24 hours):

IAM.4 - IAM root user access key should not exist
IAM.5 - MFA should be enabled for all IAM users that have a console password
S3.3 - S3 buckets should prohibit public write access
RDS.3 - RDS DB instances should have encryption at rest enabled
EC2.3 - EBS default encryption should be enabled
```

---

## KMS and Secrets Manager — Encryption and Secrets

### Enable Default EBS Encryption

```bash
# Enable EBS encryption by default in each region
aws ec2 enable-ebs-encryption-by-default
# All new EBS volumes will now be encrypted using the default KMS key
# This catches developers who forget to specify encryption

# Verify
aws ec2 get-ebs-encryption-by-default
```

### Use Secrets Manager for Application Credentials

```bash
# Store a database password in Secrets Manager
aws secretsmanager create-secret \
  --name "prod/myapp/db-password" \
  --description "Production database password for myapp" \
  --secret-string '{"username":"admin","password":"my-secure-password"}' \
  --kms-key-id "arn:aws:kms:us-east-1:123456789012:key/abc-123"

# Enable automatic rotation (rotates every 30 days)
aws secretsmanager rotate-secret \
  --secret-id "prod/myapp/db-password" \
  --rotation-lambda-arn "arn:aws:lambda:us-east-1:123456789012:function:SecretsManagerRotation" \
  --rotation-rules AutomaticallyAfterDays=30
```

Retrieve from application code:

```python
import boto3
import json

def get_db_credentials():
    client = boto3.client('secretsmanager', region_name='us-east-1')
    response = client.get_secret_value(SecretId='prod/myapp/db-password')
    return json.loads(response['SecretString'])

# Never log or print the returned credentials
creds = get_db_credentials()
db_connection = connect(
    host="db.example.com",
    user=creds['username'],
    password=creds['password']
)
```

### When to Use Secrets Manager vs Parameter Store

```
AWS Secrets Manager:
✓ Database credentials, API keys, OAuth tokens
✓ Automatic rotation built in
✓ Cross-account access support
✓ Fine-grained access per secret
✗ Costs $0.40/secret/month

AWS Systems Manager Parameter Store (Standard):
✓ Configuration values (URLs, feature flags, non-secrets)
✓ Free for standard parameters (up to 10,000)
✓ Integrated with many AWS services
✗ No built-in rotation
✗ Encryption with KMS requires explicit setup

Rule: Use Secrets Manager for anything that could cause a breach if exposed.
      Use Parameter Store for non-sensitive configuration.
```

---

## VPC Security — Network Defense

```bash
# Enable VPC Flow Logs for all VPCs (essential for incident investigation)
for vpc_id in $(aws ec2 describe-vpcs --query 'Vpcs[*].VpcId' --output text); do
  echo "Enabling flow logs for $vpc_id..."
  aws ec2 create-flow-logs \
    --resource-type VPC \
    --resource-ids "$vpc_id" \
    --traffic-type ALL \
    --log-destination-type s3 \
    --log-destination "arn:aws:s3:::my-vpc-flow-logs-bucket"
done

# Security group best practices:
# 1. Never use 0.0.0.0/0 for SSH (port 22) or RDP (port 3389) ingress
# 2. Prefer Systems Manager Session Manager over SSH — no inbound port needed
# 3. Separate security groups by function (web tier, app tier, database tier)
# 4. Use security group IDs as sources instead of CIDR blocks where possible
```

### Use Systems Manager Session Manager Instead of SSH

Traditional SSH requires an inbound port 22 rule in your security group — an attack surface that attracts brute force attempts and credential attacks. Session Manager eliminates this entirely:

```bash
# Traditional SSH (avoid this)
# Requires: security group inbound rule port 22
# Requires: SSH key management
# Requires: bastion host or VPN
ssh -i my-key.pem ec2-user@10.0.1.100

# Session Manager (preferred)
# Requires: IAM permission + SSM Agent on instance
# No inbound ports. No SSH keys. Full CloudTrail audit trail.
aws ssm start-session --target i-0abc1234def5678

# Attach the required policy to your EC2 role
aws iam attach-role-policy   --role-name my-app-ec2-role   --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
```

The security group for EC2 instances behind Session Manager can have **zero inbound rules** — a significantly smaller attack surface. All access is authorized via IAM and logged to CloudTrail.

### Security Group Audit

```bash
# Find security groups allowing SSH from the internet
aws ec2 describe-security-groups \
  --filters "Name=ip-permission.from-port,Values=22" \
             "Name=ip-permission.cidr,Values=0.0.0.0/0" \
  --query 'SecurityGroups[*].{ID:GroupId,Name:GroupName,VPC:VpcId}' \
  --output table

# Find security groups allowing RDP from the internet
aws ec2 describe-security-groups \
  --filters "Name=ip-permission.from-port,Values=3389" \
             "Name=ip-permission.cidr,Values=0.0.0.0/0" \
  --query 'SecurityGroups[*].{ID:GroupId,Name:GroupName,VPC:VpcId}' \
  --output table

# Find all unrestricted egress rules
aws ec2 describe-security-groups \
  --filters "Name=ip-permission-egress.cidr,Values=0.0.0.0/0" \
  --query 'SecurityGroups[*].{ID:GroupId,Name:GroupName}' \
  --output table
```

---

## AWS Organizations and SCPs — Multi-Account Guardrails

For organizations with multiple AWS accounts, Service Control Policies (SCPs) set maximum permission boundaries that no IAM policy can override:

```json
// Prevent disabling CloudTrail across the organization
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyCloudTrailDisable",
    "Effect": "Deny",
    "Action": [
      "cloudtrail:StopLogging",
      "cloudtrail:DeleteTrail",
      "cloudtrail:UpdateTrail"
    ],
    "Resource": "*"
  }]
}
```

```json
// Deny root user usage in member accounts
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyRootUser",
    "Effect": "Deny",
    "Action": "*",
    "Resource": "*",
    "Condition": {
      "StringLike": {
        "aws:PrincipalArn": "arn:aws:iam::*:root"
      }
    }
  }]
}
```

```json
// Restrict to approved AWS regions only
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyNonApprovedRegions",
    "Effect": "Deny",
    "NotAction": [
      "iam:*",
      "sts:*",
      "organizations:*",
      "cloudfront:*",
      "route53:*"
    ],
    "Resource": "*",
    "Condition": {
      "StringNotEquals": {
        "aws:RequestedRegion": ["us-east-1", "ap-south-1"]
      }
    }
  }]
}
```

Apply SCPs via AWS CLI:

```bash
# Create an SCP
aws organizations create-policy \
  --name "DenyCloudTrailDisable" \
  --description "Prevent disabling CloudTrail" \
  --content file://deny-cloudtrail-disable.json \
  --type SERVICE_CONTROL_POLICY

# Attach to the root (applies to all accounts in the organization)
aws organizations attach-policy \
  --policy-id p-xxxxxxxx \
  --target-id r-xxxx   # Root ID
```

---

## AWS Config — Continuous Compliance Monitoring

While Security Hub checks against known standards, AWS Config tracks resource configuration changes over time and evaluates them against rules you define:

```bash
# Enable AWS Config
# First: create IAM role and S3 bucket (see IaC module for Terraform version)

DETECTOR_ACCOUNT=$(aws sts get-caller-identity --query Account --output text)

aws configservice put-configuration-recorder \
  --configuration-recorder name=default,roleARN=arn:aws:iam::${DETECTOR_ACCOUNT}:role/AWSConfigRole \
  --recording-group allSupported=true,includeGlobalResourceTypes=true

aws configservice put-delivery-channel \
  --delivery-channel name=default,s3BucketName=my-config-bucket-${DETECTOR_ACCOUNT}

aws configservice start-configuration-recorder --configuration-recorder-name default
```

### Add Managed Compliance Rules

```bash
# S3 bucket public access should be blocked
aws configservice put-config-rule \
  --config-rule '{
    "ConfigRuleName": "s3-bucket-public-access-prohibited",
    "Source": {
      "Owner": "AWS",
      "SourceIdentifier": "S3_BUCKET_PUBLIC_ACCESS_PROHIBITED"
    }
  }'

# RDS instances should have encryption at rest
aws configservice put-config-rule \
  --config-rule '{
    "ConfigRuleName": "rds-storage-encrypted",
    "Source": {
      "Owner": "AWS",
      "SourceIdentifier": "RDS_STORAGE_ENCRYPTED"
    }
  }'

# Root MFA should be enabled
aws configservice put-config-rule \
  --config-rule '{
    "ConfigRuleName": "root-account-mfa-enabled",
    "Source": {
      "Owner": "AWS",
      "SourceIdentifier": "ROOT_ACCOUNT_MFA_ENABLED"
    }
  }'

# CloudTrail should be enabled in all regions
aws configservice put-config-rule \
  --config-rule '{
    "ConfigRuleName": "cloudtrail-enabled",
    "Source": {
      "Owner": "AWS",
      "SourceIdentifier": "CLOUD_TRAIL_ENABLED"
    }
  }'

# Query compliance status across all rules
aws configservice describe-compliance-by-config-rule \
  --query 'ComplianceByConfigRules[*].{Rule:ConfigRuleName,Status:Compliance.ComplianceType}' \
  --output table
```

---

## 💻 Lab: AWS Security Baseline

This lab establishes a security baseline on a fresh AWS account. Each step corresponds to one of the controls in this module.

### Part 1 — IAM Hardening

```bash
# 1. Check root account status
aws iam get-account-summary | python3 -c "
import sys, json
data = json.load(sys.stdin)['SummaryMap']
print('Root access keys:', data.get('AccountAccessKeysPresent', 0))
print('Root MFA enabled:', data.get('AccountMFAEnabled', 0))
print('IAM users:', data.get('Users', 0))
"

# 2. List users without MFA
aws iam get-account-authorization-details \
  --query 'UserDetailList[*].{User:UserName,MFADevices:MFADevices}' \
  --output json | \
  python3 -c "
import sys, json
users = json.load(sys.stdin)
for u in users:
    if not u['MFADevices']:
        print(f\"No MFA: {u['User']}\")
"

# 3. Find access keys older than 90 days
python3 << 'EOF'
import boto3
from datetime import datetime, timezone, timedelta

iam = boto3.client('iam')
cutoff = datetime.now(timezone.utc) - timedelta(days=90)
users = iam.list_users()['Users']
for user in users:
    keys = iam.list_access_keys(UserName=user['UserName'])['AccessKeyMetadata']
    for key in keys:
        if key['CreateDate'] < cutoff:
            last_used = iam.get_access_key_last_used(AccessKeyId=key['AccessKeyId'])
            print(f"{user['UserName']}: key {key['AccessKeyId']} created {key['CreateDate'].date()}")
EOF
```

### Part 2 — Enable Core Security Services

```bash
# Enable GuardDuty
aws guardduty create-detector --enable

# Enable Security Hub with default standards
aws securityhub enable-security-hub --enable-default-standards

# Enable CloudTrail multi-region trail
aws cloudtrail create-trail \
  --name security-baseline-trail \
  --s3-bucket-name my-cloudtrail-$(aws sts get-caller-identity --query Account --output text) \
  --is-multi-region-trail \
  --enable-log-file-validation

aws cloudtrail start-logging --name security-baseline-trail

# Enable EBS default encryption
aws ec2 enable-ebs-encryption-by-default

echo "Core security services enabled"
```

### Part 3 — Audit S3 Buckets

```bash
# Find all public S3 buckets
python3 << 'EOF'
import boto3

s3 = boto3.client('s3')
buckets = s3.list_buckets()['Buckets']

print(f"Checking {len(buckets)} buckets...")
for bucket in buckets:
    name = bucket['Name']
    try:
        pab = s3.get_public_access_block(Bucket=name)['PublicAccessBlockConfiguration']
        if not all([
            pab.get('BlockPublicAcls', False),
            pab.get('BlockPublicPolicy', False),
            pab.get('IgnorePublicAcls', False),
            pab.get('RestrictPublicBuckets', False)
        ]):
            print(f"WARNING: {name} - not all public access blocked")
    except s3.exceptions.NoSuchPublicAccessBlockConfiguration:
        print(f"CRITICAL: {name} - no public access block configured")
EOF
```

### Part 4 — Security Hub Score

```bash
# Check your Security Hub compliance score after 15-30 minutes
aws securityhub get-findings \
  --filters '{
    "ComplianceStatus":[{"Value":"FAILED","Comparison":"EQUALS"}],
    "SeverityLabel":[{"Value":"CRITICAL","Comparison":"EQUALS"}]
  }' \
  --query 'Findings[*].{Title:Title,Resource:Resources[0].Id}' \
  --output table

# Count findings by severity
aws securityhub get-findings \
  --filters '{"ComplianceStatus":[{"Value":"FAILED","Comparison":"EQUALS"}]}' \
  --query 'length(Findings)' \
  --output text
```

After completing the lab, your account should have CloudTrail enabled, GuardDuty monitoring, Security Hub running with CIS Benchmarks, all S3 buckets with public access blocked, and EBS encryption on by default. This baseline is what separates accounts that get breached from accounts that catch threats early.

