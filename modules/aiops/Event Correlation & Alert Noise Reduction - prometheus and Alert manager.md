---
title: "Event Correlation & Alert Noise Reduction - prometheus and Alert manager"
slug: "event-correlation-alert-noise-reduction"
tags: "ALERTMANAGER,ALERT-CORRELATION,NOISE-REDUCTION,PROMETHEUS,INHIBITION,AIOPS,INCIDENT-RESPONSE,ON-CALL"
description: "During a production incident, 200 alerts fire and 180 of them are noise from one root cause. This module teaches you how to group, deduplicate, inhibit, and correlate alerts so your team sees one clear signal instead of a storm "
primaryKeyword: "alertmanager alert correlation noise reduction"
---

## The Alert Storm Problem

### What actually happens during a production incident

It is 2 AM. Your payment service goes down. Within 90 seconds, 200 alerts fire across your monitoring stack. Your phone explodes. Slack is unreadable. Your on-call engineer is staring at a wall of red with no idea where to start.

Here is the brutal truth: 180 of those 200 alerts are not real problems. They are symptoms. One database node went down, and every service that depends on it started screaming — every API timeout, every connection refused, every health check failure. All of it traces back to one root cause. But your engineer does not know that yet. They are drowning.

This is an **alert storm**. And it destroys incident response time.

Studies show that engineers spend 40% of their time on incident management. More than half of all alerts are not actionable. Over 80% of engineers admit they ignore alerts occasionally — not because they are lazy, but because the noise has trained them to. The result: real problems get buried. An outage that should take 10 minutes to fix takes 2 hours because the engineer cannot see the signal through the noise.

### Alert vs event vs incident

These three words get used interchangeably in ops. They mean different things.

An **event** is anything that happens in your system — a pod restarted, a CPU spiked, a disk write completed. Events are raw data. Your system generates thousands per minute. Most are completely normal.

An **alert** is an event that crossed a threshold you care about. You told Prometheus: if CPU stays above 90% for 5 minutes, fire an alert. That alert is a signal that something might be wrong. Alerts are not confirmed problems — they are questions the system is asking you.

An **incident** is a confirmed problem impacting users or services. One database going down is one incident. The 200 alerts it triggers are not 200 incidents. They are 200 signals pointing at the same incident.

When you treat every alert as a separate incident, your team burns out. When you group alerts into incidents correctly, your team can focus.

### Root cause alerts vs symptom alerts

During an alert storm, most alerts are symptoms. This is the most important mental model in incident response.

Imagine an order service that depends on a Redis cache:

```
Redis cluster goes down
        ↓
Order service  →  "cannot connect to cache" alert
        ↓
API gateway    →  "order service returning 503" alert
        ↓
Mobile app     →  "API timeout" alert
```

Three alerts. One root cause. The Redis alert is the root cause alert. The other two are symptom alerts — they fired because Redis went down, not because anything is independently wrong with the order service or API gateway.

If you page three different engineers for those three alerts, you have wasted two engineers' time. Fix Redis and all three alerts resolve automatically.

The goal of alert correlation is to automatically identify this relationship and suppress the symptoms when the root cause is already being handled.

---

## How Alertmanager Fits Into Your Stack

### Where it sits

Alertmanager is a separate process from Prometheus. A lot of beginners think it is part of Prometheus — it is not. Here is the complete flow:

```
Your application (exposes /metrics)
        ↓
Prometheus (scrapes every 15s, evaluates alert rules)
        ↓  fires alert via HTTP POST
Alertmanager (groups, deduplicates, inhibits, silences)
        ↓
Receivers (Slack, PagerDuty, email, webhook)
```

Prometheus evaluates your alerting rules. When a condition is true for the configured duration, it sends the alert to Alertmanager. Alertmanager then decides: should it notify someone? Should it group this with other alerts? Should it suppress it because a more critical alert is already firing?

Alertmanager is stateful — it remembers which alerts have been sent, which are silenced, and which are inhibited. Prometheus is stateless about notifications — it just keeps sending the alert to Alertmanager until the condition resolves.

> **Important:** Prometheus sends alerts continuously while the condition is true. Alertmanager uses `repeat_interval` to decide how often to re-notify. Without this, your on-call engineer gets paged every 15 seconds.

### What Alertmanager does and does not do

**Does:**
* Group multiple related alerts into one notification
* Deduplicate the same alert from multiple Prometheus servers
* Suppress downstream alerts when a root cause alert fires
* Silence alerts during maintenance windows
* Route different alerts to different teams or channels
* Throttle notifications to prevent spam

**Does not:**
* Evaluate alert rules — that is Prometheus
* Store metrics or time series data
* Auto-remediate problems
* Understand your service topology automatically

Alertmanager works entirely on **labels**. Every alert carries labels — key-value pairs like `alertname="HighCPU"`, `severity="critical"`, `service="payments"`, `cluster="prod-mumbai"`. Alertmanager uses these labels to make every decision.

This is why your Prometheus alert rules need good labels. Garbage labels in Prometheus means Alertmanager cannot do its job.

---

## Grouping Alerts to Cut the Noise

### What grouping does

Grouping is Alertmanager's primary noise reduction mechanism. Instead of one notification per alert, it batches related alerts into a single notification.

Without grouping: 50 pods lose database connectivity → 50 pages in 30 seconds.

With grouping on `cluster` and `alertname`: 1 page saying "50 instances of DatabaseConnectionFailed in prod-mumbai cluster."

That is the difference between a team that responds effectively and a team that is paralyzed.

### The four fields that control grouping

**`group_by`** — which labels decide what belongs in the same group.

```yaml
group_by: ['alertname', 'cluster', 'service']
```

Alerts with the same values for all these labels are batched together. A `HighMemory` alert in `prod-mumbai` for `payments` groups with other `HighMemory` in `prod-mumbai` for `payments`. It does not group with `HighMemory` in `prod-delhi` or `payments` in a different cluster.

**`group_wait`** — how long to wait before sending the first notification for a new group.

```yaml
group_wait: 30s
```

During an incident, alerts do not all fire at exactly the same moment. A database going down triggers a chain of alerts over 20-30 seconds. A 30s wait collects them all before sending one combined notification instead of multiple incomplete ones.

> **Common mistake:** Setting `group_wait` too low (5s) means your first notification goes out before all related alerts arrive — engineer sees an incomplete picture. Too high (5m) means waiting 5 minutes before anyone knows about the incident. 30s is a good default.

**`group_interval`** — after the first notification, how long to wait before sending updates when new alerts join the group.

```yaml
group_interval: 5m
```

**`repeat_interval`** — how long to wait before re-notifying about a group that has not changed. This prevents Alertmanager going silent on a persistent problem.

```yaml
repeat_interval: 4h
```

Without `repeat_interval`, if your team does not resolve the alert, Alertmanager goes quiet after the first notification. With `repeat_interval: 4h`, they get reminded every 4 hours the problem is still open.

### A complete routing config with comments

```yaml
global:
  # How long to wait before marking a resolved alert as "resolved"
  # if Prometheus stops sending it
  resolve_timeout: 5m

route:
  # Default receiver if no child route matches — always set this
  # so no alert disappears silently
  receiver: 'default-slack'

  # Group alerts by alertname + cluster at the root level
  group_by: ['alertname', 'cluster']

  # Wait 30s for more alerts before sending the first notification
  group_wait: 30s

  # After first notification, wait 5m before sending updates for new alerts
  group_interval: 5m

  # Re-notify every 4h if alert is still firing and nothing changed
  repeat_interval: 4h

  routes:
    # Critical payment alerts go to PagerDuty with faster timing
    - receiver: 'pagerduty-payments'
      matchers:
        - severity="critical"
        - service="payments"
      # Faster grouping for critical alerts — we want fast notification
      group_wait: 10s
      group_interval: 1m
      repeat_interval: 30m

    # Database alerts go to the DB team channel
    # service=~"mysql|redis|postgres" means: match any of these three values
    # =~ is a regex match — the | means "or"
    - receiver: 'slack-db-team'
      matchers:
        - service=~"mysql|redis|postgres"
      group_by: ['alertname', 'cluster', 'service']
      group_wait: 30s

    # Warning alerts — less urgent, longer intervals
    - receiver: 'slack-warnings'
      matchers:
        - severity="warning"
      group_wait: 1m
      repeat_interval: 8h

receivers:
  - name: 'default-slack'
    slack_configs:
      - api_url: 'https://hooks.slack.com/services/YOUR/WEBHOOK/URL'
        channel: '#alerts'
        # {{ .GroupLabels.alertname }} is a Go template — it inserts the value
        # of the alertname label from the group into the message
        title: '{{ .GroupLabels.alertname }} - {{ .GroupLabels.cluster }}'
        # range .Alerts loops over all alerts in the group and prints each summary
        text: '{{ range .Alerts }}{{ .Annotations.summary }}{{ end }}'

  - name: 'pagerduty-payments'
    pagerduty_configs:
      - routing_key: 'YOUR_PAGERDUTY_KEY'

  - name: 'slack-db-team'
    slack_configs:
      - api_url: 'https://hooks.slack.com/services/YOUR/WEBHOOK/URL'
        channel: '#db-alerts'

  - name: 'slack-warnings'
    slack_configs:
      - api_url: 'https://hooks.slack.com/services/YOUR/WEBHOOK/URL'
        channel: '#warnings'
```

---

## Stopping Duplicate Alerts with Deduplication

### How it works automatically

When you run multiple Prometheus servers for high availability — which every production setup should — the same alert can fire from multiple sources at once. Without deduplication, your on-call engineer gets the same page two or three times.

Alertmanager solves this with **fingerprinting**. Every alert gets a fingerprint — a hash computed from its labels. Think of it like a unique ID generated from the alert's content: if two alerts have exactly the same labels, they produce the same fingerprint. When two alerts arrive with the same fingerprint, Alertmanager treats them as one alert regardless of which Prometheus server sent them.

```
Prometheus Server 1  →  HighCPU{service="api", cluster="prod"}
Prometheus Server 2  →  HighCPU{service="api", cluster="prod"}
                                    ↓
                            Alertmanager
                    fingerprints match → one notification sent
```

This works automatically. You do not configure it — it is built in.

What you do need to ensure: both Prometheus servers use exactly the same labels. If one sends `cluster="prod"` and the other sends `cluster="production"`, fingerprints will not match and you get duplicate notifications.

### Repeat interval and severity

The right `repeat_interval` depends on alert severity. A pattern that works well:

| Severity | repeat_interval |
|---------|----------------|
| critical | 30m |
| warning | 4h |
| info | 24h |

Configure this per route so each severity level gets appropriate repeat behavior.

---

## Silencing Alerts During Maintenance

### What silences are

A silence is a temporary mute applied to specific alerts. While active, matching alerts are suppressed — they still fire and are tracked internally, but no notifications go out.

Silences exist for one main use case: **planned work**. When your team is deploying a new version of the payments service, you expect some alerts during the deployment window. Create a silence, do your deployment, no one gets woken up unnecessarily.

Silences are intentional and time-bounded. If you find yourself creating the same silence every week, that is a signal your alerting threshold is wrong — not that you need a recurring silence.

### Creating silences with amtool

Alertmanager ships with a CLI tool called `amtool` and a web UI at port 9093.

```bash
# Silence all alerts for the payments service for 2 hours
# --author tracks who created this silence
# --comment explains why it exists
amtool silence add \
  --alertmanager.url=http://localhost:9093 \
  --duration=2h \
  --author="priya@company.com" \
  --comment="Deploying payments service v2.4.1" \
  service="payments"

# List active silences
amtool silence --alertmanager.url=http://localhost:9093

# Expire a silence early when deployment finishes ahead of schedule
amtool silence expire --alertmanager.url=http://localhost:9093 <silence-id>
```

### Recurring maintenance windows in config

For recurring windows — like a weekly database backup that always causes high I/O alerts Sunday at 3 AM:

```yaml
# Define the recurring time window
time_intervals:
  - name: weekly-maintenance
    time_intervals:
      - times:
          - start_time: '02:00'
            end_time: '04:00'
        weekdays: ['sunday']
        # Always set location — without it Alertmanager uses UTC
        # 3 AM IST is actually 9:30 PM UTC the previous day
        location: 'Asia/Kolkata'

route:
  receiver: 'default-slack'
  routes:
    - receiver: 'slack-db-team'
      matchers:
        - service=~"mysql|redis"
      # This route goes silent during the weekly maintenance window
      mute_time_intervals:
        - weekly-maintenance
```

---

## Suppressing Downstream Noise with Inhibition

### Silencing vs inhibition — which to use when

Both suppress alerts but solve different problems.

**Silencing** is manual and time-based. A human says: "I know work is happening, mute these alerts for 2 hours."

**Inhibition** is automatic and condition-based. You define a rule: "If alert A is firing, automatically suppress alert B." It triggers based on the presence of other alerts, not time.

Use silencing for planned maintenance. Use inhibition for known dependency relationships — to suppress symptom alerts when the root cause alert is already firing.

The rule: if you are suppressing because of human action, use a silence. If you are suppressing because of a system dependency, use inhibition.

### How inhibition rules work

An inhibition rule has three parts:

* `source_matchers` — the alert that does the suppressing (root cause)
* `target_matchers` — the alert being suppressed (symptom)
* `equal` — labels that must have the same value in both alerts

The `equal` field is critical. Without it, a critical database alert in `prod-mumbai` would suppress warning alerts in `prod-delhi` — which makes no sense. The `equal` field scopes inhibition to the right logical boundary.

How it works step by step:

```
1. DatabaseDown{cluster="prod-mumbai", severity="critical"} fires
2. Alertmanager checks inhibition rules
3. Rule: if source=critical, suppress target=warning
4. equal: ['cluster'] — only suppress if cluster matches
5. All warning alerts in prod-mumbai are suppressed
6. Warning alerts in prod-delhi are NOT suppressed
```

### Inhibition config for a real ops scenario

Scenario: An order platform's matching engine depends on Redis and PostgreSQL. When the database goes down during peak hours, dozens of alerts fire across services. Without inhibition: 40 pages. With inhibition: 1.

```yaml
inhibit_rules:
  # Rule 1: Critical alert suppresses warnings in the same cluster
  # Use case: DB down (critical) suppresses "high latency" warnings downstream
  - name: "suppress-warnings-when-critical"
    source_matchers:
      - severity="critical"
    target_matchers:
      - severity="warning"
    # Only suppress within the same cluster
    # Critical in prod-mumbai should NOT silence warnings in prod-delhi
    equal: ['cluster']

  # Rule 2: Database down suppresses all dependent service alerts
  # Use case: PostgreSQL down should suppress order-service, auth-service alerts
  # because those alerts exist ONLY because the DB is down
  - name: "suppress-downstream-when-db-down"
    source_matchers:
      - alertname="PostgreSQLDown"
      - severity="critical"
    target_matchers:
      - alertname=~"OrderServiceUnavailable|AuthServiceTimeout|APIHighLatency"
    # Scope to same cluster AND environment
    # prevents staging inhibitions affecting production
    equal: ['cluster', 'environment']

  # Rule 3: Warning suppresses info in same service
  # Use case: Reduce total notification volume during degraded state
  - name: "suppress-info-when-warning"
    source_matchers:
      - severity="warning"
    target_matchers:
      - severity="info"
    equal: ['cluster', 'service']
```

> **Most common mistake:** Writing inhibition rules without the `equal` field, or with too few labels in it. A broad inhibition rule can suppress alerts in completely unrelated clusters or services. Always ask: "What scope should this suppression apply to?" then add those labels to `equal`.

---

## Three Ways Systems Correlate Alerts

Alertmanager handles rule-based correlation well. But real AIOps systems use three different correlation approaches depending on the problem.

### 1. Time-based correlation

Alerts that fire within the same time window are likely related. This is the simplest approach and what Alertmanager's `group_wait` implements.

```
T=0s   DatabaseDown fires
T=5s   OrderServiceUnavailable fires
T=8s   AuthServiceTimeout fires
T=12s  APIHighLatency fires
```

All four alerts fired within a 12-second window. Time-based correlation groups them as one incident.

**When it works well:** Alert storms where a single event triggers a cascade.

**Where it breaks:** Unrelated alerts that happen to fire at the same time look correlated even if they are not.

### 2. Topology-based correlation

This approach understands your service dependency graph. If Service A depends on Service B, and Service B alerts, then Service A's alerts are symptoms — not independent problems.

```
Service dependency map:
  PostgreSQL ← Order Service ← API Gateway ← Mobile App

Alert correlation:
  PostgreSQL DOWN (root cause)
      ↓ suppress
  Order Service timeout (symptom — DB is down)
      ↓ suppress
  API Gateway 503 (symptom — orders are down)
      ↓ suppress
  Mobile App errors (symptom — API is down)
```

This is what Alertmanager's inhibition rules implement manually. You define the relationships with `source_matchers` and `target_matchers`.

Enterprise AIOps platforms like Moogsoft and BigPanda take this further — they automatically discover your service dependency topology from infrastructure data and apply correlation without manual rule writing.

**When it works well:** Known, stable dependency relationships.

**Where it breaks:** Dynamic environments where service dependencies change frequently, or microservices with complex mesh topologies.

### 3. ML-based correlation

When your system is too large or too dynamic for hand-written rules, machine learning can learn correlation patterns from historical incidents.

The basic idea: cluster alerts by similarity. Alerts that appear together in past incidents are likely related in future incidents too.

> **New terms before the code:**
> * **Co-occurrence matrix** — a table that tracks how often two alerts fire in the same incident. If `DatabaseDown` and `OrderServiceTimeout` appear together in 90% of past incidents, their co-occurrence score is high.
> * **DBSCAN** — a clustering algorithm that groups similar items together without you having to say how many groups you want. Items that are too different from everything else are labelled as noise (-1). Perfect for alert grouping where you do not know in advance how many correlation groups exist.
> * **Distance vs similarity** — DBSCAN measures distance (how far apart things are). Similarity is the opposite — so we pass `1 - similarity` to convert. A similarity of 0.9 becomes a distance of 0.1 (very close, same cluster).

```python
# pip install scikit-learn numpy
from sklearn.cluster import DBSCAN
import numpy as np

def correlate_alerts_by_pattern(alert_history: list) -> dict:
    """
    Look at past incidents and find which alerts always fire together.
    Returns a dict mapping each alert name to its correlation group number.
    Group -1 means the alert does not consistently appear with others.

    alert_history: list of dicts like:
      [{'alertname': 'DatabaseDown', 'service': 'db', 'timestamp': datetime(...)}]
    """

    # Get unique alert names from all history
    alert_names = list(set(a['alertname'] for a in alert_history))
    n = len(alert_names)

    # Create a lookup: alert name → its index in the matrix
    idx = {name: i for i, name in enumerate(alert_names)}

    # n x n matrix — co_occurrence[i][j] = how many times alert i and alert j
    # fired in the same incident window
    co_occurrence = np.zeros((n, n))

    # Group all historical alerts into incidents (5-minute time windows)
    # Alerts within 5 minutes of each other are treated as one incident
    incidents = group_by_time_window(alert_history, window_minutes=5)

    for incident_alerts in incidents:
        names = [a['alertname'] for a in incident_alerts]
        # For every pair of alerts in this incident, count them as co-occurring
        for i, a in enumerate(names):
            for b in names[i+1:]:
                co_occurrence[idx[a]][idx[b]] += 1
                co_occurrence[idx[b]][idx[a]] += 1  # matrix is symmetric

    # Convert raw counts to a 0-1 similarity score
    # Row sum = total times this alert appeared with any other alert
    row_sums = co_occurrence.sum(axis=1, keepdims=True)
    row_sums[row_sums == 0] = 1  # prevent division by zero for alerts with no co-occurrence
    similarity_matrix = co_occurrence / row_sums

    # DBSCAN groups alerts by how similar their co-occurrence patterns are
    # eps=0.3 → alerts must have at least 70% similarity to be in the same cluster
    # min_samples=2 → need at least 2 alerts to form a valid cluster
    # metric='precomputed' → we provide the distance matrix ourselves
    clustering = DBSCAN(eps=0.3, min_samples=2, metric='precomputed').fit(
        1 - similarity_matrix   # convert similarity to distance for DBSCAN
    )

    # clustering.labels_ contains the group number for each alert
    # -1 means the alert is "noise" — does not consistently group with others
    return {name: int(label) for name, label in zip(alert_names, clustering.labels_)}


def group_by_time_window(alerts: list, window_minutes: int) -> list:
    """
    Split a flat list of alerts into groups (incidents) where each group
    contains alerts that fired within window_minutes of each other.

    Example: alerts at T=0, T=3, T=4, T=12 with window=5
    → Group 1: [T=0, T=3, T=4]  (all within 5 min of previous)
    → Group 2: [T=12]            (8 min gap — starts new group)
    """
    if not alerts:
        return []

    # Sort by time so we process alerts in order
    alerts_sorted = sorted(alerts, key=lambda a: a['timestamp'])
    incidents = []
    current_group = [alerts_sorted[0]]

    for alert in alerts_sorted[1:]:
        # How many minutes since the last alert in the current group?
        time_diff = (alert['timestamp'] - current_group[-1]['timestamp']).total_seconds() / 60

        if time_diff <= window_minutes:
            # Within the window — same incident
            current_group.append(alert)
        else:
            # Gap too large — save current group and start a new one
            incidents.append(current_group)
            current_group = [alert]

    incidents.append(current_group)  # add the last group
    return incidents
```

> **Note:** This is the conceptual foundation of what enterprise AIOps platforms do at scale. Tools like Moogsoft and BigPanda use more sophisticated models but the core idea is the same — learn from historical alert patterns to automatically group related alerts into incidents. For most teams starting out, well-configured Alertmanager rules cover 80% of the value at 10% of the complexity.

### Which approach to use

| Approach | Best For | Requires |
|---------|---------|---------|
| Time-based (group_wait) | Any alert storm, easy to start | Just Alertmanager config |
| Topology-based (inhibition) | Known dependency relationships | Well-labeled alerts + inhibition rules |
| ML-based (clustering) | Large dynamic systems, unknown patterns | Historical incident data + ML |

**For most teams:** Start with time-based grouping to cut initial noise, add inhibition rules for your known critical dependencies, and only consider ML-based correlation when you have more incidents than your rules can handle.

---

## Hands-On: Build and Test a Full Alertmanager Setup

### What you will build

Alertmanager running locally with grouping and inhibition configured. You will fire test alerts through the API and watch noise reduction happen — 4 alerts sent, 1 notification received.

### Prerequisites

Docker installed. Nothing else.

### Step 1: Create your project folder

```bash
mkdir alertmanager-lab && cd alertmanager-lab
```

### Step 2: Write the config file

```bash
cat > alertmanager.yml << 'EOF'
global:
  resolve_timeout: 5m

route:
  receiver: 'webhook-logger'
  group_by: ['alertname', 'cluster']
  group_wait: 10s        # short for testing — use 30s in production
  group_interval: 30s
  repeat_interval: 1h

  routes:
    - receiver: 'webhook-logger'
      matchers:
        - severity="critical"
      group_wait: 5s     # critical alerts notify faster
      group_interval: 10s
      repeat_interval: 30m

inhibit_rules:
  # Critical alerts suppress warnings in the same cluster
  - name: "critical-inhibits-warning"
    source_matchers:
      - severity="critical"
    target_matchers:
      - severity="warning"
    equal: ['cluster']   # only suppress within same cluster

receivers:
  - name: 'webhook-logger'
    webhook_configs:
      - url: 'http://host.docker.internal:5001/webhook'
        send_resolved: true
EOF
```

### Step 3: Run a webhook logger to see what Alertmanager sends

```python
# webhook_logger.py
# A simple HTTP server that prints everything Alertmanager sends

from http.server import HTTPServer, BaseHTTPRequestHandler
import json

class WebhookHandler(BaseHTTPRequestHandler):
    def do_POST(self):
        # Read the incoming notification payload
        length = int(self.headers['Content-Length'])
        body = json.loads(self.rfile.read(length))

        print("\n--- NOTIFICATION RECEIVED ---")
        print(f"Status: {body['status']}")
        print(f"Group: {body['groupLabels']}")
        print(f"Alerts in this notification: {len(body['alerts'])}")

        # Show each alert that made it through
        for alert in body['alerts']:
            print(f"  → {alert['labels'].get('alertname')} | "
                  f"severity={alert['labels'].get('severity')} | "
                  f"cluster={alert['labels'].get('cluster')}")

        self.send_response(200)
        self.end_headers()

    def log_message(self, format, *args):
        pass   # suppress default access logs to keep output clean

print("Webhook logger running on port 5001...")
HTTPServer(('0.0.0.0', 5001), WebhookHandler).serve_forever()
```

```bash
# Run it in the background
python3 webhook_logger.py &
```

> **Note:** A webhook is just an HTTP endpoint that receives data. When Alertmanager has a notification to send, it makes an HTTP POST request to the URL you configure. Our webhook logger is a tiny Python HTTP server that receives those POST requests and prints what Alertmanager sent — so you can see exactly what your on-call engineer would receive without needing a real Slack or PagerDuty account.

### Step 4: Start Alertmanager

```bash
docker run -d \
  --name alertmanager \
  -p 9093:9093 \
  -v $(pwd)/alertmanager.yml:/etc/alertmanager/alertmanager.yml \
  prom/alertmanager:latest \
  --config.file=/etc/alertmanager/alertmanager.yml

# Wait a few seconds then confirm it is healthy
sleep 3 && curl -s http://localhost:9093/-/healthy
# Should print: OK
```

### Step 5: Fire test alerts — 1 critical + 3 warnings

```bash
# Send 1 root cause alert (critical) and 3 symptom alerts (warning)
# All in cluster=prod-mumbai — inhibition should suppress the 3 warnings
curl -s -X POST http://localhost:9093/api/v2/alerts \
  -H 'Content-Type: application/json' \
  -d '[
    {
      "labels": {
        "alertname": "PostgreSQLDown",
        "severity": "critical",
        "cluster": "prod-mumbai",
        "service": "database"
      },
      "annotations": { "summary": "PostgreSQL primary node is unreachable" }
    },
    {
      "labels": {
        "alertname": "OrderServiceHighLatency",
        "severity": "warning",
        "cluster": "prod-mumbai",
        "service": "orders"
      },
      "annotations": { "summary": "Order service p99 latency above 500ms" }
    },
    {
      "labels": {
        "alertname": "AuthServiceTimeout",
        "severity": "warning",
        "cluster": "prod-mumbai",
        "service": "auth"
      },
      "annotations": { "summary": "Auth service returning timeouts" }
    },
    {
      "labels": {
        "alertname": "APIGatewayErrors",
        "severity": "warning",
        "cluster": "prod-mumbai",
        "service": "api-gateway"
      },
      "annotations": { "summary": "API gateway error rate above 5%" }
    }
  ]'
```

### Step 6: See the result

After about 10 seconds (the `group_wait`), check your webhook logger output. You should see **one notification containing only the critical alert**. The three warnings are inhibited because the critical alert with matching `cluster` label is firing.

```
--- NOTIFICATION RECEIVED ---
Status: firing
Group: {'alertname': 'PostgreSQLDown', 'cluster': 'prod-mumbai'}
Alerts in this notification: 1
  → PostgreSQLDown | severity=critical | cluster=prod-mumbai
```

Without inhibition: 4 alerts in the notification (or 4 separate notifications).
With inhibition: 1 alert. The 3 downstream symptoms are suppressed.

That is noise reduction working.

```bash
# Also check the Alertmanager UI to see all active alerts including suppressed ones
open http://localhost:9093
```

### Step 7: Validate your config before any production change

Always run this before deploying an Alertmanager config change:

```bash
docker run --rm \
  -v $(pwd)/alertmanager.yml:/etc/alertmanager/alertmanager.yml \
  prom/alertmanager:latest \
  amtool check-config /etc/alertmanager/alertmanager.yml
# Prints SUCCESS or the exact line and reason for any error
```

### Step 8: Clean up

```bash
docker stop alertmanager && docker rm alertmanager
kill %1   # stop the webhook logger
```

---

## How This Connects to AIOps

### Correlation is the input to everything else

Event correlation is not just about reducing notification noise. It is the foundation that makes AI-assisted incident response possible.

When your AI agent receives a single correlated incident — "PostgreSQL down in prod-mumbai, affecting orders and auth" — instead of 40 separate alerts, it can:

* Search your runbooks for the right procedure (RAG)
* Identify the root cause from the alert context
* Suggest or execute the correct remediation steps
* Send a clear stakeholder update

When your agent receives 200 raw alerts with no correlation, it cannot reason effectively. It does not know which alert is the root cause. It does not know which are symptoms. It cannot give a useful answer.

Good correlation = clear signal → agent can reason well.
Poor correlation = noise → agent is as confused as a human.

### What enterprise AIOps platforms add on top

Tools like Moogsoft, BigPanda, and PagerDuty Event Intelligence go beyond what Alertmanager does:

* They ingest alerts from multiple sources — Prometheus, Datadog, Nagios, cloud provider alerts — and correlate across all of them
* They automatically discover service topology from infrastructure data instead of requiring manual inhibition rules
* They use ML to learn correlation patterns from historical incidents
* They track mean time to resolve (MTTR) and surface patterns over time

For most teams building their first AIOps system, Alertmanager covers 80% of the value. You add enterprise correlation platforms when your environment has grown too dynamic and too large for manual rules.

---

## Quick Reference

### Config fields

| Field | Where | What it controls |
|-------|-------|-----------------|
| `group_by` | route | Which labels define a group |
| `group_wait` | route | Wait before first notification |
| `group_interval` | route | Wait before update notifications |
| `repeat_interval` | route | Re-notify interval for unchanged groups |
| `source_matchers` | inhibit_rules | Alert that triggers suppression |
| `target_matchers` | inhibit_rules | Alert that gets suppressed |
| `equal` | inhibit_rules | Labels that must match between source and target |
| `resolve_timeout` | global | Time before declaring an alert resolved |

### amtool commands

| Command | What it does |
|---------|-------------|
| `amtool check-config alertmanager.yml` | Validate config before deploying |
| `amtool silence add service="x" --duration=2h` | Create a 2-hour silence |
| `amtool silence` | List all active silences |
| `amtool silence expire <id>` | Expire a silence early |
| `amtool alert` | List all currently firing alerts |

### Common mistakes

**No `equal` field in inhibition rules** — the most common mistake. Without it, a critical alert in one cluster suppresses warnings everywhere. Always scope with `equal` to at least `cluster` or `environment`.

**`group_wait` too low** — setting 5s means your first notification goes out before all related alerts arrive. Engineer sees an incomplete picture. Use 30s as baseline.

**No receiver on the root route** — alerts that match no child route disappear silently. Always set a catch-all receiver at the root.

**Using `group_by: ['...']`** — the `'...'` value disables grouping entirely, not groups by everything. Never use it in production unless you genuinely want every alert as a separate notification.

**Same silence every week** — this means your alert threshold is wrong. Fix the threshold instead of creating recurring silences.

**Not running `amtool check-config` before deploying** — an invalid config can silently fail. Run validation in your CI pipeline before every Alertmanager config change.

