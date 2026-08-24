```json
{
  "title": "AWS Security and Encryption - KMS, Secrets Manager, WAF, Shield, GuardDuty",
  "slug": "aws-security-and-encryption-kms-secrets-manager-waf-shield-guardduty",
  "cluster": "aws-cloud-engineering",
  "description": "Implement layered AWS security with KMS encryption, secret rotation, WAF rules, DDoS protection, and intelligent threat detection with GuardDuty.",
  "icon": "🏷️",
  "primaryKeyword": "aws kms encryption security"
}
```

// ExpirationNotification — EventBridge alert 15 days before expiry
{"Type":"ExpirationNotification","Attributes":{"Before":"15","Unit":"Days"}}

// NoChangeNotification — alert if parameter not updated in 20 days
{"Type":"NoChangeNotification","Attributes":{"After":"20","Unit":"Days"}}
```

### AWS Secrets Manager

A newer service specifically built for storing and rotating secrets — database credentials, API keys, OAuth tokens. The key difference from SSM Parameter Store is built-in automatic rotation.

    Force rotation every X days — password changes automatically on schedule
    Auto-generates new secrets using a Lambda function — no manual effort
    Deep RDS integration — when secret rotates, Secrets Manager updates the DB password too
    Always encrypted with KMS — no option to store plaintext

    Without rotation: a stolen DB password works forever
    With rotation: the stolen password stops working in X days

    Day 1:  password = "abc123"
    Day 30: Secrets Manager auto-rotates
            Lambda generates new secret → updates RDS → stores new secret
            password = "xyz789"
    Day 60: auto-rotates again

Your app always fetches the latest password from Secrets Manager. It never breaks because it never stores the password itself.

**Multi-Region Secrets:**

Replicate secrets across multiple AWS regions. Replica stays in sync with primary automatically. If primary region fails, promote replica to standalone secret.

**SSM Parameter Store vs Secrets Manager:**

| | SSM Parameter Store | Secrets Manager |
|---|---|---|
| Cost | Free (standard) | Paid |
| Auto rotation | No | Yes — built-in with Lambda |
| RDS integration | No | Yes — syncs DB password on rotation |
| Encryption | Optional (KMS) | Always (KMS) |
| Best for | Config values, feature flags, simple secrets | DB passwords and API keys needing rotation |

> 📌 **Remember:** The decision between SSM Parameter Store and Secrets Manager comes down to one question: does this secret need automatic rotation? If yes, use Secrets Manager. If no, SSM Parameter Store is free and sufficient.

### CloudHSM — Dedicated Hardware Key Management

KMS is a software-managed service. CloudHSM provisions dedicated encryption hardware for you — an HSM (Hardware Security Module). You manage your own encryption keys entirely.

    KMS:       AWS manages the software for encryption
    CloudHSM:  AWS provides dedicated hardware, you manage keys

Key facts:

    Single-tenant hardware — not shared with other AWS customers
    FIPS 140-2 Level 3 — higher than KMS Level 2
    Tamper-resistant device
    No free tier
    Must use CloudHSM Client Software to interact

**CloudHSM vs KMS:**

| Feature | AWS KMS | AWS CloudHSM |
|---|---|---|
| Tenancy | Multi-tenant | Single-tenant dedicated hardware |
| FIPS standard | Level 2 | Level 3 |
| Key types | AWS Owned, AWS Managed, CMK | Customer Managed only |
| Free tier | Yes | No |
| Access control | AWS IAM | You create users and manage permissions |

Use CloudHSM when: FIPS 140-2 Level 3 compliance is required, your organisation needs to own and manage all key material with zero AWS involvement, regulatory requirements mandate dedicated hardware.

### AWS Certificate Manager (ACM)

ACM provisions, manages, and auto-renews TLS certificates for HTTPS. Public certificates are free.

**Where ACM certificates can be used:**

    Elastic Load Balancers (CLB, ALB, NLB)
    CloudFront Distributions
    APIs on API Gateway

> 🔴 **Common Mistake:** ACM certificates cannot be used directly with EC2 instances. The certificate cannot be extracted from ACM and installed manually. Use ACM only with the supported services above.

**DNS Validation (preferred):**

    Route 53 integration adds CNAME record automatically
    Certificate auto-renews without any action needed
    Works even if the domain is not in Route 53

**Import your own certificate:**

    ACM does not auto-renew imported certificates
    Two alerting mechanisms to prevent expiry surprises:
      EventBridge fires daily starting 45 days before expiry → wire to Lambda/SNS
      AWS Config rule acm-certificate-expiration-check → flags as non-compliant

**Edge-Optimized API Gateway certificate rule:**

    Edge-Optimized endpoint → TLS certificate must be in us-east-1
    Regional endpoint       → TLS certificate must be in same region as API

> 📌 **Remember:** Edge-Optimized API Gateway uses CloudFront under the hood. All CloudFront certificates must be in us-east-1 globally. If your certificate is in ap-south-1 and your API is Edge-Optimized, it will not work.

### AWS WAF — Web Application Firewall

WAF protects web applications from attacks at Layer 7 (HTTP/HTTPS). It evaluates each request against rules you define — allow, block, or count.

**Where WAF can be attached:**

    Application Load Balancer
    API Gateway
    CloudFront
    AppSync GraphQL API
    Cognito User Pool

WAF cannot attach to NLB — NLB operates at Layer 4, WAF requires Layer 7.

**Web ACL rule types:**

    IP-based rules    → allow or block specific IPs or CIDR ranges (up to 10,000 IPs per set)
    Request rules     → inspect headers, body, query strings for SQL injection and XSS
    Geo Match rules   → block or allow traffic from specific countries
    Size Constraint   → block requests with unusually large payloads
    Rate-Based rules  → limit requests per IP per time window (DDoS and brute-force protection)

**Fixed IP with WAF + ALB:**

ALB does not have a static IP — its IPs can change. When clients or firewalls need to whitelist a fixed IP, use Global Accelerator in front of ALB.

    User → Global Accelerator (fixed Anycast IP) → ALB (with WAF WebACL) → EC2

WAF Web ACL must be in the same region as the ALB. Global Accelerator provides the fixed IP.

### AWS Shield — DDoS Protection

**Shield Standard (free, automatic):**

    Automatically enabled for all AWS customers
    Protects against Layer 3 and Layer 4 attacks
    SYN floods, UDP floods, reflection attacks
    Always on, no configuration required

**Shield Advanced ($3,000/month per organisation):**

    Advanced DDoS mitigation for large-scale attacks
    Protects EC2, ELB, CloudFront, Global Accelerator, Route 53
    24/7 access to AWS DDoS Response Team (DRT) during active attacks
    Cost protection — AWS may credit scaling costs caused by a DDoS event
    Automatically creates and deploys WAF rules during active Layer 7 attacks

**When Shield Advanced is worth it:**

    Your application generates significant revenue and downtime is catastrophic
    You have SLA commitments to customers with financial penalties
    You need DRT support during an active attack — Standard gives you no access to AWS experts
    You need cost protection for auto-scaling triggered by attack traffic

### Threat Detection — GuardDuty, Inspector, Macie

**Amazon GuardDuty — runtime threat detection:**

Monitors your account continuously using ML and threat intelligence. One click to enable. No agents.

    Data sources GuardDuty analyses:
      CloudTrail Logs  → unusual API calls, privilege escalation attempts
      VPC Flow Logs    → unusual traffic patterns, known malicious IPs
      DNS Logs         → instances connecting to suspicious domains

    What it detects:
      Compromised EC2 (communicating with command-and-control servers)
      Unauthorized API calls from unusual locations
      Data exfiltration attempts
      Cryptocurrency mining (dedicated finding type)
      Credential theft and usage from unexpected locations

GuardDuty generates findings. Connect findings to EventBridge to trigger SNS alerts or Lambda automated responses. GuardDuty detects — it does not block.

```bash
## Enable GuardDuty in ap-south-1
aws guardduty create-detector \
  --enable \
  --region ap-south-1

## List findings
aws guardduty list-findings \
  --detector-id DETECTOR-ID \
  --region ap-south-1
```

**Amazon Inspector — vulnerability scanning:**

Automated security assessments for EC2, container images in ECR, and Lambda functions.

    For EC2:
      Uses SSM Agent to collect OS and package data
      Compares against CVE databases
      Checks network reachability for unintended internet exposure

    For containers:
      Scans ECR images automatically when pushed
      Continuous scanning when base image CVEs are disclosed

    For Lambda:
      Checks function code and dependencies when deployed

Inspector performs continuous scanning — re-scans automatically when changes happen. Every finding gets a risk score for prioritisation. Findings go to EventBridge and Security Hub.

**GuardDuty vs Inspector:**

    GuardDuty = "Something suspicious is happening right now" (active threat detection)
    Inspector  = "This system has a weakness that could be exploited" (vulnerability scanning)

**Amazon Macie — sensitive data classification:**

Discovers, classifies, and protects sensitive data in S3. Uses ML and pattern matching to find PII, financial data, and confidential business information.

    S3 Buckets → Macie scans content → finds sensitive patterns
                 (credit card numbers, email addresses, government IDs, Aadhaar numbers)
                   ↓
    Generates findings
                   ↓
    Sends to Amazon EventBridge
                   ↓
    Trigger Lambda or SNS for automated response

Real example at an Indian fintech: a developer accidentally uploads a file containing customer KYC data to an S3 bucket. Macie detects PAN card and Aadhaar number patterns, generates an alert, fires an EventBridge event, and Lambda restricts bucket access automatically.

### Hands-on Lab — KMS, Secrets Manager, and GuardDuty

**Step 1 — Create a Customer Managed KMS Key**

```bash
## Create CMK in ap-south-1
aws kms create-key \
  --description "Key for production secrets and snapshots" \
  --region ap-south-1

## Create a memorable alias
aws kms create-alias \
  --alias-name alias/devops-prod-key \
  --target-key-id KEY-ID-FROM-ABOVE \
  --region ap-south-1
```

**Step 2 — Create a secret in Secrets Manager**

```bash
## Store RDS database credentials as a JSON secret
aws secretsmanager create-secret \
  --name "prod/devops-app/rds-mysql" \
  --description "RDS MySQL credentials for production app" \
  --secret-string '{"username":"admin","password":"Str0ng@DBPass#2024"}' \
  --kms-key-id alias/devops-prod-key \
  --region ap-south-1
```

**Step 3 — Retrieve the secret from application code**

```bash
## Retrieve full secret value
aws secretsmanager get-secret-value \
  --secret-id "prod/devops-app/rds-mysql" \
  --region ap-south-1

## Extract just the secret string
aws secretsmanager get-secret-value \
  --secret-id "prod/devops-app/rds-mysql" \
  --query SecretString \
  --output text \
  --region ap-south-1
## Returns: {"username":"admin","password":"Str0ng@DBPass#2024"}
```

**Step 4 — Store config values in SSM Parameter Store**

```bash
## Plaintext config value (no encryption needed)
aws ssm put-parameter \
  --name "/devops-app/prod/db-host" \
  --value "devops-prod-db.abc123.ap-south-1.rds.amazonaws.com" \
  --type String \
  --region ap-south-1

## Encrypted sensitive value using our CMK
aws ssm put-parameter \
  --name "/devops-app/prod/api-key" \
  --value "sk_live_abc123xyz789" \
  --type SecureString \
  --key-id alias/devops-prod-key \
  --region ap-south-1

## Retrieve encrypted parameter (SSM decrypts via KMS automatically)
aws ssm get-parameter \
  --name "/devops-app/prod/api-key" \
  --with-decryption \
  --region ap-south-1

## Retrieve all parameters for an app path in one call
aws ssm get-parameters-by-path \
  --path "/devops-app/prod/" \
  --with-decryption \
  --region ap-south-1
```

**Step 5 — Enable GuardDuty**

```bash
## Enable GuardDuty (one click, no agents)
aws guardduty create-detector \
  --enable \
  --finding-publishing-frequency FIFTEEN_MINUTES \
  --region ap-south-1
## Note the DetectorId from output

## List detectors
aws guardduty list-detectors --region ap-south-1

## List findings (initially empty on new account)
aws guardduty list-findings \
  --detector-id DETECTOR-ID \
  --region ap-south-1
```

**Step 6 — Cleanup**

```bash
## Delete secret (7-day recovery window by default)
aws secretsmanager delete-secret \
  --secret-id "prod/devops-app/rds-mysql" \
  --force-delete-without-recovery \
  --region ap-south-1

## Delete SSM parameters
aws ssm delete-parameters \
  --names "/devops-app/prod/db-host" "/devops-app/prod/api-key" \
  --region ap-south-1

## Disable GuardDuty
aws guardduty delete-detector \
  --detector-id DETECTOR-ID \
  --region ap-south-1

## Schedule KMS key deletion (minimum 7 day waiting period)
aws kms schedule-key-deletion \
  --key-id alias/devops-prod-key \
  --pending-window-in-days 7 \
  --region ap-south-1
```

### Production Best Practices and Common Pitfalls

* Enable GuardDuty in every AWS account and every region from day one — it is one click and the cost is minimal compared to the cost of a breach
* Use Secrets Manager for any credential that needs rotation — SSM Parameter Store has no built-in rotation
* Enable KMS key rotation on all Customer Managed Keys — rotating keys limits the exposure window if a key is ever compromised
* Use KMS CMKs for cross-account encrypted snapshot sharing — AWS Managed Keys cannot be shared
* Never put API keys or database passwords in Lambda environment variables — use Secrets Manager and retrieve at initialisation
* Set up ACM expiry alerts with EventBridge on day one for imported certificates — ACM does not auto-renew imported certs
* Use WAF rate-based rules on all public-facing APIs — basic DDoS and brute-force protection at minimal cost
* Enable Macie on buckets containing PII or financial data — the first data classification run often finds data in places teams did not expect

### Quick Reference and Troubleshooting Commands

| Task | Command |
|---|---|
| Create KMS key | `aws kms create-key --description "description" --region ap-south-1` |
| Create key alias | `aws kms create-alias --alias-name alias/my-key --target-key-id <key-id>` |
| Create secret | `aws secretsmanager create-secret --name <name> --secret-string '{"key":"value"}'` |
| Get secret value | `aws secretsmanager get-secret-value --secret-id <name> --query SecretString --output text` |
| Store SSM parameter | `aws ssm put-parameter --name /path/param --value "value" --type SecureString` |
| Get SSM parameter | `aws ssm get-parameter --name /path/param --with-decryption` |
| Enable GuardDuty | `aws guardduty create-detector --enable --region ap-south-1` |
| List GuardDuty findings | `aws guardduty list-findings --detector-id <id> --region ap-south-1` |
| List KMS keys | `aws kms list-keys --region ap-south-1` |
| List ACM certificates | `aws acm list-certificates --region ap-south-1` |

**Common problems and fixes:**

| Problem | Likely cause | Fix |
|---|---|---|
| KMS throttling on S3 downloads | SSE-KMS at high request rate hitting KMS quota | Request KMS quota increase or switch to SSE-S3 |
| Cannot share encrypted snapshot cross-account | Encrypted with AWS Managed Key | Re-encrypt with a Customer Managed Key that you can share via key policy |
| Secrets Manager rotation failing | Rotation Lambda has no network access to RDS | Deploy Lambda in same VPC as RDS with correct Security Groups |
| ACM certificate not renewing | Domain validation CNAME was deleted | Re-add the validation CNAME record in Route 53 |
| GuardDuty finding not triggering alert | EventBridge rule not configured | Create EventBridge rule on GuardDuty finding events → SNS |

> 🔴 **Common Mistake:** Using SSM Parameter Store Standard tier for database passwords that need rotation. SSM has no built-in rotation. You would need to write your own rotation Lambda, schedule it, update RDS manually, and store the new value. Secrets Manager handles all of this natively. Use Secrets Manager for any credential that must rotate automatically.

> ⚠️ **Security:** GuardDuty generates findings but does not block anything. It detects — your response infrastructure must block. Wire GuardDuty findings to EventBridge → Lambda that automatically adds the offending IP to a WAF IP block list or a NACL deny rule. Detection without automated response is incomplete security.

> 💡 **Tip:** Run Macie on all S3 buckets at least once after initial setup. Teams are consistently surprised by what Macie finds — developer test data containing real customer records, legacy files with unmasked payment information, backup files with credentials. The first scan is almost always the most valuable.
