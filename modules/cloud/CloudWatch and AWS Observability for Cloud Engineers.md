---
title: "CloudWatch and AWS Observability for Cloud Engineers"
slug: "monitoring-cloud-engineering"
tags: "CLOUDWATCH,CLOUDTRAIL,LOGS-INSIGHTS,EVENTBRIDGE,AWS-CONFIG,MONITORING"
description: "Learn to monitor, audit, and enforce compliance on AWS using CloudWatch, CloudTrail, Config, and EventBridge."
primaryKeyword: "aws-cloudwatch-monitoring"
---

## Understanding Why Observability Is Several Separate Problems

It is 2 AM. An engineer on the acme-payments team gets paged because the
payments-api service is throwing errors at peak traffic. CloudWatch shows
CPU is fine. Memory looks fine too, or does it - nobody set up memory
monitoring. Twenty minutes later someone finds an EC2 instance was
terminated by a script an intern ran from their laptop three hours earlier,
using credentials nobody rotated.

That incident touches three core observability and governance questions,
plus one automation layer. Is the system healthy right now? Who did this,
and when? Was the instance even configured correctly to begin with? And
once you know the answer, what should happen automatically next time? One
tool cannot answer all four. AWS gives you separate services because these
are separate problems, and conflating them is how root causes stay hidden.

* **CloudWatch** answers "is my system healthy right now" - metrics, logs, alarms
* **CloudTrail** answers "who did what and when" - a full API call history
* **AWS Config** answers "is this resource configured the way it should be"
* **EventBridge** ties all three together - it reacts the instant something happens

This module builds all four, in the order you actually reach for them during
an incident: notice something is wrong, find out who caused it, check if it
was ever compliant, then wire up automation so it never pages a human again.

## Understanding CloudWatch Metrics and Namespaces

A **metric** is a number tracked over time - CPU utilization, request count,
queue depth. Most AWS services publish a default set of metrics to
CloudWatch automatically, often at no additional charge - but the exact
metrics available, their resolution, and their pricing vary by service, so
always check the service's own CloudWatch documentation rather than
assuming.

Metrics are grouped into **namespaces**, one per service, the same way files
are grouped into folders. EC2 metrics live in `AWS/EC2`, Lambda metrics in
`AWS/Lambda`. A **dimension** is extra context attached to a metric so you
can filter it down - which instance ID, which environment, which Lambda
function. Each metric supports up to 30 dimensions.

> 📌 **Remember:** RAM is not a default EC2 metric. AWS can see the CPU and
> network activity of the hypervisor, but it cannot see inside your guest OS
> to know how much memory your application is using. That requires an agent,
> covered later in this module.

### Why standard monitoring gives you gaps at exactly the wrong moment

EC2's default monitoring pushes metrics every 5 minutes. That is fine for
capacity planning, but useless for catching a 90-second CPU spike that
crashes a checkout service during a Big Billion Days sale. **Detailed
Monitoring** pushes metrics every 60 seconds instead, at a small additional
cost per instance.

```bash
## Enable 1-minute detailed monitoring on a running instance
## Without this flag the instance reports every 5 minutes by default
aws ec2 monitor-instances --instance-ids i-0a1b2c3d4e5f67890
```

> **Note:** "Detailed" here just means more frequent, not more metrics. You
> still get the same CPU, network, and disk metrics - just sampled 5x faster.

### Custom metrics for anything AWS cannot see

If AWS does not track it by default, you push it yourself with
`PutMetricData` - from your application code, a cron script, or the Unified
Agent. Common examples: RAM used, active DB connections in a pool, queue
depth in an internal job system, business KPIs like signups per minute.

```python
import boto3
from datetime import datetime

cloudwatch = boto3.client("cloudwatch", region_name="ap-south-1")

def publish_queue_depth(queue_name, depth):
    """
    Push a custom metric to CloudWatch under a namespace we own.
    Custom namespaces should NOT start with 'AWS/' - that prefix is
    reserved for AWS's own service metrics.
    """
    cloudwatch.put_metric_data(
        Namespace="AcmePayments/PaymentQueue",
        MetricData=[
            {
                "MetricName": "QueueDepth",
                "Dimensions": [
                    {"Name": "QueueName", "Value": queue_name}
                ],
                "Value": depth,
                "Unit": "Count",
                "Timestamp": datetime.utcnow(),
            }
        ],
    )
```

> **Note:** `Unit` tells CloudWatch how to label the graph axis - `Count`,
> `Percent`, `Bytes`, `Seconds` are common ones. Getting this wrong does not
> break anything, it just mislabels your dashboard.

## Building CloudWatch Dashboards for Operational Visibility

A dashboard is a single screen showing the metrics that actually matter for
one system, so an on-call engineer does not have to hunt across a dozen
service pages during an incident.

Good dashboards follow the **RED method** for anything request-driven: Rate
(requests per second), Errors (error rate), Duration (latency). For anything
resource-driven, like a database or a queue worker, use the **USE method**:
Utilization, Saturation, Errors.

* One dashboard per service or system, not one giant dashboard for everything
* Put the "is it on fire" metrics (error rate, latency p99) at the top
* Group related metrics together - all ALB metrics in one row, all RDS in another
* Add a text widget at the top linking to the runbook for this service

```bash
## Create a dashboard from a JSON body describing widgets and layout
aws cloudwatch put-dashboard \
  --dashboard-name "payments-service-prod" \
  --dashboard-body file://payments-dashboard.json \
  --region ap-south-1
```

> 💡 **Tip:** Build dashboards from the CLI or Terraform, not by clicking in
> the console. A dashboard that lives in version control survives when
> someone accidentally deletes it, and it can be copied for a new
> environment in seconds.

## Configuring CloudWatch Alarms Without Causing Alert Fatigue

An **alarm** watches one metric and changes state when it crosses a
threshold you define. It has three states:

* `OK` - metric is within the range you defined
* `ALARM` - the threshold has been breached
* `INSUFFICIENT_DATA` - not enough data points yet to evaluate, common right after creation

The **evaluation period** controls how many consecutive breaches are needed
before the alarm actually fires. A single 60-second CPU spike should not
page anyone - requiring 3 consecutive breaches over 3 minutes filters out
noise that would otherwise wake someone up for nothing.

```bash
## Fires only if CPU averages above 80% for 3 straight 1-min periods
## --evaluation-periods 3 with --period 60 means 3 minutes of sustained load
aws cloudwatch put-metric-alarm \
  --alarm-name "high-cpu-payments-prod" \
  --metric-name CPUUtilization \
  --namespace AWS/EC2 \
  --dimensions Name=InstanceId,Value=i-0a1b2c3d4e5f67890 \
  --statistic Average \
  --period 60 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 3 \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:payments-oncall \
  --region ap-south-1
```

> **Note:** `--period 60` is how often CloudWatch checks the metric.
> `--evaluation-periods 3` is how many checks in a row must breach before
> the alarm actually fires. Together they define the 3-minute window above.

### Composite Alarms - the fix for a pager that never stops

A single alarm on CPU fires on every brief spike, even ones that resolve
themselves in seconds and never affect a real user. A **Composite Alarm**
combines several individual alarms with AND / OR logic, and only fires when
the combined condition is genuinely a problem.

    CW Alarm: CPU > 80%      ──┐
                                ├──> Composite Alarm (AND) ──> SNS ──> PagerDuty
    CW Alarm: p99 latency high ┘

CPU alone spiking is common and often harmless. CPU high *and* latency
degraded at the same time is a real incident. This single change is
frequently the difference between an on-call rotation people can sustain and
one that burns engineers out in three months.

> 🔴 **Common Mistake:** Teams create a CloudWatch Alarm per metric per
> service and route every single one straight to PagerDuty. Within a month,
> engineers start ignoring pages because most of them are noise. The fix is
> Composite Alarms for anything with more than one signal, and routing only
> genuinely actionable alarms to a page - everything else goes to a Slack
> channel instead.

## Working with CloudWatch Logs and Metric Filters

**CloudWatch Logs** is where AWS stores logs from your applications and
services. A **Log Group** is a container, typically one per application. A
**Log Stream** inside it holds logs from one specific source - one EC2
instance, one Lambda invocation stream, one container task.

EC2 sends zero logs to CloudWatch by default. You install the **Unified
Agent** and give it IAM permission to write logs, covered in the next
section.

### Querying logs with Logs Insights

**Logs Insights** is a purpose-built query language for searching stored
logs - closer to SQL than to grep. It auto-discovers fields in JSON-formatted
logs and can query across multiple log groups, even multiple AWS accounts,
in a single request.

```text
## Find every ERROR-level log line in the last search window
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 50
```

```text
## Count 5xx errors per minute - useful for spotting a slow-building outage
fields @timestamp, @message
| filter @message like /statusCode=5/
| stats count(*) as errorCount by bin(1m)
```

> 📌 **Remember:** Logs Insights queries stored logs on demand - it is not a
> live stream. For real-time reaction to a log line the instant it appears,
> you need a Subscription Filter feeding Lambda, covered next.

### Metric Filters - turning raw log text into an alarmable number

A **Metric Filter** scans a log group for a pattern and converts matches
into a CloudWatch metric you can alarm on. This is how you get paged on
"5xx errors exceeded 50 in 5 minutes" without ever writing a Logs Insights
query by hand during an incident.

```bash
## Every time "statusCode=5" appears in a log line, increment a metric by 1
aws logs put-metric-filter \
  --log-group-name "/ecs/payments-api-prod" \
  --filter-name "5xx-error-count" \
  --filter-pattern "statusCode=5" \
  --metric-transformations \
    metricName=PaymentApi5xxCount,metricNamespace=RazorpayOps/Payments,metricValue=1 \
  --region ap-south-1
```

Once that metric exists, put a normal CloudWatch Alarm on it - it behaves
exactly like `AWS/EC2` `CPUUtilization` from this point forward.

> 💡 **Tip:** Metric Filters are the cleanest way to alert on application
> error rates without adding a metrics library to your app code. If your
> logs are already structured, this is often less work than instrumenting
> custom metrics by hand.

## Deploying the CloudWatch Unified Agent for Memory and Disk Metrics

EC2 exposes CPU, network, and disk I/O out of the box - but never memory
usage or swap, because those live inside the guest OS, not the hypervisor.
The fix is the **Unified Agent**, which pushes both logs and system-level
metrics from inside the instance itself.

* For new deployments, use the unified CloudWatch agent rather than the
  legacy CloudWatch Logs agent - it can collect system-level metrics as well
  as logs, and is typically configured centrally via SSM Parameter Store
  instead of a local file on every box
* It needs an IAM role attached to the instance with permission to call
  `cloudwatch:PutMetricData` and `logs:PutLogEvents`
* The same agent binary works on both EC2 and on-premises servers, though
  the configuration you give it differs slightly by environment - for
  example, on-premises hosts need credentials supplied explicitly instead
  of inheriting them from an instance role

```bash
## Install the agent on Amazon Linux 2023
sudo yum install -y amazon-cloudwatch-agent

## Start it using a config stored in SSM Parameter Store
## -m ec2 tells it it's running on an EC2 instance, not on-prem
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config -m ec2 -s \
  -c ssm:AmazonCloudWatch-payments-prod-config
```

> **Note:** `AmazonCloudWatch-payments-prod-config` is a Parameter Store key
> holding a JSON config file - which metrics to collect, which log files to
> tail. Managing it centrally means you update monitoring for a whole fleet
> by editing one parameter, not SSHing into every box.

> 🔴 **Common Mistake:** Engineers spend an hour looking for a "MemoryUtilization"
> metric under `AWS/EC2` that does not exist and never will. Memory is not
> an AWS-level metric on any instance type - it always requires the Unified
> Agent pushing it as a custom metric under a namespace like `CWAgent`.

## Going Beyond Metrics and Logs - Traces and Application Signals

Metrics tell you *what* is happening - error rate went up. Logs tell you
*what happened* in detail - this specific request threw this specific
exception. Neither one tells you *where a request spent its time* once it
crosses five microservices. That is what tracing is for.

* **AWS X-Ray** attaches a trace ID to a request the moment it enters your
  system, and every service it touches - API Gateway, Lambda, an ECS
  service, a downstream call to DynamoDB - records a segment against that
  same trace ID. X-Ray stitches the segments back into one timeline.
* The **service map** it produces shows every service a request touched and
  how long each hop took, which turns "checkout is slow" into "checkout is
  slow because the inventory-service call takes 800ms."
* **CloudWatch Application Signals** builds on the same tracing data to
  automatically calculate service-level metrics - request rate, error rate,
  latency - per service, without you hand-building a dashboard for each one.
  It also supports defining **SLOs** directly against those signals, so
  "99.5% of checkout requests under 300ms" becomes a tracked object instead
  of a number in a wiki page.

> 💡 **Tip:** You do not need X-Ray everywhere on day one. Instrument the
> two or three services most involved in your worst past incidents first -
> that is usually where tracing pays for itself immediately.

Together, metrics, logs, and traces are often called the three pillars of
observability - each answers a different question, and a mature system
needs all three, correlated by request or trace ID so you can jump from a
metric spike straight to the exact traces and log lines behind it.

## Knowing What to Actually Monitor Per Service

RED and USE give you the method. The next question every engineer asks is
more specific: for *this* AWS service, which metrics actually matter? This
table is a starting checklist, not exhaustive - refine it against your own
past incidents over time.

| Service | Watch |
|:---|:---|
| EC2 | CPU, network in/out, disk I/O, status checks, memory via agent |
| ALB | request count, target response time, 4xx/5xx, healthy/unhealthy host count |
| RDS | CPU, DB connections, free storage, read/write latency, replica lag |
| SQS | ApproximateNumberOfMessagesVisible, age of oldest message, DLQ depth |
| Lambda | invocations, errors, duration, throttles, concurrent executions |

> 📌 **Remember:** For a queue, "messages visible" alone does not tell you
> if you are falling behind - a queue can hold steady at 10,000 messages
> because it is processing them exactly as fast as they arrive. Age of the
> oldest message is usually the better signal for "are we actually stuck."

## Auditing Every API Call with AWS CloudTrail

CloudTrail records every API call made in your account - console clicks, CLI
commands, SDK calls, even calls AWS services make to each other on your
behalf. It answers exactly one question, extremely well: who did this, and
when.

CloudTrail is on by default and keeps 90 days of history for free with zero
setup. For longer retention, or to query with Athena, you configure a
**Trail** that ships events to an S3 bucket.

    User or service calls an AWS API
        |
    CloudTrail captures:
        -> Who: IAM user, role, or account
        -> What: the exact API action
        -> When: timestamp
        -> Where: source IP, region
        -> Result: success or the specific error
        |
    Stored in CloudTrail History (90 days, free)
    or shipped to an S3 bucket (long-term, needs a Trail)

### Management Events vs Data Events - the coverage gap that bites teams

* **Management Events** are control-plane actions - creating an EC2 subnet,
  changing an IAM policy, configuring CloudTrail itself. These are logged
  by default, at no extra cost.
* **Data Events** are high-volume, resource-level activity - S3 `GetObject`
  and `PutObject`, Lambda `Invoke` calls. These are **not logged by default**,
  and they are **not free** - you are billed per event once enabled, because
  the volume can be enormous on a busy S3 bucket.

> 📌 **Remember:** If someone exfiltrates data from a sensitive S3 bucket
> using `GetObject`, and you never enabled Data Events on that bucket,
> CloudTrail has no record of it happening. Enable Data Event logging
> specifically on your sensitive buckets and critical Lambda functions -
> not account-wide, or the cost adds up fast.

```bash
## Create a trail that captures management events across every region
aws cloudtrail create-trail \
  --name acme-payments-audit-trail \
  --s3-bucket-name acme-payments-cloudtrail-logs \
  --is-multi-region-trail \
  --enable-log-file-validation \
  --region ap-south-1

aws cloudtrail start-logging \
  --name acme-payments-audit-trail \
  --region ap-south-1
```

```bash
## Find every action a specific IAM user took recently
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=Username,AttributeValue=rahul-devops \
  --max-results 10 \
  --region ap-south-1
```

## Tracking Configuration Drift with AWS Config

AWS Config records how your resources are configured over time, and checks
them against rules you define. It is purely a detective control - it never
blocks an action, it only tells you afterward that something drifted out of
compliance.

Questions Config answers that CloudTrail and CloudWatch cannot:

* Is there a security group anywhere in this account allowing 0.0.0.0/0 on port 22?
* Did every S3 bucket have versioning enabled last Tuesday, and does it now?
* How exactly did this ALB's listener configuration change over the last 30 days?

**Config Rules** define what "compliant" means for a resource type. AWS
ships over 75 managed rules out of the box, and you can write custom ones
in Lambda for anything specific to your org.

```bash
## Enable a managed rule that flags any security group allowing
## unrestricted SSH access from the internet
aws configservice put-config-rule \
  --config-rule '{
    "ConfigRuleName": "restricted-ssh-check",
    "Source": {
      "Owner": "AWS",
      "SourceIdentifier": "INCOMING_SSH_DISABLED"
    }
  }' \
  --region ap-south-1
```

When a rule flags a resource as `NON_COMPLIANT`, Config can trigger a
**Remediation** - an SSM Automation Document that fixes it automatically,
for example deactivating an IAM access key that was accidentally committed
to a public GitHub repo.

> 🔴 **Common Mistake:** Teams treat Config Rules as if they prevent bad
> configuration from ever happening. They do not - the non-compliant change
> has already occurred by the time Config flags it. For actual prevention,
> use IAM policies or Service Control Policies that block the action
> outright. Use Config to catch what slips through and to prove compliance
> during an audit.

## Reacting in Real Time with Amazon EventBridge

CloudWatch tells you something is unhealthy. CloudTrail tells you who did
something. Neither one, by itself, sends a Slack message the second a root
user logs into your account. That real-time reaction is EventBridge's job -
it is an event router, formerly called CloudWatch Events.

AWS service activity is recorded by CloudTrail, and many CloudTrail-recorded
events are also delivered to EventBridge as they happen, where a rule can
match them and trigger a target. EventBridge is not polling your CloudTrail
logs on a schedule - it reacts to the event as it is delivered.

**EventBridge Rules** are simple: a Source, an optional Filter, and a
Destination. Events arrive as JSON, get matched against your rule pattern,
and get routed to whatever should react.

    IAM root user signs in
        |
    CloudTrail records the sign-in event
        |
    Event delivered to EventBridge, rule matches the pattern
        |
    SNS -> Slack / email / PagerDuty, instantly

```bash
## Match any successful console sign-in by the root account specifically
aws events put-rule \
  --name "root-login-alert" \
  --event-pattern '{
    "source": ["aws.signin"],
    "detail-type": ["AWS Console Sign In via CloudTrail"],
    "detail": {
      "userIdentity": { "type": ["Root"] },
      "responseElements": { "ConsoleLogin": ["Success"] }
    }
  }' \
  --region ap-south-1

## Send matches to the security team's SNS topic
aws events put-targets \
  --rule "root-login-alert" \
  --targets "Id"="1","Arn"="arn:aws:sns:ap-south-1:123456789012:security-alerts" \
  --region ap-south-1
```

This same pattern works for any sensitive action - someone opening a
security group to the internet, someone deleting a DynamoDB table, someone
disabling CloudTrail itself. Anything CloudTrail logs, EventBridge can react
to within seconds.

> 💡 **Tip:** A root account should almost never log in during normal
> operations - MFA-protected IAM roles handle daily work. That makes root
> sign-in one of the highest-signal, lowest-noise alerts you can wire up,
> and it takes about ten minutes to build.

## Choosing the Right Tool During an Incident

These four get confused constantly because they all deal with visibility or
automation, but each answers a different question and none of them replaces
another.

| Layer | Primary Question | Role |
|:---|:---|:---|
| CloudWatch | Is my system healthy right now? | Observability - metrics, logs, alarms, traces |
| CloudTrail | Who did what, and when? | Governance - API audit history |
| Config | Is this resource configured correctly? | Governance - compliance and drift |
| EventBridge | What should happen automatically? | Automation - event routing |

**A real example - the acme-payments Application Load Balancer:**

* CloudWatch monitors connection count, tracks error rate over time, powers
  the on-call dashboard
* Config tracks security group changes on the ALB, confirms an SSL
  certificate stays attached, flags configuration drift
* CloudTrail records exactly who changed a listener rule, through which API
  call, at what timestamp
* EventBridge watches for a specific dangerous change - like a listener rule
  edit outside business hours - and pages someone the moment it happens

All four run simultaneously, all the time, on the same resource. None of
them is optional in a production account.

## Hands-on Lab - Building a Complete Observability and Governance Pipeline

This lab wires CloudWatch, CloudTrail, Config, and EventBridge together end
to end - starting from an empty account and ending with a working pipeline
you can verify yourself, including the S3 bucket CloudTrail actually needs.

1. Create an SNS topic and subscribe your email to it:

```bash
## Create the topic that will receive every alert in this lab
aws sns create-topic --name acme-payments-alerts --region ap-south-1

## Subscribe your email - AWS will send a confirmation link
aws sns subscribe \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:acme-payments-alerts \
  --protocol email \
  --notification-endpoint rahul@acme-payments.com \
  --region ap-south-1
## Check your inbox and click Confirm before continuing - later steps
## will not deliver email until this subscription is confirmed
```

2. Create the S3 bucket CloudTrail will log to, and attach the bucket
policy CloudTrail requires to write into it:

```bash
## Bucket names must be globally unique - adjust if this is taken
aws s3api create-bucket \
  --bucket acme-payments-cloudtrail-logs \
  --region ap-south-1 \
  --create-bucket-configuration LocationConstraint=ap-south-1

## CloudTrail needs explicit permission to write into this bucket -
## without this policy, create-trail in step 4 will fail
cat > cloudtrail-bucket-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AWSCloudTrailAclCheck",
      "Effect": "Allow",
      "Principal": {"Service": "cloudtrail.amazonaws.com"},
      "Action": "s3:GetBucketAcl",
      "Resource": "arn:aws:s3:::acme-payments-cloudtrail-logs"
    },
    {
      "Sid": "AWSCloudTrailWrite",
      "Effect": "Allow",
      "Principal": {"Service": "cloudtrail.amazonaws.com"},
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::acme-payments-cloudtrail-logs/AWSLogs/123456789012/*",
      "Condition": {"StringEquals": {"s3:x-amz-acl": "bucket-owner-full-control"}}
    }
  ]
}
EOF

aws s3api put-bucket-policy \
  --bucket acme-payments-cloudtrail-logs \
  --policy file://cloudtrail-bucket-policy.json
```

> **Note:** Replace `123456789012` with your own account ID -
> `aws sts get-caller-identity` prints it if you do not have it memorised.

3. Create a CloudWatch Alarm on EC2 CPU:

```bash
## Fires if average CPU exceeds 80% for a single 5-minute period
aws cloudwatch put-metric-alarm \
  --alarm-name "high-cpu-payments-prod" \
  --metric-name CPUUtilization \
  --namespace AWS/EC2 \
  --dimensions Name=InstanceId,Value=i-0a1b2c3d4e5f67890 \
  --statistic Average \
  --period 300 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 1 \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:acme-payments-alerts \
  --region ap-south-1
```

4. Force the alarm into `ALARM` state to test the pipeline without waiting
for real load:

```bash
## Manually flips the alarm state - does not touch the actual instance
aws cloudwatch set-alarm-state \
  --alarm-name "high-cpu-payments-prod" \
  --state-value ALARM \
  --state-reason "testing the notification pipeline" \
  --region ap-south-1
## An email should arrive within a minute - if not, check step 1's confirmation
```

5. Enable a multi-region CloudTrail, pointed at the bucket from step 2:

```bash
aws cloudtrail create-trail \
  --name acme-payments-audit-trail \
  --s3-bucket-name acme-payments-cloudtrail-logs \
  --is-multi-region-trail \
  --enable-log-file-validation \
  --region ap-south-1

aws cloudtrail start-logging \
  --name acme-payments-audit-trail \
  --region ap-south-1
```

6. Build the EventBridge rule end to end: match any `StopInstances` call,
route it to the SNS topic from step 1, then actually trigger it.

```bash
## Match EC2 StopInstances specifically, rather than every EC2 API call
aws events put-rule \
  --name "ec2-stop-instance-alert" \
  --event-pattern '{
    "source": ["aws.ec2"],
    "detail-type": ["AWS API Call via CloudTrail"],
    "detail": { "eventName": ["StopInstances"] }
  }' \
  --region ap-south-1

## Route matches to the same SNS topic used by the CloudWatch alarm
aws events put-targets \
  --rule "ec2-stop-instance-alert" \
  --targets "Id"="1","Arn"="arn:aws:sns:ap-south-1:123456789012:acme-payments-alerts" \
  --region ap-south-1

## Trigger it for real - stop the same instance the alarm was watching
aws ec2 stop-instances --instance-ids i-0a1b2c3d4e5f67890 --region ap-south-1
## A second email should arrive - this one from the EventBridge rule,
## independent of the CloudWatch alarm from step 3
```

7. Enable an AWS Config rule and confirm it evaluates a real resource:

```bash
## AWS Config needs a configuration recorder running before rules evaluate
aws configservice put-configuration-recorder \
  --configuration-recorder name=default,roleARN=arn:aws:iam::123456789012:role/aws-config-role \
  --recording-group allSupported=true \
  --region ap-south-1

aws configservice start-configuration-recorder \
  --configuration-recorder-name default \
  --region ap-south-1

## Flag any security group allowing unrestricted inbound SSH
aws configservice put-config-rule \
  --config-rule '{
    "ConfigRuleName": "restricted-ssh-check",
    "Source": {"Owner": "AWS", "SourceIdentifier": "INCOMING_SSH_DISABLED"}
  }' \
  --region ap-south-1

## Check compliance - a security group open on port 22 shows NON_COMPLIANT
aws configservice get-compliance-details-by-config-rule \
  --config-rule-name restricted-ssh-check \
  --region ap-south-1
```

8. Confirm the alarm exists and check its current state:

```bash
aws cloudwatch describe-alarms \
  --alarm-names "high-cpu-payments-prod" \
  --region ap-south-1
## Expected output includes "StateValue": "ALARM" from step 4
```

9. Look up who created the alarm using CloudTrail:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=PutMetricAlarm \
  --max-results 5 \
  --region ap-south-1
## Confirms CloudTrail is correctly auditing your own CloudWatch actions
```

10. Clean up everything created in this lab:

```bash
aws cloudwatch delete-alarms \
  --alarm-names "high-cpu-payments-prod" \
  --region ap-south-1

aws events remove-targets --rule "ec2-stop-instance-alert" --ids "1" --region ap-south-1
aws events delete-rule --name "ec2-stop-instance-alert" --region ap-south-1

aws configservice delete-config-rule --config-rule-name restricted-ssh-check --region ap-south-1
aws configservice stop-configuration-recorder --configuration-recorder-name default --region ap-south-1

aws cloudtrail stop-logging --name acme-payments-audit-trail --region ap-south-1
aws cloudtrail delete-trail --name acme-payments-audit-trail --region ap-south-1

## Empty the bucket before deleting it - S3 refuses to delete a non-empty bucket
aws s3 rm s3://acme-payments-cloudtrail-logs --recursive
aws s3api delete-bucket --bucket acme-payments-cloudtrail-logs --region ap-south-1
```

## Quick Reference and Common Mistakes

| Task | Command |
|:---|:---|
| Create a CloudWatch alarm | `aws cloudwatch put-metric-alarm` |
| Force alarm state for testing | `aws cloudwatch set-alarm-state` |
| List alarms and states | `aws cloudwatch describe-alarms` |
| Create a metric filter on logs | `aws logs put-metric-filter` |
| Create a CloudTrail trail | `aws cloudtrail create-trail` |
| Look up recent API events | `aws cloudtrail lookup-events` |
| List Config rules | `aws configservice describe-config-rules` |
| Create an EventBridge rule | `aws events put-rule` |

Trying to find a memory metric under `AWS/EC2` is the most common EC2
monitoring mistake in the first month. RAM lives inside the guest OS, not
the hypervisor, so AWS structurally cannot see it without help. The fix is
always the Unified Agent, configured to push memory as a custom metric.

Routing every single alarm straight to a pager is how teams train
themselves to ignore pages within a few weeks. A brief CPU spike is not an
incident on its own. Use Composite Alarms to combine signals, and reserve
direct paging for conditions that are genuinely actionable at 2 AM.

Assuming CloudTrail already logs S3 and Lambda data-plane activity is a
dangerous audit gap. Data Events are off by default specifically because of
their volume and cost - if a sensitive bucket needs `GetObject` auditing,
you must turn that on explicitly, per bucket or per function.

Treating AWS Config as a preventive control leads to false confidence. A
Config Rule flags a problem after it has already happened - it never blocks
the API call in the first place. Actual prevention requires IAM policies or
Service Control Policies; Config is for detection, evidence, and automated
cleanup after the fact.

Building CloudWatch dashboards by clicking in the console feels faster in
the moment, but it means the dashboard exists nowhere in version control. It
gets deleted by accident, or nobody can recreate it for a new environment.
Define dashboards as code from day one, even for a quick first version.

Confusing CloudWatch with CloudTrail sends engineers down the wrong
investigation path during an incident. CloudWatch tells you a system is
unhealthy right now; it has no idea who caused it. CloudTrail tells you
exactly who made an API call and when; it has no opinion on whether your
system is currently healthy. An incident review almost always needs both,
in that order.

Skipping EventBridge and relying only on periodic dashboard checks means
sensitive events - a root login, a security group opened to the world - can
sit unnoticed for hours. Wiring CloudTrail through EventBridge into SNS or
Slack turns a rare, high-signal event into an alert that arrives within
seconds of it happening, with almost no ongoing maintenance cost.

