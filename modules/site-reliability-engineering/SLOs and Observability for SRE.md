---
title: "SLOs and Observability for SRE"
slug: "slos-observability-sre"
tags: "SRE, SLO, SLI, error budget, observability, distributed tracing, burn rate alerting, OpenTelemetry"
description: "Learn how to define SLIs, set SLOs, calculate and track error budgets, write multi-window multi-burn-rate alerts, and use structured logging and distributed tracing to run production systems reliably."
primaryKeyword: "SLO SRE"
---

## Why This Module Exists

You already know how to look at a dashboard. This module is about something harder: deciding **what number actually matters**, deciding **how wrong that number is allowed to be**, and building **alerts that page you at the right moment, not every moment.**

Prometheus, Grafana, and Loki are tools. SLOs are a decision-making framework built on top of those tools. This module assumes you can already query a metric - it teaches you which metric to pick, how to turn it into a promise, and how to know when that promise is broken.

> 📌 **Remember:** A dashboard tells you what happened. An SLO tells you whether it mattered.

---

## Part 1: SLI - Picking the Right Indicator

An **SLI (Service Level Indicator)** is a single, precisely defined measurement of some aspect of the service your users actually experience.

The most common SRE mistake is picking an SLI that is easy to measure instead of one that reflects user pain.

### The Three SLI Shapes

* **Availability ratio** - good events divided by total valid events. Example: `successful_requests / total_requests` over 5 minutes.
* **Latency percentile** - what fraction of requests complete under a threshold. Example: `p99 latency < 300ms`.
* **Quality ratio** - what fraction of responses were correct/complete, not just "not an error". Example: a search API that returns HTTP 200 but zero results is not a quality failure by status code, but it is one by user experience.

> 🔴 **Common Mistake:** Measuring "server did not crash" instead of "user got what they asked for". A checkout service returning HTTP 200 with an empty cart is not "available" from the user's point of view.

### Choosing SLIs for Different Service Types

    Request/response service (API)  -> availability ratio + latency percentile
    Data pipeline / batch job       -> freshness (data age) + correctness ratio
    Storage system                  -> durability + read/write latency
    Streaming service (Hotstar)     -> startup time + rebuffering ratio, NOT uptime alone

Think about Hotstar during an IPL final. "Is the server up" is meaningless if 40% of users see a spinning buffer wheel. The SLI has to be "percentage of playback sessions with zero rebuffering events in the first 10 seconds."

### The Right Measurement Point

Where you measure changes what the SLI can see:

* **Client-side (RUM)** - closest to real user experience, but noisy and harder to attribute to your service specifically.
* **Load balancer / edge** - sees everything that reaches your infrastructure, including failures the application layer never gets to log.
* **Application server** - clean and easy to instrument, but blind to anything that fails before the request reaches your code.
* **Database** - useful for internal SLOs owned by a data team, but far removed from what the end user actually experiences.

A backend service can report 100% success while the load balancer is silently dropping 5% of connections before they ever reach it. If you only instrument the application layer, you are blind to that 5%.

> 💡 **Tip:** Measure as close to the user experience as practical, while keeping the measurement boundary aligned with the service's actual responsibility. Client-side (RUM) data can surface failures that never reach your gateway at all, but a backend team's SLO may intentionally measure only the part of the journey that team owns. There is no single "correct" layer - pick the one that matches what you are actually promising.

---

## Part 2: SLO - Setting the Target

An **SLO (Service Level Objective)** is the target value or range for an SLI, over a defined time window.

    SLI: availability ratio (successful_requests / total_requests)
    SLO: 99.9% over a rolling 30-day window

### SLA vs SLO vs SLI - Do Not Confuse These

| Term | What it is | Who sees it | Consequence of missing it |
|---|---|---|---|
| SLI | The raw measurement | Engineering | None directly - it's just data |
| SLO | Internal target on the SLI | Engineering + product | Triggers error budget policy (freeze, postmortem) |
| SLA | External contractual promise, usually looser than the SLO | Customers/legal | Triggers refunds, penalties, contract breach |

> 📌 **Remember:** Organizations commonly set internal SLOs stricter than their external SLAs, so they have margin to detect and correct reliability problems before ever breaching a contractual commitment. If your SLA promises 99.9% to customers, an internal SLO around 99.95% is a common way to build that margin in.

### Rolling Window vs Calendar Window

* **Rolling window** (e.g. "last 30 days, updated every minute") - smooths out the "reset to zero on the 1st" problem, always shows current reliability trend. Preferred by most modern SRE teams.
* **Calendar window** (e.g. "this calendar month") - easier for stakeholder reporting and quarterly business reviews, but creates a weird incentive: a bad outage on the 30th barely dents the budget for that month, while an outage on the 2nd haunts you for 29 days.

> 💡 **Tip:** Use rolling windows for alerting and engineering decisions. Use calendar windows only for the monthly report you send to leadership.

### How Strict Should the SLO Be?

This is a business conversation, not a pure engineering one. Every extra "9" costs exponentially more engineering effort.

| SLO | Allowed downtime per year | Allowed downtime per 30 days |
|---|---|---|
| 99% | 3.65 days | 7.2 hours |
| 99.9% | 8.76 hours | 43.2 minutes |
| 99.95% | 4.38 hours | 21.6 minutes |
| 99.99% | 52.6 minutes | 4.32 minutes |
| 99.999% | 5.26 minutes | 25.9 seconds |

> 🔴 **Common Mistake:** Picking 99.999% because it "sounds premium." At that level you need multi-region active-active, zero-downtime everything, and a team on-call 24x7 purely for that one service. Most internal tools, admin panels, and even many customer-facing APIs are perfectly fine at 99.9%. Ask "what actually breaks for the user, and how often is that acceptable" before picking a number.

---

## Part 3: Error Budget - The Number That Runs the Team

If your SLO is 99.9% over 30 days, your **error budget** is the remaining 0.1% - the amount of unreliability you are *allowed* to spend.

    Error budget = (1 - SLO) x total valid events in the window

Example: SLO 99.9%, 10 million requests in 30 days.
    Error budget = 0.001 x 10,000,000 = 10,000 failed requests allowed

For a request-based SLI this gives you a budget in "number of failed/invalid requests allowed." Not every SLO is naturally expressed as an event count (a latency SLO, for instance, is usually tracked as "% of requests exceeding threshold" rather than a spendable count) - the underlying idea is the same, but the units change with the SLI shape.

This reframes reliability from an abstract virtue into a **spendable resource**. A risky deployment, a chaos experiment, a maintenance window - these all cost budget. If you have budget left, ship fast. If you don't, stop.

> 📌 **Remember:** The error budget is a negotiation tool between SRE and product teams. It turns "should we deploy this risky change" into a math problem instead of an argument.

### Error Budget Policy - What Actually Happens at Each Threshold

This is the part most teams skip, and it's the part that gives the SLO teeth. The table below is an **example policy**, not a universal SRE standard - actual thresholds and actions should be negotiated between engineering and product for each service. Some teams freeze earlier, some never freeze and instead reprioritize the backlog, some scale response by business hours or remaining calendar time in the window.

| Budget consumed | Example action |
|---|---|
| 0-50% | Normal operations. Ship features freely. |
| 50-75% | Increase caution. Flag risky deployments for extra review. |
| 75-100% | Feature freeze on the affected service. Only reliability work and bug fixes ship. |
| 100%+ (budget exhausted) | Mandatory postmortem. All non-critical deploys blocked until a remediation plan exists. |

> 🔴 **Common Mistake:** Defining an SLO and never writing *any* error budget policy. Without a policy, the SLO is just a number on a dashboard nobody acts on. Having an agreed policy - whatever its exact thresholds - is what makes the SLO operational, not any specific number in the table above.

Imagine a payment-gateway path at a fintech-style platform: an exhausted error budget there would typically mean no new payment methods ship and no UI experiments run until the reliability issue causing the burn is fixed. This is illustrative of the pattern, not a claim about how any specific company actually operates.

---

## Part 4: Multi-Window Multi-Burn-Rate Alerting

This is the single most important alerting pattern in modern SRE, popularized by Google's SRE Workbook. It solves one specific problem: **how do you alert on SLO risk without either paging too late or paging too often?**

### The Core Idea: Burn Rate

**Burn rate** = how fast you are consuming your error budget, relative to the rate that would exactly exhaust it by the end of the window.

    Burn rate of 1x = you will exhaust the entire 30-day budget in exactly 30 days (expected pace)
    Burn rate of 10x = you will exhaust the entire 30-day budget in 3 days
    Burn rate of 100x = you will exhaust the entire 30-day budget in ~7.2 hours

### Why One Threshold Is Not Enough

* A short, sharp spike (2 minutes of 100% errors) burns budget fast but resolves before a slow alert window even notices.
* A long, low-grade problem (0.5% error rate for 3 days) never trips a short-window threshold, but quietly eats the whole month's budget.

The fix: **use multiple time windows simultaneously**, each requiring a different burn rate to fire, and require the short window and a slightly longer window to *both* agree before paging - this cuts false positives from brief blips.

### A Common Multi-Window Pattern

A widely used version of this pattern (popularized by Google's SRE Workbook) pairs a **long window** (how much budget has actually burned over a meaningful period) with a **short window** (confirming the burn is still happening right now, not something that already recovered). Both windows must exceed the burn-rate threshold together before the alert fires - that pairing is what makes the alert trustworthy enough to page a human.

| Tier | Long window | Short window | Burn rate | Detects | Response |
|---|---|---|---|---|---|
| Fast | 1 hour | 5 minutes | 14.4x | Fast, severe outages | Page immediately |
| Medium | 6 hours | 30 minutes | 6x | Medium-severity sustained issues | Page immediately |
| Slow | 3 days | 6 hours | 1x | Slow, creeping degradation | Ticket, not page - review next business day |

> 📌 **Remember:** As a common starting policy, fast and medium burn get paged immediately, and slow burn becomes a ticket reviewed calmly rather than a 3 AM page. The right severity for your team also depends on service criticality, business hours, and how much budget is already gone - treat this as a sensible default, not a law.

### PromQL for Multi-Window Burn Rate Alerts

Assume SLO = 99.9% (error budget = 0.1%), and you track error ratio via a recording rule.

```yaml
groups:
  - name: slo-burn-rate-fast
    rules:
      - alert: HighBurnRateFast
        expr: |
          (
            sum(rate(http_requests_total{status=~"5.."}[1h]))
            /
            sum(rate(http_requests_total[1h]))
          ) > (14.4 * 0.001)
          and
          (
            sum(rate(http_requests_total{status=~"5.."}[5m]))
            /
            sum(rate(http_requests_total[5m]))
          ) > (14.4 * 0.001)
        for: 2m
        labels:
          severity: page
        annotations:
          summary: "Fast burn rate - budget exhausted in ~2 days at this rate"

  - name: slo-burn-rate-medium
    rules:
      - alert: HighBurnRateMedium
        expr: |
          (
            sum(rate(http_requests_total{status=~"5.."}[6h]))
            /
            sum(rate(http_requests_total[6h]))
          ) > (6 * 0.001)
          and
          (
            sum(rate(http_requests_total{status=~"5.."}[30m]))
            /
            sum(rate(http_requests_total[30m]))
          ) > (6 * 0.001)
        for: 15m
        labels:
          severity: page
        annotations:
          summary: "Medium burn rate - budget exhausted in ~5 days at this rate"

  - name: slo-burn-rate-slow
    rules:
      - alert: HighBurnRateSlow
        expr: |
          (
            sum(rate(http_requests_total{status=~"5.."}[3d]))
            /
            sum(rate(http_requests_total[3d]))
          ) > (1 * 0.001)
          and
          (
            sum(rate(http_requests_total{status=~"5.."}[6h]))
            /
            sum(rate(http_requests_total[6h]))
          ) > (1 * 0.001)
        for: 1h
        labels:
          severity: ticket
        annotations:
          summary: "Slow burn - budget on track to exhaust before window ends"
```

The pattern with two time ranges ANDed together (a long window + a short window) is intentional and applies to all three tiers, including the slow one - it means "this isn't just a brief blip, it's been sustained." That combination is what makes these alerts trustworthy enough to page a human at 3 AM instead of firing on every transient spike.

> 🔴 **Common Mistake:** Alerting only on the raw error rate without connecting it to burn rate math. "Error rate > 1%" sounds reasonable but is meaningless without knowing your SLO - for a 99% SLO service that's fine, for a 99.99% SLO service that's a five-alarm fire.

---

## Part 5: The Four Golden Signals

Google's SRE book defines four signals that provide a broadly useful starting point for understanding the health of almost any service.

* **Latency** - time to service a request. Split successful vs failed latency separately - a fast error is not the same as a fast success.
* **Traffic** - demand on the system (requests/sec, concurrent streams for Hotstar, transactions/sec for Zerodha).
* **Errors** - rate of failed requests, explicit (HTTP 500) and implicit (HTTP 200 with wrong content).
* **Saturation** - how "full" the service is - CPU, memory, connection pool, queue depth. The signal that tells you how close you are to falling over even before errors appear.

    Golden Signal Grid for any service:

    Latency    | p50, p95, p99 by endpoint, split success/failure
    Traffic    | req/sec, by region, by client type
    Errors     | error rate, by error class (4xx vs 5xx vs timeout)
    Saturation | CPU %, memory %, connection pool %, queue depth

> 💡 **Tip:** If you are instrumenting a brand-new service and don't know where to start, build these four panels first. They cover 80% of "is this service healthy" questions before you need anything fancier.

---

## Part 6: Structured Logging for SRE

The observability module elsewhere covers Loki setup. Here we cover what SRE actually needs *from* logs: the ability to reconstruct a single request's journey.

### Correlation IDs and Trace IDs

Every request entering your system at the edge should get a unique ID that is propagated through every downstream service call and included in every log line.

```json
{
  "timestamp": "2026-08-12T10:15:32.451Z",
  "level": "error",
  "service": "payment-service",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7",
  "correlation_id": "req-9f8a7b6c",
  "user_id": "usr_88213",
  "message": "upstream gateway timeout",
  "upstream": "bank-gateway",
  "latency_ms": 4021
}
```

Without `trace_id`, imagine a payment failing in a fintech-style system - you'd get 15 separate log lines across 6 services with no way to know they belong to the same user action. With it, one query pulls the entire story.

> 📌 **Remember:** Log level and message text are for humans. `trace_id`, `user_id`, and structured fields are for machines. Optimize logs for machine queryability (joinable through Loki, Elasticsearch, or similar), not prose.

> ⚠️ **Security:** Never log passwords, access tokens, API keys, card numbers, authentication cookies, or personal data beyond what you actually need for debugging. A `user_id` used purely as an internal join key is generally fine; a customer's phone number, full card number, or session token in a log line is a compliance and security incident waiting to happen. Treat every field you add to a log schema as something that will eventually leak into a dashboard, an export, or a support ticket - log accordingly.

### Sampling Strategies

At high volume, logging every single request is expensive and mostly noise.

* **Head-based sampling** - decide to sample at the start of a request (e.g. "log 1 in 100 requests"). Cheap, but you might miss the exact failing request.
* **Tail-based sampling** - buffer the full trace, decide after it completes whether to keep it (always keep errors and high-latency traces, sample successes). More expensive but far more useful - you never lose the interesting cases.

> 💡 **Tip:** Prioritize retaining errors, anomalously slow requests, and other high-value traces at a much higher sampling rate than normal successful traffic. At very high scale even "100% of errors" can become expensive - the principle is to bias retention heavily toward the interesting cases, not to treat 100% as a fixed rule.

### Log-Based SLIs

When you don't have a clean metric for something (e.g. "did the recommendation engine return relevant results"), derive the SLI from logs instead.

```logql
sum(count_over_time({service="search"} |= "results_count=0" [5m]))
/
sum(count_over_time({service="search"} [5m]))
```

This gives you a "zero-results ratio" SLI straight from log lines when no purpose-built metric exists yet.

> 💡 **Tip:** Prefer emitting a dedicated metric when a signal is important and high-volume - metrics are cheaper to query at scale and built for exactly this. Derive an SLI from logs when a metric isn't practical yet or the event is naturally log-shaped (a specific error string, a rare condition). Log-based SLIs are a good bridge, not a permanent substitute for instrumenting the metric properly.

---

## Part 7: Distributed Tracing for SRE

Tracing answers a question metrics and logs can't: **across 10+ microservices, which one is actually slow?**

### The Trace / Span Model

A **trace** represents one end-to-end request. A **span** represents one unit of work within it (one service call, one DB query). Spans nest to form a tree.

    Trace: checkout-request (total: 890ms)
    +-- span: api-gateway (12ms)
        +-- span: cart-service (45ms)
        +-- span: inventory-service (38ms)
        +-- span: payment-service (720ms)   <- the bottleneck
            +-- span: bank-gateway-call (695ms)
            +-- span: fraud-check (18ms)

Without tracing, you'd see "checkout took 890ms" and have to manually check every service's dashboard. With tracing, the offending span is visually obvious immediately.

> 🔴 **Common Mistake:** Instrumenting only your own services and treating third-party calls (bank gateways, SMS providers, payment processors) as a black box span. Those external calls are frequently the actual root cause - always wrap them in a named span too.

### OpenTelemetry - The Unified Standard

**OpenTelemetry (OTel)** provides a common instrumentation and telemetry framework - APIs/SDKs across languages plus semantic conventions and the OTLP protocol for transporting traces, metrics, and logs. It is steadily consolidating a landscape that used to require separate, incompatible agents for each signal, though plenty of systems still run older dedicated agents alongside it.

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

trace.set_tracer_provider(TracerProvider())
tracer = trace.get_tracer(__name__)

exporter = OTLPSpanExporter(endpoint="otel-collector:4317", insecure=True)  # insecure=True is for local dev only
trace.get_tracer_provider().add_span_processor(BatchSpanProcessor(exporter))

@tracer.start_as_current_span("process_payment")
def process_payment(order_id, amount):
    span = trace.get_current_span()
    span.set_attribute("order_id", order_id)
    span.set_attribute("amount", amount)
    try:
        result = call_bank_gateway(amount)
        span.set_attribute("gateway_status", result.status)
        return result
    except Exception as e:
        span.record_exception(e)
        span.set_status(trace.Status(trace.StatusCode.ERROR))
        raise
```

    Application code (Python/Go/Java SDK)
            |
            v
    OpenTelemetry Collector (batches, processes, routes)
            |
    +-------+--------+--------+
    v                v        v
    Traces backend   Metrics  Logs backend
    (Jaeger/Tempo)   (Prom)   (Loki)

> 🔴 **Common Mistake:** Copying `insecure=True` straight into production. Use insecure transport only for local development; production telemetry should use an authenticated, encrypted connection to the collector, just like any other data leaving your services.

> 💡 **Tip:** Put the OTel Collector between your services and your backends. It lets you switch tracing backends (Jaeger to Tempo, for example) without touching a single line of application code.

---

## Part 8: SRE Dashboard Design

Not every dashboard serves the same purpose. Building one giant dashboard with 40 panels for every audience is a common failure.

| Dashboard type | Audience | Contains | Refresh |
|---|---|---|---|
| On-call dashboard | Engineer paged at 3 AM | 4 Golden Signals, error budget burn rate, recent deploys, top error logs | 30s-1m |
| SLO dashboard | Product + engineering leadership | SLO compliance %, error budget remaining, trend over 30/90 days | 5m |
| Planning dashboard | Capacity/architecture reviews | Growth trends, saturation forecasts, cost per request | Daily |

> 🔴 **Common Mistake:** Putting business KPIs (revenue, signups) on the same dashboard an engineer stares at during an incident. During a P1, every extra panel is cognitive load competing for attention with the panel that actually matters.

### On-Call Platforms - Escalation Without the Guesswork

An incident-management/on-call platform handles who gets paged and in what order, so escalation doesn't depend on someone remembering to forward an alert. Grafana OnCall is one example of this category (others include PagerDuty and Opsgenie); the concepts below apply regardless of which tool you use.

* **Schedules** - rotation calendars (primary, secondary, weekend override).
* **Escalation policies** - "page primary, wait 5 min, if unacknowledged page secondary, wait 5 min, page manager."
* **Overrides** - swap a shift for a specific day without touching the base rotation.

    Alert fires
        |
        v
    Primary on-call paged --(5 min, no ack)--> Secondary paged --(5 min, no ack)--> EM paged
        |
       ack
        |
        v
    Incident owned, escalation stops

---

## Hands-On Lab: Build a Full SLO Stack

This lab deliberately defines **two separate SLOs** for the same service, because a latency problem does not necessarily burn an availability budget - and conflating the two is a common real-world mistake this lab is designed to make obvious.

1. **Define two SLIs and SLOs for `orders-service`** (part of a 3-service sample app: gateway, orders, payments):
   * **Availability SLO** - SLI = `successful_requests / total_requests`. Target = 99.9% over a rolling 30-day window.
   * **Latency SLO** - SLI = `% of requests completing under 500ms`. Target = 99% over a rolling 30-day window.
2. **Write the recording rules.** Create Prometheus recording rules that pre-compute, for both SLIs, the short and long window ratios needed for burn rate math (e.g. `orders_availability_ratio_5m`, `orders_availability_ratio_1h`, `orders_latency_ratio_5m`, `orders_latency_ratio_1h`, and so on for the 6h/30m and 3d/6h pairs).
3. **Write the multi-window burn rate alerts for both SLOs.** Implement the fast (1h/5m, 14.4x), medium (6h/30m, 6x), and slow (3d/6h, 1x) alert tiers from Part 4 - once for the availability SLI, once for the latency SLI. You should end up with two independent alert families.
4. **Build the SLO compliance dashboard.** In Grafana, create a panel showing, for each SLO separately: current compliance %, error budget remaining (as a percentage and as a count), and a 30-day burn-down chart.
5. **Instrument with OpenTelemetry.** Add OTel tracing to the `orders-service` -> `payments-service` call path. Deploy the OTel Collector and route traces to a backend (Tempo or Jaeger).
6. **Experiment A - break availability.** Configure `payments-service` to return HTTP 500 for roughly 10% of requests. Confirm: the *availability* burn-rate alerts fire, the *latency* SLO stays largely unaffected, and the trace shows failed spans on `payments-service`.
7. **Experiment B - break latency, not availability.** Reset `payments-service` to return HTTP 200 for all requests, but inject a 2-second delay. Confirm: the *latency* burn-rate alerts fire while the *availability* SLO barely moves, since every request still eventually succeeds. This is the key lesson - observability and SLOs are not just about HTTP 500s, and a service can be "available" by one definition while badly failing users by another.
8. **Write the error budget policy for each SLO.** Document, as an example policy, what happens to the `orders-service` team at 50%, 75%, and 100% consumption of *each* budget, and get sign-off from a "product owner" (can be a teammate for this lab). Discuss what should happen if the two SLOs disagree - for example, availability is fine but latency budget is exhausted.

---

## Quick Reference

**SLO target to downtime allowance (30-day window)**

| SLO | Downtime allowed / 30 days |
|---|---|
| 99% | 7.2 hours |
| 99.9% | 43.2 minutes |
| 99.95% | 21.6 minutes |
| 99.99% | 4.32 minutes |

**Burn rate formula**

    burn_rate = (actual error ratio in window) / (1 - SLO)
    time_to_exhaust_budget = window_length / burn_rate

**Multi-window alert thresholds (99.9% SLO example)**

| Long window | Short window | Burn rate | Action |
|---|---|---|---|
| 1h | 5m | 14.4x | Page |
| 6h | 30m | 6x | Page |
| 3d | 6h | 1x | Ticket |

---

## Common Mistakes

Setting the SLO too high without a business reason is the most expensive mistake on this list - 99.999% forces multi-region active-active infrastructure, dedicated on-call, and engineering effort that most services never needed. Always ask what actually breaks for the user and how rarely that's tolerable before picking a number.

Alerting on causes instead of symptoms is the second most common failure - paging on "CPU > 80%" instead of "error budget burning fast" means you get woken up for problems that never actually hurt a user, while missing ones that quietly do. Alert on the SLI, not on infrastructure metrics, and use infrastructure metrics only for diagnosis after the page fires.

Defining an SLO with no error budget policy behind it leaves the number decorative - nobody changes behavior because a dashboard turned red. The policy (freeze at 75%, mandatory postmortem at 100%) is what gives the SLO organizational teeth, and skipping it is why many SLO programs fail to change engineering behavior at all.

