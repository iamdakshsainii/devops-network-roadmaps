---
title: "Event-Driven Architecture on AWS — Building Systems That Scale Themselves"
category: "AWS"
slug: "event-driven-architecture-on-aws-building-systems-that-scale-themselves"
tags: "AWS, EVENT-DRIVEN, SQS, SNS, EVENTBRIDGE, LAMBDA"
status: "PUBLISHED"
coverImage: "https://images.unsplash.com/photo-1518432031352-d6fc5c10da5a?auto=format&fit=crop&w=800&q=80"
excerpt: "Event-driven architecture on AWS decouples services, handles traffic spikes, and enables workflows that scale automatically. Here is how to build it correctly with SQS, SNS, EventBridge, and Lambda."
---

Swiggy receives 50,000 orders per minute during the IPL final dinner rush. Each order triggers seven downstream actions: fraud check, restaurant notification, delivery partner assignment, payment processing, inventory update, email confirmation, and analytics write. If the Order Service calls all seven directly and any one of them is slow or unavailable, the user waits. At 50,000 orders per minute, one slow downstream service turns into 50,000 stalled transactions.

Event-driven architecture solves this. The Order Service publishes one event and moves on. Seven subscribers each receive the event and process it independently. If the email service is slow, orders still complete. If analytics is down, payments still work. Each service scales independently based on its own load.

## The Core Problem with Synchronous Architecture

Tight coupling is the root cause. When Service A calls Service B directly, A depends on B's availability, B's latency, and B's capacity.

    Synchronous (tightly coupled):

    Order Service → HTTP call → Fraud Service (300ms)
                 → HTTP call → Restaurant Service (200ms)
                 → HTTP call → Email Service (150ms)
                 → HTTP call → Analytics Service (400ms)
    Total: 1,050ms before order confirmation + any service can break the chain

    Asynchronous (event-driven):

    Order Service → publish event → SNS Topic → done (10ms)
    Order Service confirms to user immediately

    Downstream in parallel (invisible to user):
    Fraud Service    ← reads from SQS Queue A
    Restaurant Svc   ← reads from SQS Queue B
    Email Service    ← reads from SQS Queue C
    Analytics        ← Kinesis Firehose → S3

Event-driven architecture converts sequential serial processing into parallel independent processing.

## SQS — The Work Queue

SQS is the backbone of most event-driven AWS systems. It decouples producers from consumers and absorbs traffic spikes through persistence.

At Razorpay, webhook events from payment gateways arrive in bursts during peak hours. The processing system reads from SQS at a controlled rate, preventing the database from being overwhelmed during spikes.

**Standard Queue for high throughput:**

```bash
## Create a standard SQS queue with DLQ
aws sqs create-queue \
  --queue-name razorpay-webhook-dlq \
  --region ap-south-1

aws sqs create-queue \
  --queue-name razorpay-webhooks \
  --attributes '{
    "VisibilityTimeout": "60",
    "ReceiveMessageWaitTimeSeconds": "20",
    "RedrivePolicy": "{
      \"deadLetterTargetArn\":
      \"arn:aws:sqs:ap-south-1:123456789012:razorpay-webhook-dlq\",
      \"maxReceiveCount\":\"3\"
    }"
  }' \
  --region ap-south-1
```

**FIFO Queue for ordered processing:**

When processing financial transactions, order matters. A sell before a buy on the same account is a compliance violation. SQS FIFO guarantees strict ordering per Message Group ID.

```bash
## Create FIFO queue for trade order processing
aws sqs create-queue \
  --queue-name zerodha-trade-orders.fifo \
  --attributes '{
    "FifoQueue": "true",
    "ContentBasedDeduplication": "true",
    "VisibilityTimeout": "30"
  }' \
  --region ap-south-1
```

**Visibility timeout — get it right:**

The visibility timeout is the time a consumer has to process and delete a message before it reappears. Too short means duplicate processing. Too long means slow retry on failure.

    Set visibility timeout = 6 × Lambda timeout
    Lambda timeout: 30 seconds
    Visibility timeout: 180 seconds minimum

## SNS — Fan-Out to Multiple Services

SNS delivers one message to all subscribers simultaneously. When an order is placed, every service that cares about the event receives it at the same time.

**SNS alone loses messages if a subscriber is down.** The production pattern is SNS + SQS — SNS fans out to durable SQS queues:

```bash
## Create SNS topic for order events
aws sns create-topic \
  --name swiggy-order-events \
  --region ap-south-1

## Create SQS queues for each downstream service
aws sqs create-queue \
  --queue-name swiggy-fraud-queue \
  --region ap-south-1

aws sqs create-queue \
  --queue-name swiggy-restaurant-queue \
  --region ap-south-1

## Subscribe each SQS queue to the SNS topic
aws sns subscribe \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:swiggy-order-events \
  --protocol sqs \
  --notification-endpoint arn:aws:sqs:ap-south-1:123456789012:swiggy-fraud-queue \
  --region ap-south-1

aws sns subscribe \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:swiggy-order-events \
  --protocol sqs \
  --notification-endpoint arn:aws:sqs:ap-south-1:123456789012:swiggy-restaurant-queue \
  --region ap-south-1
```

**Message filtering — each service gets only what it needs:**

```bash
## Fraud service only processes high-value orders
aws sns set-subscription-attributes \
  --subscription-arn arn:aws:sns:...:fraud-queue-subscription \
  --attribute-name FilterPolicy \
  --attribute-value '{"orderValue": [{"numeric": [">=", 2000]}]}' \
  --region ap-south-1
```

The fraud queue only receives orders above Rs. 2,000. Lower-value orders go directly to fulfilment without fraud review. One topic, intelligent routing.

## EventBridge — React to Everything That Happens in AWS

EventBridge watches every AWS service event and routes them to targets based on rules you define. No polling. No custom integrations. Zero-latency reaction to infrastructure events.

At Zerodha, when a production EC2 instance terminates unexpectedly, an incident is created automatically:

```bash
## React to unexpected EC2 termination
aws events put-rule \
  --name detect-ec2-termination \
  --event-pattern '{
    "source": ["aws.ec2"],
    "detail-type": ["EC2 Instance State-change Notification"],
    "detail": {"state": ["terminated"]}
  }' \
  --state ENABLED \
  --region ap-south-1

## Route to Lambda for incident creation
aws events put-targets \
  --rule detect-ec2-termination \
  --targets '[{
    "Id": "create-incident-lambda",
    "Arn": "arn:aws:lambda:ap-south-1:123456789012:function:create-pagerduty-incident"
  }]' \
  --region ap-south-1
```

**Scheduled triggers — no cron servers:**

```bash
## Run nightly data cleanup at 2 AM IST (8:30 PM UTC)
aws events put-rule \
  --name nightly-cleanup \
  --schedule-expression "cron(30 20 * * ? *)" \
  --state ENABLED \
  --region ap-south-1
```

**Custom application events:**

```bash
## Publish custom business events from your application
aws events put-events \
  --entries '[{
    "EventBusName": "prod-business-events",
    "Source": "com.razorpay.payments",
    "DetailType": "PaymentSucceeded",
    "Detail": "{
      \"paymentId\": \"pay_abc123\",
      \"amount\": 4500,
      \"merchantId\": \"merch_xyz789\"
    }"
  }]' \
  --region ap-south-1
```

## Kinesis — Real-Time Streaming for High Volume

For high-volume event streams — clickstream data, IoT sensor readings, financial tick data — Kinesis Data Streams handles what SQS cannot: multiple consumers reading the same stream simultaneously with replay capability.

```bash
## Create Kinesis stream for Hotstar clickstream
aws kinesis create-stream \
  --stream-name hotstar-clickstream \
  --shard-count 10 \
  --region ap-south-1

## Send clickstream event
aws kinesis put-record \
  --stream-name hotstar-clickstream \
  --partition-key "user-98765" \
  --data '{"userId":"user-98765","event":"play","contentId":"match-ipl-2024-01","ts":1704067200}' \
  --region ap-south-1
```

    10 shards:
    Ingest:  10 MB/s or 10,000 records/second
    Read:    20 MB/s (2 MB/s per shard)
    Multiple Lambda, Flink, and Firehose consumers read simultaneously

Kinesis Data Firehose delivers the stream to S3 for archiving — no consumer code needed:

```bash
## Deliver Kinesis stream to S3 in Parquet format
aws firehose create-delivery-stream \
  --delivery-stream-name hotstar-clicks-to-s3 \
  --kinesis-stream-source-configuration \
    'KinesisStreamARN=arn:aws:kinesis:ap-south-1:123456789012:stream/hotstar-clickstream,
     RoleARN=arn:aws:iam::123456789012:role/FirehoseRole' \
  --extended-s3-destination-configuration '{
    "BucketARN": "arn:aws:s3:::hotstar-analytics-raw",
    "Prefix": "clicks/year=!{timestamp:yyyy}/month=!{timestamp:MM}/",
    "BufferingHints": {"SizeInMBs": 64, "IntervalInSeconds": 60},
    "DataFormatConversionConfiguration": {
      "Enabled": true,
      "OutputFormatConfiguration": {
        "Serializer": {"ParquetSerDe": {}}
      }
    }
  }' \
  --region ap-south-1
```

## Dead Letter Queues — Handle Failures Gracefully

Every event-driven system needs a failure path. Messages that fail processing repeatedly go to a Dead Letter Queue for inspection and manual reprocessing.

The complete failure handling flow:

    Message arrives in SQS queue
        ↓
    Lambda consumer picks it up
        ↓
    Processing fails (downstream service down, parsing error, etc.)
        ↓
    Message returns to queue (visibility timeout expires)
        ↓
    Retried 3 times (maxReceiveCount = 3)
        ↓
    Moved to DLQ automatically
        ↓
    CloudWatch alarm on DLQ depth → SNS alert → engineer investigates

```bash
## Alert when messages land in DLQ
aws cloudwatch put-metric-alarm \
  --alarm-name dlq-messages-detected \
  --metric-name ApproximateNumberOfMessagesVisible \
  --namespace AWS/SQS \
  --dimensions Name=QueueName,Value=swiggy-fraud-queue-dlq \
  --statistic Sum \
  --period 60 \
  --threshold 1 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --evaluation-periods 1 \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:devops-alerts \
  --region ap-south-1
```

## SQS + ASG — Self-Regulating Processing Pipeline

The most powerful pattern for batch and background processing: SQS queue depth drives Auto Scaling Group size automatically.

    Orders land in SQS queue
        ↓
    CloudWatch monitors ApproximateNumberOfMessages
        ↓
    Queue depth > 1,000 → alarm fires → ASG adds 5 EC2 workers
    Queue depth < 100  → alarm fires → ASG removes workers down to minimum

    Result: worker fleet automatically matches workload volume
    3 AM quiet → 2 workers running
    Dinner rush → 20 workers running
    Cost tracks workload exactly

## Trade-offs and When to Choose Each Service

| Pattern | SQS | SNS | EventBridge | Kinesis |
|---|---|---|---|---|
| Message persistence | Yes — until consumed | No | No | Yes — 1-365 days |
| Consumers per message | One | All subscribers | All matching targets | All shards |
| Replay | No | No | Via archive | Yes |
| AWS event reactions | No | No | Yes — native | No |
| Throughput | Unlimited | Unlimited | Unlimited | Per shard |
| Best for | Work queues | Fan-out notifications | AWS event reactions | High-volume streams |

## Production Implementation Guidelines

Follow these patterns to build a resilient event-driven system:

* Start with SQS + Lambda for any new background processing job. This is the lowest-risk, easiest-to-operate combination.
* Use SNS fan-out to SQS when multiple services need the same event. Never let services call each other directly for async events.
* Enable long polling (ReceiveMessageWaitTimeSeconds=20) on every SQS queue. Short polling wastes API calls and adds latency.
* Set Dead Letter Queue maxReceiveCount to 3. Alert on DLQ depth going above zero. A message in the DLQ always means a bug or a downstream failure.
* Use EventBridge for AWS infrastructure events. Do not write Lambda functions to poll CloudTrail — EventBridge delivers the same events in under 60 seconds with zero polling.
* Design every Lambda consumer to be idempotent. Standard SQS delivers at-least-once. Your consumer will process the same message more than once. Handle it.

> 📌 **References and Further Reading**
>
> * [Amazon SQS developer guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) — visibility timeout, FIFO, and DLQ patterns
> * [EventBridge patterns](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html) — event filtering and routing reference
> * [Kinesis Data Streams vs SQS](https://aws.amazon.com/kinesis/data-streams/faqs/) — AWS's own comparison
