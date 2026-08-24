---
title: "Reliability Architecture and Design Patterns"
slug: "senior-sre-reliability-architecture"
tags: "SRE,RELIABILITY,ARCHITECTURE,DISTRIBUTED-SYSTEMS,KUBERNETES"
description: "Learn to design systems that are reliable before they are built - architecture reviews, failure mode analysis, PRR, RTO/RPO, multi-region design, and graceful degradation."
primaryKeyword: "reliability architecture sre"
---

## Reliability Architecture and Design Patterns

The Zerodha trading platform processed 4 million orders on a single IPL final day. Six weeks before that, a senior SRE sat in a design review for the new order routing service and asked one question: "What happens to in-flight orders if this service restarts mid-transaction?" The engineer who built it had not thought about it. The answer led to a fundamental change in how state was persisted. That one question, asked six weeks early, prevented a P0 that would have hit during the highest-traffic day of the year.

This is what senior SREs do. They do not just respond to incidents - they prevent entire categories of incidents by being in the right room at the right time, asking the right questions, and having the technical vocabulary to influence design before the first line of code is written.

The previous modules in this roadmap taught tools and practices for operating reliable systems. This module teaches the upstream skill: designing systems that are reliable from the start. Architecture review, failure mode analysis, Production Readiness Reviews, RTO and RPO design, multi-region architecture, and graceful degradation.

### Why design-time reliability is worth 10x more than operational reliability

Every reliability problem caught at design time costs one hour of conversation. The same problem caught at code review costs one day of rework. Caught in staging, one week of firefighting. Caught in production, one month of incidents, postmortems, and remediation.

A senior SRE who reviews designs and shapes architecture decisions pays for their salary in a single prevented P0. This is why the most effective SREs are not the fastest at incident response - they are the ones who make incidents rare.

## Architecture Review from a Reliability Perspective

A software engineer reads a design document looking for correctness. A senior SRE reads the same document looking for failure modes. These are fundamentally different questions. Software engineers are trained to think about the happy path. SREs are trained to think about the unhappy path first.

### The 5 questions every SRE asks in a design review

Before reading any design document in detail, an SRE must be able to answer five questions. If the document does not address them, those are your comments.

**Question 1: What is the SLO for this service?**

If the design does not specify an SLO, it has no reliability requirement. Without a reliability requirement, there is no basis for any architecture decision - no way to know if two nines or four nines is appropriate, no way to evaluate whether adding a cache is worth the complexity. Ask this first. If the engineer does not have an answer, help them derive one before reviewing anything else.

**Question 2: What is the critical path?**

Every service has a critical path - the sequence of operations that must succeed for the core user action to complete. Everything else is optional. A Swiggy food order has a critical path: menu fetch, cart update, payment processing, order placement. Everything else - recommendations, promotional banners, loyalty points - is not on the critical path. Map it explicitly. Every component on it is a potential single point of failure. Every component off it is a candidate for graceful degradation.

**Question 3: What are the single points of failure?**

A **single point of failure (SPOF)** is any component whose failure causes the entire system to fail. Finding SPOFs is the most valuable thing you can do in a design review.

    Common SPOF patterns to look for:

    Single database instance      -> Entire service fails if DB crashes
    Synchronous external call     -> Service fails if external API is slow
    Shared cache with no fallback -> Service fails if cache is unavailable
    Single-region deployment      -> Regional outage takes down everything
    Config loaded once at startup -> Cannot update config without restart

**Question 4: What happens when each dependency fails?**

Draw a dependency map. For each dependency ask: what does this service do if this dependency is unavailable? If the answer is "it fails immediately", that is a hard dependency. If the answer is "it degrades gracefully", that is a soft dependency. Hard dependencies on the critical path are existential risks. The design should have a plan for each one.

**Question 5: How does this service get deployed and rolled back?**

If the engineer has not thought about rollback at design time, they will not have a working rollback procedure at 3 AM during an incident. The rollback strategy is not a nice-to-have - it is a reliability requirement.

```bash
## Questions to put in design review comments for every external dependency

## 1. What is the timeout on this call?
## 2. What happens if it takes 30 seconds instead of 300ms?
## 3. What is the retry strategy?
## 4. Is there a circuit breaker?
## 5. What is the fallback if this is unavailable?

## For every database in the design:
## 1. Is this a single instance or replicated?
## 2. What is the failover time if the primary goes down?
## 3. What happens to in-flight transactions during failover?
## 4. What is the backup and recovery procedure?

## For every queue or async component:
## 1. What is the max queue depth before the producer blocks?
## 2. What happens to messages if the consumer is down for 2 hours?
## 3. Is message processing idempotent (safe to retry)?
```

### A worked example - reading a design document as an SRE

Here is a simplified design document. Read it as an SRE would:

    Design: PhonePe Notification Service

    The notification service receives events from the payment service
    via an HTTP call. It looks up the user's notification preferences
    from the preferences database, then sends the notification via
    the Twilio SMS API or Firebase push notification API.

    The service will be deployed as a single replica initially
    and scaled up based on load.

An SRE reading this immediately sees five problems:

* **Synchronous HTTP call from payment service** - If the notification service is slow, it slows down payment processing. Payments should never wait for notifications. This must be async via a queue.
* **Single replica initially** - Any restart causes notification delivery failures. A node drain takes it to zero replicas.
* **Two external API dependencies (Twilio and Firebase)** - Both are third-party services. What happens if Twilio is down? Does the notification fail silently? Get retried?
* **Preferences database** - What happens if this is unavailable? Does the notification fail or fall back to a default?
* **No mention of idempotency** - If the payment service retries the HTTP call, does the user get two SMS notifications?

None of these are the engineer's fault - they were focused on the happy path. This is exactly why design reviews with SRE involvement exist.

## Failure Mode and Effects Analysis

**FMEA** is a systematic technique for identifying every way a system can fail before it does. It originated in aerospace engineering (NASA used it for Apollo) and is now standard practice in senior SRE work.

For every component in your system, list every way it can fail, estimate the probability and impact, and identify what would detect it and how to mitigate it.

### Building an FMEA for a microservices architecture

Create a worksheet with these columns. Probability and Impact are scored 1-5. Detectability is scored 1 (easy to detect) to 5 (hard to detect).

| Component | Failure Mode | Prob | Impact | Detect | RPN | Mitigation | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Payment DB | Primary node crash | 2 | 5 | 2 | 20 | Multi-AZ, auto-failover | TODO |
| Payment DB | Disk full | 3 | 5 | 4 | 60 | Storage autoscaling, alert at 80% | TODO |
| Twilio API | HTTP 500 responses | 3 | 4 | 2 | 24 | Retry with backoff, fallback to Firebase | TODO |
| Twilio API | Latency spike >5s | 3 | 4 | 3 | 36 | 500ms timeout + circuit breaker | TODO |
| Redis cache | Connection pool full | 3 | 3 | 2 | 18 | Pool size increase, alert on saturation | DONE |
| Redis cache | Cache eviction under load | 4 | 2 | 1 | 8 | Increase memory allocation | DONE |

RPN = Probability x Impact x Detectability. Higher RPN = higher priority reliability investment.

```bash
## Use FMEA output to drive design conversations

## "Payment DB disk full" has RPN 60 - the highest risk item
## This means the design MUST address storage autoscaling before launch

## Check current disk usage trend for the database
aws cloudwatch get-metric-statistics \
    --namespace AWS/RDS \
    --metric-name FreeStorageSpace \
    --dimensions Name=DBInstanceIdentifier,Value=prod-payment-db \
    --start-time $(date -u -d '7 days ago' +%Y-%m-%dT%H:%M:%S) \
    --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
    --period 3600 \
    --statistics Minimum \
    --region ap-south-1

## Project when disk will run out based on weekly trend
## If FreeStorage went from 50GB to 40GB in 7 days,
## you have approximately 35 days of runway at current growth rate
## This is the concrete data for your design review comment
```

### Using FMEA to make the business case for reliability investment

After building the FMEA, sort by RPN descending. The top items are your highest priority reliability investments. This gives you a data-driven argument for why certain reliability work should happen before certain feature work.

Present it as: "The Payment DB disk full scenario has RPN 60. If it happens, it is a total payment outage. We have no mitigation in place. This is our highest reliability risk and should be addressed before the feature launch."

That conversation is much easier to have with a spreadsheet than with a gut feeling.

## Production Readiness Review - The Gate Before Go-Live

A **Production Readiness Review (PRR)** is a structured checklist-based review that every service must pass before it joins the on-call rotation. It is not a bureaucratic checkbox exercise - it is a reliability conversation that ensures the team has thought through every dimension of operating the service safely at 3 AM.

The goal is not to block deployment. It is to ensure that when something goes wrong, the on-call engineer has the tools, knowledge, and runbooks to diagnose and fix it without causing more damage.

### The five PRR domains

**Domain 1 - Observability:** The service must be observable before it is deployed. If you cannot see what it is doing, you cannot debug it when it breaks.

* SLOs defined, approved by product stakeholders, and implemented as Prometheus recording rules
* Four Golden Signals (Latency, Traffic, Errors, Saturation) visible on an on-call dashboard
* Multi-window multi-burn-rate alerts configured and tested in staging
* Structured logging with correlation IDs and trace IDs
* Every alert has a runbook linked in the alert annotation

**Domain 2 - Capacity:** The service must have been load tested before production.

* Load tested at 2x expected peak traffic (peaks are always underestimated)
* Resource requests and limits set based on VPA recommendations from the load test
* HPA configured for stateless services, VPA for stateful
* Database connection pool sized for peak load, measured during load test
* Pod Disruption Budget set so at least one replica survives any voluntary disruption

**Domain 3 - Reliability:** The service must handle failures gracefully.

* Hard and soft dependencies documented
* Circuit breakers configured for all hard external dependencies
* Timeouts set on every external call - no unbounded waits anywhere
* Retry logic with exponential backoff and jitter (not naive retry loops)
* Graceful degradation implemented for every soft dependency
* Rollback procedure documented and tested in staging

**Domain 4 - Operability:** The on-call engineer must be able to operate the service without the author present.

* Runbook written for every alert that can fire
* On-call rotation assigned and trained on the service
* Deployment procedure documented including expected duration and rollback trigger criteria
* On-call handoff template populated with service-specific context

**Domain 5 - Security:** Secrets in a secrets manager (not environment variables), network policies applied, RBAC minimal, container runs as non-root.

```bash
## PRR as a GitHub issue with checkboxes - create one per service pre-launch

## Example PRR tracking issue

## == OBSERVABILITY ==
## - [ ] SLO defined: availability 99.9%, latency p99 < 500ms
## - [ ] Approved by: product-manager@company.com, eng-lead@company.com
## - [ ] Four Golden Signals dashboard: https://grafana.internal/d/xxx
## - [ ] Burn rate alerts: fast (1h/5%), medium (6h/2%) - tested in staging
## - [ ] Every alert has runbook URL in annotations

## == CAPACITY ==
## - [ ] Load test report: https://internal/load-test/notification-svc-2026-08
## - [ ] Tested at 2x peak: 20,000 RPS (expected peak: 10,000 RPS)
## - [ ] HPA: minReplicas=2, maxReplicas=20, targetCPU=70%
## - [ ] PDB: minAvailable=1
## - [ ] DB connection pool: max=50 tested at peak RPS

## == RELIABILITY ==
## - [ ] Dependencies mapped: payment-db (HARD), redis (HARD), recommendations (SOFT)
## - [ ] Circuit breaker: payment-db timeout 500ms
## - [ ] Graceful degradation: empty recommendations if svc unavailable
## - [ ] Rollback tested in staging: procedure takes 4 minutes, documented

## == OPERABILITY ==
## - [ ] Runbooks: https://internal/runbooks/notification-service
## - [ ] On-call rotation: payments-oncall team added
## - [ ] Deployment: blue-green, 10 min rollout window documented

## == SECURITY ==
## - [ ] Secrets in Vault (confirmed, not in ConfigMap or env vars)
## - [ ] NetworkPolicy applied: default deny, explicit allows documented
## - [ ] Running as UID 1000 (non-root, verified in pod spec)
```

### Blocking vs non-blocking findings

Not every PRR gap blocks deployment. Use a simple classification:

* **Blocking** - cannot go live without this. Missing SLOs, missing runbooks, no timeout on external calls, secrets in environment variables.
* **Non-blocking with deadline** - must be fixed within 30 days of launch. Missing full tracing coverage, single-AZ database, no PDB.
* **Nice to have** - tracked but not required. Performance optimisations, additional observability coverage.

This prevents PRR from becoming a process that delays useful features indefinitely. It also creates an explicit 30-day commitment for the team.

## RTO and RPO - Designing to a Recovery Target

**RTO (Recovery Time Objective)** is the maximum acceptable time the system can be unavailable. **RPO (Recovery Point Objective)** is the maximum acceptable data loss in case of failure. These are business requirements, not technical metrics.

### Deriving RTO and RPO from business requirements

The conversation with the business is not "what RTO do you want?" - they will always say zero. The conversation is: "what does one hour of downtime cost, and how much are you willing to spend to reduce that risk?"

    Example: Razorpay payment processing

    Business: What does 1 hour of payment downtime cost?
    Answer: ~1 crore INR in lost transaction fees + merchant trust damage

    Business: What would it cost to achieve 5-minute RTO?
    Engineering: Active-passive multi-region with warm standby = 1.5x infrastructure cost

    Business: What would it cost to achieve 30-minute RTO?
    Engineering: Single region with Multi-AZ failover = 1.2x infrastructure cost

    Decision: 5-minute RTO with active-passive multi-region is the right tradeoff
    given the cost of downtime vs the cost of the architecture

This is a business conversation. The engineer provides options with costs and capabilities. The business makes the decision with full information.

### The RTO and RPO design matrix

Different targets require fundamentally different architectures:

| RTO | RPO | Architecture Required | Relative Cost |
| :--- | :--- | :--- | :--- |
| Hours | Hours | Single region, backups only | 1x |
| 15-30 min | Minutes | Single region, Multi-AZ, read replicas | 1.3x |
| 1-5 min | Seconds | Active-passive multi-region, async replication | 2x |
| Under 1 min | Near-zero | Active-active multi-region, sync replication | 3-4x |

```bash
## Measure your ACTUAL current RTO - not what you assume it is

START_TIME=$(date +%s)

## Simulate a database failover in staging (RDS example)
aws rds failover-db-cluster \
    --db-cluster-identifier staging-payments \
    --region ap-south-1

echo "Failover initiated. Waiting for application to recover..."

## Poll health check until service recovers
until curl -sf http://staging-payments.internal/health > /dev/null; do
    ELAPSED=$(( $(date +%s) - START_TIME ))
    echo "  Not healthy yet... ${ELAPSED}s elapsed"
    sleep 5
done

ACTUAL_RTO=$(( $(date +%s) - START_TIME ))
echo "Actual RTO measured: ${ACTUAL_RTO} seconds"
echo "Document this - it is probably different from what the team assumed"

## For PostgreSQL with streaming replication - measure current RPO
psql -h prod-primary.internal -c \
    "SELECT now() - pg_last_xact_replay_timestamp() AS replication_lag;"
## Example output: 00:00:02.341
## This means your current RPO is approximately 2.3 seconds
## If the primary fails right now, you lose 2.3 seconds of committed transactions
```

> 🔴 **Common Mistake:** Teams regularly assume their failover takes "a few minutes" when the actual measurement is 18 minutes. This gap only surfaces during an incident. Run failover drills in staging, time them, and use those real measurements for architecture decisions.

## Multi-Region Architecture Design

Multi-region is where RTO and RPO requirements force the most expensive and complex decisions. Understanding the trade-offs is core senior SRE knowledge.

### Active-passive vs active-active

**Active-passive**: One region handles all traffic. The second region runs in standby, receiving replicated data but not serving requests. On failure, traffic fails over to the passive region.

    Normal state:
    Users -> Route53 (100% traffic) -> Region ap-south-1 (primary)
                                       Data replicates to ap-southeast-1 (standby)

    Failure state:
    ap-south-1 fails
    Route53 health check detects failure (30s-60s)
    Traffic switches to ap-southeast-1
    RTO = Route53 detection + DNS propagation (1-3 minutes typically)

**Active-active**: Both regions serve traffic simultaneously. Each handles some users. Data is replicated bidirectionally. On failure, all traffic routes to the surviving region with no switchover needed.

    Normal state:
    Users in Mumbai    -> Route53 latency routing -> ap-south-1
    Users in Singapore -> Route53 latency routing -> ap-southeast-1
    Data replicates bidirectionally

    Failure state:
    ap-south-1 fails
    Route53 health check detects failure
    All traffic routes to ap-southeast-1 automatically
    RTO = Route53 detection time (seconds, not minutes)

### The data consistency problem that most architecture documents skip

Active-active introduces a fundamental dilemma that you must make explicit:

**Synchronous replication**: Every write must be confirmed by both regions before the write is acknowledged to the user. RPO = zero (no data loss possible). But write latency = normal latency + round-trip time between regions (Mumbai to Singapore is approximately 40ms). For a payment service processing thousands of writes per second, this added latency is often unacceptable.

**Asynchronous replication**: Writes are acknowledged immediately after the primary persists them. The secondary region receives the data in the background. Write latency is unaffected. But if the primary fails before replication completes, those writes are lost. RPO = current replication lag (typically 1-30 seconds).

    Synchronous - zero data loss, higher write latency:
    User writes data
        -> Primary region persists
        -> Data sent to secondary
        -> Secondary confirms receipt
        -> Write acknowledged to user
    Extra latency: 40ms per write (round trip to secondary)

    Asynchronous - potential data loss, normal latency:
    User writes data
        -> Primary region persists
        -> Write acknowledged to user immediately
        -> Data sent to secondary in background
    Extra latency: zero
    Risk: if primary fails before background sync, those writes are lost

For most services, asynchronous replication with a well-understood and business-approved RPO is the right choice. For payment systems, the decision requires explicit business sign-off on the RPO.

```bash
## Aurora Global Database - AWS managed multi-region
## Typically achieves 1 second replication lag (RPO = ~1 second)

## Create Aurora Global Cluster in primary region
aws rds create-global-cluster \
    --global-cluster-identifier payments-global \
    --engine aurora-postgresql \
    --engine-version 14.9 \
    --region ap-south-1

## Add secondary region cluster
aws rds create-db-cluster \
    --db-cluster-identifier payments-ap-southeast-1 \
    --engine aurora-postgresql \
    --global-cluster-identifier payments-global \
    --region ap-southeast-1

## Monitor replication lag - this is your live RPO measurement
aws cloudwatch get-metric-statistics \
    --namespace AWS/RDS \
    --metric-name AuroraGlobalDBReplicationLag \
    --dimensions Name=DBClusterIdentifier,Value=payments-global \
    --start-time $(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%S) \
    --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
    --period 60 \
    --statistics Average \
    --region ap-south-1
```

## Graceful Degradation - Designing for Partial Availability

**Graceful degradation** means the system continues providing the most important parts of its service even when some components fail. Instead of returning an error when a dependency is unavailable, it returns a reduced but still useful response.

Users can tolerate a reduced experience much better than a complete failure. A Swiggy app that loads without personalised recommendations is far better than one that shows an error page.

### Classifying dependencies as hard or soft

Every dependency falls into one of two categories:

**Hard dependency**: If this fails, your service cannot function at all. It is on the critical path. Examples: the database that stores orders, the payment gateway that processes transactions.

**Soft dependency**: If this fails, your service can still function with reduced capability. It is not on the critical path. Examples: a recommendation engine, a promotions service, a non-critical analytics call.

The design goal is to minimise hard dependencies and ensure every soft dependency has a defined degradation behaviour.

```python
## Swiggy restaurant listing service
## Showing the pattern for a soft dependency

import httpx
import logging
from typing import Optional

logger = logging.getLogger(__name__)

async def get_recommendations(user_id: str) -> Optional[list]:
    """
    Fetch personalised restaurant recommendations.
    SOFT dependency - the listing page works without this.
    Returns None on failure - caller handles degraded response.
    """
    try:
        async with httpx.AsyncClient(timeout=0.3) as client:
            ## Tight 300ms timeout - not on critical path
            ## Prefer missing recommendations over slowing page load
            response = await client.get(
                f"http://recommendations-svc/v1/restaurants/{user_id}",
                headers={"X-Trace-ID": get_trace_id()}
            )
            response.raise_for_status()
            return response.json()["recommendations"]

    except httpx.TimeoutException:
        logger.warning(
            "recommendations_timeout",
            extra={"user_id": user_id, "timeout_ms": 300}
        )
        return None  ## Caller will use default sort order

    except Exception as e:
        logger.error(
            "recommendations_error",
            extra={"user_id": user_id, "error": str(e)}
        )
        return None  ## Never raise - this is a soft dependency


async def get_restaurant_listing(user_id: str, lat: float, lon: float):
    """
    Build the restaurant listing page.
    Works fully with or without the recommendations service.
    """
    ## HARD dependency - must work or we return an error to the user
    nearby_restaurants = await get_nearby_restaurants(lat, lon)

    ## SOFT dependency - degrade gracefully if unavailable
    recommendations = await get_recommendations(user_id)

    if recommendations:
        ## Personalised ordering
        return sort_with_recommendations(nearby_restaurants, recommendations)
    else:
        ## Default ordering by rating - still useful, just not personalised
        return sort_by_rating(nearby_restaurants)
```

### Circuit breakers for hard dependency protection

Even hard dependencies need protection. If the payment database is slow, you do not want every request to wait for the full timeout - that causes request queuing, thread pool exhaustion, and cascading failure.

A **circuit breaker** monitors calls to a dependency. When error rate or latency crosses a threshold, it opens - subsequent calls fail immediately without trying. After a timeout, it allows one test request through. If that succeeds, it closes.

```python
## Circuit breaker - three states that protect a dependency

import time
import threading
from enum import Enum

class CircuitState(Enum):
    CLOSED = "closed"       ## Normal - requests go through
    OPEN = "open"           ## Failing fast - requests rejected immediately
    HALF_OPEN = "half_open" ## Testing recovery - one request allowed

class CircuitBreaker:
    """
    Protects a hard dependency from cascading failure.
    CLOSED: all requests flow normally
    OPEN: all requests fail immediately without calling the dependency
    HALF_OPEN: one test request - success closes it, failure reopens
    """
    def __init__(self, failure_threshold=5, timeout_seconds=30.0):
        self.failure_threshold = failure_threshold
        self.timeout_seconds = timeout_seconds
        self._state = CircuitState.CLOSED
        self._failure_count = 0
        self._last_failure_time = 0.0
        self._lock = threading.Lock()

    def call(self, func, *args, **kwargs):
        with self._lock:
            if self._state == CircuitState.OPEN:
                ## Has enough time passed to try again?
                if time.time() - self._last_failure_time > self.timeout_seconds:
                    self._state = CircuitState.HALF_OPEN
                else:
                    raise CircuitOpenError("Circuit OPEN - failing fast")
        try:
            result = func(*args, **kwargs)
            self._on_success()
            return result
        except CircuitOpenError:
            raise
        except Exception as e:
            self._on_failure()
            raise

    def _on_success(self):
        with self._lock:
            self._state = CircuitState.CLOSED
            self._failure_count = 0

    def _on_failure(self):
        with self._lock:
            self._failure_count += 1
            self._last_failure_time = time.time()
            if self._failure_count >= self.failure_threshold:
                self._state = CircuitState.OPEN

class CircuitOpenError(Exception):
    pass


## Usage
db_circuit = CircuitBreaker(failure_threshold=5, timeout_seconds=30)

def get_user_profile(user_id: str):
    try:
        return db_circuit.call(database.fetch_user, user_id)
    except CircuitOpenError:
        ## Circuit is open - return cached version if available
        cached = redis_cache.get(f"user:{user_id}")
        return cached or {"user_id": user_id, "degraded": True}
```

## Deployment Patterns for Reliability

How a service is deployed is as important as how it is designed. The best-designed service can be made unreliable by a deployment process that does not account for failure.

### Blue-green deployments - atomic rollback

**Blue-green** maintains two identical environments. Traffic switches atomically from current (blue) to new version (green). Rollback means switching back to blue.

    Blue (current, 100% traffic):  v1.0.0, fully warm, all caches hot
    Green (new version, no traffic): v1.1.0, deployed, smoke tests passing

    Deployment:
    1. Deploy v1.1.0 to green environment
    2. Run smoke tests against green
    3. Switch load balancer: 100% traffic to green
    4. Monitor for 10 minutes
    5a. Success: decommission blue
    5b. Problem detected: switch back to blue (under 1 minute rollback)

Cost: double infrastructure during deployment window. Best for: payment processing, authentication, anything where partial failure during deployment is catastrophic.

### Canary releases - progressive validation

**Canary releases** shift traffic progressively with automated rollback if metrics degrade.

    Traffic progression:
    0% -> 1% -> 5% -> 10% -> 25% -> 50% -> 100%

    At each step, Flagger checks your SLO metrics:
    - Error rate: if new version error rate > baseline + 0.1%, roll back
    - Latency p99: if new version p99 > baseline + 10%, roll back

```yaml
## Flagger canary - automated SLO-gated progressive delivery
apiVersion: flagger.app/v1beta1
kind: Canary
metadata:
  name: payment-api
  namespace: payments
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: payment-api
  progressDeadlineSeconds: 600
  service:
    port: 8080
  analysis:
    interval: 1m      ## Check SLO metrics every minute
    threshold: 5      ## 5 consecutive passing checks to advance
    maxWeight: 50     ## Maximum traffic to canary before promotion
    stepWeight: 5     ## Increase by 5% each step
    metrics:
    - name: request-success-rate
      ## Roll back if error rate exceeds 1%
      thresholdRange:
        min: 99
      interval: 1m
    - name: request-duration
      ## Roll back if p99 latency exceeds 500ms
      thresholdRange:
        max: 500
      interval: 1m
```

> 📌 **Remember:** Blue-green gives instant atomic rollback with zero traffic to bad code. Canary gives gradual validation with limited blast radius. For most stateless services, canary is the right default. For database migrations or state-changing operations, blue-green is safer because partial traffic to a broken version can corrupt data.

## Hands-on Lab

This lab conducts a complete reliability architecture review, builds an FMEA, and implements PRR fixes on a real Kubernetes cluster.

1. Deploy the sample service with deliberate reliability gaps:

```bash
kubectl create namespace reliability-lab

## Deploy with common reliability gaps built in
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: notification-api
  namespace: reliability-lab
  annotations:
    sre-review: "needs-audit"
spec:
  replicas: 1               ## Gap: single replica, no HA
  selector:
    matchLabels:
      app: notification-api
  template:
    metadata:
      labels:
        app: notification-api
    spec:
      containers:
      - name: notification-api
        image: nginx:alpine
        resources:
          requests:
            memory: "64Mi"
            cpu: "50m"
                              ## Gap: no limits set - can consume unbounded memory
        livenessProbe:
          httpGet:
            path: /healthz
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5   ## Gap: checking every 5s is aggressive for a slow-starting service
EOF

echo "Deployed with gaps. Running audit now."
```

2. Run the automated reliability gap audit:

```bash
echo "=== Reliability Gap Audit: reliability-lab ==="

echo ""
echo "--- Replica count (single replica = no HA) ---"
kubectl get deployments -n reliability-lab \
    -o jsonpath='{range .items[*]}{.metadata.name}{" replicas="}{.spec.replicas}{"\n"}{end}' | \
    awk -F'=' '$2 == "1" {print "  RISK: " $1 " has only 1 replica"}'

echo ""
echo "--- Resource limits (missing = OOMKill surprise) ---"
kubectl get pods -n reliability-lab -o json | \
    jq -r '.items[] |
    .metadata.name as $pod |
    .spec.containers[] |
    select(.resources.limits == null) |
    "  RISK: \($pod)/\(.name) has no resource limits"'

echo ""
echo "--- PodDisruptionBudget (missing = node drain kills all replicas) ---"
DEPLOYMENTS=$(kubectl get deployments -n reliability-lab \
    -o jsonpath='{.items[*].metadata.name}')
for dep in $DEPLOYMENTS; do
    PDB=$(kubectl get pdb -n reliability-lab \
        -o jsonpath="{.items[?(@.spec.selector.matchLabels.app=='$dep')].metadata.name}" \
        2>/dev/null)
    if [ -z "$PDB" ]; then
        echo "  RISK: $dep has no PodDisruptionBudget"
    fi
done

echo ""
echo "--- HPA (missing = no autoscaling under load) ---"
for dep in $DEPLOYMENTS; do
    HPA=$(kubectl get hpa -n reliability-lab \
        -o jsonpath="{.items[?(@.spec.scaleTargetRef.name=='$dep')].metadata.name}" \
        2>/dev/null)
    if [ -z "$HPA" ]; then
        echo "  WARN: $dep has no HPA configured"
    fi
done
```

3. Apply PRR-compliant fixes:

```bash
kubectl apply -f - <<EOF
## Fix 1: PodDisruptionBudget - node drain cannot take all replicas
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: notification-api-pdb
  namespace: reliability-lab
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: notification-api
---
## Fix 2: HPA - autoscale on CPU load
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: notification-api-hpa
  namespace: reliability-lab
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: notification-api
  minReplicas: 2        ## Always at least 2 - survives one pod failure
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
---
## Fix 3: Deployment with proper resources and corrected probe timing
apiVersion: apps/v1
kind: Deployment
metadata:
  name: notification-api
  namespace: reliability-lab
spec:
  replicas: 2
  selector:
    matchLabels:
      app: notification-api
  template:
    metadata:
      labels:
        app: notification-api
    spec:
      containers:
      - name: notification-api
        image: nginx:alpine
        resources:
          requests:
            memory: "64Mi"
            cpu: "50m"
          limits:
            memory: "128Mi"   ## Prevents unbounded growth causing OOMKill
            cpu: "200m"
        livenessProbe:
          httpGet:
            path: /healthz
            port: 80
          initialDelaySeconds: 10  ## Give service time to fully start
          periodSeconds: 10        ## Less aggressive than every 5s
          failureThreshold: 3      ## 30 seconds of failures before restart
        readinessProbe:
          httpGet:
            path: /ready
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
          failureThreshold: 2      ## Remove from LB after 2 failures
EOF

kubectl rollout status deployment/notification-api -n reliability-lab
echo "PRR fixes applied and deployment is healthy"
```

4. Measure actual rollback time:

```bash
echo "Testing rollback speed..."
ROLLBACK_START=$(date +%s)

## Simulate a bad deployment
kubectl set image deployment/notification-api \
    notification-api=nginx:this-image-does-not-exist \
    -n reliability-lab

## Watch for the failure
sleep 15

## Rollback to the previous working version
kubectl rollout undo deployment/notification-api -n reliability-lab

## Wait for rollback to complete
kubectl rollout status deployment/notification-api \
    -n reliability-lab --timeout=120s

ROLLBACK_SECONDS=$(( $(date +%s) - ROLLBACK_START ))
echo "Rollback completed in ${ROLLBACK_SECONDS} seconds"
echo "This is your measured deployment RTO - document it in your PRR"

## Clean up the lab
kubectl delete namespace reliability-lab
```

## Quick Reference

### Architecture review checklist

| Area | What to check | Red flag |
| :--- | :--- | :--- |
| SLO | Defined and stakeholder-approved? | No SLO defined at all |
| Critical path | Explicitly mapped? | Everything appears critical |
| SPOFs | Any single points of failure? | Single DB instance, no replica |
| Dependency classification | Hard vs soft documented? | All dependencies are hard |
| Timeouts | Every external call has a timeout? | Any unbounded call exists |
| Retry strategy | Backoff with jitter? | Naive retry without backoff |
| Rollback | Procedure documented and tested? | "We will figure it out" |
| Observability | SLO monitored, alerts have runbooks? | Only process-level metrics |

### RTO and RPO design options

| RTO Target | RPO Target | Architecture | Cost |
| :--- | :--- | :--- | :--- |
| Hours | Hours | Single region, snapshots only | 1x |
| 30 min | Minutes | Single region Multi-AZ | 1.3x |
| 5 min | Seconds | Active-passive multi-region | 2x |
| Under 1 min | Near-zero | Active-active multi-region | 3-4x |

### PRR domain - blocking vs non-blocking

| Domain | Blocking gate | Non-blocking (30 day fix) |
| :--- | :--- | :--- |
| Observability | SLOs defined, burn rate alerts | Full distributed tracing |
| Capacity | Load tested at 2x peak | VPA applied to all containers |
| Reliability | All calls have timeouts, rollback tested | Circuit breakers on all hard deps |
| Operability | Runbooks for every alert | On-call shadowing documented |
| Security | Secrets not in env vars, non-root | RBAC minimised |

## Quick Reference and Common Mistakes

Skipping the SLO conversation at design time and adding monitoring after launch is the most common reliability mistake senior SREs encounter in design reviews. Without an SLO defined before the service is built, every subsequent reliability decision has no basis - no way to know if two nines or four nines is appropriate, no way to evaluate whether adding a cache justifies the complexity. The fix is simple: make SLO definition the first required item on every design document template, before any technical section is approved.

Treating all dependencies as hard dependencies inflates the blast radius of every failure unnecessarily. If the recommendation service is down and it takes down the entire product listing page, the team has over-engineered their failure modes. During architecture review, explicitly ask for each dependency: "what does this service do if this is unavailable?" For every answer that is "it fails", push back and ask whether a degraded response would be acceptable. The goal is to maximise the number of soft dependencies on the non-critical path.

Designing for an RTO without measuring the actual current RTO creates a dangerous gap between assumption and reality. Teams regularly assume their failover takes "a few minutes" when the actual measurement is 18 minutes - a gap that only surfaces during a real incident. Run failover drills in staging, time them precisely, and use those numbers as the basis for architecture decisions. An untested failover procedure is not a procedure - it is a hypothesis.

Using PRR as a bureaucratic checklist that blocks deployments rather than a reliability conversation causes engineers to game the checklist. Items get marked done without being implemented because PRR is perceived as a gate, not a tool. The fix is for the SRE running the review to ask "show me what happens when this dependency fails" - not "is this checkbox ticked?" That conversation reveals gaps that no checkbox can catch.

Choosing blue-green deployment for every service regardless of whether the atomic rollback guarantee justifies the infrastructure cost wastes engineering time and money. Blue-green is the right pattern for services where instant atomic rollback is essential and the business can justify running two full environments. For most stateless services, a canary release with automated SLO-based rollback achieves the same reliability guarantee at a fraction of the cost and complexity. Match the deployment pattern to the service's risk profile.

Not documenting the point of no return for database schema migrations before the migration runs is how teams end up in an unrecoverable state at 2 AM. Migrations that drop columns, rename tables, or change data types often have a point after which rollback requires data reconstruction - not just a kubectl rollout undo. Identifying that point explicitly before the migration starts, testing the rollback in staging against a production data copy, and writing a go/no-go decision checklist into the deployment plan prevents the most severe category of data incidents.

