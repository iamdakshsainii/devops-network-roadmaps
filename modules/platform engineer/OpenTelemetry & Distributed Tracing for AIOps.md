---
title: "OpenTelemetry & Distributed Tracing for AIOps"
slug: "opentelemetry-distributed-tracing"
tags: "OPENTELEMETRY,DISTRIBUTED-TRACING,OBSERVABILITY,PROMETHEUS,JAEGER,AIOPS"
description: "Learn to instrument Python services with OpenTelemetry, collect traces through the OTel Collector, and use distributed tracing to find the exact cause of production incidents."
primaryKeyword: "opentelemetry distributed tracing python"
---

## Why Your Monitoring Stack Has a Blind Spot

### What logs and metrics cannot tell you

Your payment service is slow. Error rate is 4%. Users are complaining. You open Grafana and the dashboard confirms it — p99 latency is at 6 seconds instead of the normal 200ms. You open the logs and see timeouts. You check CPU and memory — both normal.

You know *something* is wrong. You do not know *where*.

The payment service makes calls to three other services — auth, inventory, and the payment gateway. One of those three is causing the slowdown. But your logs only show what happens inside the payment service. Your metrics tell you the aggregate is bad. Neither one tells you which downstream call is eating 5.8 seconds of that 6-second response time.

This is the gap that distributed tracing fills.

### What distributed tracing adds

**Distributed tracing** records the full journey of a request as it travels through your services. Instead of seeing what happened inside one service, you see what happened across all of them — in sequence, with exact timing.

Here is what a trace shows you for that slow payment request:

```text
POST /payments/process  (6,020ms total)
  ├── auth.validate_token          45ms  ✓
  ├── inventory.check_stock        38ms  ✓
  ├── payment-gateway.charge    5,890ms  ← THIS ONE
  └── db.save_transaction          47ms  ✓
```

In 10 seconds you know the answer. The payment gateway call is taking 5.8 seconds. Everything else is fine. You do not need to check logs from four different services or guess which one is slow.

This is why distributed tracing has become a standard part of every production ops stack.

### The four signals and when to use each

Distributed tracing is one of four observability signals. Each one answers a different question. Understanding when to reach for which one prevents wasted time during incidents.

| Signal | Question it answers | Best used for |
|--------|-------------------|--------------|
| **Metrics** | Is something wrong right now? How bad is it? | Alerts, dashboards, trend analysis |
| **Logs** | What happened at this moment in the code? | Debugging specific decisions, audit trails |
| **Traces** | Which service call was slow or broken? | Latency debugging, dependency mapping |
| **Errors** | What exception was thrown and where? | Crash investigation, error grouping |

The Sentry engineering team describes it well: metrics tell you the rate is wrong, logs tell you what the code decided, traces tell you where the time went.

None of these replaces the others. Used together they give you the complete picture. A real incident workflow looks like this:

    Metric alert fires (something is wrong)
            |
            v
    Check traces (which service call is slow/broken)
            |
            v
    Check logs at the failing service (what did the code decide and why)
            |
            v
    Root cause found

> 📌 **Remember:** Traces are sampled — you do not keep every single one. Logs are not sampled — you keep all of them. This is why you use traces to find the slow request and logs to understand why it made a specific decision. Do not try to use traces as a substitute for logs.

---

## Understanding Traces, Spans, and Trace IDs

### What a trace is

A **trace** is the complete record of one request traveling through your system, from the moment it arrives to the moment the response is returned.

Think of it like a receipt that follows a customer's order through a Swiggy restaurant — it records every station the order passed through, how long each station took, and in what order. When something goes wrong with the order, you can read the receipt instead of asking every station what happened.

In software: one user clicks "Pay Now" on Razorpay → one trace records everything that happens until the payment confirmation is shown.

### What a span is

A **span** is one unit of work within a trace. Every time a service does something meaningful — receives a request, calls another service, queries a database — it creates a span.

A span records:
* What operation it represents (name)
* When it started and how long it took (timestamp and duration)
* Whether it succeeded or failed (status)
* Any additional context (attributes like user ID, HTTP method, DB query)

The trace from earlier has five spans:

```text
Span 1: POST /payments/process     (the whole request)
  Span 2: auth.validate_token      (child of span 1)
  Span 3: inventory.check_stock    (child of span 1)
  Span 4: payment-gateway.charge   (child of span 1)
  Span 5: db.save_transaction      (child of span 1)
```

Span 1 is the **root span** — it represents the entire request. Spans 2-5 are **child spans** — they represent work that happens as part of the root request.

### How trace ID connects everything across services

Each trace has a unique **trace ID** — a random string like `a3ce929d0e0e4736f03067aa0ba902b7`. This ID is passed along with every request across service boundaries.

When the payment service calls the auth service, it includes the trace ID in the request header. The auth service creates its own span and attaches that same trace ID to it. When both spans land in the tracing backend, they are connected by the shared trace ID into one unified trace.

This is the key mechanism. Without the trace ID being passed between services, you would have isolated spans with no way to connect them.

```
Payment Service                Auth Service
      |                              |
Creates span (trace_id=abc123)       |
      |                              |
Calls auth with trace_id=abc123 ---> |
                              Creates span (trace_id=abc123, parent=payment)
                                     |
                              Returns response
      |
Trace backend connects spans by trace_id=abc123
```

> **Note:** The trace ID travels in an HTTP header called `traceparent`. The W3C TraceContext standard defines its format: `version-trace_id-parent_span_id-flags`. For example: `00-a3ce929d0e0e4736f03067aa0ba902b7-f03067aa0ba902b7-01`. You rarely need to work with this directly — the OpenTelemetry SDK handles it automatically.

### Parent and child spans — the waterfall

The parent-child relationship between spans creates the waterfall view you see in tracing tools like Jaeger or Grafana Tempo.

```
Root span: POST /payments/process ████████████████████████ 6020ms
  auth.validate_token             ██ 45ms
  inventory.check_stock            ██ 38ms
  payment-gateway.charge              ██████████████████ 5890ms
  db.save_transaction                                   ██ 47ms
```

Each bar starts at the moment the operation began (relative to the root span start) and ends when it completed. Overlapping bars mean operations ran in parallel. Sequential bars mean they ran one after another.

This waterfall view is how you instantly see which span is slow — it is the longest bar in the chart.

---

## How Context Propagation Works

### The mechanism that connects spans across services

**Context propagation** is how trace information travels from one service to another. Without it, each service creates isolated spans that cannot be connected into a trace.

The mechanism is straightforward: when Service A calls Service B, it injects the current trace context into the outgoing request headers. Service B extracts that context from the incoming headers, creates a new span as a child of the incoming context, and does the same when it calls Service C.

```
Service A                 Service B                 Service C
    |                         |                         |
Creates root span             |                         |
(trace_id=xyz, span_id=001)   |                         |
    |                         |                         |
HTTP call with header:        |                         |
traceparent: 00-xyz-001-01 -> |                         |
                    Extracts context                    |
                    Creates child span                  |
                    (trace_id=xyz, span_id=002,         |
                     parent_id=001)                     |
                              |                         |
                    HTTP call with header:              |
                    traceparent: 00-xyz-002-01 -------> |
                                               Extracts context
                                               Creates child span
                                               (trace_id=xyz, span_id=003,
                                                parent_id=002)
```

All three spans share trace_id=xyz. The tracing backend reconstructs the full trace from these three spans.

### What breaks when propagation fails

If any service in the chain does not pass the `traceparent` header forward, the trace breaks. Downstream spans cannot connect to the root, and you see orphaned spans in your tracing backend instead of a complete trace.

Common reasons propagation breaks:
* A service uses an HTTP client that does not auto-propagate headers
* An async job or message queue does not carry the trace context
* A load balancer or proxy strips custom headers
* A new service was added without OTel instrumentation

When you see broken or incomplete traces in Jaeger or Tempo, the first thing to check is where the `traceparent` header stops being passed.

> 🔴 **Common Mistake:** Forgetting to propagate context through message queues and async jobs. When the payment service puts a job on a Kafka queue and a worker picks it up, the worker is part of the same logical operation — but it runs in a separate process. Without explicit context injection into the Kafka message and extraction in the worker, the trace breaks here and you lose visibility into async operations.

---

## Instrumenting Python Services with OpenTelemetry

### Installing the SDK

OpenTelemetry for Python is split into packages. You install what you need:

```bash
## Core SDK — needed for all instrumentation
pip install opentelemetry-api opentelemetry-sdk

## Exporter to send traces to a collector or Jaeger
pip install opentelemetry-exporter-otlp

## Auto-instrumentation for Flask web framework
pip install opentelemetry-instrumentation-flask

## Auto-instrumentation for outgoing HTTP requests
pip install opentelemetry-instrumentation-requests

## Semantic conventions — standard attribute names
pip install opentelemetry-semantic-conventions
```

> **Note:** The OTel Python SDK is split into `opentelemetry-api` and `opentelemetry-sdk`. The API defines the interfaces. The SDK implements them. Your application code imports from the API. The SDK is configured at startup. If no SDK is configured, all API calls are no-ops — this means you can instrument a library with the OTel API without forcing its users to use OTel if they do not want to.

### Setting up a tracer and creating your first spans

```python
# tracing_setup.py
# Configure OpenTelemetry once at application startup
# Then use the tracer anywhere in your code

from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.resources import Resource

def setup_tracing(service_name: str, otlp_endpoint: str = "http://localhost:4317"):
    """
    Initialize OpenTelemetry tracing for a service.
    Call this once at application startup before any requests are handled.

    service_name: identifies this service in the tracing backend
    otlp_endpoint: where to send spans (OTel Collector or Jaeger)
    """

    # Resource describes this service to the tracing backend
    # service.name is the most important attribute — it appears in Jaeger/Tempo
    resource = Resource.create({
        "service.name": service_name,
        "service.version": "1.0.0",
        "deployment.environment": "production"
    })

    # TracerProvider is the central object that manages tracing
    provider = TracerProvider(resource=resource)

    # OTLPSpanExporter sends spans to the OTel Collector (or directly to Jaeger)
    # BatchSpanProcessor buffers spans and sends them in batches
    # — much more efficient than sending one span at a time
    # insecure=True disables TLS — required for local Jaeger/Collector without certificates
    # Remove insecure=True in production and configure proper TLS
    exporter = OTLPSpanExporter(endpoint=otlp_endpoint, insecure=True)
    provider.add_span_processor(BatchSpanProcessor(exporter))

    # Set as the global provider so trace.get_tracer() works anywhere in the app
    trace.set_tracer_provider(provider)

    return trace.get_tracer(service_name)
```

Using the tracer in your service code:

```python
# payment_service.py
# Example: instrumenting a payment processing function

from opentelemetry import trace
from opentelemetry.trace import Status, StatusCode

# Get a tracer — the name identifies which part of the code created the span
tracer = trace.get_tracer("payment-service")

def process_payment(user_id: str, amount: float, card_token: str) -> dict:
    """Process a payment request and return the result."""

    # start_as_current_span creates a span for this block of code
    # The span automatically closes when the with block exits
    # even if an exception is raised
    with tracer.start_as_current_span("process_payment") as span:

        # Attributes add context to the span — visible in Jaeger/Tempo
        # Use semantic conventions for standard fields (http.method, db.system)
        # Use your own names for business-specific attributes
        span.set_attribute("user.id", user_id)
        span.set_attribute("payment.amount", amount)
        span.set_attribute("payment.currency", "INR")

        try:
            # Each significant sub-operation gets its own child span
            # This is what creates the waterfall view
            with tracer.start_as_current_span("validate_card") as validate_span:
                result = validate_card_token(card_token)
                validate_span.set_attribute("card.valid", result["valid"])

            with tracer.start_as_current_span("charge_gateway") as gateway_span:
                charge = call_payment_gateway(amount, card_token)
                gateway_span.set_attribute("gateway.transaction_id", charge["txn_id"])
                gateway_span.set_attribute("gateway.response_code", charge["code"])

            # Mark span as successful
            span.set_status(Status(StatusCode.OK))
            return {"status": "success", "transaction_id": charge["txn_id"]}

        except Exception as e:
            # Record the exception so it appears in the trace
            span.record_exception(e)
            span.set_status(Status(StatusCode.ERROR), str(e))
            raise
```

### Adding attributes and events to spans

Attributes and events make spans rich with context. Without them, you know a span was slow but not why.

```python
from opentelemetry import trace

tracer = trace.get_tracer("order-service")

def check_inventory(product_id: str, quantity: int) -> bool:
    """Check if sufficient inventory exists for an order."""

    with tracer.start_as_current_span("check_inventory") as span:

        # Attributes: key-value pairs that describe the operation
        # These are searchable in Jaeger and Grafana Tempo
        span.set_attribute("product.id", product_id)
        span.set_attribute("requested.quantity", quantity)

        available = get_stock_from_db(product_id)
        span.set_attribute("available.quantity", available)

        # Events: timestamped markers for significant moments within a span
        # Think of them as lightweight log lines attached to the span
        if available < quantity:
            span.add_event("insufficient_stock", {
                "product_id": product_id,
                "requested": quantity,
                "available": available
            })
            return False

        span.add_event("inventory_confirmed")
        return True
```

> **Note:** The difference between attributes and events: attributes describe the span as a whole (what was the user ID, what was the HTTP method). Events mark specific moments within the span's lifetime (when did the cache miss happen, when did the retry trigger). Use attributes for facts about the operation, events for things that happened during it.

### Auto-instrumentation for Flask and outgoing requests

Manual instrumentation gives you full control but takes time. Auto-instrumentation wraps popular frameworks automatically so you get traces with no extra code.

```python
# app.py
# Flask application with automatic OTel instrumentation

from flask import Flask, request, jsonify
from opentelemetry.instrumentation.flask import FlaskInstrumentor
from opentelemetry.instrumentation.requests import RequestsInstrumentor
import requests

from tracing_setup import setup_tracing

app = Flask(__name__)

# Initialize tracing BEFORE instrumenting
# The service name appears in Jaeger and Tempo
tracer = setup_tracing(
    service_name="payment-api",
    otlp_endpoint="http://otel-collector:4317"
)

# FlaskInstrumentor automatically creates a span for every HTTP request
# — you get route, method, status code, and duration without any extra code
FlaskInstrumentor().instrument_app(app)

# RequestsInstrumentor automatically creates a span for every outgoing
# HTTP call made with the requests library, and propagates trace context
# so downstream services see the correct parent span
RequestsInstrumentor().instrument()


@app.route("/payments/process", methods=["POST"])
def process_payment():
    data = request.json

    # This span is created automatically by FlaskInstrumentor
    # You can enrich it by getting the current span
    # trace.get_current_span() is the correct way — do not call it on the tracer object
    current_span = trace.get_current_span()

    # This outgoing call automatically gets a child span with traceparent header
    # The auth service receives the header and creates its span as a child
    auth_response = requests.post(
        "http://auth-service/validate",
        json={"token": data.get("token")}
    )

    if not auth_response.json().get("valid"):
        return jsonify({"error": "unauthorized"}), 401

    # Process payment logic here
    return jsonify({"status": "success"})
```

---

## The OpenTelemetry Collector

### What the collector does and why you need it

The **OpenTelemetry Collector** is a standalone service that sits between your instrumented applications and your observability backends (Jaeger, Grafana Tempo, Prometheus, etc.).

Without the collector, every service needs to know about every backend — if you have 20 services and want to send traces to Jaeger and metrics to Prometheus, each service needs both exporters configured. Change backends and you update 20 services.

With the collector:

```
Service A  \
Service B   > ---> OTel Collector ---> Jaeger (traces)
Service C  /              |----------> Prometheus (metrics)
                          |----------> Grafana Loki (logs)
```

Every service sends data to the collector in one standard format (OTLP). The collector handles routing, filtering, and sending to the right backends. Change backends by updating one collector config.

### Receivers, processors, and exporters explained

The collector has three stages. Data flows through them in order:

**Receivers** — how data gets in. Your services push OTLP data to the receiver. The collector can also receive data from Prometheus, Jaeger, Zipkin, and other formats.

**Processors** — what happens to data in transit. You can batch spans for efficiency, filter out noise, add attributes like the environment or cluster name, or sample high-volume data before it reaches the backend.

**Exporters** — where data goes. One pipeline can fan out to multiple destinations simultaneously.

The data pipeline looks like this:

```
Application (sends OTLP)
        |
        v
    [Receiver]         receives OTLP on port 4317 (gRPC) or 4318 (HTTP)
        |
        v
    [Processor]        batch, filter, add attributes
        |
        v
    [Exporter]         send to Jaeger, Tempo, Prometheus, etc.
```

### A complete collector config for an AIOps ops stack

```yaml
## otel-collector-config.yaml
## A production-ready collector config for an AIOps environment
## Receives traces and metrics from services, sends to Jaeger and Prometheus

receivers:
  otlp:
    protocols:
      grpc:
        ## Services send traces and metrics to this port
        endpoint: 0.0.0.0:4317
      http:
        ## Alternative HTTP endpoint for services that prefer it
        endpoint: 0.0.0.0:4318

  ## Also scrape Prometheus metrics from the collector itself
  ## Useful for monitoring collector health
  prometheus:
    config:
      scrape_configs:
        - job_name: otel-collector
          scrape_interval: 10s
          static_configs:
            - targets: [localhost:8888]

processors:
  ## Batch spans before sending — much more efficient than one at a time
  ## send_batch_size: send when this many spans accumulate
  ## timeout: send even if batch isn't full after this long
  batch:
    send_batch_size: 1000
    timeout: 10s

  ## Add metadata to every span — useful for identifying source
  ## This adds cluster and environment to every span and metric
  resource:
    attributes:
      - key: cluster
        value: prod-mumbai
        action: insert
      - key: environment
        value: production
        action: insert

  ## Memory limiter prevents the collector from OOM crashing
  ## under high load — essential for production
  memory_limiter:
    check_interval: 5s
    limit_mib: 512       ## restart if collector uses more than 512MB
    spike_limit_mib: 128

exporters:
  ## Send traces to Jaeger (for development/internal use)
  otlp/jaeger:
    endpoint: jaeger:4317
    tls:
      insecure: true    ## remove this in production — use proper TLS

  ## Send traces to Grafana Tempo (for production)
  otlp/tempo:
    endpoint: tempo:4317
    tls:
      insecure: true

  ## Expose metrics in Prometheus format for scraping
  prometheus:
    endpoint: 0.0.0.0:8889
    namespace: otel

  ## Debug exporter — prints spans to stdout, useful during development
  ## Remove this in production
  debug:
    verbosity: basic

extensions:
  ## Exposes a health endpoint at http://localhost:13133
  ## Required for the curl health check below and for Kubernetes liveness probes
  health_check:
    endpoint: 0.0.0.0:13133

service:
  pipelines:
    ## Traces pipeline: receive from services, add metadata, send to Jaeger and Tempo
    traces:
      receivers: [otlp]
      processors: [memory_limiter, resource, batch]
      exporters: [otlp/jaeger, otlp/tempo]

    ## Metrics pipeline: receive from services and self-monitoring
    metrics:
      receivers: [otlp, prometheus]
      processors: [memory_limiter, resource, batch]
      exporters: [prometheus]

  ## Extensions must be listed here to be active — defining them above is not enough
  extensions: [health_check]
```

Run the collector with Docker during development:

```bash
## Run the OTel Collector with your config
docker run -d \
  --name otel-collector \
  -p 4317:4317 \     ## gRPC OTLP receiver
  -p 4318:4318 \     ## HTTP OTLP receiver
  -p 8889:8889 \     ## Prometheus metrics exporter
  -v $(pwd)/otel-collector-config.yaml:/etc/otelcol/config.yaml \
  otel/opentelemetry-collector-contrib:latest

## Check the collector is healthy
curl http://localhost:13133/
```

---

## Choosing a Tracing Backend

### Jaeger for local development

**Jaeger** is an open source distributed tracing backend originally built by Uber. It is the standard choice for local development and small to medium production setups.

Run Jaeger locally in one command:

```bash
## Run Jaeger all-in-one — includes UI, collector, and storage
## The UI is at http://localhost:16686
## Traces are received on port 4317 (OTLP) or 14268 (Jaeger native)
docker run -d \
  --name jaeger \
  -p 16686:16686 \   ## Jaeger UI
  -p 4317:4317 \     ## OTLP receiver
  -p 14268:14268 \   ## Jaeger native receiver
  jaegertracing/all-in-one:latest
```

Open `http://localhost:16686`, select your service from the dropdown, click "Find Traces", and you see all traces from your service.

Jaeger stores traces in memory by default — data disappears when the container restarts. For production use with Jaeger, add a persistent backend (Cassandra or Elasticsearch).

### Grafana Tempo for production

**Grafana Tempo** is the production-grade tracing backend from Grafana Labs. Its key advantage is storage efficiency — it only requires object storage (S3, GCS, or a local disk), which is far cheaper than Elasticsearch or Cassandra.

Tempo integrates tightly with Grafana dashboards and Grafana Loki (log storage). This means you can jump from a slow trace directly to the logs from that time window in the same UI.

For teams already using the Grafana stack (Prometheus + Grafana + Loki), Tempo is the natural choice for traces. The complete Grafana observability stack covers all three pillars in one place.

### What to look for in any backend

| Requirement | Why it matters |
|------------|---------------|
| Native OTLP support | No translation layer needed — send directly from collector |
| Trace to logs linking | Jump from a slow trace to the logs from the same time |
| Search by attributes | Find traces by user ID, error type, service name |
| Retention policy | How long traces are kept — balance cost vs debugging needs |
| Sampling support | High-volume environments need tail-based sampling at the backend |

---

## Sampling — Keeping What Matters

### Why you cannot trace everything

In a high-traffic system, tracing every single request is not practical. A service handling 10,000 requests per minute generates tens of thousands of spans per minute. Storing all of them is expensive and makes querying slow.

**Sampling** is the practice of only keeping a percentage of traces, chosen intelligently so the traces you keep are the ones worth investigating.

The important point: sampling applies to traces, not logs. You keep all logs. You sample traces. This is why the debugging workflow from earlier uses traces to find the slow request and logs to understand why it behaved that way.

### Head-based vs tail-based sampling

**Head-based sampling** makes the keep/drop decision at the beginning of the trace, before it completes.

```
Request arrives
    |
Decision: keep this trace? (random 10% chance)
    |
If keep: all spans in this request are recorded
If drop: no spans recorded, no overhead
```

Simple to implement. Low overhead. The problem: you make the decision before you know if the request was interesting. A 500 error or a 6-second request has the same chance of being dropped as a normal request.

**Tail-based sampling** makes the decision after the trace completes, based on what actually happened.

```
Request completes
    |
Was it slow? Did it have errors? Did it hit a critical path?
    |
If yes: keep the trace
If no: drop it
```

You end up with a collection of traces that are actually useful — slow requests, errors, unusual behaviour — rather than a random sample that might miss the interesting cases.

The downside: tail-based sampling requires buffering complete traces before deciding, which adds complexity and memory usage. The OTel Collector's `tail_sampling` processor handles this.

### Recommended sampling rates

| Environment | Approach | Rate |
|------------|---------|------|
| Development | Always sample | 100% — you want to see everything |
| Staging | Head-based | 100% — not enough traffic to worry about cost |
| Production (low traffic) | Head-based | 100% or 50% |
| Production (high traffic) | Head-based + tail-based | 1-10% head, keep all errors via tail |
| Critical endpoints | Always sample | 100% regardless of volume |

```yaml
## Tail-based sampling processor in the OTel Collector
## Keeps all error traces and slow traces, samples the rest at 10%

processors:
  tail_sampling:
    ## Wait this long to receive all spans for a trace before deciding
    decision_wait: 10s

    policies:
      ## Always keep traces with errors
      - name: keep-errors
        type: status_code
        status_code: {status_codes: [ERROR]}

      ## Always keep slow traces (over 2 seconds)
      - name: keep-slow
        type: latency
        latency: {threshold_ms: 2000}

      ## Keep 10% of remaining traces randomly
      - name: sample-remainder
        type: probabilistic
        probabilistic: {sampling_percentage: 10}

## Defining a processor does not enable it — you must add it to the pipeline.
## Here is the traces pipeline with tail sampling enabled:
## Order matters: memory_limiter first, tail_sampling before batch

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, resource, tail_sampling, batch]
      exporters: [otlp/jaeger, otlp/tempo]
```

> 📌 **Remember:** Sampling decisions propagate downstream. When Service A decides to sample a trace (keep it), it passes that decision to Service B via the `traceparent` header's flags field. Service B respects that decision — it does not re-sample independently. This is why the sampling decision is made at the entry point and followed consistently through the entire trace.

---

## Using Traces During Incidents

### Reading a trace waterfall

When you open a trace in Jaeger or Grafana Tempo, you see the waterfall view — a timeline of all spans in the trace.

Reading it:

```
Root span (total request time)   |████████████████████████| 6020ms
  ├── auth.validate_token        |██| 45ms          (starts at T=0)
  ├── inventory.check_stock         |██| 38ms        (starts after auth)
  ├── payment-gateway.charge           |████████████████| 5890ms
  └── db.save_transaction                              |██| 47ms
```

* **Width** of a bar = duration of that span
* **Position** (left-right) = when it started relative to the root
* **Indentation** = parent-child relationship
* **Colour** = usually green for success, red for errors

The slow span is always the widest bar. The error span is usually highlighted in red.

### Finding the root cause span

In most incidents, you are looking for one of three things:

**A slow span** — one service call is taking much longer than expected:
* Look for the widest bar in the waterfall
* Check the span attributes — does the DB query have a query string? Is it missing an index?
* Compare with a healthy trace from the same service — how long does this span normally take?

**An error span** — one service call is failing:
* Look for red spans in the waterfall
* Open the span and check the `exception` event — it contains the stack trace
* Check the status code attribute and error message

**A missing span** — a call you expect to see is not in the trace:
* This means context propagation broke somewhere
* The service that should be calling the missing service is the one to investigate
* Check if that service passes the `traceparent` header to its downstream calls

### Connecting traces to the RCA process

Traces are step 3 of the five-step RCA process from the RCA & Production Debugging module — they are the "where exactly did it break" signal.

A typical trace-assisted incident investigation:

```bash
## Step 1: Find a trace from the incident time window
## In Jaeger UI: search for service="payment-api" with time range during incident
## Or query programmatically:

import requests

## Query Jaeger API for slow traces (>2 seconds) in the last 15 minutes
## Note: Jaeger query APIs vary by version and deployment.
## In production, use Grafana Tempo UI or Jaeger UI instead of direct API queries.
response = requests.get("http://localhost:16686/api/traces", params={
    "service": "payment-api",
    "minDuration": "2s",        ## only traces slower than 2 seconds
    "limit": 10,
    "lookback": "15m"
})

traces = response.json()["data"]
print(f"Found {len(traces)} slow traces")

## Step 2: Identify the slow span in each trace
for trace in traces[:3]:
    for span in trace["spans"]:
        duration_ms = span["duration"] / 1000   ## Jaeger uses microseconds
        if duration_ms > 1000:
            print(f"Slow span: {span['operationName']} took {duration_ms:.0f}ms")
            ## Print span attributes for context
            for tag in span.get("tags", []):
                print(f"  {tag['key']}: {tag['value']}")
```

Once you identify the slow span from the trace, you know exactly which service to investigate next. You then check that specific service's logs for what it was doing during those slow seconds — closing the loop between traces and logs.

---

## Using Semantic Conventions

### Why standardized attribute names matter

When you add attributes to spans, you could name them anything:

```python
span.set_attribute("method", "POST")          # your own naming
span.set_attribute("http_method", "POST")     # someone else's naming
span.set_attribute("request.method", "POST")  # yet another
```

All three record the same fact. But when three different services each use different names, you cannot write a single query in Jaeger or Grafana Tempo that finds all HTTP POST spans across your system. Every team's traces look different. Dashboards break when you switch backends.

**Semantic conventions** are OpenTelemetry's standard dictionary of attribute names. When everyone uses the same names, traces become consistent and queryable regardless of which service produced them or which backend stores them.

### The most useful semantic conventions for ops

```python
## pip install opentelemetry-semantic-conventions
from opentelemetry.semconv.trace import SpanAttributes
from opentelemetry import trace

tracer = trace.get_tracer("payment-service")

## HTTP service span — use standard attribute names
with tracer.start_as_current_span("handle_payment_request") as span:
    ## Standard HTTP attributes — recognised by Jaeger, Tempo, Datadog, Honeycomb
    span.set_attribute(SpanAttributes.HTTP_METHOD, "POST")
    span.set_attribute(SpanAttributes.HTTP_URL, "https://api.razorpay.com/v1/payments")
    span.set_attribute(SpanAttributes.HTTP_STATUS_CODE, 200)

    ## Standard database attributes
    with tracer.start_as_current_span("db_query") as db_span:
        db_span.set_attribute(SpanAttributes.DB_SYSTEM, "postgresql")
        db_span.set_attribute(SpanAttributes.DB_NAME, "payments_db")
        db_span.set_attribute(SpanAttributes.DB_STATEMENT,
                              "SELECT * FROM transactions WHERE user_id = $1")

    ## Standard RPC attributes for service-to-service calls
    with tracer.start_as_current_span("call_auth_service") as rpc_span:
        rpc_span.set_attribute(SpanAttributes.RPC_SYSTEM, "grpc")
        rpc_span.set_attribute(SpanAttributes.RPC_SERVICE, "auth.AuthService")
        rpc_span.set_attribute(SpanAttributes.RPC_METHOD, "ValidateToken")
```

### The most commonly used attributes

| Category | Attribute | Example Value |
|----------|-----------|--------------|
| HTTP | `http.method` | `"POST"` |
| HTTP | `http.url` | `"https://api.razorpay.com/v1/payments"` |
| HTTP | `http.status_code` | `200` |
| Database | `db.system` | `"postgresql"` or `"redis"` |
| Database | `db.name` | `"payments_db"` |
| Database | `db.statement` | `"SELECT * FROM users WHERE id=$1"` |
| Network | `net.peer.name` | `"redis-cache.internal"` |
| Network | `net.peer.port` | `6379` |
| Service | `service.name` | `"payment-api"` |
| Service | `service.version` | `"2.4.1"` |
| RPC | `rpc.system` | `"grpc"` |
| RPC | `rpc.service` | `"auth.AuthService"` |

> 💡 **Tip:** Auto-instrumentation libraries like `FlaskInstrumentor` and `RequestsInstrumentor` already use semantic conventions automatically — you get `http.method`, `http.status_code`, and `http.url` without writing them yourself. Use them manually only for your own custom spans where the auto-instrumentation does not reach.

> 📌 **Remember:** Semantic conventions are not required — your spans work fine without them. But if you ever want to use a pre-built Grafana dashboard for HTTP services, search all DB spans across 20 services in one query, or switch from Jaeger to Tempo without rewriting your queries, consistent attribute names make all of that possible. Adopt them from the start — retrofitting them later is painful.

---

## Hands-On: Instrument a Python Service End to End

### What you will build

A simple Flask payment API fully instrumented with OpenTelemetry. Traces sent to a local Jaeger instance. You will fire a request, open Jaeger, and see the full trace.

### Step 1: Install everything

```bash
pip install flask \
  opentelemetry-api \
  opentelemetry-sdk \
  opentelemetry-exporter-otlp \
  opentelemetry-instrumentation-flask \
  opentelemetry-instrumentation-requests
```

### Step 2: Start Jaeger

```bash
## Start Jaeger — the UI will be at http://localhost:16686
docker run -d \
  --name jaeger \
  -p 16686:16686 \
  -p 4317:4317 \
  jaegertracing/all-in-one:latest

## Confirm it is running
curl http://localhost:16686/
```

### Step 3: Write the instrumented service

```python
## payment_api.py
## A fully instrumented Flask service

from flask import Flask, jsonify, request
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.resources import Resource
from opentelemetry.instrumentation.flask import FlaskInstrumentor
from opentelemetry.trace import Status, StatusCode
import time
import random

## ── Tracing Setup ─────────────────────────────────────────────────────────

resource = Resource.create({"service.name": "payment-api"})
provider = TracerProvider(resource=resource)

## Send spans to Jaeger running locally
exporter = OTLPSpanExporter(endpoint="http://localhost:4317", insecure=True)
provider.add_span_processor(BatchSpanProcessor(exporter))
trace.set_tracer_provider(provider)

tracer = trace.get_tracer("payment-api")

## ── Flask App ─────────────────────────────────────────────────────────────

app = Flask(__name__)
FlaskInstrumentor().instrument_app(app)   ## auto-instruments all Flask routes

@app.route("/payments/process", methods=["POST"])
def process_payment():
    data = request.json or {}

    with tracer.start_as_current_span("process_payment") as span:
        span.set_attribute("user.id", data.get("user_id", "unknown"))
        span.set_attribute("amount", data.get("amount", 0))

        try:
            ## Simulate calling an auth service
            with tracer.start_as_current_span("auth.validate_token") as auth_span:
                time.sleep(0.045)   ## simulates 45ms auth call
                auth_span.set_attribute("auth.valid", True)

            ## Simulate calling inventory service
            with tracer.start_as_current_span("inventory.check_stock") as inv_span:
                time.sleep(0.038)   ## simulates 38ms inventory call
                inv_span.set_attribute("product.in_stock", True)

            ## Simulate calling payment gateway — sometimes slow
            with tracer.start_as_current_span("payment_gateway.charge") as gw_span:
                ## 20% chance of being slow — simulates a degraded gateway
                delay = random.choice([0.05, 0.05, 0.05, 0.05, 5.89])
                time.sleep(delay)
                gw_span.set_attribute("gateway.response_ms", delay * 1000)
                gw_span.set_attribute("gateway.provider", "razorpay")

                if delay > 1:
                    ## Add an event marking the slow detection
                    gw_span.add_event("slow_gateway_detected", {
                        "threshold_ms": 1000,
                        "actual_ms": delay * 1000
                    })

            span.set_status(Status(StatusCode.OK))
            return jsonify({"status": "success", "transaction_id": "txn_xyz123"})

        except Exception as e:
            span.record_exception(e)
            span.set_status(Status(StatusCode.ERROR), str(e))
            return jsonify({"error": str(e)}), 500

if __name__ == "__main__":
    app.run(port=8080, debug=False)
```

### Step 4: Run and send a request

```bash
## Start the payment API
python3 payment_api.py &

## Send a test request
curl -X POST http://localhost:8080/payments/process \
  -H "Content-Type: application/json" \
  -d '{"user_id": "rahul@company.com", "amount": 1500}'

## Send 5 more to have enough data to look at in Jaeger
for i in {1..5}; do
  curl -s -X POST http://localhost:8080/payments/process \
    -H "Content-Type: application/json" \
    -d "{\"user_id\": \"user_$i\", \"amount\": $((RANDOM % 5000))}"
done
```

### Step 5: View traces in Jaeger

```bash
## Open Jaeger UI in your browser
open http://localhost:16686

## In the UI:
## 1. Select "payment-api" from the Service dropdown
## 2. Click "Find Traces"
## 3. Look for the slow trace — it will show a much longer total duration
## 4. Click on it to see the waterfall
## 5. Find the payment_gateway.charge span — it will be the widest bar
```

What you should see:
* Fast traces: total duration around 140ms with all spans narrow
* Slow trace: total duration around 6 seconds with the `payment_gateway.charge` span spanning most of the waterfall

This is exactly what a real payment gateway degradation looks like in production.

### Step 6: Clean up

```bash
## Stop the Flask app
kill %1

## Stop Jaeger
docker stop jaeger && docker rm jaeger
```

---

## Connecting Traces to Metrics and Logs

### Why correlation matters

A trace on its own tells you one request was slow. Connecting it to metrics tells you how many requests were slow and whether it is getting worse. Connecting it to logs tells you why the slow span made the decisions it made. This three-way correlation is what modern incident response relies on — and it is one of the most common interview topics for SRE and Platform Engineer roles.

### Trace to metric correlation

The workflow looks like this:

    Prometheus alert: p99 latency above 2s on payment-api
            |
            v
    Open Grafana — latency metric shows spike started at 14:32
            |
            v
    Open Jaeger/Tempo — filter traces for payment-api after 14:32
    with duration > 2s
            |
            v
    Find the slow span: payment_gateway.charge is 5.8s
            |
            v
    Open Prometheus — check payment_gateway specific metrics
    (if instrumented separately)
            |
            v
    Root cause confirmed: payment gateway latency spiked at 14:32

The trace narrows the blame to one specific call. The metric confirms it is widespread, not just one unlucky request.

### Trace to log correlation

The most powerful pattern: inject the trace ID into your log lines so you can jump from a trace directly to the logs from that same request.

```python
# trace_log_correlation.py
# Inject trace ID into log records so logs and traces are linkable

import logging
from opentelemetry import trace

class TraceIDFilter(logging.Filter):
    """
    A logging filter that adds the current trace ID to every log record.
    Attach this to your logger at startup.

    With this in place, every log line will contain the trace ID.
    When you find a slow trace in Jaeger, copy the trace ID and
    search for it in your log aggregator (Loki, ELK, CloudWatch)
    to see exactly what the code was doing during that request.
    """
    def filter(self, record):
        # Get the current active span
        span = trace.get_current_span()
        ctx = span.get_span_context()

        if ctx.is_valid:
            # Format trace_id as a 32-character hex string
            # This matches the format shown in Jaeger and Grafana Tempo
            record.trace_id = format(ctx.trace_id, "032x")
            record.span_id = format(ctx.span_id, "016x")
        else:
            # No active trace — happens for background jobs and startup code
            record.trace_id = "no-trace"
            record.span_id = "no-span"

        return True

# Setup: attach the filter to your logger
def setup_logging_with_trace_id():
    """Configure logging to include trace IDs in every log line."""

    # Add trace ID to log format so it appears in every line
    formatter = logging.Formatter(
        "%(asctime)s %(levelname)s %(name)s "
        "[trace_id=%(trace_id)s span_id=%(span_id)s] %(message)s"
    )

    handler = logging.StreamHandler()
    handler.setFormatter(formatter)
    handler.addFilter(TraceIDFilter())

    root_logger = logging.getLogger()
    root_logger.addHandler(handler)
    root_logger.setLevel(logging.INFO)

# Usage: after calling setup_logging_with_trace_id(), every log line
# automatically includes the trace ID:
#
# 2024-11-14 14:32:15 INFO payment [trace_id=a3ce929d0e0e4736 span_id=f03067aa] payment started
# 2024-11-14 14:32:15 INFO payment [trace_id=a3ce929d0e0e4736 span_id=f03067aa] gateway call initiated
# 2024-11-14 14:32:21 ERROR payment [trace_id=a3ce929d0e0e4736 span_id=f03067aa] gateway timeout after 5890ms
```

Now your incident workflow becomes:

```text
Slow trace found in Jaeger
        |
        v
Copy trace_id: a3ce929d0e0e4736
        |
        v
Search logs in Loki or ELK:
{app="payment-api"} |= "a3ce929d0e0e4736"
        |
        v
See every log line from that exact request
including the gateway decision and the timeout details
```

This is the difference between knowing a request was slow (trace) and understanding why it made every decision it did (logs). You get both, linked by the trace ID.

> 💡 **Tip:** Grafana makes this connection native — if you use Grafana Tempo for traces and Grafana Loki for logs with trace IDs in your log format, Grafana automatically shows a "Logs" button inside every trace view. One click takes you from the slow span directly to the log lines from that request, with no manual searching.

---

## Quick Reference and Common Mistakes

### OTel command and concept reference

| Concept | What it is |
|---------|-----------|
| `TracerProvider` | Central object that manages tracing — configure once at startup |
| `tracer.start_as_current_span()` | Create and start a span as a context manager |
| `span.set_attribute(key, value)` | Add key-value context to a span |
| `span.add_event(name, attributes)` | Add a timestamped log-like marker to a span |
| `span.record_exception(exception)` | Attach an exception and its stack trace to a span |
| `span.set_status(Status(StatusCode.ERROR))` | Mark a span as failed |
| `BatchSpanProcessor` | Buffers spans and sends in batches — always use in production |
| `OTLPSpanExporter` | Sends spans to OTel Collector or compatible backend |
| `FlaskInstrumentor` | Auto-instruments Flask routes — no manual spans needed |
| `RequestsInstrumentor` | Auto-instruments outgoing HTTP calls and propagates context |
| `traceparent` header | W3C standard header that carries trace ID between services |

### Common mistakes

**Not calling FlaskInstrumentor before the first request.** Auto-instrumentation must be set up before any requests are handled — ideally right after creating the Flask app. Calling it after the app has already received requests means some routes are not instrumented.

**Using ConsoleSpanExporter in production.** The console exporter prints spans to stdout — useful for debugging but it creates enormous log volume in production and provides no querying capability. Always switch to OTLP export before deploying.

**Creating a new TracerProvider for every request.** TracerProvider is expensive to create and should be a singleton. Create it once at startup, set it as the global default with `trace.set_tracer_provider(provider)`, and use `trace.get_tracer(name)` everywhere else.

**Not recording exceptions on spans.** A span with status ERROR but no exception attached tells you something failed but not what. Always call `span.record_exception(e)` inside your except blocks. This is what shows the stack trace in Jaeger.

**Forgetting insecure=True when connecting to a local collector.** By default the OTLP gRPC exporter uses TLS. Local Jaeger and the OTel Collector in development typically do not have TLS configured. Set `insecure=True` in the exporter or spans will silently fail to export.

**Not checking if spans actually arrive.** A common trap: you add instrumentation, start the app, send requests, and see no traces in Jaeger. The instrumentation might be misconfigured or the exporter might be failing silently. Add `SimpleSpanProcessor(ConsoleSpanExporter())` temporarily during development to verify spans are being created before switching to OTLP export.

**Sampling at 100% in high-traffic production.** 10,000 requests per minute with 5 spans each is 50,000 spans per minute. At 100% sampling this is expensive and query performance degrades. Set a sensible sampling rate for production and use tail-based sampling to ensure errors and slow requests are always kept.

