---
title: "ECS, Lambda, and Serverless for Cloud Engineers"
slug: "containers-serverless-cloud-engineering"
tags: "ECS,FARGATE,LAMBDA,API-GATEWAY,SERVERLESS,ECR"
description: "Learn to deploy containers on ECS Fargate and functions on Lambda, and choose the right compute model for any workload."
primaryKeyword: "aws-ecs-lambda-serverless"
---

## Understanding Why One Compute Model Never Fits Everything

An engineer at acme-payments ships a Docker image for the payments-api
service. It needs to run continuously behind a load balancer, hold a
predictable amount of memory, and keep a long-lived connection pool to
Postgres open. The same team also needs a function that runs for 200
milliseconds every time a file lands in an S3 bucket - spinning up a
container and keeping it warm all day for that would waste money for
nothing.

Neither compute model is wrong. They solve different shapes of problem. A
service that needs to run continuously, hold long-lived connections, or
requires predictable resource allocation is often a strong fit for
ECS/Fargate. A short-lived, event-driven workload that benefits from
automatic scaling and scaling to zero is often a strong fit for Lambda.
Picking the wrong one shows up months later as either a huge idle compute
bill or a service straining against a 15-minute execution limit it was
never designed to work within.

This module builds both compute models end to end - containers on ECS
Fargate, functions on Lambda, the API Gateway front door that exposes
Lambda to the internet, and the decision framework for choosing between
them on your next project.

## Understanding ECS Task Definitions, Tasks, and Services

If you already know Docker, ECS adds very little that is genuinely new -
most of it maps directly onto commands you already run.

* A **Task Definition** is your `docker run` command, saved as versioned AWS
  config - which image, how much CPU and memory, which ports, which IAM
  roles
* A **Task** is one running container started from that Task Definition -
  the ECS equivalent of a single `docker run` execution
* A **Service** keeps a target number of tasks running continuously,
  restarting any that crash - the ECS equivalent of `docker-compose`
  keeping containers alive, except it also integrates with a load balancer

```json
{
  "family": "acme-payments-api",
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "512",
  "memory": "1024",
  "containerDefinitions": [
    {
      "name": "payments-api",
      "image": "123456789012.dkr.ecr.ap-south-1.amazonaws.com/payments-api:latest",
      "portMappings": [{ "containerPort": 8080 }]
    }
  ]
}
```

> **Note:** `cpu` and `memory` here are for the whole Task, not per
> container. `512` CPU units equals 0.5 vCPU - Fargate bills you for
> exactly this much, whether the container is busy or idle.

### Choosing Fargate vs the EC2 launch type

* **Fargate** - you define the container's CPU and memory, AWS runs it on
  infrastructure you never see. No servers to patch, no cluster capacity to
  plan. Scaling means changing task count, nothing else.
* **EC2 launch type** - you provision the EC2 instances that form the
  cluster yourself, and ECS places containers onto them. You own patching,
  instance sizing, and cluster capacity planning in exchange for access to
  specific instance types, GPUs, or Reserved Instance pricing.

> 💡 **Tip:** Default to Fargate for new workloads. Reach for the EC2
> launch type only when you have a concrete reason - GPU instances, deep
> Reserved Instance savings already committed, or a compliance requirement
> around physical instance isolation.

## Understanding ECS Task Role vs Execution Role

This is the single most confused pair of concepts in ECS, and it comes up
in nearly every production incident involving permissions.

* The **Execution Role** is used by the ECS agent itself, before your
  container code ever runs - to pull the image from ECR and to push logs
  to CloudWatch. Your application code never touches this role.
* The **Task Role** is used by your application code while it runs - to
  call S3, DynamoDB, or any other AWS API your container needs.

    ECS Task starting up
        |
    Execution Role -> pulls image from ECR
    Execution Role -> creates the CloudWatch log stream
        |
    Container starts running
        |
    Task Role -> your app code calls S3, DynamoDB, SQS, etc.

> 📌 **Remember:** If a task fails to even start, with an error about
> pulling the image or writing logs, the Execution Role is missing a
> permission. If the task starts fine but your application code gets an
> `AccessDenied` calling S3 or DynamoDB, the Task Role is missing a
> permission. Checking the wrong role wastes the first ten minutes of most
> ECS permission incidents.

```json
{
  "family": "acme-payments-api",
  "executionRoleArn": "arn:aws:iam::123456789012:role/ecsTaskExecutionRole",
  "taskRoleArn": "arn:aws:iam::123456789012:role/paymentsApiTaskRole",
  "containerDefinitions": [ { "name": "payments-api" } ]
}
```

> 🔴 **Common Mistake:** Engineers attach S3 or DynamoDB permissions to the
> Execution Role instead of the Task Role, assuming "it's the role on the
> task definition" is enough. The container's own API calls run under the
> Task Role specifically - putting application permissions on the
> Execution Role does nothing for your app code, and leaves the actual
> Task Role under-permissioned.

## Deploying a Service Behind an Application Load Balancer

An ECS Service on its own has no public entry point. Traffic reaches it
through an Application Load Balancer, which also handles the part of
container networking that used to require manual bookkeeping.

### Why dynamic port mapping matters

Running several containers on one host used to mean tracking which
container landed on which random port by hand. With the `awsvpc` network
mode Fargate uses, every task gets its own elastic network interface with
its own private IP, so this problem mostly disappears - but the same
underlying mechanism still applies when tasks register with a Target Group.
Each task registers itself and its assigned port automatically. When a task
stops, the ALB removes it from rotation immediately.

    ALB
     |
    Target Group: payments-api-tg
     |
     +-- Task 1 (10.0.1.12:8080) -- healthy -- receiving traffic
     +-- Task 2 (10.0.1.45:8080) -- healthy -- receiving traffic
     +-- Task 3 (10.0.1.51:8080) -- draining -- being replaced

Health checks are configured on the Target Group, not on the Service or the
Task Definition. A task only starts receiving traffic once its health check
passes, and the ALB stops routing to it the instant a check fails.

### End-to-end deployment - Docker build to running Fargate service

> **Note:** Prerequisites for this deployment: a VPC with private subnets,
> an ALB with a listener and target group, security groups allowing the
> ALB to reach the tasks, and the Execution Role and Task Role from the
> previous section must already exist. This section wires a container
> image into that infrastructure - it does not create the infrastructure
> itself.

```bash
## Authenticate Docker to ECR - token is valid for 12 hours
aws ecr get-login-password --region ap-south-1 | \
  docker login --username AWS --password-stdin \
  123456789012.dkr.ecr.ap-south-1.amazonaws.com

## Build the image from the Dockerfile in the current directory
docker build -t payments-api:latest .

## Tag it with the full ECR repository URI
docker tag payments-api:latest \
  123456789012.dkr.ecr.ap-south-1.amazonaws.com/payments-api:latest

## Push - this is the image the Task Definition above references
docker push 123456789012.dkr.ecr.ap-south-1.amazonaws.com/payments-api:latest
```

```bash
## Register the Task Definition from the JSON shown earlier
aws ecs register-task-definition \
  --cli-input-json file://payments-api-taskdef.json \
  --region ap-south-1

## Create the Service - keeps 2 tasks running, wired to the ALB target group
aws ecs create-service \
  --cluster acme-payments-cluster \
  --service-name payments-api-service \
  --task-definition acme-payments-api \
  --desired-count 2 \
  --launch-type FARGATE \
  --load-balancers targetGroupArn=arn:aws:elasticloadbalancing:ap-south-1:123456789012:targetgroup/payments-api-tg/abc123,containerName=payments-api,containerPort=8080 \
  --network-configuration 'awsvpcConfiguration={subnets=[subnet-0a1b2c],securityGroups=[sg-0d4e5f],assignPublicIp=DISABLED}' \
  --region ap-south-1
```

> **Note:** `assignPublicIp=DISABLED` keeps the tasks in a private subnet,
> reachable only through the ALB - the same pattern you would use for any
> EC2-based web tier sitting behind a load balancer.

## Understanding Lambda's Event-Driven Execution Model

Lambda is AWS's serverless compute service. You write a function, tell AWS
what triggers it, and AWS runs it on demand - no servers to provision, no
capacity to plan ahead of time. You pay for the milliseconds your code
actually executes, not for idle time.

    EC2 / ECS - always on:            Lambda - on demand:
    Runs continuously                 Event arrives
        |                                  |
    You pay even when idle             Lambda starts, runs, returns
        |                                  |
    You manage capacity                Shuts down - pay only for that time

Every Lambda invocation is bound by two hard limits that decide whether
Lambda is even the right tool for a given task:

* **Maximum execution time is 900 seconds (15 minutes).** Anything longer
  belongs on ECS, Fargate, or EC2 - there is no way to extend this.
* **Memory is the only performance knob, from 128 MB to 10 GB.** Lambda has
  no separate CPU setting - allocating more memory proportionally
  increases the CPU and network bandwidth available to your function.

> 📌 **Remember:** If a task might run past 15 minutes, or needs a
> persistent process holding state between requests, Lambda is the wrong
> tool from the start. Reach for ECS or Fargate instead of trying to work
> around the timeout.

## Wiring Up the Triggers That Invoke Lambda

Lambda code never runs on its own - something has to invoke it. The trigger
you choose also decides how Lambda behaves when it fails.

| Trigger | Typical Use | Invocation Type |
|:---|:---|:---|
| API Gateway | Public HTTP APIs | Synchronous - caller waits |
| S3 | React to a file upload | Asynchronous - S3 moves on |
| SQS | Process queued messages | Poll-based - Lambda pulls batches |
| EventBridge | Scheduled jobs, event routing | Asynchronous |
| DynamoDB Streams | React to a table change | Poll-based - ordered per shard |

The distinction between synchronous and asynchronous matters most when
something goes wrong:

* **Synchronous** (API Gateway, an SDK call, an ALB) - the caller is
  actively waiting. If Lambda throttles or errors, the caller gets the
  error back immediately and must decide whether to retry.
* **Asynchronous** (S3, SNS, EventBridge) - the caller fires the event and
  moves on. Lambda retries automatically for a period of time, and if every
  retry fails, the event lands in a **Dead Letter Queue** for you to
  inspect later.
* **Poll-based** (SQS, DynamoDB Streams, Kinesis) - Lambda itself polls the
  source and pulls batches of records to process, rather than being pushed
  to directly.

```python
import json

def lambda_handler(event, context):
    """
    Triggered by S3 whenever a new object is created in the upload bucket.
    event['Records'] can contain more than one file if several uploads
    happened close together - always loop, never assume a single record.
    """
    for record in event["Records"]:
        bucket = record["s3"]["bucket"]["name"]
        key = record["s3"]["object"]["key"]
        print(f"Processing {key} from {bucket}")
        # Real logic - generate a thumbnail, extract metadata, etc.

    return {"statusCode": 200, "body": json.dumps({"processed": len(event["Records"])})}
```

> 💡 **Tip:** For SQS specifically, set the queue's visibility timeout to
> at least 6 times your Lambda's timeout. If Lambda is still processing a
> message when visibility expires, SQS makes the message visible again and
> a second Lambda invocation can pick up the same message - a subtle bug
> that shows up as duplicate processing under load.

## Fixing Cold Starts Without Overpaying

Lambda shuts an instance down after it finishes handling requests. The next
invocation on a fresh instance has to load your code, load dependencies,
and run any initialization logic outside the handler - before it can even
start your actual function. That startup delay is a **cold start**.

    New instance needed:
    Load code and dependencies
        |
    Run init code outside the handler   <- the slow part
        |
    Run your handler function

The first request on a new instance pays this cost. Every following request
on that same warm instance is fast. Cold starts hurt most for runtimes with
heavy startup work - Java and .NET in particular, because of JVM and CLR
initialization.

* **Provisioned Concurrency** keeps a set number of instances pre-warmed
  and ready before any request arrives, at the cost of paying for that idle
  capacity even when no traffic is coming in. Use it for user-facing APIs
  where a slow first response is genuinely unacceptable.
* **SnapStart** is available for supported Lambda runtimes, including
  selected Java, Python, and .NET versions - check current AWS
  documentation for which versions qualify before relying on it. It takes
  a snapshot of a fully initialized instance once, when you publish a new
  version, and restores from that snapshot on future cold starts instead
  of re-running Init. There is no code change required, and it can cut
  cold starts by up to 10x on supported runtimes.

> 🔴 **Common Mistake:** Teams reach for Provisioned Concurrency by default
> because it is the more familiar knob, and end up paying for idle warm
> instances around the clock. If your runtime supports SnapStart, try that
> first - it solves the same problem for free before you pay for
> Provisioned Concurrency.

## Reaching Private Resources - Lambda Inside a VPC

By default, Lambda runs inside an AWS-owned VPC that has no route into your
own private network. Public AWS services like DynamoDB and S3 work fine
from here. A private RDS instance or ElastiCache cluster does not, because
Lambda simply has no network path to reach it.

    Default Lambda (AWS-owned VPC):
    Lambda -> DynamoDB (public endpoint)   works
    Lambda -> Private RDS                  cannot reach - no route exists
    Lambda -> ElastiCache                  cannot reach - no route exists

Deploying Lambda into your own VPC fixes this. You specify a VPC, subnets,
and security groups, and AWS attaches an **Elastic Network Interface (ENI)**
to the function in your private subnet, giving it a private IP that can
reach RDS or ElastiCache directly - provided their security groups allow
inbound traffic from Lambda's security group.

    Lambda Function (deployed into your VPC)
        |
    ENI in a private subnet - private IP inside your VPC
        |
    Amazon RDS (same VPC, same subnet group - now reachable)

> 📌 **Remember:** Attaching an ENI used to add a meaningful cold-start
> penalty, since Lambda had to provision networking before it could even
> start your code. AWS has significantly improved ENI provisioning speed
> over time, but a VPC-attached function still has more moving parts at
> cold start than one running outside a VPC - factor that into your
> comparison, and verify current behavior for your runtime if latency is
> critical, since this is an area AWS continues to actively improve.

If many concurrent Lambda invocations each try to open their own database
connection, a database can run out of connections quickly - RDS Proxy
solves this by pooling connections centrally so Lambda's connection count
never overwhelms the database directly, which is worth setting up
alongside any VPC-attached Lambda that talks to RDS at meaningful scale.

## Fronting Lambda with API Gateway

A Lambda function has no public URL of its own. To call it from a browser
or mobile app, you put API Gateway in front of it.

* **REST API** - the original, feature-rich option: request/response
  transformation, usage plans, API keys, and the widest integration
  surface.
* **HTTP API** - a newer, lighter-weight option covering the common case -
  lower latency, lower cost, simpler configuration - but with a smaller
  feature set than REST API.

> 💡 **Tip:** Default to HTTP API for a new Lambda-backed service unless
> you specifically need a REST API feature like request validation, usage
> plans, or API keys - it is cheaper and faster for the common case.

### Choosing how to expose Lambda

* **HTTP API** - default choice for a simple Lambda-backed HTTP workload
* **REST API** - reach for it when you need a specific advanced feature -
  usage plans, API keys, request validation, or the widest integration set
* **Application Load Balancer** - use this when Lambda is one backend
  among several load-balanced targets, sitting alongside EC2 or ECS behind
  the same ALB
* **Lambda Function URL** - the simplest option, a direct HTTPS endpoint
  on the function itself with no API Gateway in front at all. Good for a
  single-purpose endpoint, a webhook receiver, or internal tooling that
  does not need API Gateway's routing, throttling, or auth layer

### Lambda proxy integration

With proxy integration, API Gateway passes the entire HTTP request through
to Lambda as a single event object - method, path, headers, query string,
and body all included - and expects Lambda to return a specific response
shape back.

```python
def lambda_handler(event, context):
    """
    Lambda proxy integration hands the full request to your function.
    You are responsible for returning statusCode, headers, and body -
    API Gateway does not reshape the response for you.
    """
    method = event.get("httpMethod")
    path = event.get("path")

    if method == "GET" and path == "/payments":
        return {
            "statusCode": 200,
            "headers": {"Content-Type": "application/json"},
            "body": "[]"
        }

    return {"statusCode": 404, "body": "Not found"}
```

### Authorizing requests

* **IAM authorization** - for internal AWS services and applications
  calling with AWS credentials, no login flow needed
* **Cognito authorizer** - validates a JWT issued by a Cognito User Pool,
  the standard fit for mobile and web app users
* **Lambda authorizer** - your own function that runs before the request
  reaches the backend, for custom auth logic API Gateway does not support
  natively

## Managing Images with Amazon ECR

Every container running on ECS in this module pulls its image from Amazon
ECR - AWS's private container registry with IAM integration. Enable
scan-on-push, shown below, or enhanced scanning if you want images
automatically assessed for known vulnerabilities on every push.

```bash
## Create a repository once, with scan-on-push enabled
aws ecr create-repository \
  --repository-name payments-api \
  --image-scanning-configuration scanOnPush=true \
  --region ap-south-1
```

Left unmanaged, an ECR repository accumulates every image you ever pushed,
and storage cost climbs quietly in the background. A **lifecycle policy**
keeps only the images you actually need.

```json
{
  "rules": [
    {
      "rulePriority": 1,
      "description": "Keep only the last 10 images",
      "selection": {
        "tagStatus": "any",
        "countType": "imageCountMoreThan",
        "countNumber": 10
      },
      "action": { "type": "expire" }
    }
  ]
}
```

```bash
aws ecr put-lifecycle-policy \
  --repository-name payments-api \
  --lifecycle-policy-text file://ecr-lifecycle-policy.json \
  --region ap-south-1
```

> 🔴 **Common Mistake:** When an ECS task fails to pull its image, the
> instinct is to check network configuration first. Almost always the real
> cause is a missing `ecr:GetDownloadUrlForLayer` or `ecr:BatchGetImage`
> permission on the Execution Role - check IAM before you check
> networking.

## Choosing Between ECS, Lambda, and EC2 for a Given Workload

None of these three replace each other - they fit different traffic and
duration shapes.

| Signal | Best Fit |
|:---|:---|
| Long-running process, persistent connections, predictable traffic | ECS / Fargate |
| Short task under 15 minutes, event-driven, spiky or idle traffic | Lambda |
| Specific hardware (GPU), full OS access, legacy software | EC2 |
| Needs to scale to zero when idle | Lambda |
| Runs continuously regardless of traffic | ECS / Fargate |

**A concrete comparison - acme-payments' two real workloads:**

* `payments-api` runs continuously, holds a warm database connection pool,
  and serves steady traffic all day - Fargate behind an ALB, exactly as
  built earlier in this module.
* `receipt-thumbnail-generator` fires only when a customer uploads a
  receipt image to S3, runs for under two seconds, and sits idle the rest
  of the time - Lambda, triggered directly by the S3 event, paying only
  for the seconds it actually executes.

Running the thumbnail generator on ECS would mean paying for an idle
container around the clock for a job that fires a few hundred times a day.
Running payments-api on Lambda would mean fighting the 15-minute limit and
rebuilding a connection pool on every cold start. The workload shape
decides the compute model, not personal preference.

## Hands-on Lab - From Docker Image to Two Running Compute Models

This lab builds both patterns from this module against the same
application - an ECS Fargate service behind an ALB, and a Lambda function
triggered by S3 - so you can see the operational differences directly.

1. Build and push the container image to ECR:

```bash
aws ecr create-repository --repository-name payments-api --region ap-south-1

aws ecr get-login-password --region ap-south-1 | \
  docker login --username AWS --password-stdin \
  123456789012.dkr.ecr.ap-south-1.amazonaws.com

docker build -t payments-api:latest .
docker tag payments-api:latest \
  123456789012.dkr.ecr.ap-south-1.amazonaws.com/payments-api:latest
docker push 123456789012.dkr.ecr.ap-south-1.amazonaws.com/payments-api:latest
```

2. Register the Task Definition and create the cluster:

```bash
aws ecs create-cluster --cluster-name acme-payments-cluster --region ap-south-1

aws ecs register-task-definition \
  --cli-input-json file://payments-api-taskdef.json \
  --region ap-south-1
```

3. Create the Service, wired to an existing ALB target group:

> **Note:** This step assumes the VPC, private subnets, ALB, listener,
> target group, and security groups already exist - built the same way as
> in the AWS Load Balancers module. If you have not built that
> infrastructure yet, create it first; this command only attaches the
> container to infrastructure that is already there.

```bash
aws ecs create-service \
  --cluster acme-payments-cluster \
  --service-name payments-api-service \
  --task-definition acme-payments-api \
  --desired-count 2 \
  --launch-type FARGATE \
  --load-balancers targetGroupArn=arn:aws:elasticloadbalancing:ap-south-1:123456789012:targetgroup/payments-api-tg/abc123,containerName=payments-api,containerPort=8080 \
  --network-configuration 'awsvpcConfiguration={subnets=[subnet-0a1b2c],securityGroups=[sg-0d4e5f],assignPublicIp=DISABLED}' \
  --region ap-south-1
```

4. Confirm both tasks pass their health check:

```bash
aws ecs describe-services \
  --cluster acme-payments-cluster \
  --services payments-api-service \
  --region ap-south-1
## Expected: "runningCount": 2, "desiredCount": 2
```

5. Package and deploy the Lambda thumbnail function:

```bash
cat > thumbnail.py << 'EOF'
def lambda_handler(event, context):
    for record in event["Records"]:
        key = record["s3"]["object"]["key"]
        print(f"Generating thumbnail for {key}")
    return {"statusCode": 200}
EOF

zip thumbnail.zip thumbnail.py

aws lambda create-function \
  --function-name receipt-thumbnail-generator \
  --runtime python3.12 \
  --role arn:aws:iam::123456789012:role/receiptThumbnailRole \
  --handler thumbnail.lambda_handler \
  --zip-file fileb://thumbnail.zip \
  --timeout 30 \
  --memory-size 256 \
  --region ap-south-1
```

6. Grant S3 permission to invoke the function, then wire up the trigger:

```json
## s3-notification.json - triggers Lambda on every new object in the bucket
{
  "LambdaFunctionConfigurations": [
    {
      "LambdaFunctionArn": "arn:aws:lambda:ap-south-1:123456789012:function:receipt-thumbnail-generator",
      "Events": ["s3:ObjectCreated:*"]
    }
  ]
}
```

```bash
## S3 needs explicit permission to invoke this specific Lambda
aws lambda add-permission \
  --function-name receipt-thumbnail-generator \
  --statement-id s3-trigger \
  --action lambda:InvokeFunction \
  --principal s3.amazonaws.com \
  --source-arn arn:aws:s3:::acme-payments-receipts \
  --region ap-south-1

## Configure the bucket to invoke Lambda on every new object
aws s3api put-bucket-notification-configuration \
  --bucket acme-payments-receipts \
  --notification-configuration file://s3-notification.json
```

7. Trigger it for real and check the logs:

```bash
echo "test receipt" > receipt.jpg
aws s3 cp receipt.jpg s3://acme-payments-receipts/receipt.jpg

aws logs tail /aws/lambda/receipt-thumbnail-generator --since 2m --region ap-south-1
## Expected: a log line showing "Generating thumbnail for receipt.jpg"
```

8. Clean up everything created in this lab:

```bash
aws ecs delete-service --cluster acme-payments-cluster --service payments-api-service --force --region ap-south-1
aws ecs delete-cluster --cluster acme-payments-cluster --region ap-south-1

aws lambda delete-function --function-name receipt-thumbnail-generator --region ap-south-1

aws ecr delete-repository --repository-name payments-api --force --region ap-south-1
```

## Quick Reference and Common Mistakes

| Task | Command |
|:---|:---|
| Push an image to ECR | `docker push <ecr-uri>:<tag>` |
| Register a Task Definition | `aws ecs register-task-definition` |
| Create an ECS Service | `aws ecs create-service` |
| Check Service health | `aws ecs describe-services` |
| Create a Lambda function | `aws lambda create-function` |
| Invoke a Lambda function manually | `aws lambda invoke` |
| Grant S3 permission to invoke Lambda | `aws lambda add-permission` |
| Tail Lambda logs | `aws logs tail /aws/lambda/<name>` |

Putting application permissions on the Execution Role instead of the Task
Role is the most common ECS permissions mistake. The Execution Role only
covers what the ECS agent does before your code runs - pulling the image
and writing logs. Anything your application code itself needs to call
belongs on the Task Role.

Running a steady, always-on service on Lambda fights the platform instead
of using it. A 15-minute hard limit and a cold-start penalty on every new
instance are the wrong trade-offs for a service that needs to hold a
database connection pool open all day. That workload belongs on ECS or
Fargate.

Running a rarely-invoked, short-lived task on ECS wastes money quietly. A
Fargate task billed by the second still needs to exist and often stays
running continuously as a Service, even when nothing is happening. An
event-driven task that fires occasionally and finishes in seconds is
exactly what Lambda is priced for.

Reaching for Provisioned Concurrency before checking whether your runtime
supports SnapStart means paying for idle warm instances you might not need.
SnapStart addresses the same cold-start problem at no additional cost on
supported runtime versions - check whether yours qualifies and try that
first, and only add Provisioned Concurrency if latency is still not
acceptable.

Deploying Lambda into a VPC without also solving the connection-count
problem is a common oversight. Lambda can scale to a large number of
concurrent executions, each potentially opening its own database
connection - RDS Proxy pools those connections centrally so the database
itself never sees more connections than it can handle.

Skipping an ECR lifecycle policy lets storage cost grow silently. Every
push adds a new image, and without a policy to expire old ones, a
repository that started with a handful of tags can end up holding years of
history nobody ever pulls again.

Assuming REST API and HTTP API are interchangeable defaults leads to
overpaying and adding latency for the common case. HTTP API is cheaper and
faster for a typical Lambda-backed endpoint - reach for REST API
specifically when you need a feature it does not have, like usage plans or
built-in request validation.

