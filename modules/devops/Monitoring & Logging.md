---
title: "Monitoring & Logging"
slug: "monitoring-logging-devops-devsecops"
tags: "PROMETHEUS, GRAFANA, ELK-STACK, OBSERVABILITY, LOGGING, MONITORING"
description: "Know how systems are tracked with dashboards."
primaryKeyword: ""
---

## Why Monitoring and Logging Exists

### Introduction

Imagine you own a shop. You have security cameras, a cash register that records every sale, and a thermometer on the wall. If something goes wrong — a theft, a broken fridge, a fire — you know immediately. You do not wait for a customer to call and complain the next morning.

Monitoring is exactly this for your software. Without it, you are running a shop with no cameras, no receipts, and no thermometer. You only find out something broke when users start screaming.

### The Real Cost of Not Monitoring

Here is a real scenario. Your payment service breaks at 11pm on a Friday. Users cannot checkout. Your team finds out Saturday morning when the CEO calls. By then, thousands of orders are lost.

With monitoring, Grafana sends a Slack alert at 11:01pm. A developer fixes it in 20 minutes. No customers notice anything major. No CEO phone calls.

This is the difference between a reactive team that always fights fires and a proactive team that catches problems before users do.

### Where Monitoring Fits in the DevOps Lifecycle

Development
        → Developers write code AND add metrics/logging as they go
        ↓
    CI/CD Pipeline
        → Pipeline checks that metrics endpoints exist and respond
        ↓
    Staging Environment
        → Full monitoring stack runs here — same as production
        ↓
    Production
        → Monitoring watches every request, error, and resource
        ↓
    Incident Response
        → Monitoring tells you FIRST. Logs tell you WHY.
        ↓
    Continuous Improvement
        → Historical data shows where to optimize and scale

> 📌 **Remember:** The goal is not to know when things break. The goal is to know things are *about to break* before they do. Reactive monitoring catches problems. Proactive monitoring prevents them.

---

## Monitoring vs Logging - Understanding the Difference

### Introduction

These two things work together but they serve completely different purposes. Beginners often think one replaces the other. It does not. You need both.

### Monitoring - Number Over Time

Monitoring tracks numbers at regular intervals. Every 15 seconds, every minute — it records a snapshot. These numbers are called **metrics**.

```
CPU usage: 74%
Memory used: 2.1 GB of 4 GB
HTTP requests per second: 340
Error rate: 0.2%
Response time at p99: 180ms
```

Metrics tell you *that* something is wrong. They do not tell you *why*.

### Logging - Events That Happened

Logging records events — a written history of exactly what your application did, step by step.

```
2026-05-14 14:32:01 INFO  User 4521 logged in
2026-05-14 14:32:04 ERROR Database connection timeout after 30s
2026-05-14 14:32:04 ERROR Failed to process payment for order #9912
2026-05-14 14:32:05 WARN  Retry attempt 1 of 3
2026-05-14 14:32:08 ERROR All retries exhausted — order #9912 failed
```

Logs answer *what exactly happened and why it broke*.

### Why You Need Both Together

Alert fires: "Error rate jumped from 0.2% to 15% at 14:32"
            ↓
    Open Grafana → see the spike started at exactly 14:32:04
            ↓
    Check the logs for that exact time window
            ↓
    See: "Database connection timeout" repeating on every request
            ↓
    Root cause found: database connection pool exhausted
            ↓
    Fix: increase connection pool size

Without monitoring — you miss the problem entirely.
Without logs — you know something is wrong but cannot figure out why.

| | Monitoring | Logging |
|---|---|---|
| What it tracks | Numbers (metrics) over time | Events and messages with timestamps |
| Best for | Detecting problems and alerting | Diagnosing root cause |
| Data type | Time-series numbers | Text lines |
| Storage | Time-series database | Log aggregation system |
| Tools | Prometheus, Datadog, CloudWatch | Loki, ELK Stack, Splunk |
| Question answered | Is something wrong? | What exactly went wrong? |

---

## Types of Monitoring in DevOps

### Introduction

Not everything needs to be monitored the same way. Here are the five types every DevOps engineer uses.

### Infrastructure Monitoring

Watches the physical or virtual machines your apps run on. This is the foundation — if your server runs out of memory or disk, everything on it fails.

What it tracks:
* CPU usage — is the processor overloaded?
* Memory — is the app leaking memory slowly?
* Disk space — is the server about to run out of storage?
* Network traffic — how much data is moving in and out?
* Disk I/O — how fast can the server read and write?

**Tool:** Node Exporter collects all of this from Linux servers automatically.

### Application Performance Monitoring (APM)

Watches your actual application — not the server it runs on, but the code itself.

What it tracks:
* How many requests per second is the app handling?
* How long does each request take?
* Which endpoints are slowest?
* How many errors is the app returning?
* How long do database queries take?

A server with 10% CPU can still be returning 500 errors to every user. APM catches this when infrastructure monitoring cannot.

### Network Monitoring

Watches connections between your services and the outside world.

What it tracks:
* Is a URL reachable from the internet?
* How long does DNS take?
* Are SSL certificates about to expire?
* Is an internal service reachable from another service?

**Tool:** Blackbox Exporter lets Prometheus probe URLs and report if they are up or down.

### Synthetic Monitoring

Simulates real user actions on a schedule. Instead of waiting for a real user to find that checkout is broken, a script runs every 5 minutes pretending to be a user — going through the entire checkout flow. If any step fails, you get alerted immediately.

Think of it as a robot that pretends to be a user around the clock.

### Dependent System Monitoring

Modern apps rarely run alone. They depend on third-party APIs, payment gateways, cloud services, and databases managed by other teams. This type watches those external dependencies.

Your app might be perfectly healthy while a payment gateway is down. Without monitoring the dependency, you have no idea why users cannot complete purchases.

| Type | What It Watches | When You Need It |
|---|---|---|
| Infrastructure | Servers — CPU, memory, disk | Always — foundation of everything |
| APM | Your application's behavior | Always — catches code-level problems |
| Network | URLs, DNS, SSL, connections | Always — catches connectivity issues |
| Synthetic | Simulated user journeys | When user flows are business-critical |
| Dependent | External APIs and services | When you rely on third-party services |

---

## The Observability Stack - How Everything Connects

### Introduction

**Observability** is a bigger idea than monitoring. A system is observable if you can understand its internal state just by looking at the data it produces. Monitoring is one part of observability.

### The Three Pillars of Observability

Metrics  →  Numbers over time      →  Prometheus collects, Grafana shows
    Logs     →  Text events            →  Loki collects, Grafana shows
    Traces   →  Request journeys       →  Jaeger or Tempo (advanced topic)

Most teams start with metrics and logs. Traces are added later for complex distributed systems.

### How the Full Stack Connects

Your Application
            │
            ├── Exposes /metrics endpoint (numbers every 15s)
            │               ↓
            │       Prometheus scrapes it
            │               ↓
            │       Stores in time-series database
            │               ↓
            │       Grafana reads and draws dashboards
            │               ↓
            │       Alertmanager fires alerts to Slack / email
            │
            └── Writes log lines to stdout or files
                            ↓
                    Promtail reads and ships to Loki
                            ↓
                    Loki stores logs indexed by labels
                            ↓
                    Grafana reads and shows log panels

> 💡 **Tip:** Grafana is the single window for everything. It connects to both Prometheus and Loki. You can click a spike on a graph and immediately see the logs from that exact moment — metrics and logs side by side.

---

## Monitoring Tools Landscape

### Introduction

Before diving into setup, understand what tools exist and when to use each.

### Open Source Stack - Prometheus + Grafana + Loki

Free, runs on your own servers, battle-tested at thousands of companies. This is the most common setup in DevOps teams that manage their own infrastructure. This is what this entire guide teaches.

* Pros: free, fully customizable, no data leaves your servers, massive community
* Cons: you manage it yourself — setup and maintenance is your responsibility

### ELK Stack

Elasticsearch + Logstash + Kibana. Extremely powerful for log management. Elasticsearch indexes every word of every log line, making full-text search very fast. But it is also resource-heavy and complex.

Use ELK when you have massive log volumes and need advanced search across hundreds of services.

### Datadog

Commercial cloud platform. Handles metrics, logs, APM, and traces all in one subscription. You send your data to their servers. Zero infrastructure to manage. Gets expensive at scale.

Use Datadog when your team cannot afford to manage monitoring infrastructure and has the budget.

### New Relic

Similar to Datadog — commercial, cloud-based, all-in-one. Strong APM features. Has a generous free tier, good for smaller teams.

### Splunk

Enterprise-grade log management and security analytics. Common in large enterprises and regulated industries where compliance is a priority. Very expensive but very powerful for security operations teams.

| Tool | Cost | Managed | Best For |
|---|---|---|---|
| Prometheus + Grafana + Loki | Free | No — you run it | Teams with DevOps expertise |
| ELK Stack | Free (self-hosted) | No | Large log volumes, advanced search |
| Datadog | Paid per usage | Yes | Teams wanting zero maintenance |
| New Relic | Free tier + paid | Yes | APM focus, smaller teams |
| Splunk | Expensive | Both options | Enterprise security and compliance |

> 📌 **Remember:** This guide teaches the open source stack. Master this and you understand the concepts behind every other tool. The principles transfer directly to Datadog and New Relic — they just have different UIs.

---

## What is Prometheus

### Introduction

Prometheus is an open-source monitoring system that collects and stores metrics as time-series data. It is the most widely used monitoring tool in DevOps — especially in Kubernetes environments.

It was built at SoundCloud in 2012 and donated to the CNCF (the same foundation that runs Kubernetes) in 2016. Today it is a graduated CNCF project — production-proven and trusted worldwide.

### The Pull Model - How Prometheus Collects Data

Most monitoring tools have applications *push* data to a central server. Prometheus does the opposite — it *pulls* data from your applications on a schedule.

    Prometheus Server
            │
            │  "Give me your metrics" — every 15 seconds
            ▼
    Your Application at /metrics endpoint
            │
            │  Returns plain text metrics
            ▼
    Prometheus reads, timestamps, and stores the data
            │
            ▼
    Grafana reads from Prometheus and draws dashboards

Your application exposes a `/metrics` URL. Prometheus visits it every 15 seconds, reads the numbers, and stores them with a timestamp. It is as simple as an HTTP GET request on a schedule.

**Why pull instead of push?**

Prometheus knows exactly which apps it is monitoring because it configured them itself. If an app disappears — pod crashes, server dies — Prometheus immediately knows because the scrape fails. With push, a dead app simply stops sending data and you might not notice for a long time.

### Key Terms You Must Know

| Term | What It Means |
|---|---|
| Metric | A number you want to track — CPU usage, request count, error rate |
| Time-series | A metric recorded at many points in time — shows how it changes |
| Target | Any system Prometheus scrapes — your app, a server, a database |
| Exporter | A tool that collects metrics from a system and exposes them for Prometheus |
| Scrape | The act of Prometheus pulling metrics from a target |
| PromQL | Prometheus Query Language — how you ask questions about your metrics |
| Alertmanager | Sends alerts to Slack, email, PagerDuty when alert rules fire |
| Label | A key-value tag on a metric — e.g. `method="GET"`, `status="200"` |

---

## Prometheus Architecture - How It All Fits Together

### Introduction

Understanding the architecture means you know exactly where to look when something is not working.

    ┌──────────────────────────────────────────────────────┐
    │                   Prometheus Server                   │
    │                                                      │
    │   ┌─────────────┐        ┌──────────────────┐       │
    │   │  Retrieval  │        │  TSDB Storage    │       │
    │   │  (Scraper)  │───────>│  (15 days data)  │       │
    │   └─────────────┘        └────────┬─────────┘       │
    │          │                        │                  │
    │          │                ┌───────▼────────┐        │
    │          │                │   HTTP API     │        │
    │          │                └───────┬────────┘        │
    └──────────┼────────────────────────┼─────────────────┘
               │                        │
    ┌──────────▼──────────┐   ┌─────────▼────────┐   ┌──────────────────┐
    │  Your Application   │   │    Grafana        │   │  Alertmanager    │
    │  /metrics endpoint  │   │  (Dashboards)     │   │  (Slack, Email)  │
    └─────────────────────┘   └──────────────────┘   └──────────────────┘

### What Each Part Does

**Retrieval (Scraper)** — visits every configured target on a schedule. Reads the `/metrics` URL, collects numbers, hands them to storage. You configure which targets to scrape inside `prometheus.yml`.

**TSDB (Time Series Database)** — stores every scraped metric with its timestamp. By default keeps 15 days of data. Data older than the retention period is automatically deleted. This is a local disk database.

**HTTP API** — what Grafana connects to when reading metrics. Also powers the Prometheus web UI at port 9090. You can run PromQL queries directly in a browser here.

**Alertmanager** — a separate component, not built into Prometheus. Prometheus evaluates alert rules and fires them. Alertmanager receives fired alerts and decides what to do — which team to notify, which channel to use, whether to group similar alerts, whether to silence during maintenance.

---

## Prometheus Metric Types

### Introduction

Prometheus has four metric types. You need to understand them to write correct PromQL queries and to instrument your own applications properly.

### Counter - Only Goes Up

A number that only ever increases. It never goes down except when the application restarts (then it resets to zero).

Use counters for: total requests served, total errors, total bytes sent, total jobs processed.

```
http_requests_total{method="GET", route="/", status="200"} 48293
http_requests_total{method="POST", route="/api/orders", status="500"} 73
```

> 🔴 **Common Mistake:** Never graph a raw counter in Grafana. The number only goes up so the graph is always a rising line and tells you nothing useful. Always use `rate()` to turn it into "how many per second" — that is the meaningful measurement.

### Gauge - Goes Up and Down

Represents the current value of something. Can freely increase or decrease.

Use gauges for: current CPU usage, current memory, current active connections, current queue size.

```
node_memory_MemAvailable_bytes 2147483648
node_cpu_usage_percent 74.3
http_active_connections 127
```

You can graph gauges directly — the value at each point in time is meaningful on its own.

### Histogram - Tracking Distributions

Samples observations and counts them into configurable buckets. This is how you measure things like request latency — how many requests took under 100ms, under 500ms, over 1 second.

```
http_request_duration_seconds_bucket{le="0.1"}  8423   ## requests faster than 100ms
http_request_duration_seconds_bucket{le="0.5"}  14201  ## requests faster than 500ms
http_request_duration_seconds_bucket{le="1.0"}  14819  ## requests faster than 1s
http_request_duration_seconds_bucket{le="+Inf"} 14823  ## all requests total
http_request_duration_seconds_count 14823
http_request_duration_seconds_sum 1847.3
```

Histograms let you calculate percentiles — p50 (median), p95, p99. The **p99 latency** is the response time that 99% of your users experience or better. This is the standard way teams measure application performance.

### Summary - Similar to Histogram

Also tracks distributions but calculates percentiles inside your application rather than letting Prometheus calculate them. This makes summaries less flexible — you cannot aggregate percentiles from multiple instances of your app. Always prefer histograms.

| Type | Goes Up/Down | Use For | Example |
|---|---|---|---|
| Counter | Up only | Totals — requests, errors, bytes | `http_requests_total` |
| Gauge | Both directions | Current values — CPU, memory, connections | `node_memory_free_bytes` |
| Histogram | Samples | Latency, response size, distributions | `http_request_duration_seconds` |
| Summary | Samples | Same as histogram, less flexible | `rpc_duration_seconds` |

---

## Exporters - Collecting Metrics from Everything

### Introduction

Your application can expose a `/metrics` endpoint directly. But what about your Linux server? Your MySQL database? Your Redis cache? These systems do not natively expose Prometheus metrics.

**Exporters** solve this. An exporter is a small program that runs alongside a system, collects its metrics, and translates them into Prometheus format. Prometheus then scrapes the exporter just like any other target.

### Node Exporter - Linux Server Metrics

The most commonly used exporter. Runs on every Linux server and exposes hundreds of system-level metrics.

What it collects:
* CPU usage per core and per mode (user, system, idle, wait)
* Memory — total, used, free, cached, buffered
* Disk — space per partition, read/write operations per second
* Network — bytes in/out per interface, errors, dropped packets
* System load averages and open file descriptors

```bash
## Run Node Exporter with Docker
docker run -d \
  --name node-exporter \
  --net="host" \
  --pid="host" \
  -v "/:/host:ro,rslave" \
  prom/node-exporter:latest \
  --path.rootfs=/host

## Runs on port 9100
## Visit http://localhost:9100/metrics to see all metrics
```

### cAdvisor - Docker Container Metrics

Collects resource usage metrics for every Docker container running on a host.

What it collects per container:
* CPU usage
* Memory usage and limits
* Network bytes in/out
* Disk reads and writes

```bash
## Run cAdvisor with Docker
docker run -d \
  --name cadvisor \
  --volume=/var/run/docker.sock:/var/run/docker.sock:ro \
  --volume=/sys:/sys:ro \
  --volume=/var/lib/docker/:/var/lib/docker:ro \
  --publish=8080:8080 \
  gcr.io/cadvisor/cadvisor:latest

## Runs on port 8080
## Visit http://localhost:8080/metrics
```

### Blackbox Exporter - Probing URLs and Endpoints

Does not monitor from the inside. Probes from the outside — like a real user trying to reach your application.

What it can probe:
* HTTP/HTTPS — is the URL responding? What is the status code? How long does it take?
* TCP connections — is the port open?
* DNS resolution — is the domain resolving correctly?
* SSL certificates — how many days until expiry?

### Exporters Reference Table

| Exporter | What It Monitors | Port |
|---|---|---|
| Node Exporter | Linux server — CPU, memory, disk, network | 9100 |
| cAdvisor | Docker containers | 8080 |
| kube-state-metrics | Kubernetes objects — pods, deployments, nodes | 8080 |
| MySQL Exporter | MySQL database queries and performance | 9104 |
| Redis Exporter | Redis memory, commands, connections | 9121 |
| Postgres Exporter | PostgreSQL connections and query stats | 9187 |
| Blackbox Exporter | HTTP/TCP probing — is a URL responding? | 9115 |
| NGINX Exporter | NGINX request rates and connections | 9113 |

> 💡 **Tip:** For any technology your team uses, search for "prometheus exporter" plus the technology name. Almost every major database, message queue, and web server has a maintained exporter available.

---

## Installing Prometheus

### Option 1 — Docker Compose (Start Here)

The fastest way to get Prometheus running for learning and local development.

Create a folder called `monitoring/` and add these two files.

**Create `prometheus.yml` first** — this tells Prometheus what to scrape:

```yaml
## prometheus.yml

global:
  scrape_interval: 15s      ## scrape every target every 15 seconds
  evaluation_interval: 15s  ## evaluate alert rules every 15 seconds

scrape_configs:
  ## Prometheus scrapes itself so you can monitor its own health
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  ## Scrape Node Exporter for server metrics
  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node-exporter:9100']
```

**Create `docker-compose.yml`:**

```yaml
## docker-compose.yml

version: '3.8'

services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=15d'
    restart: unless-stopped

  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    ports:
      - "9100:9100"
    restart: unless-stopped

volumes:
  prometheus_data:
```

```bash
## Start everything
docker compose up -d

## Check both containers are running
docker compose ps

## View logs if something looks wrong
docker compose logs prometheus
```

Open `http://localhost:9090`. Click **Status → Targets**. You should see two targets both showing **State: UP**.

If a target shows DOWN, the endpoint is not reachable. Click on it to see the error message.

### Option 2 — Kubernetes with Helm

For Kubernetes, the `kube-prometheus-stack` Helm chart installs Prometheus, Grafana, Alertmanager, Node Exporter, and kube-state-metrics all in one command.

```bash
## Add the Helm chart repository
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

## Install the full monitoring stack into a monitoring namespace
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace

## Check all pods started correctly
kubectl get pods -n monitoring

## Access Grafana locally
kubectl port-forward -n monitoring deployment/prometheus-grafana 3000

## Access Prometheus UI
kubectl port-forward -n monitoring svc/prometheus-kube-prometheus-prometheus 9090
```

Open `http://localhost:3000` for Grafana. Default credentials: username `admin`, password `prom-operator`.

### Data Retention and Storage Management

By default Prometheus keeps 15 days of data. For a server with lots of targets, this can grow quickly.

```bash
## Check how much disk Prometheus is using
docker exec prometheus du -sh /prometheus

## Change retention in docker-compose.yml command section
## '--storage.tsdb.retention.time=30d'   keep 30 days
## '--storage.tsdb.retention.size=10GB'  or limit by size

## Apply the change
docker compose up -d prometheus
```

> 🔴 **Common Mistake:** Running Prometheus without monitoring its own disk usage. Prometheus will fill the disk if retention is too long and the volume is too small. Monitor the `prometheus_tsdb_storage_blocks_bytes` metric — it shows exactly how much disk Prometheus is using.

### Important `prometheus.yml` Configuration Options

```yaml
global:
  scrape_interval: 15s          ## how often to scrape all targets
  evaluation_interval: 15s      ## how often to evaluate alert rules
  scrape_timeout: 10s           ## how long to wait for a scrape response

scrape_configs:
  - job_name: 'my-app'
    scrape_interval: 30s        ## override global for this job only
    static_configs:
      - targets: ['app:8080']
        labels:
          environment: production  ## add extra labels to all metrics from this target
          team: backend
```

---

## PromQL - Querying Your Metrics

PromQL is the language you use to ask questions about your metrics. You use it in Grafana panels and in alerting rules. It looks complex at first but follows simple patterns.

### Selecting Metrics

```promql
## Select ALL time series for this metric
http_requests_total

## Filter by a specific label value
http_requests_total{method="GET"}

## Filter by multiple labels — both must match
http_requests_total{method="GET", status="200"}

## Regex match — all 5xx status codes
http_requests_total{status=~"5.."}

## Negative match — everything except 200
http_requests_total{status!="200"}

## Negative regex — everything except 2xx
http_requests_total{status!~"2.."}
```

### rate() — The Most Important Function

`rate()` calculates the per-second rate of increase for a counter over a time window. This is the function you will use most often.

```promql
## HTTP requests per second over the last 5 minutes
rate(http_requests_total[5m])

## Error rate — only 5xx responses per second
rate(http_requests_total{status=~"5.."}[5m])

## Common time windows
## [1m]  [5m]  [15m]  [1h]
```

> 📌 **Remember:** Always use `rate()` with counters. Never graph a raw counter — it just keeps going up and tells you nothing. The rate tells you the speed of change, which is what matters.

### Aggregation — Combining Multiple Series

```promql
## Total request rate across ALL instances of your app
sum(rate(http_requests_total[5m]))

## Request rate broken down BY instance (one line per instance in Grafana)
sum by(instance) (rate(http_requests_total[5m]))

## Average CPU across all servers
avg(node_cpu_usage_percent)

## Maximum memory usage of any single server
max(node_memory_used_bytes)

## Count how many targets are currently UP
count(up == 1)
```

### Calculating Percentiles from Histograms

```promql
## p99 latency — 99% of requests complete faster than this value
histogram_quantile(0.99,
  sum by(le) (rate(http_request_duration_seconds_bucket[5m]))
)

## p95 latency
histogram_quantile(0.95,
  sum by(le) (rate(http_request_duration_seconds_bucket[5m]))
)

## p50 — median response time
histogram_quantile(0.50,
  sum by(le) (rate(http_request_duration_seconds_bucket[5m]))
)
```

### Ready-Made Useful Queries

Copy these directly into Grafana panels:

```promql
## CPU usage percentage per server
100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

## Memory usage percentage
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100

## Disk usage percentage
(1 - node_filesystem_avail_bytes / node_filesystem_size_bytes) * 100

## HTTP error rate as percentage of total requests
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m])) * 100

## Is a target UP? (1 = up, 0 = down)
up{job="my-app"}

## How many targets are currently DOWN?
count(up == 0)
```

| PromQL Function | What It Does |
|---|---|
| `rate(metric[5m])` | Per-second rate of increase over 5 minutes |
| `sum(metric)` | Add all values together |
| `avg(metric)` | Average of all values |
| `max(metric)` | Highest value |
| `min(metric)` | Lowest value |
| `count(metric)` | Count how many series match |
| `sum by(label)` | Add values grouped by a label |
| `histogram_quantile(0.99, ...)` | p99 percentile from a histogram |
| `increase(metric[1h])` | Total increase over 1 hour |

---

> 🟡 **INTERMEDIATE** — You have Prometheus running. Now make it visual and useful.

---

## What is Grafana

Prometheus stores your metrics but its built-in UI is basic — designed for quick queries, not for dashboards you share with your team. **Grafana** is the visualization layer that turns raw metrics into interactive dashboards.

Grafana connects to many data sources — not just Prometheus. The same Grafana can show Prometheus metrics, Loki logs, CloudWatch from AWS, MySQL query results, and more. This makes it the single window for all your observability data.

### What You Can Build in Grafana

* **Time series graphs** — show how CPU, memory, and request rate change over hours or days
* **Gauge panels** — a dial showing current value like a speedometer
* **Stat panels** — a single big number (total requests today, current error rate)
* **Table panels** — list your top 10 slowest endpoints
* **Heatmap panels** — visualize request latency distribution over time
* **Logs panel** — show Loki log lines inline on the same dashboard
* **Alert annotations** — vertical lines on graphs showing exactly when alerts fired

---

## Installing Grafana

### Docker Compose — Adding Grafana to the Stack

```yaml
## docker-compose.yml — full stack with Grafana added

version: '3.8'

services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    restart: unless-stopped

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin123   ## change this in production
    volumes:
      - grafana_data:/var/lib/grafana
    depends_on:
      - prometheus
    restart: unless-stopped

  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    ports:
      - "9100:9100"
    restart: unless-stopped

volumes:
  prometheus_data:
  grafana_data:
```

```bash
## Start everything
docker compose up -d

## Grafana:    http://localhost:3000    login: admin / admin123
## Prometheus: http://localhost:9090
```

### Linux Installation (Without Docker)

```bash
## Add Grafana package repository
sudo apt-get install -y software-properties-common
sudo add-apt-repository "deb https://packages.grafana.com/oss/deb stable main"
wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -

## Install Grafana
sudo apt-get update
sudo apt-get install grafana

## Start and enable Grafana
sudo systemctl start grafana-server
sudo systemctl enable grafana-server

## Check it is running
sudo systemctl status grafana-server
```

### macOS Installation

```bash
## Install with Homebrew
brew install grafana

## Start Grafana
brew services start grafana

## Grafana runs at http://localhost:3000
```

> ⚠️ **Security:** In any environment accessible from outside your machine — a cloud server, a shared dev environment — always change the default Grafana password immediately. The default `admin/admin` credentials are the first thing attackers try.

---

## Connecting Prometheus to Grafana

After logging into Grafana for the first time, add Prometheus as a data source. Without this, Grafana has nowhere to read metrics from.

### Step by Step

```
1. Click the hamburger menu (three lines) on the left sidebar
2. Go to Connections → Data Sources
3. Click Add data source
4. Select Prometheus from the list
5. In the URL field enter:  http://prometheus:9090
6. Click Save & Test
7. You should see a green banner: "Data source is working"
```

> 📌 **Remember:** Use `http://prometheus:9090` not `http://localhost:9090`. When Grafana runs inside Docker, it uses the Docker service name `prometheus` to reach Prometheus. Using `localhost` will fail because inside Grafana's container, localhost is Grafana itself — not Prometheus.

**If you see an error:**
* Check that Prometheus is running: `docker compose ps`
* Check that the container name matches the URL you entered
* Try opening `http://localhost:9090` in your browser — if that works, Prometheus is fine and the issue is just the URL in Grafana

---

## Building Dashboards in Grafana

### Creating Your First Dashboard

```
1. Click Dashboards in the left sidebar
2. Click New → New Dashboard
3. Click Add visualization
4. Select Prometheus as your data source
5. In the query field, type a PromQL expression:
        rate(http_requests_total[5m])
6. Choose Time series as the visualization type
7. Give the panel a title: "HTTP Requests per Second"
8. Click Apply (top right)
9. Press Ctrl+S to save the dashboard
10. Give it a name and click Save
```

You now have your first live-updating dashboard.

### Panel Types and When to Use Each

| Panel Type | Best For | Example |
|---|---|---|
| Time series | Metrics that change over time | Request rate, CPU, memory over hours |
| Gauge | Current value vs min/max range | CPU % right now shown on a dial |
| Stat | Single important number | Total requests today, current uptime |
| Table | List of values with labels | Top 10 slowest endpoints |
| Heatmap | Distribution over time | Latency distribution across requests |
| Logs | Log lines from Loki | Application log stream |
| Bar chart | Comparing categories | Requests per route |

### Importing Pre-Built Dashboards

Grafana has thousands of ready-made dashboards. Import one in 30 seconds instead of building from scratch.

```
1. Click Dashboards → Import
2. Enter a dashboard ID number
3. Click Load
4. Select your Prometheus data source
5. Click Import
```

| Dashboard | ID | What It Shows |
|---|---|---|
| Node Exporter Full | 1860 | Complete Linux server metrics — CPU, memory, disk, network |
| Docker Containers | 893 | Per-container resource usage |
| Kubernetes Cluster | 6417 | Full cluster overview — nodes, pods, deployments |
| NGINX | 9614 | NGINX request rate, connections, response times |
| Prometheus Stats | 2 | Prometheus's own performance metrics |
| Blackbox Exporter | 7587 | HTTP probe results — uptime and response times |

> 💡 **Tip:** Start with dashboard ID 1860 (Node Exporter Full). It is the most complete server monitoring dashboard available and gives you a full view of server health with zero configuration work.

### Dashboard Variables — Dynamic Dropdowns

Variables make dashboards interactive. Instead of one dashboard per server, you build one dashboard with a dropdown to switch between servers.

**To add a variable:**

```
1. Open a dashboard → click the gear icon (Settings) → Variables → Add variable
2. Type: Query
3. Name: instance
4. Query: label_values(node_cpu_seconds_total, instance)
```

This queries Prometheus for all unique values of the `instance` label — giving you a list of all your servers.

Now in your PromQL queries, use `$instance` instead of a hardcoded server name:

```promql
## Without variable — only shows one specific server
node_memory_MemAvailable_bytes{instance="server1:9100"}

## With variable — dropdown at top controls which server is shown
node_memory_MemAvailable_bytes{instance="$instance"}
```

### Annotations — Marking Events on Graphs

Annotations are vertical lines on your graphs that mark when something important happened — a deployment, an incident, a configuration change.

When you deploy at 14:30 and the error rate spikes at 14:31, an annotation makes the connection obvious at a glance.

**To add a manual annotation:**
* Hold `Ctrl` and click anywhere on a time series graph
* Type a description: "Deployed v2.1.4"
* Click Save — a vertical line appears at that timestamp on all panels

You can also set up automatic annotations that appear whenever an alert fires — so every incident is automatically marked on your graphs.

### Dashboard Best Practices

* Put the most important information at the top — request rate, error rate, latency
* Group related panels together — all database metrics in one row
* Use consistent color coding — red for errors, yellow for warnings, green for healthy
* Set a default time range that makes sense — last 1 hour for operational dashboards
* Enable auto-refresh for live dashboards — 30 seconds keeps the data current
* Add a description to each panel explaining what it shows and what a healthy value looks like

---

## Alerting in Grafana

Alerts automatically notify you when a metric crosses a threshold. Instead of watching dashboards all day, you define rules and Grafana watches for you.

### How Grafana Alerting Works

Grafana evaluates alert rules on a schedule (every 1 minute)
                ↓
    If the condition is met for the pending period (e.g. 5 minutes)
                ↓
    Alert fires — Grafana sends a notification
                ↓
    Contact point receives it — Slack, email, PagerDuty
                ↓
    When the condition is no longer met, the alert resolves
                ↓
    Contact point receives a "resolved" notification

### Step by Step — Creating an Alert Rule

```
1. Open any time series panel → click panel title → Edit
2. Click the Alert tab
3. Click Create alert rule
4. Name the rule: "High Error Rate"
5. Under Define query — your PromQL query is used automatically
6. Under Set alert condition — choose IS ABOVE and set a threshold value
7. Under Set evaluation behavior:
        Evaluation group: create a new group called "default"
        Evaluation interval: every 1m
        Pending period: 5m (must be true for 5 continuous minutes before firing)
8. Under Configure labels and notifications — select your contact point
9. Click Save rule and exit
```

### The Pending Period — Why It Matters

The pending period is how long the alert condition must be *continuously true* before the alert fires.

Without a pending period: a CPU spike lasting 30 seconds wakes up a developer at 3am.
With a 5-minute pending period: brief spikes are ignored, only sustained problems trigger alerts.

| Type of Alert | Recommended Pending Period |
|---|---|
| Error rate alerts | 1–2 minutes — fast response needed |
| CPU / memory resource alerts | 5–10 minutes |
| Disk space filling up | 15–30 minutes |
| Service completely down | 1 minute |

### Setting Up a Contact Point — Slack

```
1. Click Alerting → Contact points → Add contact point
2. Name: "Slack Alerts"
3. Integration: select Slack
4. Webhook URL: paste your Slack incoming webhook URL
5. Click Test — you should receive a test message in Slack
6. Click Save contact point
```

### Setting Up a Contact Point — Email

```
1. Click Alerting → Contact points → Add contact point
2. Name: "Email Alerts"
3. Integration: select Email
4. Addresses: your email address or team email list
```

Note: for email to work, you also need to configure SMTP settings in Grafana's configuration file.

### Alert Best Practices

* Alert on *symptoms not causes* — "error rate above 1%" is better than "CPU above 80%". High CPU might not affect users. High error rate definitely does.
* Every alert must be *actionable* — if there is nothing a developer can do when they receive it, do not send it.
* Set pending periods — brief spikes should not wake anyone up.
* Avoid alert fatigue — when developers receive too many alerts, they start ignoring all of them. Fewer, high-quality alerts are better than many noisy ones.
* Include context in the alert message — tell the person what the metric is, what the threshold is, and include a link to the relevant Grafana dashboard.

---

## Alertmanager - The Dedicated Alert Router

Grafana has built-in alerting but Alertmanager is a separate, more powerful component for routing alerts in complex team environments.

### Grafana Alerting vs Alertmanager — When to Use Which

| | Grafana Alerting | Alertmanager |
|---|---|---|
| Best for | Simple setups, one team | Multiple teams, complex routing |
| Setup | Built into Grafana, easy | Separate component, more config |
| Routing | Basic — one contact point per rule | Advanced — route by labels to different teams |
| Deduplication | Basic | Advanced — groups related alerts |
| Silencing | Manual in UI | Programmatic, API-driven |

Use Grafana alerting when you are just starting out or running a small team. Use Alertmanager when you have multiple teams who need different alerts routed to different channels.

### What Alertmanager Does

**Routing** — different alerts go to different teams. Database alerts go to the DBA team. Server alerts go to the infrastructure team.

**Grouping** — if 50 servers go down at once, Alertmanager sends one notification saying "50 servers are down" instead of 50 individual notifications. Critical during incidents.

**Deduplication** — if the same alert fires multiple times, Alertmanager sends only one notification until the state changes.

**Silencing** — during scheduled maintenance, silence alerts so your on-call team is not woken up by expected downtime.

### Alertmanager Configuration File

```yaml
## alertmanager.yml

global:
  slack_api_url: 'https://hooks.slack.com/services/YOUR/WEBHOOK/URL'

route:
  receiver: 'slack-general'
  group_by: ['alertname']
  group_wait: 30s        ## wait 30s before sending first notification
  group_interval: 5m     ## wait 5m before sending more for the same group
  repeat_interval: 4h    ## resend alert every 4h if still firing

  routes:
    - match:
        team: database
      receiver: 'slack-database'
    - match:
        severity: critical
      receiver: 'pagerduty'

receivers:
  - name: 'slack-general'
    slack_configs:
      - channel: '#alerts'
        text: '{{ .CommonAnnotations.summary }}'

  - name: 'slack-database'
    slack_configs:
      - channel: '#database-alerts'

  - name: 'pagerduty'
    pagerduty_configs:
      - service_key: 'YOUR_PAGERDUTY_KEY'
```

---

> 🟡 **INTERMEDIATE** — Logging with Loki. The second half of observability.

---

## What is Loki and Promtail

Prometheus handles metrics — numbers over time. But metrics alone cannot tell you the full story. When an alert fires, you know *something* is wrong. To find out exactly *what* happened, you need logs.

**Grafana Loki** is a log aggregation system built to work natively with Grafana and Prometheus. It collects logs from all your services and containers, stores them efficiently, and lets you search and filter them using **LogQL**.

**Promtail** is the agent that does the collection work. It runs alongside your application, watches log files or Docker container logs, and ships them to Loki with labels attached.

### How Loki Works — The Full Flow

Your application writes logs to stdout or a file
                ↓
    Promtail runs on the same host watching those logs
                ↓
    Promtail reads each log line and attaches labels
        (app="my-api", env="production", host="server1")
                ↓
    Promtail ships the labeled log lines to Loki
                ↓
    Loki stores logs — indexes ONLY the labels, not the log content
                ↓
    Grafana queries Loki with LogQL and displays log lines

The key design decision in Loki is that it only indexes the **labels** attached to log lines — not the content. This makes Loki dramatically cheaper to run than systems that index every word of every log line.

### Loki vs ELK Stack — Which to Choose

| | Loki | ELK Stack |
|---|---|---|
| Indexing approach | Labels only — lightweight and cheap | Full text — indexes every word |
| Storage cost | Low — compressed log storage | High — indexed data is large |
| Setup complexity | Simple — one config file | Complex — three separate tools |
| Query language | LogQL — similar to PromQL | Kibana Query Language (KQL) |
| Grafana integration | Native — built-in data source | Plugin needed |
| Best for | Cloud-native, Kubernetes, teams using Prometheus | Large enterprises needing full-text search |
| Resource usage | Low | High — Elasticsearch is memory-hungry |

> 💡 **Tip:** If you are already using Prometheus and Grafana, Loki is the natural choice. You manage everything in one place and the query language feels familiar. Choose ELK only if you need advanced full-text search across very large log volumes.

### What Labels Are and Why They Matter

Labels are the key-value pairs you attach to log streams. They are how Loki organizes and finds logs.

Good labels to use:
* `app` — which application wrote the log (e.g. `app="payment-service"`)
* `env` — which environment (e.g. `env="production"`)
* `host` — which server (e.g. `host="web-01"`)
* `container` — which Docker container (e.g. `container="nginx"`)

> 🔴 **Common Mistake:** Using high-cardinality values as labels — things like user IDs, order IDs, or request IDs. If every log line gets a unique label, Loki creates a separate stream for each one and performance collapses. Labels should have a small, fixed set of values. User IDs belong inside the log content, not as labels.

---

## LogQL - Querying Logs

LogQL is Loki's query language. It looks similar to PromQL and follows the same pattern — start with a stream selector, then filter and transform.

### Log Stream Selectors — Choosing Which Logs to See

Every LogQL query starts with a stream selector in curly braces. This picks which labeled streams to query.

```logql
## Show ALL logs from the payment-service app
{app="payment-service"}

## Show logs from payment-service in production only
{app="payment-service", env="production"}

## Show logs from any app in production
{env="production"}

## Show logs from a specific Docker container
{container="nginx"}

## Regex match — show logs from any service ending in "-service"
{app=~".*-service"}
```

### Line Filter Expressions — Searching Within Logs

After the stream selector, pipe the logs through filters to show only relevant lines.

```logql
## Show only lines containing "error"
{app="payment-service"} |= "error"

## Exclude health check logs
{app="payment-service"} != "health check"

## Case-insensitive regex match — lines with error, Error, or ERROR
{app="payment-service"} |~ "(?i)error"

## Lines that do NOT match a regex
{app="payment-service"} !~ "debug|trace"

## Chain multiple filters — errors that are not health check errors
{app="payment-service"} |= "error" != "health check"
```

### JSON Log Parsing — Structured Logs

If your application writes logs as JSON, LogQL can parse the fields and filter by them.

```logql
## Parse JSON and filter where level field equals "error"
{app="payment-service"} | json | level="error"

## Parse JSON and filter by multiple fields
{app="payment-service"} | json | level="error" | status_code="500"

## Parse JSON and reformat the output line
{app="payment-service"} | json | line_format "{{.level}} {{.message}}"
```

### Metric Queries — Counting Errors Over Time

LogQL can turn log lines into metrics — useful for graphing error counts directly from logs.

```logql
## Count error log lines per minute
sum(rate({app="payment-service"} |= "error" [1m]))

## Count errors grouped by container
sum by(container) (rate({env="production"} |= "error" [1m]))

## Count all log lines per service per minute
sum by(app) (rate({env="production"} [5m]))
```

### Ready-Made Useful LogQL Queries

```logql
## All ERROR level logs across all production apps
{env="production"} |= "ERROR"

## Logs containing both "database" and "timeout"
{app="api-server"} |= "database" |= "timeout"

## Count of 500 errors per minute from the API
sum(rate({app="api-server"} |= "500" [1m]))

## Show logs for a specific user ID
{app="user-service"} |= "user_id=8821"

## All logs from a specific pod in Kubernetes
{namespace="production", pod="payment-service-7d4f8b-xkz9p"}
```

| LogQL Operator | What It Does |
|---|---|
| `\|= "text"` | Include lines containing this text |
| `!= "text"` | Exclude lines containing this text |
| `\|~ "regex"` | Include lines matching this regex |
| `!~ "regex"` | Exclude lines matching this regex |
| `\| json` | Parse JSON fields from log line |
| `\| logfmt` | Parse logfmt key=value pairs |
| `\| line_format` | Reformat the output line |
| `rate({...}[5m])` | Rate of matching log lines per second |
| `sum(rate(...))` | Total rate across all matching streams |

---

## Installing the Full Stack

Here is how to run the complete monitoring and logging stack locally with Docker Compose. This is the setup you use for learning, local development, and the hands-on project at the end of this guide.

### Create the Configuration Files

Create a folder called `monitoring-stack/` and add all these files inside it.

**`prometheus.yml`:**

```yaml
## prometheus.yml

global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node-exporter:9100']

  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']
```

**`loki-config.yml`:**

```yaml
## loki-config.yml

auth_enabled: false

server:
  http_listen_port: 3100

ingester:
  lifecycler:
    address: 127.0.0.1
    ring:
      kvstore:
        store: inmemory
      replication_factor: 1
    final_sleep: 0s
  chunk_idle_period: 5m
  chunk_retain_period: 30s

schema_config:
  configs:
    - from: 2020-10-24
      store: boltdb-shipper
      object_store: filesystem
      schema: v11
      index:
        prefix: index_
        period: 24h

storage_config:
  boltdb_shipper:
    active_index_directory: /loki/index
    cache_location: /loki/boltdb-cache
    shared_store: filesystem
  filesystem:
    directory: /loki/chunks

limits_config:
  reject_old_samples: true
  reject_old_samples_max_age: 168h
  ingestion_rate_mb: 16
  ingestion_burst_size_mb: 32
```

**`promtail-config.yml`:**

```yaml
## promtail-config.yml

server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml   ## tracks which log lines have already been sent

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  ## Collect logs from all Docker containers automatically
  - job_name: docker
    docker_sd_configs:
      - host: unix:///var/run/docker.sock
        refresh_interval: 5s
    relabel_configs:
      ## Use the container name as the "container" label
      - source_labels: ['__meta_docker_container_name']
        regex: '/(.*)'
        target_label: container
      ## Use the compose service name as the "service" label
      - source_labels: ['__meta_docker_container_label_com_docker_compose_service']
        target_label: service
```

**`docker-compose.yml` — the complete stack:**

```yaml
## docker-compose.yml

version: '3.8'

services:

  ## ── Metrics ──────────────────────────────────────────────
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=15d'
    restart: unless-stopped

  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.rootfs=/rootfs'
      - '--path.sysfs=/host/sys'
    restart: unless-stopped

  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    container_name: cadvisor
    ports:
      - "8080:8080"
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
    restart: unless-stopped

  ## ── Visualization ────────────────────────────────────────
  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin123
    volumes:
      - grafana_data:/var/lib/grafana
    depends_on:
      - prometheus
      - loki
    restart: unless-stopped

  ## ── Logging ──────────────────────────────────────────────
  loki:
    image: grafana/loki:latest
    container_name: loki
    ports:
      - "3100:3100"
    volumes:
      - ./loki-config.yml:/etc/loki/local-config.yaml
      - loki_data:/loki
    command: -config.file=/etc/loki/local-config.yaml
    restart: unless-stopped

  promtail:
    image: grafana/promtail:latest
    container_name: promtail
    volumes:
      - /var/log:/var/log:ro
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - /var/run/docker.sock:/var/run/docker.sock
      - ./promtail-config.yml:/etc/promtail/config.yml
    command: -config.file=/etc/promtail/config.yml
    restart: unless-stopped

volumes:
  prometheus_data:
  grafana_data:
  loki_data:
```

### Start the Full Stack

```bash
## Start all services in the background
docker compose up -d

## Check all containers are running — all should show "Up"
docker compose ps

## Watch logs from all services
docker compose logs -f

## Watch logs from one specific service
docker compose logs -f loki
```

### Verify Everything is Working

```bash
## Check Prometheus targets — all should show State: UP
open http://localhost:9090/targets

## Check Loki is ready
curl http://localhost:3100/ready

## Open Grafana
open http://localhost:3000
## login: admin / admin123
```

### Add Loki as a Data Source in Grafana

* Go to **Connections → Data Sources → Add data source**
* Select **Loki**
* URL: `http://loki:3100`
* Click **Save & Test** — should show "Data source connected and labels found"

### Viewing Logs in Grafana Explore

* Click **Explore** in the left sidebar (compass icon)
* Select **Loki** from the data source dropdown
* In the query field enter: `{container="grafana"}`
* Click **Run query**

You should see log lines streaming from the Grafana container itself.

The Explore view is where you go when actively investigating a problem — not a dashboard for watching, but a tool for searching.

---

> 🔴 **ADVANCED** — Kubernetes monitoring, SLOs, security, and production best practices.

---

## Monitoring in Kubernetes

Kubernetes environments need special monitoring because the infrastructure is dynamic. Pods start and stop constantly. A server might have 50 different pods on it. Container names change with every deployment. Static configuration cannot keep up.

Prometheus solves this with **service discovery** — instead of listing targets manually, Prometheus talks to the Kubernetes API and automatically discovers everything running in the cluster.

### One-Command Setup — kube-prometheus-stack

The `kube-prometheus-stack` Helm chart is the standard way to deploy monitoring on Kubernetes. One command installs:
* Prometheus with Kubernetes service discovery configured
* Grafana with pre-built Kubernetes dashboards
* Alertmanager with basic alerting rules
* Node Exporter on every node automatically
* kube-state-metrics for Kubernetes object monitoring

```bash
## Add the Helm repository
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

## Install into a dedicated monitoring namespace
helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set grafana.adminPassword=admin123

## Watch the pods start up — all should reach Running state
kubectl get pods -n monitoring --watch
```

### Accessing Grafana and Prometheus in Kubernetes

```bash
## Port-forward Grafana to your local machine
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
## Open http://localhost:3000  login: admin / admin123

## Port-forward Prometheus
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090

## Port-forward Alertmanager
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-alertmanager 9093:9093
```

### kube-state-metrics — Monitoring Kubernetes Objects

kube-state-metrics is automatically installed by the Helm chart. It talks to the Kubernetes API and exposes metrics about the logical state of Kubernetes objects — not the resources they consume, but their health and status.

What it tracks:
* Are all pods in a deployment running or are some crashing?
* How many replicas does a deployment have vs how many are available?
* Are any nodes unschedulable?
* Are any PersistentVolumeClaims unbound?
* How many times has a container restarted?

```promql
## Pods that are NOT in Running state — should always be 0
kube_pod_status_phase{phase!="Running", phase!="Succeeded"}

## Deployments where available replicas is less than desired
kube_deployment_status_replicas_available < kube_deployment_spec_replicas

## Pods that have restarted more than 5 times — crashing containers
kube_pod_container_status_restarts_total > 5

## Nodes that are not ready
kube_node_status_condition{condition="Ready", status="true"} == 0

## PersistentVolumeClaims that are not bound
kube_persistentvolumeclaim_status_phase{phase!="Bound"}
```

### Useful Kubernetes PromQL Queries

```promql
## CPU usage by pod — top resource consumers
sum by(pod, namespace) (
  rate(container_cpu_usage_seconds_total{container!=""}[5m])
)

## Memory usage by pod in megabytes
sum by(pod, namespace) (
  container_memory_working_set_bytes{container!=""}
) / 1024 / 1024

## Network traffic in per pod
sum by(pod) (rate(container_network_receive_bytes_total[5m]))

## How many pods are running per namespace
count by(namespace) (kube_pod_status_phase{phase="Running"})

## Node CPU usage
100 - (avg by(node) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

## Node memory usage percentage
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100
```

### Pre-Built Kubernetes Grafana Dashboards

| Dashboard | ID | What It Shows |
|---|---|---|
| Kubernetes Cluster Overview | 6417 | Nodes, pods, deployments at a glance |
| Kubernetes Pods | 6336 | Per-pod CPU, memory, network |
| Kubernetes Nodes | 1860 | Per-node server metrics |
| Kubernetes Deployments | 8588 | Deployment health and replica status |
| Kubernetes Persistent Volumes | 13646 | PVC usage and capacity |

> 💡 **Tip:** After installing kube-prometheus-stack, open Grafana and go to Dashboards. You will find dozens of pre-built dashboards already there — no importing needed. Explore them before building custom ones.

---

## SLOs, SLIs, and SLAs - What Every DevOps Engineer Must Know

These three terms come up constantly in DevOps, site reliability engineering, and every senior DevOps interview. Many people confuse them. Here is a clear, simple explanation.

### The Problem They Solve

Without defined targets, "is the system healthy?" is a matter of opinion. One engineer says 800ms response time is fine. Another says it is terrible. The product manager says users are complaining. Everyone is guessing.

SLOs, SLIs, and SLAs replace guessing with measurement. They define what "healthy" means in numbers.

### SLI — Service Level Indicator — The Measurement

An SLI is a specific metric that measures one aspect of your service from the user's perspective. It is just a number.

Examples of SLIs:
* Availability — what percentage of requests returned a successful response?
* Latency — what percentage of requests completed in under 200ms?
* Error rate — what percentage of requests returned a 5xx error?

```promql
## SLI: Availability — percentage of successful requests
sum(rate(http_requests_total{status!~"5.."}[5m]))
/
sum(rate(http_requests_total[5m])) * 100

## SLI: Latency — percentage of requests under 200ms
sum(rate(http_request_duration_seconds_bucket{le="0.2"}[5m]))
/
sum(rate(http_request_duration_seconds_count[5m])) * 100

## SLI: Error rate
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m])) * 100
```

### SLO — Service Level Objective — The Target

An SLO is the target you set for your SLI. It is the definition of "good enough."

Examples of SLOs:
* Availability SLO: 99.9% of requests return a successful response over a 30-day window
* Latency SLO: 95% of requests complete in under 200ms
* Error rate SLO: fewer than 0.1% of requests return a 5xx error

| Availability SLO | Downtime Allowed Per Month | Downtime Allowed Per Year |
|---|---|---|
| 99% | 7.3 hours | 3.65 days |
| 99.5% | 3.6 hours | 1.83 days |
| 99.9% | 43.8 minutes | 8.7 hours |
| 99.95% | 21.9 minutes | 4.4 hours |
| 99.99% | 4.4 minutes | 52.6 minutes |

> 📌 **Remember:** Higher SLOs cost more to maintain. Going from 99.9% to 99.99% might require redundant systems, more on-call engineers, and significant infrastructure. Define SLOs based on what users actually need — not what sounds impressive.

### SLA — Service Level Agreement — The Contract

An SLA is a formal contract between a service provider and a customer that defines the SLOs and what happens if they are not met — usually financial penalties or service credits.

    SLI = the measurement       (99.94% availability last month)
    SLO = the internal target   (we aim for 99.9%)
    SLA = the customer contract (we guarantee 99.9% — miss it and you get a refund)

You can have SLOs without SLAs — internal targets your team holds itself to. Most engineering teams have SLOs. SLAs are for formal commitments to paying customers.

### Error Budgets — The Most Practical Concept

The **error budget** is the amount of time or errors you are allowed before you breach your SLO.

If your availability SLO is 99.9% over 30 days, your error budget is 0.1% of 30 days = **43.8 minutes**. You can be down for 43.8 minutes this month and still meet your SLO.

Error budgets change how teams talk about reliability:
* "We have 40 minutes of error budget left this month — let us not deploy anything risky"
* "We used only 5 minutes — we can afford to ship features faster"
* "We burned through our entire error budget in the first week — stop new deployments, focus on stability"

### Tracking SLOs in Grafana

```promql
## Current availability SLI over the last 30 days
sum(rate(http_requests_total{status!~"5.."}[30d]))
/
sum(rate(http_requests_total[30d])) * 100
```

Create a Stat panel in Grafana with this query. The result tells you your current availability percentage. Add a threshold at 99.9 so the panel turns red when you breach the SLO.

---

## Security - Protecting Your Monitoring Stack

Monitoring systems contain sensitive data. Metrics reveal your infrastructure topology, capacity, and traffic patterns. Logs can contain API keys accidentally printed, user data, and internal system details. Leaving them unprotected is a serious security risk.

### Why Exposed Metrics Are a Danger

The Prometheus `/metrics` endpoint reveals a huge amount about your infrastructure. An attacker who can reach it learns:
* How many servers you have and their names
* What software you are running and which versions
* How much traffic your application handles
* When deployments happen
* Internal service names and endpoints

Never expose port 9090 (Prometheus), 9100 (Node Exporter), or 3100 (Loki) to the public internet.

### Restricting Access with Docker Networks

```yaml
## docker-compose.yml — isolate Prometheus from the internet

services:
  prometheus:
    image: prom/prometheus:latest
    networks:
      - monitoring-internal   ## only on internal network — not exposed to internet
    ## No ports section — completely internal

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"           ## only Grafana is exposed
    networks:
      - monitoring-internal   ## can reach Prometheus internally
      - web                   ## also on public network for user access

networks:
  monitoring-internal:
    internal: true            ## no external access to this network
  web:
```

With this setup, only Grafana is reachable from outside. Prometheus, Loki, and all exporters are on an internal network that cannot be accessed from the internet.

### Role-Based Access Control in Grafana

| Role | What They Can Do |
|---|---|
| Viewer | View dashboards only — cannot edit anything |
| Editor | Create and edit dashboards — cannot manage users or data sources |
| Admin | Full access — manage users, data sources, plugins, settings |

Best practice:
* Give developers **Editor** access
* Give managers and non-technical stakeholders **Viewer** access
* Keep **Admin** access to the platform team only
* Create **Teams** in Grafana and assign dashboards per team

### Grafana Cloud vs Self-Hosted

| | Self-Hosted | Grafana Cloud |
|---|---|---|
| Cost | Free — you pay for servers only | Free tier + paid plans |
| Setup | You install and maintain everything | Nothing to install |
| Data stays | On your own servers | On Grafana Labs servers |
| Scalability | You manage scaling | Automatically scales |
| Best for | Compliance requirements, sensitive data | Getting started quickly, small teams |

---

## DevOps Monitoring Best Practices

These are the principles that separate good monitoring from great monitoring. Follow them from the start — retrofitting them later is painful.

### Shift-Left Monitoring

Do not wait until production to add monitoring. Monitoring should exist in development and staging too.

In development, developers run Prometheus and Grafana locally and see the metrics their code produces before it ships. In staging, the full monitoring stack runs identically to production. Before any deployment goes live, you verify that all dashboards and alerts work correctly in staging first.

The principle is to move monitoring earlier in the development process so problems are caught sooner, when they are cheaper to fix.

### Define SLOs Before Building Dashboards

The most common monitoring mistake is building dashboards before knowing what questions you are trying to answer.

Start by asking: what does healthy look like for this service?

* Define your SLIs — which metrics matter to users?
* Set your SLOs — what are acceptable values?
* Build dashboards that show those SLIs prominently
* Create alerts that fire when SLOs are at risk
* Only then add diagnostic dashboards

### Alert on Symptoms, Not Causes

Wrong approach — alerting on causes:
* CPU above 80% → alert fires
* Memory above 90% → alert fires
* Disk above 85% → alert fires

These might not affect users at all. They create noise that trains engineers to ignore alerts.

Right approach — alerting on symptoms:
* Error rate above 1% for 5 minutes → alert fires
* p99 latency above 2 seconds for 5 minutes → alert fires
* Service completely unreachable → alert fires

If symptom-based alerts fire, use the cause-based metrics as diagnostic tools to figure out why.

### The YBIYRI Principle

YBIYRI stands for "You Build It, You Run It." The engineering team that writes a service is also responsible for monitoring it and being on-call for it.

When developers know they will be woken up at 3am if their service misbehaves, they write better code, add proper monitoring, and think carefully about failure modes.

In practice:
* Each team defines SLOs for their services
* Each team builds dashboards for their services
* Each team is on-call for their services
* The platform team provides the monitoring infrastructure and supports teams in using it

---

## Common Mistakes and Fixes

| Mistake | Why It Happens | Fix |
|---|---|---|
| Grafana cannot connect to Prometheus | Using `localhost` instead of the Docker service name | Use `http://prometheus:9090` not `http://localhost:9090` |
| Target shows DOWN in Prometheus | Wrong port, wrong hostname, or app not running | Check `http://localhost:9090/targets`, click the error message for details |
| Raw counter graph is a rising line | Graphing the counter directly | Use `rate(counter[5m])` instead of the raw metric |
| Alert never fires | No evaluation group set, or pending period too long | Check **Alerting → Alert Rules** for the current evaluation state |
| Alert fires on every brief spike | No pending period configured | Add a 5-minute pending period to the alert rule |
| Grafana dashboards disappear after restart | No persistent volume configured | Add a named volume: `grafana_data:/var/lib/grafana` |
| Prometheus disk fills up | Retention too long or no size limit set | Add `--storage.tsdb.retention.size=5GB` to the command |
| Loki shows no logs | Promtail cannot reach Loki or wrong config | Run `docker compose logs promtail` and look for connection errors |
| No data in Grafana panel | Time range set to a period before data existed | Check the time range selector top right — widen it |
| PromQL returns nothing | Label filter typo or wrong metric name | Remove all filters first, run the metric name alone, then add filters back one by one |

---

> 🔴 **ADVANCED** — Hands-on project. Build a complete monitoring setup from scratch.

---

## Hands-On Project - Monitor a Real Node.js Application End to End

This project builds everything from scratch. By the end you will have:
* A Node.js API exposing custom Prometheus metrics
* The full Docker Compose stack — Prometheus, Grafana, Loki, Promtail
* A Grafana dashboard showing request rate, error rate, and latency
* Logs visible inside Grafana
* An alert that fires when the error rate gets too high

### What You Need

* Docker and Docker Compose installed
* Node.js version 18 or later
* A text editor
* Basic familiarity with running terminal commands

### Project Structure

monitoring-demo/
    ├── app/
    │   ├── index.js          ← Node.js API with Prometheus metrics
    │   ├── package.json
    │   └── Dockerfile
    ├── prometheus.yml
    ├── loki-config.yml
    ├── promtail-config.yml
    └── docker-compose.yml

### Step 1 — Create the Project Folder

```bash
mkdir monitoring-demo
cd monitoring-demo
mkdir app
```

### Step 2 — Create the Node.js Application

Create `app/package.json`:

```json
{
  "name": "monitoring-demo",
  "version": "1.0.0",
  "description": "Node.js API with Prometheus metrics",
  "main": "index.js",
  "scripts": {
    "start": "node index.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "prom-client": "^14.2.0"
  }
}
```

Create `app/index.js`:

```javascript
const express = require('express');
const client = require('prom-client');

const app = express();
const PORT = process.env.PORT || 3001;

## ── Prometheus Setup ──────────────────────────────────────────────────────

const register = new client.Registry();

## Collect default Node.js metrics — heap, GC, event loop lag, etc.
client.collectDefaultMetrics({ register });

## Counter — total HTTP requests (tracks totals per method, route, status)
const httpRequestsTotal = new client.Counter({
  name: 'http_requests_total',
  help: 'Total number of HTTP requests received',
  labelNames: ['method', 'route', 'status_code'],
  registers: [register]
});

## Histogram — request duration (lets us calculate p50, p95, p99)
const httpRequestDuration = new client.Histogram({
  name: 'http_request_duration_seconds',
  help: 'HTTP request duration in seconds',
  labelNames: ['method', 'route', 'status_code'],
  buckets: [0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5],
  registers: [register]
});

## Gauge — requests currently in progress
const httpRequestsInFlight = new client.Gauge({
  name: 'http_requests_in_flight',
  help: 'Number of HTTP requests currently being processed',
  registers: [register]
});

## ── Middleware — runs on every request ───────────────────────────────────

app.use((req, res, next) => {
  if (req.path === '/metrics') return next();

  httpRequestsInFlight.inc();
  const end = httpRequestDuration.startTimer({ method: req.method, route: req.path });

  res.on('finish', () => {
    httpRequestsInFlight.dec();
    httpRequestsTotal.inc({ method: req.method, route: req.path, status_code: res.statusCode });
    end({ status_code: res.statusCode });
    console.log(`${new Date().toISOString()} INFO ${req.method} ${req.path} ${res.statusCode}`);
  });

  next();
});

## ── Routes ────────────────────────────────────────────────────────────────

app.get('/', (req, res) => {
  res.json({ message: 'Monitoring Demo API', endpoints: ['/', '/health', '/slow', '/error', '/flaky'] });
});

app.get('/health', (req, res) => {
  res.json({ status: 'ok', timestamp: new Date().toISOString() });
});

## Simulates slow responses — useful for testing latency graphs
app.get('/slow', (req, res) => {
  const delay = Math.floor(Math.random() * 2000) + 100;
  setTimeout(() => {
    console.log(`${new Date().toISOString()} INFO /slow responded after ${delay}ms`);
    res.json({ message: 'Slow response', delay_ms: delay });
  }, delay);
});

## Always returns a 500 error — useful for testing error rate alerts
app.get('/error', (req, res) => {
  console.error(`${new Date().toISOString()} ERROR Simulated server error`);
  res.status(500).json({ error: 'Simulated internal server error' });
});

## Returns a 500 error 30% of the time — useful for realistic error rate testing
app.get('/flaky', (req, res) => {
  if (Math.random() < 0.3) {
    console.error(`${new Date().toISOString()} ERROR Flaky endpoint failed`);
    return res.status(500).json({ error: 'Random failure' });
  }
  res.json({ message: 'Flaky endpoint succeeded this time' });
});

## ── Metrics Endpoint — Prometheus scrapes this ───────────────────────────

app.get('/metrics', async (req, res) => {
  res.setHeader('Content-Type', register.contentType);
  res.send(await register.metrics());
});

## ── Start ─────────────────────────────────────────────────────────────────

app.listen(PORT, () => {
  console.log(`${new Date().toISOString()} INFO Server running on port ${PORT}`);
  console.log(`${new Date().toISOString()} INFO Metrics at http://localhost:${PORT}/metrics`);
});
```

Create `app/Dockerfile`:

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install --production

COPY index.js ./

EXPOSE 3001

CMD ["node", "index.js"]
```

### Step 3 — Create Monitoring Configuration Files

Create `prometheus.yml`:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node-app'
    static_configs:
      - targets: ['app:3001']   ## Docker service name — not localhost
    labels:
      service: monitoring-demo

  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node-exporter:9100']
```

Use the same `loki-config.yml` and `promtail-config.yml` from the full stack installation section above.

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  app:
    build: ./app
    container_name: node-app
    ports:
      - "3001:3001"
    restart: unless-stopped

  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=7d'
    restart: unless-stopped

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin123
    volumes:
      - grafana_data:/var/lib/grafana
    depends_on:
      - prometheus
      - loki
    restart: unless-stopped

  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    ports:
      - "9100:9100"
    restart: unless-stopped

  loki:
    image: grafana/loki:latest
    container_name: loki
    ports:
      - "3100:3100"
    volumes:
      - ./loki-config.yml:/etc/loki/local-config.yaml
      - loki_data:/loki
    command: -config.file=/etc/loki/local-config.yaml
    restart: unless-stopped

  promtail:
    image: grafana/promtail:latest
    container_name: promtail
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - ./promtail-config.yml:/etc/promtail/config.yml
    command: -config.file=/etc/promtail/config.yml
    restart: unless-stopped

volumes:
  prometheus_data:
  grafana_data:
  loki_data:
```

### Step 4 — Start Everything

```bash
## Build the Node.js app image and start all services
docker compose up -d --build

## Check all 6 containers are running
docker compose ps
## Expected: app, prometheus, grafana, node-exporter, loki, promtail — all "Up"

## Check the app is responding
curl http://localhost:3001/

## Check the metrics endpoint — this is what Prometheus scrapes
curl http://localhost:3001/metrics

## Check Prometheus has found the app as a target
open http://localhost:9090/targets
## Expected: node-app target shows State: UP
```

### Step 5 — Generate Traffic to Get Data

```bash
## Normal traffic — run this in a terminal loop
while true; do curl -s http://localhost:3001/ > /dev/null; sleep 0.5; done

## Slow requests in another terminal
while true; do curl -s http://localhost:3001/slow > /dev/null; sleep 1; done

## Errors in another terminal
while true; do curl -s http://localhost:3001/error > /dev/null; sleep 2; done
```

After 2-3 minutes of traffic, you will have enough data to build meaningful dashboards.

### Step 6 — Add Data Sources to Grafana

Open `http://localhost:3000` and log in with `admin / admin123`.

Add Prometheus:
* **Connections → Data Sources → Add data source → Prometheus**
* URL: `http://prometheus:9090`
* Click **Save & Test**

Add Loki:
* **Connections → Data Sources → Add data source → Loki**
* URL: `http://loki:3100`
* Click **Save & Test**

### Step 7 — Build the Dashboard

Go to **Dashboards → New → New Dashboard → Add visualization**.

**Panel 1 — Request Rate:**

```promql
sum(rate(http_requests_total[5m]))
```

* Visualization: Time series
* Title: "Requests per Second"

**Panel 2 — Error Rate Percentage:**

```promql
sum(rate(http_requests_total{status_code=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m])) * 100
```

* Visualization: Time series
* Title: "Error Rate %"
* Add a red threshold at value 5

**Panel 3 — p99 Response Time:**

```promql
histogram_quantile(0.99,
  sum by(le) (rate(http_request_duration_seconds_bucket[5m]))
)
```

* Visualization: Time series
* Title: "p99 Response Time (seconds)"

**Panel 4 — Median Response Time:**

```promql
histogram_quantile(0.50,
  sum by(le) (rate(http_request_duration_seconds_bucket[5m]))
)
```

* Visualization: Time series
* Title: "Median Response Time (seconds)"

**Panel 5 — Requests In Flight:**

```promql
http_requests_in_flight
```

* Visualization: Stat
* Title: "Requests Currently In Flight"

**Panel 6 — Application Logs (select Loki as data source):**

```logql
{container="node-app"}
```

* Visualization: Logs
* Title: "Application Logs"

**Panel 7 — Error Logs Only (select Loki as data source):**

```logql
{container="node-app"} |= "ERROR"
```

* Visualization: Logs
* Title: "Error Logs"

Save the dashboard with **Ctrl+S** and name it "Node.js Application Monitor".

### Step 8 — Set Up an Alert

* Edit the Error Rate panel → click the **Alert** tab → click **Create alert rule**
* Name: "High Error Rate"
* Condition: **IS ABOVE 5**
* Evaluation group: create "application-alerts" with 1 minute interval
* Pending period: 2 minutes
* Add a contact point (Slack or email if configured)
* Click **Save rule and exit**

Test the alert by generating sustained errors:

```bash
for i in {1..100}; do curl -s http://localhost:3001/error > /dev/null; sleep 0.1; done
```

After 2 minutes of elevated error rate, the alert should fire.

### Step 9 — The Investigation Workflow

This is what you do every time an alert fires.

    Alert fires: "Error rate above 5%"
            ↓
    Open Grafana → check Error Rate panel → note the exact timestamp
            ↓
    Click Explore in the sidebar
            ↓
    Select Loki and run:
        {container="node-app"} |= "ERROR"
            ↓
    See the error log lines with timestamps
            ↓
    Identify the root cause from the log content
            ↓
    Fix it

This is the monitoring and logging workflow in action — metrics detect the problem, logs diagnose it.

---

> 🔴 **ADVANCED** — Advanced concepts. Read after you are comfortable with everything above.

---

## Advanced Concepts

### Recording Rules - Speeding Up Expensive Queries

When PromQL queries get expensive — like calculating p99 across millions of series — they slow down your dashboards. **Recording rules** let you pre-compute expensive queries and store the results as new metrics.

Instead of calculating p99 latency fresh on every dashboard load, you calculate it once every 15 seconds and store the result. Grafana then queries the pre-computed result, which is instant.

```yaml
## Add this to a file called rules.yml and reference it in prometheus.yml

groups:
  - name: app_recording_rules
    interval: 15s
    rules:
      ## Pre-compute p99 latency — stored as a new metric
      - record: job:http_request_duration_p99:rate5m
        expr: |
          histogram_quantile(0.99,
            sum by(le, job) (rate(http_request_duration_seconds_bucket[5m]))
          )

      ## Pre-compute request rate per job
      - record: job:http_requests:rate5m
        expr: sum by(job) (rate(http_requests_total[5m]))

      ## Pre-compute error rate per job
      - record: job:http_errors:rate5m
        expr: |
          sum by(job) (rate(http_requests_total{status_code=~"5.."}[5m]))
          /
          sum by(job) (rate(http_requests_total[5m]))
```

```yaml
## In prometheus.yml — tell Prometheus to load the rules file
rule_files:
  - "rules.yml"
```

Now in Grafana, use the pre-computed metric name instead:

```promql
## Before — slow, calculated fresh every time
histogram_quantile(0.99, sum by(le) (rate(http_request_duration_seconds_bucket[5m])))

## After — instant, reads pre-computed result
job:http_request_duration_p99:rate5m
```

> 💡 **Tip:** Use recording rules for any query that takes more than a second to return in Grafana, any query used on multiple dashboards, and any query used inside an alerting rule. Alerts especially benefit because they evaluate every minute — expensive alert queries add up.

### Distributed Tracing — The Third Pillar

Metrics tell you something is slow. Logs tell you what happened. But in a microservices architecture with 20 services, neither tells you *which specific service* in the call chain is causing the slowness.

**Distributed tracing** follows a single request as it travels through every service. Each service adds a timing record (called a span) to a trace. When the request completes, you can see the full journey and which service added latency.

    User Request
        ↓
    API Gateway (2ms)
        ↓
    Auth Service (45ms)
        ↓
    Order Service (320ms)   ← this is the slow one
        ↓
    Payment Service (12ms)
        ↓
    Response to User (379ms total)

Without tracing, you see 379ms but have no idea where the time went.

**Tempo** (Grafana's tracing backend) integrates with Grafana the same way Loki does — you can click from a log line directly into the associated trace.

**OpenTelemetry** is the emerging standard for instrumentation. Instrument your application once and export metrics, logs, and traces to any compatible backend.

### Long-Term Storage — Thanos

Prometheus stores data locally on disk — 15 days by default. For long-term trending and capacity planning you need months or years of data.

**Thanos** extends Prometheus with long-term storage. It uploads Prometheus data blocks to object storage (S3, GCS, Azure Blob) and provides a global query layer across multiple Prometheus instances. You can query 2 years of metrics as if they were local.

---

## Quick Reference

### All Service Ports

| Service | Port | URL |
|---|---|---|
| Node.js App | 3001 | http://localhost:3001 |
| Prometheus | 9090 | http://localhost:9090 |
| Prometheus Targets | 9090 | http://localhost:9090/targets |
| Grafana | 3000 | http://localhost:3000 |
| Loki | 3100 | http://localhost:3100/ready |
| Promtail | 9080 | http://localhost:9080/metrics |
| Node Exporter | 9100 | http://localhost:9100/metrics |
| cAdvisor | 8080 | http://localhost:8080/metrics |
| Blackbox Exporter | 9115 | http://localhost:9115 |
| Alertmanager | 9093 | http://localhost:9093 |

### PromQL Cheat Sheet

| Expression | What It Does |
|---|---|
| `metric_name` | Select all series for this metric |
| `metric{label="value"}` | Filter by label |
| `metric{label=~"regex"}` | Filter by regex |
| `rate(counter[5m])` | Per-second rate over 5 minutes |
| `sum(metric)` | Total across all series |
| `avg(metric)` | Average across all series |
| `sum by(label)(metric)` | Total grouped by label |
| `histogram_quantile(0.99, ...)` | p99 percentile |
| `increase(counter[1h])` | Total increase over 1 hour |
| `count(up == 0)` | Number of targets currently down |

### LogQL Cheat Sheet

| Expression | What It Does |
|---|---|
| `{app="name"}` | Select logs from this app |
| `{app="name"} \|= "text"` | Filter to lines with this text |
| `{app="name"} != "text"` | Exclude lines with this text |
| `{app="name"} \|~ "regex"` | Filter by regex |
| `{app="name"} \| json` | Parse JSON log fields |
| `{app="name"} \| json \| level="error"` | Filter parsed JSON by field |
| `rate({app="name"}[5m])` | Rate of log lines per second |
| `sum by(app)(rate({...}[5m]))` | Log rate grouped by app |

### SLO Downtime Reference

| SLO | Monthly Downtime Allowed |
|---|---|
| 99% | 7.3 hours |
| 99.5% | 3.6 hours |
| 99.9% | 43.8 minutes |
| 99.95% | 21.9 minutes |
| 99.99% | 4.4 minutes |

### Docker Compose Commands

```bash
## Start the entire stack
docker compose up -d --build

## Stop everything (keeps data)
docker compose down

## Stop and delete all data — fresh start
docker compose down -v

## Restart one service after a config change
docker compose restart prometheus

## View logs from all services
docker compose logs -f

## View logs from one service
docker compose logs -f loki

## Check resource usage of each container
docker stats
```

### Production Readiness Checklist

* Prometheus is scraping all services — check /targets page, all show UP
* At least one alert configured for error rate
* At least one alert configured for service availability
* Contact points configured and tested with the Test button
* Loki is receiving logs from all services — verified in Grafana Explore
* Data persisted with named volumes — dashboards survive container restarts
* Prometheus and Loki ports are NOT exposed to the internet
* Grafana default password has been changed
* Retention periods configured — Prometheus will not fill the disk
* SLOs defined for all critical services

