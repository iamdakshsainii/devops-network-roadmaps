---
term: Affinity
slug: kubernetes-affinity
cluster: kubernetes
---
A Kubernetes scheduling rule that expresses attraction constraints — directing the scheduler to prefer or require that pods land on specific nodes or near specific other pods. Comes in two forms: Node Affinity (pod-to-node preferences) and Pod Affinity/Anti-Affinity (pod-to-pod co-location or separation rules).

+++
## Affinity — Telling the Scheduler Where Your Pods Belong

### The Full Picture: Taints vs Affinity

These two mechanisms are often confused because they both influence scheduling. Here is the distinction:

| Taints (on Nodes) | Affinity (on Pods) |
|:--- |:--- |
| Node says: "Stay away unless you tolerate me" | Pod says: "I want to be near X" or "I must be on Y" |
| Push-based repulsion | Pull-based attraction |

They work together. Taints keep unwanted pods off nodes. Affinity rules pull the right pods to the right nodes.

### Node Affinity — Pod Wants a Specific Node Type

**Use case:** Zerodha's market-data processing pods need GPU nodes. Regular pods should not land there.

```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:    # HARD rule — must match
        nodeSelectorTerms:
          - matchExpressions:
              - key: node.kubernetes.io/instance-type
                operator: In
                values:
                  - p3.2xlarge                           # GPU instance type
                  - p3.8xlarge
      preferredDuringSchedulingIgnoredDuringExecution:   # SOFT rule — try to match
        - weight: 80                                     # 0-100, higher = stronger preference
          preference:
            matchExpressions:
              - key: topology.kubernetes.io/zone
                operator: In
                values:
                  - ap-south-1a                          # Prefer Mumbai AZ-A
```

**The two scheduling modes:**

| Mode | Behavior |
|:--- |:--- |
| `requiredDuringSchedulingIgnoredDuringExecution` | Pod will NOT schedule if no matching node found (hard requirement) |
| `preferredDuringSchedulingIgnoredDuringExecution` | Pod tries to schedule on matching node, but falls back if none available |

> 📌 **Remember:** The `IgnoredDuringExecution` part means if a node's labels change after a pod is already running, the pod is NOT evicted. The rule only applies at scheduling time.

### Pod Anti-Affinity — Spread Pods Across Nodes/Zones

**Use case:** Swiggy's order-service runs 6 replicas. If all 6 land on one node and that node dies, the entire service goes down. Anti-affinity forces the scheduler to spread them out.

```yaml
spec:
  affinity:
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchLabels:
              app: order-service        # Don't place me near other order-service pods
          topologyKey: kubernetes.io/hostname   # "near" means "on the same node"
```

This guarantees no two `order-service` pods share a node. For zone-level HA, change `topologyKey` to `topology.kubernetes.io/zone`.

### Pod Affinity — Keep Pods Together

**Use case:** A data-processing pod and its Redis sidecar should always land on the same node to minimize latency.

```yaml
spec:
  affinity:
    podAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm:
            labelSelector:
              matchLabels:
                app: redis-cache
            topologyKey: kubernetes.io/hostname   # "with" means "on the same node"
```

### Quick Decision Tree

```text
+------------------------------------------------------+
| Do you need to control where a pod lands?            |
+------------------------------------------------------+
          |                          |
          v                          v
+---------------------+    +------------------------+
| Based on node       |    | Based on other pods?   |
| hardware/labels?    |    +------------------------+
| -> Node Affinity    |          |           |
+---------------------+          v           v
          |              +------------+  +------------+
          v              | Stay AWAY  |  | Stay NEAR  |
  +-------+-------+      | from pods  |  | a pod      |
  |               |      | -> Anti-   |  | -> Pod     |
  v               v      |   Affinity |  |   Affinity |
+--------+  +---------+  +------------+  +------------+
| Hard   |  | Soft    |  | Spread replicas  across    |
| must   |  | prefer  |  | nodes/zones for HA         |
| land   |  | to land |  +----------------------------+
| required  preferred |
+--------+  +---------+
```

> 🔴 **Common Mistake:** Using `required` anti-affinity with more replicas than nodes. If you have 3 nodes and 4 replicas with `required` anti-affinity, the 4th pod will be stuck in `Pending` forever — there is no node without an existing pod to satisfy the constraint. Use `preferred` unless you are certain about your node count.
===
---
term: Alertmanager
slug: alertmanager
cluster: kubernetes
---
A Prometheus stack component that receives firing alerts, deduplicates and groups related ones, applies routing rules, and delivers notifications to Slack, PagerDuty, or email. Alertmanager turns raw metric threshold violations into actionable team notifications.

+++
## Alertmanager — Getting the Right Alert to the Right Person at the Right Time

### What is Alertmanager in Simple Terms?

Prometheus detects problems — it watches metrics and fires an alert when a threshold is crossed. But Prometheus itself cannot send a Slack message or wake someone up on PagerDuty. That is Alertmanager's job.

Alertmanager sits between Prometheus and your team. It receives all firing alerts, groups related ones together (so a node failure that affects 50 pods sends ONE notification, not 50), routes different severity alerts to different destinations, and silences alerts during planned maintenance windows.

```text
+------------------------------------------+
| Prometheus                               |
| Evaluates alert rules every 1 minute     |
| Fires alert when condition is true       |
+------------------------------------------+
                    |
                    | HTTP POST (alert payload)
                    v
+------------------------------------------+
| Alertmanager                             |
|                                          |
| 1. Receives alert from Prometheus        |
| 2. Groups related alerts together        |
| 3. Waits group_wait (30s) for more       |
| 4. Routes based on labels                |
| 5. Sends to correct receiver             |
| 6. Repeats until alert resolves          |
+------------------------------------------+
          |                   |
          v                   v
+------------------+  +------------------+
| Slack            |  | PagerDuty        |
| #prod-warnings   |  | On-call engineer |
| (severity=warn)  |  | (severity=crit)  |
+------------------+  +------------------+
```

### Installing Alertmanager

Alertmanager is installed automatically by the `kube-prometheus-stack` Helm chart:

```bash
# Verify Alertmanager is running
kubectl get pods -n monitoring -l app.kubernetes.io/name=alertmanager
# NAME                                        READY   STATUS
# alertmanager-kube-prometheus-stack-0        2/2     Running

# Access the Alertmanager web UI
kubectl port-forward svc/alertmanager-operated 9093:9093 -n monitoring
# Open http://localhost:9093
# Shows all currently firing alerts and their state
```

### Understanding the Core Configuration Concepts

```text
+------------------------------------------+
| Route                                    |
| Defines how alerts are matched and       |
| directed to receivers                    |
| Like an if-else decision tree for alerts |
+------------------------------------------+

+------------------------------------------+
| Receiver                                 |
| A named destination — Slack channel,     |
| PagerDuty service, email address, or     |
| any webhook endpoint                     |
+------------------------------------------+

+------------------------------------------+
| Inhibition Rule                          |
| Suppresses certain alerts when a more    |
| severe alert is already firing           |
| e.g. suppress pod alerts when whole      |
| node is already alerting                 |
+------------------------------------------+

+------------------------------------------+
| Silence                                  |
| Temporarily mutes matching alerts        |
| Used during planned maintenance windows  |
+------------------------------------------+
```

### A Complete Production Alertmanager Configuration

```yaml
# alertmanager.yaml — applied via Kubernetes Secret
apiVersion: v1
kind: Secret
metadata:
  name: alertmanager-kube-prometheus-stack-alertmanager
  namespace: monitoring
type: Opaque
stringData:
  alertmanager.yaml: |
    global:
      resolve_timeout: 5m
      # Default Slack webhook for all receivers
      slack_api_url: 'https://hooks.slack.com/services/T00/B00/xxx'

    # -- Routing Tree --------------------------------------------
    route:
      # Default receiver if no child route matches
      receiver: 'slack-warnings'

      # Group alerts by these labels
      # All alerts with same alertname + namespace go to one notification
      group_by: ['alertname', 'namespace', 'severity']

      # Wait 30s after first alert fires before sending
      # Allows grouping of related alerts that fire within 30s
      group_wait: 30s

      # Wait 5 minutes before sending a NEW group notification
      group_interval: 5m

      # Resend an unresolved alert every 12 hours
      repeat_interval: 12h

      # Child routes — checked in order, first match wins
      routes:
        # Critical alerts -> wake someone up via PagerDuty
        * match:
            severity: critical
          receiver: pagerduty-production
          group_wait: 10s       # Send critical alerts faster
          repeat_interval: 1h  # Repeat every hour until resolved

        # Payment team alerts -> their own Slack channel
        * match_re:
            namespace: 'payments.*'
          receiver: slack-payments-team

        # Warning alerts -> general ops channel
        * match:
            severity: warning
          receiver: slack-warnings

    # -- Receivers -----------------------------------------------
    receivers:
      * name: 'slack-warnings'
        slack_configs:
          * channel: '#prod-warnings'
            send_resolved: true    # Send green recovery message
            title: |
              [{{ .Status | toUpper }}] {{ .GroupLabels.alertname }}
            text: |
              *Namespace:* {{ .GroupLabels.namespace }}
              *Severity:* {{ .GroupLabels.severity }}
              {{ range .Alerts }}
              *Alert:* {{ .Annotations.summary }}
              *Description:* {{ .Annotations.description }}
              {{ end }}

      * name: 'slack-payments-team'
        slack_configs:
          * channel: '#payments-alerts'
            send_resolved: true
            title: 'Payments Alert: {{ .GroupLabels.alertname }}'

      * name: 'pagerduty-production'
        pagerduty_configs:
          * service_key: '<your-pagerduty-integration-key>'
            description: '{{ .GroupLabels.alertname }} in {{ .GroupLabels.namespace }}'

    # -- Inhibition Rules -----------------------------------------
    inhibit_rules:
      # If a node is down, suppress individual pod alerts from that node
      # Prevents 50 pod alerts flooding Slack when the real issue is 1 node
      * source_match:
          alertname: 'NodeDown'
        target_match_re:
          alertname: 'Pod.*'
        equal: ['node']
```

### Writing PrometheusRule Alert Rules

```yaml
# prometheusrule.yaml — defines what Prometheus monitors and alerts on
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: production-alerts
  namespace: monitoring
  labels:
    release: kube-prometheus-stack  # Must match Prometheus ruleSelector
spec:
  groups:
    * name: pod-health
      interval: 1m   # Evaluate these rules every 1 minute
      rules:
        # Alert when a pod keeps restarting
        * alert: PodCrashLooping
          expr: |
            rate(kube_pod_container_status_restarts_total{
              namespace="production"
            }[15m]) * 900 > 3
          for: 5m    # Only fire if restarting for 5 continuous minutes
          labels:
            severity: critical
            team: platform
          annotations:
            summary: "Pod {{ $labels.pod }} is crash looping"
            description: |
              Pod {{ $labels.pod }} in namespace {{ $labels.namespace }}
              has restarted {{ $value | humanize }} times in 15 minutes.
              Check logs: kubectl logs {{ $labels.pod }} -n {{ $labels.namespace }} --previous

        # Alert when memory usage is above 85% of limit
        * alert: PodMemoryNearLimit
          expr: |
            container_memory_working_set_bytes{namespace="production"} /
            container_spec_memory_limit_bytes{namespace="production"} > 0.85
          for: 10m
          labels:
            severity: warning
          annotations:
            summary: "Pod {{ $labels.pod }} memory above 85% of limit"
            description: "Memory at {{ $value | humanizePercentage }}"

        # Alert when error rate exceeds 5%
        * alert: HighErrorRate
          expr: |
            sum by (service) (
              rate(http_requests_total{status=~"5..", namespace="production"}[5m])
            ) /
            sum by (service) (
              rate(http_requests_total{namespace="production"}[5m])
            ) > 0.05
          for: 2m
          labels:
            severity: critical
          annotations:
            summary: "High error rate on {{ $labels.service }}"
            description: "Error rate is {{ $value | humanizePercentage }}"
```

### Managing Silences During Maintenance

```bash
# Create a silence via Alertmanager UI at http://localhost:9093
# Or use amtool CLI:

# Install amtool
go install github.com/prometheus/alertmanager/cmd/amtool@latest

# Silence all alerts in the payments namespace during maintenance
amtool silence add \
  --alertmanager.url=http://localhost:9093 \
  --comment="Planned maintenance window 02:00-04:00" \
  --duration=2h \
  namespace="payments-prod"

# List all active silences
amtool silence query --alertmanager.url=http://localhost:9093

# Expire a silence early
amtool silence expire --alertmanager.url=http://localhost:9093 <silence-id>
```

### Troubleshooting Alertmanager

| Problem | Likely Cause | Fix |
|:---|:---|:---|
| Alerts firing but no Slack message | Receiver misconfigured | Check `amtool config routes test` — trace which receiver is selected |
| Too many duplicate notifications | `group_by` not set | Add `group_by: ['alertname', 'namespace']` to the route |
| Alert fires and resolves repeatedly | `for` duration too short | Increase `for: 5m` on the alert rule to require sustained condition |
| Silence not working | Labels don't match alert labels | Check alert labels exactly with `amtool alert query` |
| PagerDuty not receiving | Wrong integration key | Verify service key in receiver config matches PagerDuty service |

```bash
# Check Alertmanager logs for routing and delivery errors
kubectl logs -n monitoring \
  alertmanager-kube-prometheus-stack-alertmanager-0 \
  -c alertmanager --tail=50

# View all currently firing alerts
kubectl port-forward svc/alertmanager-operated 9093:9093 -n monitoring
# Open http://localhost:9093/#/alerts

# Test your routing configuration
amtool config routes test \
  --alertmanager.url=http://localhost:9093 \
  alertname=HighErrorRate namespace=production severity=critical
# Shows which receiver would handle this alert
```

> 🔴 **Common Mistake:** Not setting `group_wait` and relying on defaults. Without explicit grouping configuration, a single node failure that takes down 30 pods will fire 30 separate Slack messages simultaneously — completely flooding the channel. Always set `group_by: ['alertname', 'namespace']` and `group_wait: 30s` so related alerts are batched into a single notification.

> 💡 **Tip:** Write alert annotations that include the exact kubectl command engineers need to start debugging. The `description` field should say `kubectl logs {{ $labels.pod }} -n {{ $labels.namespace }} --previous` rather than just `pod is crashing`. At 3am during a Zerodha production incident, engineers should be able to copy the command from the Slack notification and run it immediately without thinking.

> 📌 **Remember:** Alertmanager deduplicates alerts by their label set. If Prometheus fires the same alert with identical labels twice (which it does when a condition is persistently true), Alertmanager sends only ONE notification — not two. This is intentional. The `repeat_interval` controls when the reminder notification is sent for still-unresolved alerts.

> ⚠️ **Security:** Never put Slack webhook URLs, PagerDuty keys, or any credentials directly in your Alertmanager ConfigMap that gets committed to Git. Store credentials in a Kubernetes Secret and reference it in the Alertmanager configuration. On a shared Razorpay cluster, the Alertmanager ConfigMap is visible to anyone with `kubectl get configmap` access — credentials must be in Secrets, not ConfigMaps.
===
---
term: BestEffort
slug: kubernetes-besteffort
cluster: kubernetes
---
A Kubernetes QoS Class assigned to pods that have no resource requests or limits configured at all. BestEffort pods receive whatever CPU and memory is left over on the node, have zero resource guarantees, and are the first pods evicted when a node experiences memory pressure.

+++
## BestEffort QoS — The Most Dangerous Pod Class in Production

### What is BestEffort in Simple Terms?

BestEffort is what Kubernetes assigns to a pod when you write no resource requests or limits at all. The name sounds acceptable — "best effort" — but in production it means the pod has zero guarantees and will be killed first when any node runs low on memory. It is the lowest possible priority class.

Think of it like this: on a crowded Mumbai local train, Guaranteed passengers have reserved seats, Burstable passengers have standing room, and BestEffort passengers are told "we will let you on if there is space, and we will push you off first if we need room."

```text
+------------------------------------------+
| Node Memory Pressure Event               |
| Available memory drops below 200Mi       |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| kubelet eviction order:                  |
|                                          |
| 1. BestEffort pods killed FIRST          | <- No resources configured
| 2. Burstable pods killed second          | <- requests < limits
| 3. Guaranteed pods killed last           | <- requests == limits
+------------------------------------------+
```

### How a Pod Gets BestEffort Classification

BestEffort is assigned automatically when there is no `resources` block at all on any container:

```yaml
# This pod has BestEffort QoS — NEVER do this in production
apiVersion: v1
kind: Pod
metadata:
  name: risky-api
  namespace: production
spec:
  containers:
    * name: api
      image: registry.swiggy.in/api:v2.1.0
      ports:
        * containerPort: 8080
      # No resources block at all
      # Kubernetes classifies this as BestEffort automatically
```

```bash
# Verify the QoS class of any pod
kubectl get pod risky-api -n production \
  -o jsonpath='{.status.qosClass}'
# Output: BestEffort

# Find ALL BestEffort pods in your cluster right now
kubectl get pods -A -o json | \
  jq '.items[] | select(.status.qosClass=="BestEffort") | 
  {name: .metadata.name, namespace: .metadata.namespace}'
```

### What Happens to BestEffort Pods at Swiggy Scale

At 7pm during dinner rush, Swiggy's nodes spike in memory usage as HPA adds pods rapidly. The kubelet on each node monitors memory pressure continuously. When available memory drops below the eviction threshold (default 200Mi free), it immediately kills BestEffort pods — no warning, no graceful shutdown timer.

```text
+------------------------------------------+
| Normal traffic: node at 60% memory       |
| BestEffort pod running fine              |
+------------------------------------------+
                    |
          Traffic spike at 7pm
                    v
+------------------------------------------+
| Memory climbs: node at 92% memory        |
| Available drops below 200Mi threshold    |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| kubelet kills BestEffort pod immediately | <- No graceful shutdown
| Exit code: 137 (SIGKILL)                 |    Data in memory lost
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| If inside a Deployment:                  |
| Deployment creates replacement pod       |
| Pod restarts from scratch                |
+------------------------------------------+
```

### Why BestEffort Pods Get Rejected in Quota Namespaces

If a namespace has a `ResourceQuota` set for CPU or memory, BestEffort pods are rejected outright at admission — they cannot even start:

```bash
# Namespace has ResourceQuota:
kubectl get quota -n production
# NAME             AGE   REQUEST                    LIMIT
# prod-quota       5d    requests.cpu: 14/32        limits.cpu: 28/64

# Try to create a BestEffort pod (no resources block)
kubectl apply -f no-resources-pod.yaml -n production
# Error from server (Forbidden): pods "risky-api" is forbidden:
# failed quota: prod-quota: must specify limits.cpu for: api;
# must specify limits.memory for: api;
# must specify requests.cpu for: api;
# must specify requests.memory for: api
```

This rejection behaviour is actually a feature — it forces developers to set resource values, which is the correct behaviour for any production namespace.

### How to Fix BestEffort — Add Proper Resources

```yaml
# Correct version — Burstable QoS (most appropriate for most services)
spec:
  containers:
    * name: api
      image: registry.swiggy.in/api:v2.1.0
      resources:
        requests:
          cpu: "200m"      # Guaranteed minimum — scheduler reserves this
          memory: "256Mi"  # Guaranteed minimum
        limits:
          cpu: "1000m"     # Can burst up to 5x request under low node load
          memory: "512Mi"  # Hard ceiling — OOMKilled if exceeded
      # QoS class: Burstable (requests != limits)
```

```bash
# After adding resources, verify QoS class changed
kubectl get pod api-pod -n production \
  -o jsonpath='{.status.qosClass}'
# Output: Burstable
```

### Finding and Fixing BestEffort Pods in an Existing Cluster

```bash
# Step 1 — Find all BestEffort pods in the cluster
kubectl get pods -A -o json | \
  jq -r '.items[] | select(.status.qosClass=="BestEffort") |
  [.metadata.namespace, .metadata.name] | @tsv' | \
  column -t

# Step 2 — Find which Deployments produce BestEffort pods
kubectl get deployments -A -o json | \
  jq -r '.items[] | 
  select(.spec.template.spec.containers[].resources == {}) |
  [.metadata.namespace, .metadata.name] | @tsv' | \
  column -t

# Step 3 — Check what resource values they actually use right now
kubectl top pods -n production
# Use this output to set informed requests and limits
# Rule: requests = average observed, limits = peak observed + 30%

# Step 4 — Apply LimitRange to auto-inject defaults for any pods that slip through
kubectl apply -f - <<EOF
apiVersion: v1
kind: LimitRange
metadata:
  name: prevent-besteffort
  namespace: production
spec:
  limits:
    * type: Container
      defaultRequest:
        cpu: "100m"
        memory: "128Mi"
      default:
        cpu: "500m"
        memory: "512Mi"
EOF
# Now any pod created without resources gets Burstable defaults injected
# BestEffort is impossible in this namespace
```

> ⚠️ **Security:** BestEffort pods on a multi-tenant cluster at Razorpay or PhonePe are a stability risk for everyone. One BestEffort pod with a memory leak can cause node-level memory pressure that evicts Burstable pods from completely different teams. Always apply a `ResourceQuota` and `LimitRange` to every production namespace — this structurally prevents BestEffort pods from existing.

> 📌 **Remember:** BestEffort is not inherently bad for every use case. It is perfectly acceptable for local development clusters, one-off debugging pods (`kubectl run debug --image=busybox`), and non-critical batch jobs in non-production namespaces. The rule is simple: never BestEffort in production namespaces.

> 🔴 **Common Mistake:** Assuming that a pod running fine today will keep running fine tomorrow. A BestEffort pod can run for weeks without issue on a lightly loaded cluster. Then a traffic spike or a new team member deploying a memory-hungry service causes a node pressure event — and your BestEffort pod vanishes with no warning and no explanation in standard monitoring dashboards.

> 💡 **Tip:** Add a Prometheus alert for BestEffort pods appearing in production namespaces. Use the query `kube_pod_status_qos_class{qos_class="BestEffort", namespace=~"production|payments|orders"}` and fire a Slack warning immediately. This catches misconfigured deployments before they cause problems during peak traffic.
===
---
term: Blue-Green Deployment
slug: blue-green-deployment
cluster: kubernetes
---
A release strategy that runs two identical environments simultaneously — blue (live) and green (new version). Traffic switches from blue to green all at once after green is fully tested. Rollback is instant by switching traffic back to blue.

+++
## Blue-Green Deployment — Zero-Risk Production Releases

### What is Blue-Green Deployment in Simple Terms?

Blue-green deployment solves one of the hardest problems in production engineering: how do you test the new version of your application with real production traffic without risking your users?

The answer: run both versions simultaneously. Blue is your current live version. Green is the new version. You validate green completely before switching any real traffic to it. When you switch, it is instant and total — 100% of traffic moves from blue to green in one command. If anything goes wrong, one more command switches everything back to blue. Your users experience zero downtime in either direction.

Razorpay uses blue-green for payment API deployments during off-peak hours. A bug in a new payment flow is caught in the green environment before any user transaction is affected.

### The Architecture

```text
BEFORE SWITCH — all users on blue:

+------------------+          +------------------+
| BLUE (v1 - LIVE) |          | GREEN (v2 - IDLE)|
|                  |          |                  |
| 4 pods running   |          | 4 pods running   |
| slot: blue       |          | slot: green      |
| Serving traffic  |          | NOT serving      |
+------------------+          +------------------+
          ^
          |
+------------------------------------------+
| Kubernetes Service                       |
| selector: slot=blue                      | <- All traffic goes here
+------------------------------------------+
          ^
          |
    Internet users

AFTER SWITCH — all users on green:

+------------------+          +------------------+
| BLUE (v1 - IDLE) |          | GREEN (v2 - LIVE)|
|                  |          |                  |
| 4 pods (scale=0) |          | 4 pods running   |
| slot: blue       |          | slot: green      |
| NOT serving      |          | Serving traffic  |
+------------------+          +------------------+
                                        ^
                                        |
+------------------------------------------+
| Kubernetes Service                       |
| selector: slot=green                     | <- All traffic goes here now
+------------------------------------------+
                                        ^
                                        |
                                  Internet users
```

### Setting Up Blue-Green Deployments

**Step 1: Create Both Deployments**

```yaml
# blue-deployment.yaml — current live version
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-api-blue
  namespace: production
spec:
  replicas: 4
  selector:
    matchLabels:
      app: payment-api
      slot: blue
  template:
    metadata:
      labels:
        app: payment-api
        slot: blue
        version: v3.0.0
    spec:
      containers:
        * name: payment-api
          image: registry.razorpay.in/payment-api:v3.0.0
          ports:
            * containerPort: 8080
          readinessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 5
          resources:
            requests:
              cpu: "250m"
              memory: "256Mi"
            limits:
              cpu: "1000m"
              memory: "512Mi"
---
# green-deployment.yaml — new version being validated
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-api-green
  namespace: production
spec:
  replicas: 4
  selector:
    matchLabels:
      app: payment-api
      slot: green
  template:
    metadata:
      labels:
        app: payment-api
        slot: green
        version: v3.1.0
    spec:
      containers:
        * name: payment-api
          image: registry.razorpay.in/payment-api:v3.1.0
          ports:
            * containerPort: 8080
          readinessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 5
          resources:
            requests:
              cpu: "250m"
              memory: "256Mi"
            limits:
              cpu: "1000m"
              memory: "512Mi"
```

**Step 2: Create the Service Pointing to Blue**

```yaml
# service.yaml — the single entry point, controls which slot is live
apiVersion: v1
kind: Service
metadata:
  name: payment-api
  namespace: production
spec:
  selector:
    app: payment-api
    slot: blue           # Currently routing all traffic to blue pods
  ports:
    * name: http
      port: 80
      targetPort: 8080
```

**Step 3: The Complete Release Workflow**

```bash
# Step 1 — Deploy the new green version
kubectl apply -f green-deployment.yaml

# Step 2 — Wait for all green pods to be ready
kubectl rollout status deployment/payment-api-green -n production
# deployment "payment-api-green" successfully rolled out

# Step 3 — Verify green is healthy before switching
# Test via port-forward — users are NOT hitting green yet
kubectl port-forward deployment/payment-api-green 8081:8080 -n production &
curl http://localhost:8081/health
# {"status": "healthy", "version": "v3.1.0"}

# Run integration tests against green directly
curl http://localhost:8081/api/v1/payment/test
# Verify all critical flows work in the new version

# Step 4 — Switch ALL traffic from blue to green (instant)
kubectl patch service payment-api -n production \
  -p '{"spec":{"selector":{"slot":"green"}}}'

# Step 5 — Verify the switch happened
kubectl describe service payment-api -n production | grep slot
# Selector: app=payment-api,slot=green

# Test with real traffic hitting green
curl https://api.razorpay.in/health
# {"status": "healthy", "version": "v3.1.0"}

# Step 6 — Watch error rates in Grafana for 15-30 minutes
# If everything looks good proceed to cleanup

# Step 7 — Scale down blue (keep it for 24h, don't delete)
kubectl scale deployment payment-api-blue --replicas=0 -n production
# Keeps blue available for instant rollback but not consuming resources

# EMERGENCY ROLLBACK (can be done anytime before blue is deleted):
kubectl scale deployment payment-api-blue --replicas=4 -n production
kubectl patch service payment-api -n production \
  -p '{"spec":{"selector":{"slot":"blue"}}}'
# All traffic is back on blue in under 30 seconds
```

### Blue-Green vs Rolling Update — When to Use Which

```text
+------------------------------------------+
| Use Rolling Update when:                 |
|                                          |
| * Standard feature releases              |
| * Minor bug fixes                        |
| * Quick deploys during off-peak          |
| * Database schema is backward compatible |
|                                          |
| Rollback time: 2-5 minutes               |
| Traffic impact: zero (gradual swap)      |
+------------------------------------------+

+------------------------------------------+
| Use Blue-Green when:                     |
|                                          |
| * Database schema changes                |
| * Payment flow updates                   |
| * Major API version changes              |
| * Releases requiring extensive testing   |
| * You need instant rollback capability   |
|                                          |
| Rollback time: under 30 seconds          |
| Traffic impact: zero (atomic switch)     |
| Cost: 2x pod count during release window |
+------------------------------------------+
```

### Monitoring the Switch

```bash
# Watch request rates on both deployments during and after switch
# In one terminal — monitor blue:
kubectl logs -f -l slot=blue -n production | grep -E "GET|POST|ERROR"

# In another terminal — monitor green:
kubectl logs -f -l slot=green -n production | grep -E "GET|POST|ERROR"

# Prometheus query to compare error rates per slot
# In Grafana, run:
# sum by (slot) (rate(http_requests_total{status=~"5..", namespace="production"}[2m]))
# This shows error rate per blue/green slot in real time
```

> 💡 **Tip:** Keep the blue deployment scaled to zero (not deleted) for at least 24 hours after switching to green. If a critical bug appears the next morning during business hours, you can scale blue back to 4 replicas and switch the Service back in under 30 seconds — without waiting for a new deployment to roll out. Deleting blue immediately removes this safety net.

> 📌 **Remember:** Blue-green requires 2x the pod count during the release window. If your blue deployment normally runs 10 pods, you need capacity for 20 pods during the switch. Plan node capacity accordingly — this is where Cluster Autoscaler helps. At Razorpay, blue-green releases are scheduled during off-peak hours specifically to ensure enough node capacity exists without disrupting other services.

> 🔴 **Common Mistake:** Switching the Service before green pods are fully ready. The `readinessProbe` on green pods must be passing on all replicas before you run `kubectl patch service`. If you switch while green pods are still starting up, users immediately hit pods that are not ready — potentially seeing errors or timeouts. Always run `kubectl rollout status deployment/payment-api-green` and confirm `successfully rolled out` before switching the Service.

> ⚠️ **Security:** Blue-green deployments double your pod count during the release window. If your namespaces have ResourceQuotas, verify the quota allows twice the normal pod count before starting the deployment. A quota rejection at the moment of green deployment rollout will leave you with no green environment — and a failed deployment you need to clean up manually during what may be a time-sensitive release window.
===
---
term: Burstable
slug: kubernetes-burstable
cluster: kubernetes
---
A Kubernetes QoS Class where at least one container has resource requests set but they differ from the limits. Burstable pods can use more resources than requested when the node has spare capacity, and are evicted second after BestEffort during node memory pressure.

+++
## Burstable QoS — The Right Choice for Most Production Workloads

### What is Burstable QoS in Simple Terms?

Burstable is the middle class of Kubernetes QoS. A Burstable pod has a guaranteed minimum — the resource request — but is allowed to use more than that when the node has spare capacity. It is the most practical and most commonly used QoS class in real production clusters.

Think of it as a mobile data plan with a base allocation and an optional burst. Your pod is guaranteed its 200m CPU request, but can use up to 1000m when other pods on the node are quiet. This balances protection with efficient node utilisation.

### How a Pod Gets Burstable Classification

A pod is Burstable when at least one container has requests set but they differ from limits:

```yaml
# Example 1 — requests and limits both set but different values
containers:
  * name: order-api
    resources:
      requests:
        cpu: "200m"       # Guaranteed minimum
        memory: "256Mi"   # Guaranteed minimum
      limits:
        cpu: "1000m"      # Can burst to 5x CPU when node is idle
        memory: "512Mi"   # Hard ceiling — OOMKilled if exceeded
# QoS class: Burstable (requests != limits)

# Example 2 — only requests set, no limits
containers:
  * name: worker
    resources:
      requests:
        cpu: "100m"
        memory: "128Mi"
      # No limits — can consume unlimited resources up to node capacity
      # QoS class: Burstable BUT dangerous without limits
      # Don't do this in production — always set limits

# Example 3 — mixed containers (one Guaranteed, one not)
containers:
  * name: main-app
    resources:
      requests:
        cpu: "500m"
        memory: "512Mi"
      limits:
        cpu: "500m"      # Equal — this container is Guaranteed
        memory: "512Mi"  # Equal — this container is Guaranteed
  * name: sidecar
    resources:
      requests:
        cpu: "100m"
        memory: "64Mi"
      limits:
        cpu: "200m"      # Different — this container is Burstable
        memory: "128Mi"  # Different — this container is Burstable
# Entire pod QoS: Burstable (because sidecar has requests != limits)
```

```bash
# Check QoS class of a pod
kubectl get pod order-api-7d9f8c-xkp2q -n production \
  -o jsonpath='{.status.qosClass}'
# Output: Burstable
```

### How Burstable Bursting Actually Works

The CPU burst behaviour comes from Linux cgroups. When a node has free CPU cycles, the kernel allows Burstable containers to use beyond their request — up to their limit:

```text
| Node CPU: 16 cores
|
| 14:00 — High traffic period:
| +------------------+
| | order-api pod    |
| | request: 200m    |
| | using: 950m      | <- Bursting — other pods quiet
| | limit: 1000m     |
| +------------------+
|
| 14:30 — All services spike:
| +------------------+  +------------------+  +------------------+
| | order-api        |  | payment-api      |  | notification-api |
| | request: 200m    |  | request: 200m    |  | request: 200m    |
| | using: 200m      |  | using: 200m      |  | using: 200m      |
| | (throttled back) |  | (throttled back) |  | (throttled back) |
| +------------------+  +------------------+  +------------------+
| Each pod falls back to its guaranteed request during contention
```

Memory burst works differently — memory cannot be throttled the way CPU can. If a Burstable pod tries to use beyond its memory limit, it is immediately OOMKilled.

### The Right Way to Set Burstable Resources

```bash
# Step 1 — Measure actual usage first
kubectl top pods -n production -l app=order-api
# NAME                       CPU(cores)   MEMORY(bytes)
# order-api-7d9f8c-xkp2q    185m         198Mi
# order-api-7d9f8c-ab1cd    210m         225Mi
# order-api-7d9f8c-zx9lp    195m         207Mi

# Step 2 — Calculate good values
# Average CPU: ~195m -> set request to 200m
# Peak CPU: ~210m -> set limit to 500m (2.5x for burst headroom)

# Average memory: ~210Mi -> set request to 256Mi (round up)
# Peak memory: ~225Mi -> set limit to 384Mi (peak + 70% headroom)
# Memory headroom must be generous — exceeding limit = instant OOMKill
```

```yaml
# Result — well-configured Burstable pod
containers:
  * name: order-api
    image: registry.swiggy.in/order-api:v3.1.0
    resources:
      requests:
        cpu: "200m"       # Based on observed average
        memory: "256Mi"   # Based on observed average + buffer
      limits:
        cpu: "500m"       # 2.5x burst capacity for traffic spikes
        memory: "384Mi"   # Peak observed + 70% headroom
```

### Burstable Eviction — When Memory Pressure Hits

When a node runs low on memory and all BestEffort pods have already been evicted, the kubelet starts evicting Burstable pods. It chooses which Burstable pod to evict based on how far above its request it is currently using:

```text
| Node memory pressure — evicting Burstable pods:
|
| order-api:    request=256Mi, using=380Mi  (using 148% of request)
| payment-api:  request=256Mi, using=320Mi  (using 125% of request)
| worker:       request=256Mi, using=260Mi  (using 101% of request)
|
| Eviction order:
| 1. order-api evicted first (highest % over request)
| 2. payment-api evicted second
| 3. worker evicted last
```

This means a Burstable pod that is currently using exactly its request is nearly as safe as a Guaranteed pod during eviction events.

### Checking Burstable Pod Behaviour in Production

```bash
# List all Burstable pods in a namespace
kubectl get pods -n production -o json | \
  jq -r '.items[] | select(.status.qosClass=="Burstable") |
  [.metadata.name, .status.qosClass] | @tsv'

# Monitor whether pods are being CPU throttled (bursting to limit too often)
kubectl exec -it order-api-7d9f8c-xkp2q -n production -- \
  cat /sys/fs/cgroup/cpu/cpu.stat
# nr_throttled: 0    <- good, not hitting the CPU limit
# nr_throttled: 450  <- bad, CPU limit too low — increase it

# Watch for pods approaching their memory limit
kubectl top pods -n production -l app=order-api
# If MEMORY usage is close to the limit you set, increase the limit
# before an OOMKill happens
```

> 💡 **Tip:** Burstable is the right choice for 80-90% of workloads in a production Kubernetes cluster. Use it for all stateless API pods, workers, and background services. The key is setting the request at average observed usage and the limit at peak observed usage plus 30-50% safety headroom for memory. CPU limits can be more generous since throttling is survivable — memory limits must be carefully sized since exceeding them causes instant pod death.

> 📌 **Remember:** The memory limit in a Burstable pod is a hard wall — the kernel kills the process the instant it crosses the limit with no warning. CPU limits are soft — the kernel throttles (slows down) the container instead. This asymmetry means you should size memory limits conservatively with generous headroom, while CPU limits can afford to be set higher since throttling is recoverable.

> 🔴 **Common Mistake:** Setting requests equal to limits thinking it makes the pod safer. This creates Guaranteed QoS which sounds better but wastes cluster capacity. If your pod usually uses 200m CPU but you set request=limit=1000m, the scheduler reserves 1000m on the node even though the pod only uses 200m. You waste 800m of capacity on every node where this pod lands. Measure actual usage first and set limits based on real peak values.

> ⚠️ **Security:** Burstable pods without memory limits (`limits.memory` not set) are classified as Burstable but can consume all available memory on the node — effectively becoming a denial of service attack against other pods. Always set memory limits even if you set CPU limits generously. A Burstable pod with no memory limit is as dangerous as a BestEffort pod during a memory leak event.
===
---
term: Canary Deployment
slug: canary-deployment
cluster: kubernetes
---
A release strategy that sends a small percentage of real user traffic (typically 5-10%) to the new application version while the majority continues on the stable version. If the canary performs well, traffic percentage is gradually increased until full rollout.

+++
## Canary Deployment — Test Your Release With Real Users Safely

### What is Canary Deployment in Simple Terms?

A canary deployment lets you test a new version of your application on real production traffic — but only for a small, controlled percentage of users. If the new version has a bug, only 5-10% of users are affected instead of everyone. You catch the problem, scale the canary back to zero, and only a fraction of your users ever noticed.

The name comes from coal miners who carried canary birds into mines to detect dangerous gases. If the canary died, the miners knew to evacuate before the gas reached them. In software, the canary pods detect problems before they affect the full user base.

Hotstar uses canary deployments for streaming API changes during off-peak hours — routing 5% of traffic to the new version while 95% stays on stable. If streaming quality metrics drop for the canary users, the canary is pulled back before it affects anyone else.

### How Traffic Splitting Works With Replica Counts

The simplest canary strategy in Kubernetes uses replica ratios. The Service routes traffic roughly evenly across all pods with the matching label — so 1 canary pod out of 10 total means 10% of traffic hits the canary:

```text
| 9 stable pods (v1.9.0)  +  1 canary pod (v2.0.0)  = 10 pods total
| Service routes to all 10 pods (matched by app: notification-api)
|
| Approximate traffic split:
| 90% -> stable pods  (9 out of 10)
| 10% -> canary pod   (1 out of 10)

+-----------------------+   +----------------------+
| notification-stable   |   | notification-canary  |
| replicas: 9 (v1.9.0)  |   | replicas: 1 (v2.0.0) |
| track: stable         |   | track: canary        |
+-----------------------+   +----------------------+
            |                           |
            +---------------------------+
                           |
                +---------------------+
                | Service             |
                | selector:           |
                |   app: notif-api    |
                | (matches BOTH)      |
                +---------------------+
                           |
                    Internet traffic
```

### Setting Up a Canary Deployment

```yaml
# stable-deployment.yaml — current production version
apiVersion: apps/v1
kind: Deployment
metadata:
  name: notification-api-stable
  namespace: production
spec:
  replicas: 9
  selector:
    matchLabels:
      app: notification-api
      track: stable
  template:
    metadata:
      labels:
        app: notification-api
        track: stable
        version: v1.9.0
    spec:
      containers:
        * name: notification-api
          image: registry.hotstar.in/notification-api:v1.9.0
          ports:
            * containerPort: 8080
          readinessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 5
          resources:
            requests:
              cpu: "200m"
              memory: "256Mi"
            limits:
              cpu: "1000m"
              memory: "512Mi"
---
# canary-deployment.yaml — new version under test
apiVersion: apps/v1
kind: Deployment
metadata:
  name: notification-api-canary
  namespace: production
spec:
  replicas: 1             # Start with just 1 out of 10 pods = 10% traffic
  selector:
    matchLabels:
      app: notification-api
      track: canary
  template:
    metadata:
      labels:
        app: notification-api
        track: canary
        version: v2.0.0
    spec:
      containers:
        * name: notification-api
          image: registry.hotstar.in/notification-api:v2.0.0
          ports:
            * containerPort: 8080
          readinessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 5
          resources:
            requests:
              cpu: "200m"
              memory: "256Mi"
            limits:
              cpu: "1000m"
              memory: "512Mi"
---
# service.yaml — routes to BOTH deployments via shared app label
apiVersion: v1
kind: Service
metadata:
  name: notification-api
  namespace: production
spec:
  selector:
    app: notification-api    # Matches BOTH stable and canary pods
  ports:
    * name: http
      port: 80
      targetPort: 8080
```

### The Complete Canary Release Workflow

```bash
# Step 1 — Deploy canary at 10% (1 canary, 9 stable)
kubectl apply -f canary-deployment.yaml
kubectl rollout status deployment/notification-api-canary -n production

# Step 2 — Verify canary pod is running and receiving traffic
kubectl get pods -n production -l track=canary
# NAME                                    READY   STATUS
# notification-api-canary-7d9f8c-xkp2q   1/1     Running

# Step 3 — Monitor canary for 15-30 minutes
# Compare error rates between stable and canary:
# Prometheus query:
# sum by (track) (
#   rate(http_requests_total{status=~"5..", namespace="production"}[5m])
# ) /
# sum by (track) (
#   rate(http_requests_total{namespace="production"}[5m])
# ) * 100

# Watch canary logs for errors
kubectl logs -f -l track=canary -n production

# Check canary pod resource usage
kubectl top pods -n production -l track=canary

# Step 4 — Gradually increase canary traffic if healthy
# Increase to 30%: 3 canary, 7 stable
kubectl scale deployment notification-api-canary --replicas=3 -n production
kubectl scale deployment notification-api-stable --replicas=7 -n production

# Wait 15 minutes, monitor again

# Increase to 50%: 5 canary, 5 stable
kubectl scale deployment notification-api-canary --replicas=5 -n production
kubectl scale deployment notification-api-stable --replicas=5 -n production

# Increase to 100%: 10 canary, 0 stable
kubectl scale deployment notification-api-canary --replicas=10 -n production
kubectl scale deployment notification-api-stable --replicas=0 -n production

# Step 5 — Clean up: rename canary to stable, delete old stable
kubectl delete deployment notification-api-stable -n production

# Step 6 — EMERGENCY ROLLBACK (can happen at any stage)
# Instantly remove all canary traffic
kubectl scale deployment notification-api-canary --replicas=0 -n production
kubectl scale deployment notification-api-stable --replicas=10 -n production
# All traffic is back on stable in under 30 seconds
```

### What to Monitor During a Canary Release

```bash
# The four key metrics to watch for the canary version:

# 1. Error rate (most important)
# Any increase in 5xx errors on canary pods signals a problem
sum by (track) (
  rate(http_requests_total{status=~"5..", namespace="production"}[2m])
) / sum by (track) (
  rate(http_requests_total{namespace="production"}[2m])
) * 100
# Alert threshold: canary error rate > 2x stable error rate

# 2. Response latency
# Canary pods running slower signals performance regression
histogram_quantile(0.99,
  sum by (track, le) (
    rate(http_request_duration_seconds_bucket{namespace="production"}[2m])
  )
)
# Alert threshold: canary P99 latency > 1.5x stable P99 latency

# 3. Pod restart count
# Canary pods crashing signals a startup or runtime error
rate(kube_pod_container_status_restarts_total{
  namespace="production",
  pod=~"notification-api-canary-.*"
}[5m]) * 300 > 0

# 4. Memory usage
# Memory growing faster than stable suggests a memory leak
container_memory_working_set_bytes{
  namespace="production",
  pod=~"notification-api-canary-.*"
}
```

### Canary vs Blue-Green vs Rolling Update

| Strategy | Traffic Control | Rollback Speed | Cost | Best For |
|:---|:---|:---|:---|:---|
| Rolling Update | Gradual pod replacement | 2-5 minutes | Normal | Standard feature releases |
| Canary | Precise % control | Instant (scale to 0) | +10% pods | Risky changes, new features |
| Blue-Green | All-or-nothing switch | Instant (service patch) | +100% pods | Payment flows, schema changes |

> 📌 **Remember:** Always monitor the canary for at least 15 minutes at each traffic percentage before increasing. Error rates, P99 latency, and memory usage are the three signals that matter. A canary that looks healthy at 10% for 5 minutes but has a memory leak will only show the problem at 30% after 20 minutes — giving you enough time to catch it before full rollout.

> 💡 **Tip:** Automate the canary promotion with a script that checks error rates automatically. If the canary error rate stays below 1% for 15 minutes at the current traffic percentage, automatically increase to the next level. If error rate exceeds 2%, automatically scale canary to zero and alert the team. This removes the human decision point from the critical path and makes canary releases safe enough to run during business hours.

> 🔴 **Common Mistake:** Using a canary with only 1 pod at very low traffic. A single canary pod at 5% traffic may not receive enough requests to produce statistically meaningful error rates. If your service handles 10 requests per second total, the canary pod gets 0.5 requests per second — you need to wait much longer before the error rate is statistically reliable. Start canary at minimum 10% and ensure it is receiving at least 10 requests per minute before trusting the error rate metrics.

> ⚠️ **Security:** In Kubernetes, canary traffic splitting by replica count is not precise — kube-proxy distributes traffic randomly across all pods, not proportionally by replica count. At low replica counts (1 canary, 9 stable) the actual split fluctuates between 5% and 15% depending on which pods are serving long-lived connections. For precise percentage control (exactly 5% to canary, exactly 95% to stable), use Istio's VirtualService with traffic weight configuration instead of replica-count-based splitting.
===
---
term: Circuit Breaking
slug: circuit-breaking-mesh
cluster: kubernetes
---
A resilience pattern that stops sending requests to a failing service after a configured number of errors, giving the service time to recover while preventing cascading failures from spreading to other services. In Istio, implemented via outlier detection in a DestinationRule.

+++
### What is Circuit Breaking

The name comes from electrical circuit breakers. In an electrical system, too much current causes a breaker to trip and stop the flow before wiring catches fire. In software, too many failed requests to a service causes the circuit breaker to trip - stopping new requests before they pile up and take down the calling service too.

    Without circuit breaking:
    Payments service is failing
    Orders service keeps sending requests
    Orders fills up its thread pool waiting for timeouts
    Orders becomes slow
    Notification service calls Orders - it also fills up
    Entire system degrades in a cascade

    With circuit breaking:
    Payments service is failing
    After 5 consecutive errors, circuit trips
    Orders service gets immediate error instead of waiting
    Orders handles the fast error gracefully
    No cascade. System remains stable.

### How Istio Implements Circuit Breaking

Istio calls this "outlier detection" and implements it at the pod level inside a DestinationRule:

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: payments-circuit-breaker
  namespace: production
spec:
  host: payments-service
  trafficPolicy:
    connectionPool:
      http:
        http1MaxPendingRequests: 100  ## max queued before rejection
        maxRequestsPerConnection: 10  ## max per keep-alive connection
    outlierDetection:
      consecutive5xxErrors: 5     ## trip after 5 consecutive failures
      interval: 10s               ## check every 10 seconds
      baseEjectionTime: 30s       ## eject failing pod for 30 seconds
      maxEjectionPercent: 50      ## never eject more than 50% of pods
```

### Pod-Level Ejection

Istio's circuit breaking works at the pod level - not the service level. When a pod returns too many errors, that specific pod is ejected from the load balancing pool. Other healthy pods in the same service continue receiving traffic.

    payments-service has 3 pods: A, B, C
    Pod C starts returning 5xx errors
    After threshold: Pod C ejected from rotation
    Pods A and B continue serving traffic normally
    After baseEjectionTime: Pod C re-added to pool
    If Pod C is still failing: ejected again for 2× the time

### maxEjectionPercent Warning

Setting `maxEjectionPercent: 100` means Istio can eject ALL pods if they all fail. This makes your service completely unreachable. Keep it at 50% or lower so at least half your pods always remain in rotation.

### Istio vs Application-Level Circuit Breakers

| | Istio Outlier Detection | Hystrix / Resilience4j |
|---|---|---|
| Where it runs | Sidecar proxy | Inside application code |
| Scope | Pod level - affects all callers | Per-caller circuit state |
| Code changes | None | Requires library integration |
| Granularity | All callers see same ejected pod | Each caller has independent circuit |

> 📌 **Remember:** Istio's outlier detection ejects pods for all callers simultaneously. If pod C is ejected because orders service triggered it, notification service also stops routing to pod C automatically. This is different from Hystrix where each caller maintains its own circuit state.

> 💡 **Tip:** Set baseEjectionTime to at least 30 seconds. If a pod is failing due to a memory issue or a stuck database connection, 5-10 seconds is not enough time for it to recover. 30 seconds gives the pod time to either fix itself or be replaced by a liveness probe restart.
===
---
term: Cluster Autoscaler
slug: cluster-autoscaler
cluster: kubernetes
---
A Kubernetes component that automatically adds worker nodes when pods cannot be scheduled due to insufficient resources, and removes idle nodes when utilisation drops — reducing cloud costs without manual intervention.

+++
## Cluster Autoscaler — Automatic Node Scaling for Kubernetes

### What is Cluster Autoscaler in Simple Terms?

HPA scales your pods when traffic increases. But if your nodes do not have enough capacity to schedule those new pods, they stay stuck in Pending. Cluster Autoscaler (CA) is what adds the actual nodes.

CA watches for pods that cannot be scheduled due to insufficient resources and automatically provisions new EC2 (or GCP/Azure) instances to accommodate them. When traffic drops and nodes become idle, CA removes them to reduce your cloud bill.

```text
+------------------------------------------+
| Traffic spike at 7pm — Swiggy dinner rush|
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| HPA scales order-api from 5 to 15 pods  |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| 10 new pods stuck in Pending             |
| Nodes are full — no room to schedule     |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Cluster Autoscaler detects Pending pods  |
| Calculates: need 3 more nodes            |
| Calls AWS API: increase ASG desired=6    |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| 3 new EC2 nodes join cluster in ~90s     |
| All 10 pending pods get scheduled        |
| Traffic served successfully              |
+------------------------------------------+
                    |
          Traffic drops at 11pm
                    v
+------------------------------------------+
| Nodes idle for 10+ minutes               |
| CA drains and terminates 3 extra nodes   |
| Cloud bill reduced                       |
+------------------------------------------+
```

### HPA vs Cluster Autoscaler — The Two-Layer Scaling System

```text
+------------------------------------------+
| LAYER 1: HPA (Horizontal Pod Autoscaler) |
|                                          |
| Scales PODS inside existing nodes        |
| Reacts to CPU, memory, custom metrics   |
| Response time: seconds                   |
| Works within current node capacity       |
+------------------------------------------+
                    |
                    | When nodes are full
                    v
+------------------------------------------+
| LAYER 2: Cluster Autoscaler              |
|                                          |
| Scales NODES (provisions new VMs)        |
| Reacts to Pending pods                  |
| Response time: 60-120 seconds            |
| Calls cloud provider API                 |
+------------------------------------------+
```

### Setting Up Cluster Autoscaler on EKS

**Step 1: Create the IAM Policy for CA**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "autoscaling:DescribeAutoScalingGroups",
        "autoscaling:DescribeAutoScalingInstances",
        "autoscaling:DescribeScalingActivities",
        "autoscaling:DescribeLaunchConfigurations",
        "autoscaling:SetDesiredCapacity",
        "autoscaling:TerminateInstanceInAutoScalingGroup",
        "ec2:DescribeImages",
        "ec2:DescribeInstanceTypes",
        "ec2:DescribeLaunchTemplateVersions",
        "eks:DescribeNodegroup"
      ],
      "Resource": "*"
    }
  ]
}
```

**Step 2: Create IAM Role for Service Account (IRSA)**

```bash
eksctl create iamserviceaccount \
  --cluster=mumbai-prod-cluster \
  --namespace=kube-system \
  --name=cluster-autoscaler \
  --attach-policy-arn=arn:aws:iam::905418385260:policy/ClusterAutoscalerPolicy \
  --override-existing-serviceaccounts \
  --approve \
  --region=ap-south-1
```

**Step 3: Tag Your Node Group ASG**

```bash
# CA uses these tags to discover which ASGs it can manage
aws autoscaling create-or-update-tags \
  --tags \
    ResourceId=eks-production-nodes-asg,\
ResourceType=auto-scaling-group,\
Key=k8s.io/cluster-autoscaler/enabled,\
Value=true,PropagateAtLaunch=true \
    ResourceId=eks-production-nodes-asg,\
ResourceType=auto-scaling-group,\
Key=k8s.io/cluster-autoscaler/mumbai-prod-cluster,\
Value=owned,PropagateAtLaunch=true
```

**Step 4: Deploy Cluster Autoscaler**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cluster-autoscaler
  namespace: kube-system
spec:
  replicas: 1
  template:
    spec:
      serviceAccountName: cluster-autoscaler
      containers:
        * image: registry.k8s.io/autoscaling/cluster-autoscaler:v1.29.0
          name: cluster-autoscaler
          command:
            * ./cluster-autoscaler
            * --cloud-provider=aws
            * --node-group-auto-discovery=asg:tag=k8s.io/cluster-autoscaler/enabled=true,k8s.io/cluster-autoscaler/mumbai-prod-cluster=owned
            * --expander=least-waste         # Pick node group with most free space
            * --scale-down-enabled=true
            * --scale-down-delay-after-add=10m   # Wait 10min after scale-up before scaling down
            * --scale-down-unneeded-time=10m     # Node must be idle 10min before removal
            * --scale-down-utilization-threshold=0.5  # Remove if below 50% utilised
            * --max-node-provision-time=15m       # Fail if node not ready in 15min
            * --balance-similar-node-groups       # Keep node groups balanced across AZs
          resources:
            requests:
              cpu: 100m
              memory: 600Mi
            limits:
              cpu: 100m
              memory: 600Mi
```

### Testing That Cluster Autoscaler Works

```bash
# Step 1 — Create a deployment that needs more nodes than you have
kubectl create deployment ca-test \
  --image=nginx \
  --replicas=50 \
  -n production

# Step 2 — Watch pods go Pending (nodes are full)
kubectl get pods -n production | grep Pending

# Step 3 — Watch CA logs to see it detecting Pending pods
kubectl logs -f deployment/cluster-autoscaler \
  -n kube-system | grep -i "scale up"
# scale up: setting group eks-prod-nodes size to 6

# Step 4 — Watch new nodes joining the cluster
kubectl get nodes -w
# NAME                STATUS     AGE
# mumbai-worker-1     Ready      12d
# mumbai-worker-2     Ready      12d
# mumbai-worker-3     Ready      12d
# mumbai-worker-4     Ready      90s  <- CA provisioned this
# mumbai-worker-5     Ready      85s  <- CA provisioned this
# mumbai-worker-6     Ready      80s  <- CA provisioned this

# Step 5 — Clean up and watch CA scale down
kubectl delete deployment ca-test -n production
# After 10 minutes (scale-down-unneeded-time), CA removes extra nodes
kubectl get nodes -w
# mumbai-worker-4   NotReady  <- being drained
# mumbai-worker-4   removed   <- terminated
```

### Protecting Workloads From CA Scale-Down

```yaml
# Method 1 — Annotation to prevent eviction of a specific pod
metadata:
  annotations:
    cluster-autoscaler.kubernetes.io/safe-to-evict: "false"
# Use for: Prometheus, stateful pods, anything slow to restart

# Method 2 — PodDisruptionBudget to maintain minimum replicas
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: payment-api-pdb
  namespace: production
spec:
  minAvailable: 3   # CA cannot drain a node if it would reduce below 3 pods
  selector:
    matchLabels:
      app: payment-api
```

### Monitoring Cluster Autoscaler

```bash
# View all CA scaling decisions in real time
kubectl logs -f deployment/cluster-autoscaler \
  -n kube-system | grep -E "scale up|scale down|unneeded"

# Check which nodes CA is considering for removal
kubectl logs deployment/cluster-autoscaler \
  -n kube-system | grep "removing node"

# See CA events in the cluster
kubectl get events -n kube-system | grep -i autoscal

# Check current ASG desired vs actual node count
aws autoscaling describe-auto-scaling-groups \
  --region ap-south-1 \
  --query 'AutoScalingGroups[*].{
    Name:AutoScalingGroupName,
    Min:MinSize,
    Max:MaxSize,
    Desired:DesiredCapacity
  }'
```

> ⚠️ **Security:** Always set a `maxSize` on your node groups. Without a ceiling, a traffic surge, a misconfigured HPA with `maxReplicas` set too high, or a runaway batch job can trigger CA to provision hundreds of nodes — generating an enormous unexpected cloud bill. At Zerodha, CA max node counts are reviewed and approved as part of every infrastructure change review.

> 📌 **Remember:** CA scale-up takes 60-120 seconds — it must provision a real EC2 instance, wait for it to pass health checks, join the cluster, and download the container image. If your traffic can spike faster than this (Hotstar during IPL match start), use Kubernetes Overprovisioning — run low-priority placeholder pods that fill your nodes. When real pods need scheduling, the placeholders are evicted instantly freeing space — no waiting for new nodes.

> 🔴 **Common Mistake:** Setting `scale-down-delay-after-add` too short or removing it entirely. Without this delay, CA may provision a new node at 7:05pm, realise traffic dropped slightly at 7:08pm, and immediately remove the node at 7:08pm — only to provision it again at 7:10pm when the next traffic wave arrives. This node churn wastes money and causes unnecessary pod disruption. Set `scale-down-delay-after-add` to at least 10 minutes.

> 💡 **Tip:** Use multiple instance types in your node group rather than a single type. Configure `--balance-similar-node-groups` in CA. If AWS runs out of `t3.large` in `ap-south-1a` during a traffic spike, CA can fall back to `t3.xlarge` or `m5.large` and provision in `ap-south-1b`. Single instance type node groups get stuck when AWS has limited capacity for that specific type in your availability zone — which happens regularly with popular instance types during regional demand spikes.
===
---
term: ClusterIP
slug: clusterip
cluster: kubernetes
---
The default Kubernetes Service type that assigns a stable virtual IP address accessible only within the cluster, enabling internal pod-to-pod communication through a consistent endpoint that remains fixed regardless of underlying pod IP changes.

+++
## ClusterIP — The Internal Backbone of Kubernetes Service Discovery

### What is ClusterIP in Simple Terms?

Pods are temporary — they get new IP addresses every time they restart. ClusterIP gives your service a **permanent internal address** that never changes. Other pods always connect to this stable ClusterIP and Kubernetes handles routing to the actual pods behind it.

### Service Types Comparison

```text
+---------------+--------------------------------------------------+
| Type          | Accessibility                                    |
+---------------+--------------------------------------------------+
| ClusterIP     | Internal only — accessible only inside cluster  |
| NodePort      | Opens a port on every node — external access     |
| LoadBalancer  | Creates a cloud load balancer — full external    |
| ExternalName  | Maps to an external DNS name                     |
+---------------+--------------------------------------------------+
```

### How ClusterIP Routes Traffic

```text
+---------------------+        +----------------------+
|   payments-api pod  |        |   ClusterIP Service  |
|   (10.244.1.20)     |        |   (10.96.45.200:4000)|
+---------------------+        +----------------------+
                                          |
              +---------------------------+---------------------------+
              |                           |                           |
              v                           v                           v
+---------------------+    +---------------------+    +---------------------+
| payments pod        |    | payments pod        |    | payments pod        |
| 10.244.1.21:4000    |    | 10.244.2.15:4000    |    | 10.244.3.8:4000     |
+---------------------+    +---------------------+    +---------------------+
```

kube-proxy manages iptables rules on every node to distribute traffic across the pods behind the ClusterIP.

### Example ClusterIP Service

```yaml
# service.yaml — internal service for the payments API
apiVersion: v1
kind: Service
metadata:
  name: payments-service
  namespace: production
spec:
  type: ClusterIP           # Default — no need to specify explicitly
  selector:
    app: payments-api       # Routes to pods with this label
  ports:
    - protocol: TCP
      port: 4000            # Port the service listens on
      targetPort: 4000      # Port the container actually runs on
```

### How to Inspect a ClusterIP Service

```bash
# Get service details including the assigned ClusterIP
kubectl get service payments-service -n production

# Output:
# NAME               TYPE        CLUSTER-IP      PORT(S)    AGE
# payments-service   ClusterIP   10.96.45.200    4000/TCP   5d

# See which pods are backing this service via endpoints
kubectl get endpoints payments-service -n production

# Full describe for troubleshooting
kubectl describe service payments-service -n production
```

### Troubleshooting ClusterIP

| Symptom | Likely Cause | Fix |
|:--- |:--- |:--- |
| Connection refused on ClusterIP | No pods match the selector | Check `kubectl get endpoints` — empty means label mismatch |
| ClusterIP unreachable from outside | Expected — it is internal only | Use `kubectl port-forward` for local debugging |
| Intermittent failures | Some pods are unhealthy | Check pod readiness probes |
| DNS name not resolving | CoreDNS issue | Run `kubectl exec -it <pod> -- nslookup payments-service.production` |

```bash
# Debug ClusterIP connectivity from inside a pod
kubectl exec -it debug-pod -n production -- curl http://payments-service.production:4000/health

# Temporarily expose ClusterIP to local machine for debugging
kubectl port-forward service/payments-service 4000:4000 -n production
```

> 📌 **Remember:** ClusterIP addresses are virtual — they exist only in iptables rules managed by kube-proxy. You cannot ping a ClusterIP directly from outside the cluster.

> 💡 **Tip:** Use `kubectl port-forward service/payments-service 4000:4000 -n production` to temporarily expose a ClusterIP service to your local machine for debugging without changing the service type.

> 🔴 **Common Mistake:** Changing the `port` value in a service spec without updating all internal consumers. Every other service or pod that calls `payments-service:4000` will break immediately. Always treat ClusterIP port values as a contract between services in production at Razorpay or PhonePe scale.
===
---
term: CNI
slug: cni
cluster: kubernetes
---
Container Network Interface - a specification and set of plugins that configure network interfaces inside Linux containers, enabling pod-to-pod communication across all nodes in a Kubernetes cluster. Popular implementations include Calico, Cilium, and Flannel. Without a CNI plugin installed, no pods can communicate and all will remain stuck in Pending.

+++
## CNI — The Networking Foundation of Every Kubernetes Cluster

### What is CNI in Simple Terms?

When Kubernetes creates a pod, it needs to give that pod a unique IP address and connect it to the cluster network so it can talk to every other pod — even on different nodes. CNI is the standard that defines **how** that networking is set up. Kubernetes itself has no built-in networking — it delegates 100% of pod networking to whichever CNI plugin you install.

Popular CNI plugins used in Indian production clusters:

| Plugin | Used By | Key Strength |
|:--- |:--- |:--- |
| Calico | Zerodha, banking platforms | Network policy enforcement, BGP routing |
| Cilium | High-traffic APIs, Hotstar-scale | eBPF-based, no iptables, best performance |
| Flannel | Dev/test clusters | Simple overlay, easy to set up |
| Weave | Legacy clusters | Simple mesh networking |

### How CNI Works — Pod Creation Flow

```text
+--------------------------------------------------+
| Pod scheduled on mumbai-prod-node-1              | <- Step 1: Scheduler assigns node
+--------------------------------------------------+
                        |
                        v
+--------------------------------------------------+
| Kubelet creates a network namespace for the pod  | <- Step 2: Isolated network env
+--------------------------------------------------+
                        |
                        v
+--------------------------------------------------+
| Kubelet calls CNI plugin binary (/opt/cni/bin/)  | <- Step 3: CNI takes over
+--------------------------------------------------+
                        |
                        v
+--------------------------------------------------+
| CNI assigns pod IP 10.244.1.15 via IPAM          | <- Step 4: Unique IP allocated
+--------------------------------------------------+
                        |
                        v
+--------------------------------------------------+
| CNI creates veth pair:                           | <- Step 5: Virtual cable created
|   eth0 (inside pod ns) <-> veth0abc (cni0)       |
+--------------------------------------------------+
                        |
                        v
+--------------------------------------------------+
| Routing rules added for 10.244.1.15              | <- Step 6: All nodes can reach pod
+--------------------------------------------------+
                        |
                        v
+--------------------------------------------------+
| Pod can now communicate with every pod           | <- Step 7: Networking ready
+--------------------------------------------------+
```

### What is a veth Pair?

A veth (virtual ethernet) pair is like a virtual network cable with two ends. CNI uses it to connect the isolated pod network namespace to the node's main network:

```text
+------------------------------+          +------------------------------+
|            Pod               |          |            Node              |
|                              |          |                              |
|  eth0 (10.244.1.15)          | <------> |  veth0abc  ->  cni0 bridge   |
|  (inside pod namespace)      |          |  (node network namespace)    |
+------------------------------+          +------------------------------+
```

Traffic leaving the pod goes through eth0 -> veth pair -> node bridge -> routed to destination.

### CNI Plugin Comparison — Choosing for Production

| Feature | Calico | Cilium | Flannel |
|:--- |:--- |:--- |:--- |
| Network Policies | Full support | Full support | Not supported |
| Performance | Good | Excellent (eBPF) | Moderate |
| Observability | Basic | Deep (Hubble UI) | None |
| Encryption | WireGuard | WireGuard/IPSec | None |
| Complexity | Medium | High | Low |
| Best for | Policy-heavy prod | High-throughput prod | Dev/test |

### How to Check Which CNI is Running

```bash
# List CNI config files on any worker node
ls /etc/cni/net.d/

# Common output examples:
# 10-calico.conflist       (Calico CNI)
# 10-flannel.conflist      (Flannel CNI)
# 05-cilium.conf           (Cilium CNI)

# View the full CNI config
cat /etc/cni/net.d/10-calico.conflist

# Check CNI plugin binaries installed
ls /opt/cni/bin/
```

### Installing Cilium CNI (Recommended for Production)

```bash
# Install Cilium CLI
curl -L --remote-name-all https://github.com/cilium/cilium-cli/releases/latest/download/cilium-linux-amd64.tar.gz
tar xzvf cilium-linux-amd64.tar.gz
sudo mv cilium /usr/local/bin

# Pin to a tested version in production — never use @latest on live clusters
cilium install --version 1.15.0

# Verify all Cilium pods are running
cilium status --wait

# Run connectivity test
cilium connectivity test
```

### Troubleshooting CNI Issues

| Symptom | Likely Cause | Fix |
|:--- |:--- |:--- |
| Pod stuck in `ContainerCreating` | CNI config missing or broken | Check `/etc/cni/net.d/` on the node |
| All pods `Pending` after fresh cluster | CNI plugin never installed | Install Calico, Cilium, or Flannel |
| `networkPlugin cni failed to set up pod` | CNI binary missing | Check `/opt/cni/bin/` |
| Pods can't reach each other cross-node | Pod CIDR routing broken | Verify `kubectl get nodes -o jsonpath='{.items[*].spec.podCIDR}'` |

```bash
# Describe pod to read CNI error detail
kubectl describe pod <pod-name> -n production

# Check CNI plugin logs (Calico example)
kubectl logs -n kube-system -l k8s-app=calico-node --tail=50

# Confirm pod CIDRs are assigned per node
kubectl get nodes -o jsonpath='{.items[*].spec.podCIDR}'

# SSH into node and confirm CNI config exists
ssh rahul@10.0.1.50
ls /etc/cni/net.d/
```

> 💡 **Tip:** For production clusters running high-traffic workloads like Zerodha's trading engine or Hotstar's streaming nodes, use Cilium — it replaces iptables with eBPF for significantly better throughput and built-in observability via the Hubble UI.

> 📌 **Remember:** Kubernetes does NOT include any CNI plugin by default. On a bare kubeadm cluster, every pod will stay in `Pending` indefinitely until you install one. This is the single most common reason a fresh cluster appears broken.

> ⚠️ **Security:** CNI plugins like Calico and Cilium support Kubernetes NetworkPolicy objects that restrict pod-to-pod traffic. Without a NetworkPolicy-capable CNI, any pod in your cluster can freely reach any other pod — a serious risk in multi-tenant environments at Razorpay or PhonePe.

> 🔴 **Common Mistake:** Switching CNI plugins on a live cluster without draining all nodes first. Migrating from Flannel to Cilium mid-flight will break all existing pod networking and cause a full cluster outage. Always plan CNI migrations during a maintenance window.
===
---
term: ConfigMap
slug: configmap
cluster: kubernetes
---
A Kubernetes object that stores non-sensitive configuration data as key-value pairs, allowing application configuration to be completely decoupled from container images and injected into pods as environment variables or mounted files at runtime.

+++
## ConfigMap — Decoupling Config from Container Images

### What is a ConfigMap in Simple Terms?

Without ConfigMaps, every environment change (dev, staging, production) requires building a new Docker image. A ConfigMap lets you **store config outside the image** and inject it at runtime. Change the config, restart the pod — no new image needed.

### How ConfigMap Fits Into a Deployment

```text
+-----------------------------+
| Docker Image                | <- baked once, never changes per env
+-----------------------------+
            |
            v
+-----------------------------+
| ConfigMap                   | <- env-specific values injected here
| APP_ENV=production          |
| LOG_LEVEL=info              |
| REDIS_HOST=10.0.1.50        |
+-----------------------------+
            |
            v
+-----------------------------+
| Running Pod                 | <- sees config as env vars or files
+-----------------------------+
```

### Creating a ConfigMap

```bash
# Create from literal values
kubectl create configmap app-config \
  --from-literal=APP_ENV=production \
  --from-literal=LOG_LEVEL=info \
  --from-literal=REDIS_HOST=10.0.1.50 \
  -n production

# Create from a config file on disk
kubectl create configmap nginx-config \
  --from-file=nginx.conf \
  -n production

# View what was created
kubectl get configmap app-config -n production -o yaml
```

### Using ConfigMap as Environment Variables

```yaml
# deployment.yaml — inject ConfigMap values as env vars
spec:
  containers:
    - name: api-server
      image: registry.razorpay.in/api-server:v2.4.1
      envFrom:
        - configMapRef:
            name: app-config    # Injects ALL keys as env vars at once
      env:
        - name: DB_HOST         # Inject a single key selectively
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: REDIS_HOST
```

### Using ConfigMap as a Mounted File

```yaml
# Mount nginx.conf from ConfigMap into the container filesystem
spec:
  volumes:
    - name: nginx-config-vol
      configMap:
        name: nginx-config      # ConfigMap name to mount
  containers:
    - name: nginx
      image: nginx:1.25
      volumeMounts:
        - name: nginx-config-vol
          mountPath: /etc/nginx/nginx.conf
          subPath: nginx.conf   # Mount only this key as a single file
```

### Inspecting and Updating ConfigMaps

```bash
# List all ConfigMaps in a namespace
kubectl get configmaps -n production

# View contents of a specific ConfigMap
kubectl describe configmap app-config -n production

# Edit a ConfigMap in place
kubectl edit configmap app-config -n production

# Delete and recreate (common in CI/CD pipelines)
kubectl delete configmap app-config -n production
kubectl create configmap app-config --from-file=config/ -n production

# Force a rolling restart after ConfigMap update
kubectl rollout restart deployment/api-server -n production
```

### Troubleshooting ConfigMap Issues

| Symptom | Likely Cause | Fix |
|:--- |:--- |:--- |
| Env var missing in pod | Wrong key name in `configMapKeyRef` | `kubectl describe configmap` to verify exact key names |
| Old config still in pod | ConfigMap updated but pod not restarted | `kubectl rollout restart deployment/<name>` |
| Mounted file not updating | Volume mount caches aggressively | Restart pod or use Reloader controller |
| ConfigMap not found | Wrong namespace | Confirm ConfigMap and pod are in same namespace |

```bash
# Verify env vars are correctly injected inside a running pod
kubectl exec -it <pod-name> -n production -- env | grep APP_ENV

# Check what keys exist in a ConfigMap before referencing them
kubectl get configmap app-config -n production -o jsonpath='{.data}' | jq
```

> ⚠️ **Security:** Never store passwords, API keys, or tokens in a ConfigMap. ConfigMaps are stored as plain text in etcd and visible to anyone with cluster read access. Use Kubernetes Secrets or an external vault like HashiCorp Vault for sensitive values.

> 📌 **Remember:** Updating a ConfigMap does NOT automatically restart pods. Running pods continue using the old values in memory. You must either restart the deployment manually with `kubectl rollout restart` or use a controller like Reloader to watch ConfigMap changes and trigger rolling restarts automatically.

> 💡 **Tip:** In Razorpay or Hotstar-scale clusters with dozens of services, manage ConfigMaps through Helm `values.yaml` files instead of manually with `kubectl create`. This keeps config versioned in Git and makes environment promotion (staging -> production) a controlled, auditable process.

> 🔴 **Common Mistake:** Using `envFrom` to inject all ConfigMap keys globally, then not knowing which keys are available inside the pod. This causes hard-to-debug missing variable errors. Prefer explicit `env.valueFrom.configMapKeyRef` entries for critical config values — it makes dependencies visible in the deployment spec.
===
---
term: Control Plane
slug: control-plane-mesh
cluster: kubernetes
---
The central management component of a service mesh that distributes configuration to all sidecar proxies. In Istio, the control plane is called istiod. It manages certificate issuance, routing rule distribution, and service discovery - but never handles actual service traffic.

+++
### What is the Control Plane

A service mesh has two distinct parts. The control plane is the brain. The data plane is the muscle.

    Control Plane (istiod in Istio):
      - Watches Kubernetes for Service, Endpoint, and mesh resource changes
      - Calculates routing configuration for each sidecar
      - Pushes configuration to sidecars via xDS protocol
      - Issues and rotates mTLS certificates (built-in CA)
      - NEVER sees or handles actual service traffic

    Data Plane (all Envoy sidecars):
      - Handles actual inbound and outbound traffic for each pod
      - Enforces mTLS, applies routing rules, collects metrics
      - Receives configuration from control plane
      - DOES handle actual service traffic

    The control plane pushes config.
    The data plane executes it.

### istiod - Istio's Control Plane

In older versions of Istio, the control plane was split into multiple components (Pilot, Citadel, Galley). Modern Istio consolidates all of this into a single process: `istiod`.

```bash
## Check the control plane is running
kubectl get pods -n istio-system

## Expected:
## istiod-abc123    1/1    Running   0
```

istiod handles three responsibilities:

    1. Traffic management:
       Watches VirtualService and DestinationRule resources
       Translates them into Envoy xDS configuration
       Pushes to all affected sidecars

    2. Security (Citadel role):
       Runs as a Certificate Authority (CA)
       Issues SVID certificates to pods based on Service Account
       Rotates certificates every 24 hours automatically

    3. Configuration validation (Galley role):
       Validates Istio resource correctness
       Rejects misconfigured VirtualServices before they are applied

### Control Plane Resilience

The control plane is critical for configuration distribution but NOT for data plane availability. If istiod goes down:

    Existing sidecars continue working with their last configuration
    New routing rules cannot be pushed
    Certificate rotation stops (certificates eventually expire after 24h)
    New pods cannot join the mesh (no certificates issued)

This means a brief istiod outage does not immediately break your services - but it must be restored before certificates expire.

### Sidecar-Control Plane Communication

```bash
## Check sync status between all sidecars and the control plane
istioctl proxy-status

## Output shows per-pod sync state:
## SYNCED  = sidecar has the latest config
## STALE   = sidecar has outdated config (network issue or lag)
## NOT SENT = control plane has not sent config to this sidecar yet
```

> 📌 **Remember:** The control plane never sees your actual service traffic. It only pushes configuration. All request handling, mTLS termination, metric collection, and routing decisions happen in the data plane sidecars. If the control plane goes down, existing traffic continues flowing normally.

> 💡 **Tip:** Run the control plane with at least 2 replicas in production. A single istiod pod is a single point of failure for configuration distribution and certificate rotation. `kubectl scale deployment istiod -n istio-system --replicas=2`
===
---
term: CoreDNS
slug: coredns
cluster: kubernetes
---
The default DNS server in Kubernetes that runs as a Deployment inside the cluster, resolving service names to ClusterIP addresses and enabling pods to discover and communicate with each other using human-readable DNS names instead of raw IP addresses.

+++
## CoreDNS - The Phone Book of Your Kubernetes Cluster

### What is CoreDNS in Simple Terms?

Without CoreDNS, your pods would need to hardcode IP addresses to talk to each other — and pod IPs change every time a pod restarts. CoreDNS is the **phone book of your cluster**: you call `orders-service` and CoreDNS looks up its current IP and routes you there automatically.

### How DNS Resolution Works Step by Step

```text
+--------------------------------------------------+
| Pod calls: orders-service.production.svc.cluster.local | <- Step 1: DNS query
+--------------------------------------------------+
                        |
                        v
+--------------------------------------------------+
| Pod's /etc/resolv.conf points to CoreDNS         | <- Step 2: Resolver config
| nameserver 10.96.0.10 (CoreDNS ClusterIP)        |
+--------------------------------------------------+
                        |
                        v
+--------------------------------------------------+
| CoreDNS receives query, looks up Service in etcd | <- Step 3: Lookup
+--------------------------------------------------+
                        |
                        v
+--------------------------------------------------+
| CoreDNS returns ClusterIP: 10.96.45.200          | <- Step 4: Response
+--------------------------------------------------+
                        |
                        v
+--------------------------------------------------+
| kube-proxy routes traffic to a healthy pod       | <- Step 5: Delivery
+--------------------------------------------------+
```

### Kubernetes DNS Name Format

```bash
# Full DNS name format for any Service
<service-name>.<namespace>.svc.cluster.local

# Production examples
payments-service.production.svc.cluster.local
redis.cache.svc.cluster.local
postgres-0.postgres.production.svc.cluster.local   # StatefulSet pod DNS

# Short names also work within the same namespace
# From inside the production namespace:
curl http://payments-service:4000/health            # works
curl http://payments-service.production:4000/health # works
curl http://payments-service.production.svc.cluster.local:4000/health # always works
```

### CoreDNS Architecture Inside the Cluster

```text
+-------------------------------+          +-------------------------------+
|          kube-system ns       |          |       production ns           |
|                               |          |                               |
|  coredns pod 1 (10.244.0.5)   |          |  payments-api pod             |
|  coredns pod 2 (10.244.0.6)   | <------> |  /etc/resolv.conf:            |
|                               |          |  nameserver 10.96.0.10        |
|  CoreDNS Service              |          |  search production.svc...     |
|  ClusterIP: 10.96.0.10        |          |                               |
+-------------------------------+          +-------------------------------+
```

CoreDNS runs as 2 replicas by default for HA. All pods in the cluster are configured at creation time to point to the CoreDNS ClusterIP for DNS resolution.

### CoreDNS Configuration (Corefile)

```bash
# View the active CoreDNS config
kubectl get configmap coredns -n kube-system -o yaml
```

```yaml
# Default Corefile inside the ConfigMap
apiVersion: v1
kind: ConfigMap
metadata:
  name: coredns
  namespace: kube-system
data:
  Corefile: |
    .:53 {
        errors
        health {
           lameduck 5s
        }
        ready
        kubernetes cluster.local in-addr.arpa ip6.arpa {
           pods insecure
           fallthrough in-addr.arpa ip6.arpa
           ttl 30
        }
        prometheus :9153            # Metrics endpoint for Grafana/Prometheus
        forward . /etc/resolv.conf  # Forwards external DNS queries upstream
        cache 30
        loop
        reload
        loadbalance
    }
```

### Debugging CoreDNS Issues

```bash
# Check CoreDNS pods are running and healthy
kubectl get pods -n kube-system -l k8s-app=kube-dns

# Check CoreDNS logs for query failures or errors
kubectl logs -n kube-system -l k8s-app=kube-dns --tail=50

# Run a debug pod with full DNS tools
kubectl run dns-debug --image=busybox:1.35 -it --rm -n production -- sh

# Inside the debug pod — test resolution
nslookup payments-service.production.svc.cluster.local
nslookup kubernetes.default.svc.cluster.local

# Test cross-namespace resolution
nslookup redis.cache.svc.cluster.local

# Check what DNS config a pod received
kubectl exec -it <pod-name> -n production -- cat /etc/resolv.conf
```

### Troubleshooting CoreDNS Issues

| Symptom | Likely Cause | Fix |
|:--- |:--- |:--- |
| `nslookup` times out inside pod | CoreDNS pods not running | `kubectl get pods -n kube-system` — check coredns pods |
| Short name works, FQDN fails | Search domain misconfigured | Check `/etc/resolv.conf` inside the pod |
| Cross-namespace call fails | Using short name instead of FQDN | Use `service.namespace.svc.cluster.local` |
| DNS works for some pods, not others | CoreDNS overloaded | Scale CoreDNS replicas up |
| External DNS not resolving | Upstream forwarder misconfigured | Check `forward` directive in Corefile |

```bash
# Scale CoreDNS for high-traffic clusters (Hotstar/Swiggy scale)
kubectl scale deployment coredns --replicas=4 -n kube-system

# Restart CoreDNS if config was updated
kubectl rollout restart deployment/coredns -n kube-system

# Watch CoreDNS pod status during restart
kubectl rollout status deployment/coredns -n kube-system
```

> 🔴 **Common Mistake:** Using short service names for cross-namespace calls. `orders-service` resolves correctly only from within the same namespace. From a different namespace, it silently fails or hits the wrong service. Always use the full FQDN `orders-service.production.svc.cluster.local` for cross-namespace communication — especially critical in Swiggy or Razorpay-scale microservice environments with 50+ namespaces.

> 💡 **Tip:** If pods cannot resolve DNS, check CoreDNS logs first with `kubectl logs -n kube-system -l k8s-app=kube-dns`. DNS failures are one of the most common root causes of mysterious service connectivity issues in Kubernetes — they look like network errors but are actually name resolution failures.

> 📌 **Remember:** CoreDNS is itself a Kubernetes Service with a ClusterIP (default `10.96.0.10`). Every pod's `/etc/resolv.conf` is automatically configured by kubelet to point to this address at creation time. If CoreDNS goes down, the entire cluster's service discovery breaks — treat it as a critical infrastructure component, not just another deployment.

> ⚠️ **Security:** CoreDNS can be configured to block internal DNS queries to prevent pods from discovering services they shouldn't. In multi-tenant clusters at PhonePe or CRED, use CoreDNS policy plugins combined with NetworkPolicy to restrict which namespaces can resolve which service names.
===
---
term: CrashLoopBackOff
slug: crashloopbackoff
cluster: kubernetes
---
A Kubernetes pod status indicating the container repeatedly crashes immediately after starting and the kubelet applies exponential backoff delays before each restart attempt, beginning at 10 seconds and capping at 5 minutes. It signals that something inside the container is fundamentally broken - not a transient network issue.

+++
## CrashLoopBackOff - Why Your Pod Keeps Dying

### What Does CrashLoopBackOff Mean in Simple Terms?

Your container starts, crashes, Kubernetes restarts it, it crashes again. After a few attempts Kubernetes says: "I will keep trying but I will wait longer each time so I don't waste resources." That waiting period is the backoff. The pod is not stuck — it is actively retrying on a growing timer.

### Backoff Timer Progression

```text
+-----------------------------+
| Restart 1  ->  wait 10s     |
+-----------------------------+
            |
            v
+-----------------------------+
| Restart 2  ->  wait 20s     |
+-----------------------------+
            |
            v
+-----------------------------+
| Restart 3  ->  wait 40s     |
+-----------------------------+
            |
            v
+-----------------------------+
| Restart 4  ->  wait 80s     |
+-----------------------------+
            |
            v
+-----------------------------+
| Restart 5+ ->  wait 300s    | <- permanently capped at 5 minutes
+-----------------------------+
```

### How to Diagnose CrashLoopBackOff

```bash
# Step 1 — Get logs from the PREVIOUS crashed container
# The current container may have no logs yet — always use --previous
kubectl logs api-server-7d9f8b-xkp2q -n production --previous

# Step 2 — Check the exact exit code of the last crash
kubectl get pod api-server-7d9f8b-xkp2q -n production \
  -o jsonpath='{.status.containerStatuses[0].lastState.terminated.exitCode}'

# Step 3 — Read the full event history for the pod
kubectl describe pod api-server-7d9f8b-xkp2q -n production

# Step 4 — Watch restart count climb in real time
kubectl get pod api-server-7d9f8b-xkp2q -n production -w
```

### Exit Code Reference

| Exit Code | Meaning | Typical Fix |
|:--- |:--- |:--- |
| `1` | Application error — exception or panic on startup | Check logs for stack trace, missing config |
| `2` | Shell or script error in ENTRYPOINT | Check Dockerfile ENTRYPOINT syntax |
| `137` | OOMKilled — memory limit exceeded | Increase `resources.limits.memory` |
| `139` | Segmentation fault | Application bug — check core dump |
| `255` | Entrypoint binary not found or permission denied | Verify binary path and file permissions in image |

### Most Common Causes and Fixes

**1. Missing environment variable — app panics on startup**

```yaml
# deployment.yaml — ensure all required env vars are provided
spec:
  containers:
    - name: api-server
      image: registry.razorpay.in/api-server:v2.4.1
      env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: connection-string   # Crashes if this Secret or key doesn't exist
        - name: REDIS_HOST
          value: "10.0.1.50"
```

**2. Liveness probe too aggressive — kills a slow-starting pod**

```yaml
# Increase initialDelaySeconds for apps that take time to boot
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 30    # Give the app 30s to start before first check
  periodSeconds: 10
  failureThreshold: 3
```

**3. OOMKilled — container hitting memory limit**

```bash
# Confirm OOMKill from exit code
kubectl get pod <pod> -n production \
  -o jsonpath='{.status.containerStatuses[0].lastState.terminated.reason}'
# Output: OOMKilled

# Fix: increase memory limit in deployment spec
resources:
  requests:
    memory: "256Mi"
  limits:
    memory: "512Mi"     # Raise this if app legitimately needs more
```

**4. Image entrypoint does not exist**

```bash
# Run the image locally to confirm the binary is present
docker run --rm registry.razorpay.in/api-server:v2.4.1 ls /app/

# Override entrypoint to debug inside the container
kubectl run debug-shell \
  --image=registry.razorpay.in/api-server:v2.4.1 \
  --command -- sleep 3600 -n production
kubectl exec -it debug-shell -n production -- sh
```

### Quick Troubleshooting Checklist

| Check | Command |
|:--- |:--- |
| Get crash logs | `kubectl logs <pod> -n production --previous` |
| Read exit code | `kubectl get pod <pod> -o jsonpath='..lastState.terminated.exitCode'` |
| Check events | `kubectl describe pod <pod> -n production` |
| Verify Secrets exist | `kubectl get secret db-credentials -n production` |
| Check resource limits | `kubectl describe pod <pod> | grep -A4 Limits` |

> 💡 **Tip:** Always use `--previous` when pulling logs for a CrashLoopBackOff pod. The current container restarts so fast it often has zero log output. The logs you need are always in the previous container's run.

> 🔴 **Common Mistake:** Running `kubectl logs` without `--previous`, seeing no output, and assuming there are no logs. This causes engineers at Swiggy and Razorpay to waste 30 minutes debugging the wrong thing. The crash logs are always there — in the previous container instance.

> 📌 **Remember:** CrashLoopBackOff is a symptom, not a root cause. Exit code `137` points to memory, exit code `1` points to application errors, exit code `255` points to a broken image. Always read the exit code first — it tells you exactly which direction to debug.

> ⚠️ **Security:** If a pod enters CrashLoopBackOff due to a missing Secret, Kubernetes will log the SecretKeyRef failure in pod events visible to anyone with `kubectl describe` access. Avoid storing sensitive key names as environment variable names that reveal internal infrastructure topology in production namespaces.
===
---
term: DaemonSet
slug: kubernetes-daemonset
cluster: kubernetes
---
A Kubernetes controller that ensures exactly one copy of a pod runs on every node in the cluster (or a filtered subset). When new nodes join, the DaemonSet automatically schedules a pod on them. When nodes leave, those pods are garbage collected. Used for infrastructure agents that must run everywhere — log collectors, monitoring exporters, network plugins, and security scanners.

+++
## DaemonSet — One Agent Per Node, Always

### What is a DaemonSet in Simple Terms?

A DaemonSet is a standing order to the scheduler: "This pod must always run on every node — one copy per node, no more, no less." Not one total replica. One per node. When a new node joins the cluster, the DaemonSet pod is automatically placed on it. When a node is removed, the pod is cleaned up automatically.

### DaemonSet vs Deployment — The Key Difference

```text
+------------------------------------------+     +------------------------------------------+
|             Deployment                   |     |              DaemonSet                   |
|                                          |     |                                          |
|  You control replica count               |     |  Cluster controls replica count          |
|  replicas: 3 (on any 3 nodes)            |     |  1 pod per node (on ALL nodes)           |
|                                          |     |                                          |
|  Use for: application workloads          |     |  Use for: infrastructure agents          |
+------------------------------------------+     +------------------------------------------+
```

### One Pod Per Node — How It Looks

```text
+---------------+  +---------------+  +---------------+  +---------------+
|  mumbai-node-1|  |  mumbai-node-2|  |  mumbai-node-3|  |  mumbai-node-4|
|               |  |               |  |               |  |               |
|  [fluentd-0]  |  |  [fluentd-1]  |  |  [fluentd-2]  |  |  [fluentd-3]  |
+---------------+  +---------------+  +---------------+  +---------------+
        ^                                                          ^
        |                                                          |
        New node added to cluster -----> DaemonSet auto-schedules pod here
```

### When to Use a DaemonSet

**Use DaemonSet for infrastructure agents:**

* **Log collection** — Fluentd, Filebeat, Promtail (must read log files from every node's disk)
* **Metrics scraping** — Node Exporter (must collect CPU/memory/disk from every node)
* **Network plugins** — Calico, Cilium CNI agents (must configure networking on every node)
* **Security agents** — Falco, CrowdStrike (must inspect every node's syscalls and processes)
* **Storage drivers** — CSI node drivers that attach and mount volumes

**Do NOT use DaemonSet for:**

* Application workloads (use Deployment)
* Batch processing (use Jobs or CronJobs)
* Anything where you want explicit control over replica count

### A Real DaemonSet — Node Exporter for Prometheus

```yaml
# node-exporter-daemonset.yaml
# Runs Prometheus Node Exporter on every node in mumbai-prod-cluster
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-exporter
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: node-exporter
  template:
    metadata:
      labels:
        app: node-exporter
    spec:
      hostNetwork: true              # Uses the node's network namespace directly
      hostPID: true                  # Sees all processes on the node (required for metrics)
      tolerations:
        - operator: Exists           # Tolerate ALL taints — run on control-plane nodes too
          effect: NoSchedule
      containers:
        - name: node-exporter
          image: prom/node-exporter:v1.7.0
          ports:
            - containerPort: 9100
              hostPort: 9100         # Binds directly to the node's port 9100
          args:
            - '--path.procfs=/host/proc'
            - '--path.sysfs=/host/sys'
          volumeMounts:
            - name: proc
              mountPath: /host/proc
              readOnly: true
            - name: sys
              mountPath: /host/sys
              readOnly: true
      volumes:
        - name: proc
          hostPath:
            path: /proc              # Mounts the node's /proc filesystem
        - name: sys
          hostPath:
            path: /sys               # Mounts the node's /sys filesystem
```

### Targeting Specific Nodes — Not Always Every Node

You do not always want a DaemonSet on every node. A GPU monitoring agent should only run on GPU nodes:

```yaml
# nodeSelector — simple label match
spec:
  template:
    spec:
      nodeSelector:
        accelerator: nvidia-gpu      # Only schedule on nodes labelled as GPU nodes
```

For more complex targeting, use nodeAffinity:

```yaml
# nodeAffinity — skip control-plane, run only on worker nodes
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
        - matchExpressions:
            - key: node-role
              operator: In
              values:
                - worker             # Excludes control-plane nodes explicitly
```

### Tolerations — Getting onto Tainted Nodes

Control-plane nodes carry a default taint: `node-role.kubernetes.io/control-plane:NoSchedule`. Without a matching toleration, your DaemonSet will skip them. The `operator: Exists` toleration bypasses ALL taints — use it for critical agents that must run everywhere like Falco or CNI plugins.

```yaml
tolerations:
  - key: node-role.kubernetes.io/control-plane
    operator: Exists
    effect: NoSchedule              # Specific — only bypass this one taint
```

### Key DaemonSet Commands

| Task | Command |
|:--- |:--- |
| List DaemonSet status | `kubectl get ds -n monitoring` |
| See which nodes have the pod | `kubectl get pods -o wide -n monitoring` |
| Check rollout status | `kubectl rollout status ds/node-exporter -n monitoring` |
| Force restart all pods | `kubectl rollout restart ds/node-exporter -n monitoring` |
| Describe DaemonSet events | `kubectl describe ds/node-exporter -n monitoring` |
| Check pod count vs node count | `kubectl get ds node-exporter -n monitoring` |

```bash
# Verify a DaemonSet pod is running on every node
kubectl get pods -n monitoring -l app=node-exporter -o wide

# Output should show one pod per node:
# NAME                  READY   NODE
# node-exporter-4xk2p   1/1     mumbai-node-1
# node-exporter-7hq9r   1/1     mumbai-node-2
# node-exporter-m2pzn   1/1     mumbai-node-3
```

> ⚠️ **Security:** Setting `hostNetwork: true` and `hostPID: true` gives the container full visibility into the host's network stack and every process running on the node. Only use these flags for trusted infrastructure agents like Node Exporter or Falco — never for application workloads. In Hotstar or PhonePe production clusters, DaemonSet pods with host access should be reviewed as part of every security audit.

> 📌 **Remember:** DaemonSet pod count equals node count. If your cluster has 12 nodes and your DaemonSet shows 10 pods, two nodes have issues — either they are tainted without a matching toleration, or the pods are failing on those nodes. Use `kubectl get pods -o wide` to identify which nodes are missing coverage.

> 🔴 **Common Mistake:** Using a Deployment with `replicas` matching your node count as a substitute for a DaemonSet. If a node is added later, the Deployment will not automatically place a pod on it — you are back to manual scaling. Always use a DaemonSet for anything that must run on every node.

> 💡 **Tip:** In Zerodha or Swiggy-scale clusters, DaemonSets for log collection (Fluentd/Promtail) are often the highest-volume pods in the cluster. Set proper `resources.requests` and `resources.limits` on them — an unthrottled Fluentd pod can consume enough CPU to starve application pods on the same node during log bursts.
===
---
term: Data Plane
slug: data-plane-mesh
cluster: kubernetes
---
All the sidecar proxy instances running alongside application pods in a service mesh. The data plane handles actual service traffic - applying mTLS, routing rules, retries, and metrics collection on every request.

+++
### What is the Data Plane

In a service mesh, the data plane is all the sidecar proxies running alongside your pods. If you have 50 pods in your cluster, you have 50 sidecar proxies - this collection of proxies is the data plane.

    Data Plane = all sidecars running in the cluster
    (Envoy instances in Istio, Rust proxy instances in Linkerd)

    Every single request that flows between services passes through the data plane.
    No request bypasses the sidecar proxies.

### Data Plane vs Control Plane

The most important distinction in service mesh architecture:

    Control Plane (istiod):
      PUSHES configuration to sidecars
      NEVER handles service traffic
      If it goes down → config cannot update, but traffic continues

    Data Plane (all sidecars):
      HANDLES actual service traffic
      ENFORCES the configuration it received from control plane
      If one sidecar goes down → only that pod is affected

    Think of it like this:
    Control plane = air traffic controller (gives instructions, never flies)
    Data plane = the aircraft (actually moves the traffic)

### What the Data Plane Does on Every Request

For every inbound request to a pod:

    1. Sidecar intercepts the incoming connection (via iptables)
    2. Validates the mTLS client certificate from the caller's sidecar
    3. Decrypts the encrypted connection
    4. Applies any inbound authorization policy
    5. Delivers plain HTTP to the application
    6. Records: start time, source service, destination, request metadata

For every outbound request from a pod:

    1. Sidecar intercepts the outgoing connection
    2. Looks up the routing rules from the control plane config
    3. Applies traffic splitting weights if a VirtualService matches
    4. Initiates mTLS with the target service's sidecar
    5. Records: response code, response time, bytes transferred

### Data Plane Resource Consumption

Each sidecar proxy consumes real resources on every node:

    Envoy (Istio):  ~50-100 MB memory, ~0.1-0.5 vCPU per sidecar
    Linkerd proxy:  ~10-20 MB memory, ~0.05 vCPU per sidecar

    100 pods with Istio: 5-10 GB additional memory cluster-wide
    100 pods with Linkerd: ~1-2 GB additional memory cluster-wide

This is why resource budgeting is critical before installing a service mesh.

### Checking Data Plane Health

```bash
## See all sidecar proxies and their sync status with control plane
istioctl proxy-status

## Check a specific pod's proxy configuration
istioctl proxy-config cluster \
  $(kubectl get pod -l app=orders -n production \
    -o jsonpath='{.items[0].metadata.name}').production

## View a proxy's full Envoy config (advanced debugging)
istioctl proxy-config all \
  orders-pod-abc123.production -o json
```

> 📌 **Remember:** The data plane is what actually makes the service mesh work for your applications. The control plane is just the configuration distribution system. When engineers say "the mesh is handling mTLS" or "the mesh is applying circuit breaking" - that work is happening in the data plane sidecars, not in istiod.

> 💡 **Tip:** Monitor data plane resource usage per node, not just per pod. A node running 20 pods with Envoy sidecars has 20 × 100MB = 2 GB consumed just by mesh proxies. Factor this into your node sizing before installing Istio on a production cluster.
===
---
term: Deployment
slug: deployment
cluster: kubernetes
---
A Kubernetes controller that manages a set of identical pods — ensuring the desired number of replicas always runs, handling rolling updates to new versions with zero downtime, and automatically replacing crashed or deleted pods.

+++
## Deployment — The Standard Way to Run Applications in Kubernetes

### What is a Deployment in Simple Terms?

If a Pod is a single running container, a Deployment is the manager that keeps a group of identical pods healthy and up to date. You tell the Deployment: run 3 copies of my payment API. The Deployment then creates 3 pods and permanently watches over them. If one crashes, it starts a replacement immediately. If you push a new version, it replaces pods one by one without downtime.

At Zerodha, every trading microservice runs as a Deployment. When engineers push a new build, the Deployment handles the entire rollout — no manual pod management, no downtime, no human error.

```text
+------------------------------------------+
| Deployment: payment-api                  |
| desired replicas: 3                      |
+------------------------------------------+
       |            |            |
       v            v            v
+----------+  +----------+  +----------+
| Pod 1    |  | Pod 2    |  | Pod 3    |
| v3.1.0   |  | v3.1.0   |  | v3.1.0   |
| Running  |  | Running  |  | Running  |
+----------+  +----------+  +----------+

Pod 2 crashes -- Deployment auto-creates Pod 4:

+----------+  +----------+  +----------+  +----------+
| Pod 1    |  | Pod 2    |  | Pod 3    |  | Pod 4    |
| v3.1.0   |  | Terminat |  | v3.1.0   |  | v3.1.0   |
| Running  |  | -ing     |  | Running  |  | Starting |
+----------+  +----------+  +----------+  +----------+
    Deployment controller creates replacement immediately
```

### How a Deployment Works Internally

A Deployment does not manage pods directly. It creates a ReplicaSet, which then manages the actual pods. This indirection is what makes rolling updates work cleanly.

```text
+------------------------------------------+
| Deployment                               |
| (you manage this)                        |
+------------------------------------------+
                    |
                    | creates and manages
                    v
+------------------------------------------+
| ReplicaSet v3.1.0                        |
| Created automatically by Deployment      |
| Ensures 3 pods of v3.1.0 are running     |
+------------------------------------------+
         |            |            |
         v            v            v
    +--------+   +--------+   +--------+
    | Pod 1  |   | Pod 2  |   | Pod 3  |
    +--------+   +--------+   +--------+

After rolling update to v3.2.0:

+------------------------------------------+
| Deployment                               |
+------------------------------------------+
         |                    |
         v                    v
+------------------+  +------------------+
| ReplicaSet v3.1.0|  | ReplicaSet v3.2.0|
| (scaled to 0)    |  | (scaled to 3)    |
| kept for rollback|  | currently active |
+------------------+  +------------------+
                              |
                    +---------+---------+
                    v         v         v
               +-------+ +-------+ +-------+
               | Pod 1 | | Pod 2 | | Pod 3 |
               | v3.2.0| | v3.2.0| | v3.2.0|
               +-------+ +-------+ +-------+
```

### A Complete Deployment Specification

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-api
  namespace: production
  labels:
    app: payment-api
    team: payments
spec:
  # -- How many pod replicas to maintain ------------
  replicas: 3

  # -- Which pods this Deployment owns --------------
  # Must match labels in template.metadata.labels exactly
  selector:
    matchLabels:
      app: payment-api

  # -- Rolling Update Configuration -----------------
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1         # Allow 1 extra pod during update (4 pods at peak)
      maxUnavailable: 0   # Never go below 3 pods — zero downtime guaranteed

  # -- Pod Template ---------------------------------
  # Everything below here is the spec for each individual pod
  template:
    metadata:
      labels:
        app: payment-api     # MUST match selector.matchLabels above
        version: v3.1.0
    spec:
      containers:
        * name: payment-api
          image: registry.razorpay.in/payment-api:v3.1.0
          ports:
            * containerPort: 8080
              name: http

          # Environment variables
          env:
            * name: NODE_ENV
              value: "production"
            * name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: password

          # Resources — REQUIRED for HPA and scheduler to work correctly
          resources:
            requests:
              cpu: "250m"
              memory: "256Mi"
            limits:
              cpu: "1000m"
              memory: "512Mi"

          # Readiness probe — controls when pod receives traffic
          # Pod is NOT added to Service endpoints until this passes
          readinessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 10   # Wait 10s before first check
            periodSeconds: 5          # Check every 5s
            failureThreshold: 3       # Remove from Service after 3 failures

          # Liveness probe — controls when Kubernetes restarts the container
          livenessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 30   # Give the app 30s to start
            periodSeconds: 15
            failureThreshold: 3       # Restart after 3 consecutive failures

      # Graceful shutdown
      terminationGracePeriodSeconds: 30  # Give app 30s to finish in-flight requests

      # RBAC identity for this pod
      serviceAccountName: payment-processor
      automountServiceAccountToken: false  # Disable if app doesnt need K8s API
```

### The Rolling Update — How Zero Downtime Works

This is the most important thing to understand about Deployments. When you update the image tag, this sequence happens:

```text
Before update: 3 pods running v3.1.0

+----------+  +----------+  +----------+
| Pod 1    |  | Pod 2    |  | Pod 3    |
| v3.1.0   |  | v3.1.0   |  | v3.1.0   |
| Ready    |  | Ready    |  | Ready    |
+----------+  +----------+  +----------+

Step 1: maxSurge=1 creates a new pod (4 pods total)

+----------+  +----------+  +----------+  +----------+
| Pod 1    |  | Pod 2    |  | Pod 3    |  | Pod 4    |
| v3.1.0   |  | v3.1.0   |  | v3.1.0   |  | v3.2.0   |
| Ready    |  | Ready    |  | Ready    |  | Starting |
+----------+  +----------+  +----------+  +----------+
                                           (new pod)

Step 2: Pod 4 passes readinessProbe -- Pod 1 terminated

+----------+  +----------+  +----------+
| Pod 2    |  | Pod 3    |  | Pod 4    |
| v3.1.0   |  | v3.1.0   |  | v3.2.0   |
| Ready    |  | Ready    |  | Ready    |
+----------+  +----------+  +----------+

Step 3: Repeat until all pods are v3.2.0

+----------+  +----------+  +----------+
| Pod 4    |  | Pod 5    |  | Pod 6    |
| v3.2.0   |  | v3.2.0   |  | v3.2.0   |
| Ready    |  | Ready    |  | Ready    |
+----------+  +----------+  +----------+
```

At every step, `maxUnavailable: 0` ensures 3 pods are always Ready and serving traffic. Users never see downtime.

### Essential Deployment Commands

```bash
# Apply a Deployment from a YAML file
kubectl apply -f deployment.yaml -n production

# List all Deployments in a namespace
kubectl get deployments -n production
# NAME          READY   UP-TO-DATE   AVAILABLE   AGE
# payment-api   3/3     3            3           12d

# READY 3/3 = 3 pods running and passing readiness checks
# UP-TO-DATE 3 = all 3 pods are on the latest template version
# AVAILABLE 3 = 3 pods are available to serve traffic

# Watch a rolling update in progress
kubectl rollout status deployment/payment-api -n production
# Waiting for deployment "payment-api" rollout to finish: 1 of 3 updated...
# Waiting for deployment "payment-api" rollout to finish: 2 of 3 updated...
# deployment "payment-api" successfully rolled out

# Trigger a rolling update by changing the image tag
kubectl set image deployment/payment-api \
  payment-api=registry.razorpay.in/payment-api:v3.2.0 \
  -n production

# Scale replicas up or down
kubectl scale deployment payment-api --replicas=6 -n production

# Instantly rollback to the previous version
kubectl rollout undo deployment/payment-api -n production

# Rollback to a specific revision number
kubectl rollout undo deployment/payment-api \
  --to-revision=2 \
  -n production

# View rollout history
kubectl rollout history deployment/payment-api -n production
# REVISION  CHANGE-CAUSE
# 1         Initial deployment
# 2         Updated to v3.1.0
# 3         Updated to v3.2.0

# Pause a rolling update mid-way (to canary test one pod)
kubectl rollout pause deployment/payment-api -n production

# Resume a paused rollout
kubectl rollout resume deployment/payment-api -n production

# Force a restart of all pods (without changing the image)
# Useful after updating a ConfigMap or Secret
kubectl rollout restart deployment/payment-api -n production
```

### Deployment vs StatefulSet vs DaemonSet — When to Use Which

```text
+------------------------------------------+
| Deployment                               |
|                                          |
| Use for: stateless applications          |
| Pod identity: random (api-7d9f8c-xkp2q) |
| Storage: shared or none                  |
| Examples: APIs, web servers, workers     |
+------------------------------------------+

+------------------------------------------+
| StatefulSet                              |
|                                          |
| Use for: stateful applications           |
| Pod identity: stable (postgres-0)        |
| Storage: dedicated PVC per pod           |
| Examples: PostgreSQL, Kafka, Redis       |
+------------------------------------------+

+------------------------------------------+
| DaemonSet                                |
|                                          |
| Use for: one agent per node              |
| Pod identity: one per node               |
| Storage: host filesystem access          |
| Examples: Fluentd, Node Exporter, Calico |
+------------------------------------------+
```

### Checking Deployment Health — Reading the Status

```bash
# Get detailed Deployment status
kubectl describe deployment payment-api -n production

# Key sections to look at in the output:
# Replicas: 3 desired | 3 updated | 3 total | 3 available | 0 unavailable
# Conditions:
#   Available: True  (MinimumReplicasAvailable)
#   Progressing: True (NewReplicaSetAvailable)

# Check the ReplicaSets owned by this Deployment
kubectl get replicasets -n production -l app=payment-api
# NAME                      DESIRED   CURRENT   READY
# payment-api-7d9f8c        3         3         3     <- current version
# payment-api-6b8d4a        0         0         0     <- previous version (kept for rollback)

# See all pods belonging to a Deployment
kubectl get pods -n production -l app=payment-api

# Check live resource usage of all pods in a Deployment
kubectl top pods -n production -l app=payment-api
```

### Annotating Deployments for Rollout History

By default, rollout history shows blank CHANGE-CAUSE entries. Add the `--record` flag or use annotations to track what changed:

```bash
# Record the change cause when updating
kubectl set image deployment/payment-api \
  payment-api=registry.razorpay.in/payment-api:v3.2.0 \
  -n production \
  --record

# Or annotate manually before applying
kubectl annotate deployment payment-api \
  kubernetes.io/change-cause="Release v3.2.0 — added UPI retry logic" \
  -n production

# Now history shows meaningful messages
kubectl rollout history deployment/payment-api -n production
# REVISION  CHANGE-CAUSE
# 2         Release v3.1.0 — payment gateway integration
# 3         Release v3.2.0 — added UPI retry logic
```

### Deployment Troubleshooting Guide

| Problem | Symptom | How to Diagnose |
|:---|:---|:---|
| Pods not starting | READY shows 0/3 | `kubectl describe deployment` — check Events section |
| Rolling update stuck | UP-TO-DATE less than desired | `kubectl describe pod <new-pod>` — readinessProbe failing |
| Deployment not updating | Image change not applied | Check if `kubectl apply` was run — verify with `kubectl get deployment -o yaml` |
| Pods crashing after update | CrashLoopBackOff after rollout | `kubectl logs <pod> --previous` then `kubectl rollout undo` |
| Traffic going to old pods | Service routing incorrectly | Check Service selector matches Deployment pod labels exactly |

```bash
# Full diagnostic sequence for a Deployment problem

# Step 1 — Check the Deployment overview
kubectl get deployment payment-api -n production

# Step 2 — Read the detailed status and events
kubectl describe deployment payment-api -n production

# Step 3 — Look at the pods individually
kubectl get pods -n production -l app=payment-api

# Step 4 — Read logs from a failing pod
kubectl logs <pod-name> -n production --previous

# Step 5 — If the new version is bad, rollback immediately
kubectl rollout undo deployment/payment-api -n production
```

> 📌 **Remember:** `kubectl rollout undo` is your emergency button in production. If you deploy a broken version and your error rate spikes, run this command immediately. Kubernetes switches all traffic back to the previous version in under 30 seconds — faster than redeploying the old image manually.

> 💡 **Tip:** Always set `maxUnavailable: 0` in your rolling update strategy for production Deployments. This guarantees that your pod count never drops below the desired number during an update — meaning zero capacity reduction during releases. The cost is slightly slower rollouts, which is always the right tradeoff for production traffic.

> 🔴 **Common Mistake:** Not setting `readinessProbe` on your Deployment containers. Without a readiness probe, Kubernetes assumes a pod is ready the moment the container starts — even if your application takes 30 seconds to connect to the database and warm up its cache. Users hit the pod immediately and see errors. Always define a readiness probe that returns 200 only when the application is genuinely ready to serve requests.

> ⚠️ **Security:** Never use `latest` as your image tag in a Deployment. The `latest` tag makes rollbacks impossible — if you roll back to a previous revision, Kubernetes pulls `latest` again and gets the broken new image. Always use specific immutable tags like the Git commit SHA (`registry.razorpay.in/api:a3f9c2d`) or semantic version (`registry.razorpay.in/api:v3.1.0`) so every revision in your rollout history maps to a specific known build.
===
---
term: DestinationRule
slug: destinationrule-istio
cluster: kubernetes
---
An Istio custom resource that defines policies applied to traffic after routing decisions are made. It groups pods into named subsets (for use in VirtualService), and configures connection pooling, circuit breaking, and load balancing per destination.

+++
### What is a DestinationRule

A DestinationRule answers two questions:
1. Which pods belong to which version (for traffic splitting)?
2. What policies apply to connections reaching this service?

A VirtualService decides where to send traffic. A DestinationRule defines what those destinations look like and how connections to them should behave.

    VirtualService: "send 5% to subset v2"
    DestinationRule: "subset v2 means pods with label version=v2,
                      and connections to that subset have a circuit breaker
                      that trips after 5 consecutive errors"

### Defining Subsets

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: orders-service
  namespace: production
spec:
  host: orders-service
  subsets:
    - name: v1
      labels:
        version: "v1"    ## selects pods with this label
    - name: v2
      labels:
        version: "v2"    ## selects pods with this label
```

The `labels` field matches against pod labels. Pods tagged `version: v1` belong to the v1 subset. This is how Istio knows which physical pods to send traffic to when a VirtualService says "route to v1."

### Traffic Policy - Applies to All Subsets

```yaml
spec:
  host: orders-service
  trafficPolicy:           ## applies to all subsets unless overridden
    connectionPool:
      http:
        http1MaxPendingRequests: 100
        maxRequestsPerConnection: 10
    outlierDetection:
      consecutive5xxErrors: 5
      interval: 10s
      baseEjectionTime: 30s
      maxEjectionPercent: 50
  subsets:
    - name: v1
      labels:
        version: "v1"
    - name: v2
      labels:
        version: "v2"
      trafficPolicy:       ## override: v2 gets stricter circuit breaking
        outlierDetection:
          consecutive5xxErrors: 3
          baseEjectionTime: 60s
```

### Load Balancing Policy

```yaml
trafficPolicy:
  loadBalancer:
    simple: LEAST_CONN    ## ROUND_ROBIN, LEAST_CONN, RANDOM, PASSTHROUGH
```

    ROUND_ROBIN:   default, distribute evenly
    LEAST_CONN:    send to pod with fewest active connections
    RANDOM:        random pod selection
    PASSTHROUGH:   no load balancing, connect to destination directly

### DestinationRule for mTLS

You can also use DestinationRule to configure client-side mTLS settings:

```yaml
trafficPolicy:
  tls:
    mode: ISTIO_MUTUAL    ## use Istio's mTLS for this destination
```

> 📌 **Remember:** DestinationRule subsets use pod label selectors - not Deployment names or Service names. The label you choose must be present on the pod template in the Deployment spec. If pods do not have the label, they will not be selected into any subset and traffic routing will fail.

> 💡 **Tip:** Apply DestinationRule BEFORE VirtualService when deploying a new canary. If the VirtualService is applied first and references a subset that the DestinationRule has not defined yet, Istio returns 503 errors on all matching routes until the DestinationRule arrives.
===
---
term: Envoy Proxy
slug: envoy-proxy
cluster: kubernetes
---
An open-source high-performance proxy developed by Lyft, used as the sidecar proxy in Istio and several other service meshes. Envoy handles mTLS, load balancing, circuit breaking, retries, metrics, and distributed tracing at the proxy level.

+++
### What is Envoy Proxy

Envoy is a Layer 7 proxy designed specifically for cloud-native microservices. It was built by Lyft to solve the same networking problems that led to service meshes - retries, circuit breaking, observability - but as a separate process that any language can use without a library.

Istio uses Envoy as its data plane sidecar proxy. When Istio injects a sidecar, what it actually injects is an Envoy container.

### What Envoy Does

Envoy operates at two network layers simultaneously:

    Layer 3/4 (TCP/UDP):
    Handles raw TCP connections, TLS termination, connection pooling
    This is where mTLS is enforced

    Layer 7 (HTTP/gRPC):
    Understands HTTP headers, paths, methods
    This is where header-based routing and retries work

```text
Request arrives at pod
        |
        v
Envoy sidecar (inbound)
  - validates mTLS client certificate
  - decrypts the TLS connection
  - records request arrival time and metadata
        |
        v
Application receives plain HTTP
        |
        v
Application sends response
        |
        v
Envoy sidecar (outbound for response)
  - encrypts with mTLS
  - records response time and status code
  - reports metrics to control plane
```

### Envoy Configuration

Envoy does not read static config files in a service mesh. Its configuration is pushed dynamically by the control plane using the xDS protocol (specifically: CDS, EDS, LDS, RDS, SDS). This is how Istio can update routing rules across thousands of pods without restarting any of them.

    Istio control plane (istiod)
          |
          | xDS protocol (gRPC streaming)
          v
    Envoy sidecar
    receives updated routing rules, certificates, and cluster info
    applies them immediately without restart

### Metrics Envoy Exposes

Every Envoy sidecar exposes metrics at port 15090 that Prometheus scrapes:

```bash
## Check raw Envoy metrics from a pod's sidecar
kubectl exec -n production \
  $(kubectl get pod -l app=orders -n production \
    -o jsonpath='{.items[0].metadata.name}') \
  -c istio-proxy -- \
  curl -s localhost:15090/metrics | grep istio_requests
```

Key metrics: `istio_requests_total`, `istio_request_duration_milliseconds`, `istio_tcp_connections_opened_total`

### Envoy vs Linkerd's Proxy

| | Envoy (Istio) | Rust Proxy (Linkerd) |
|---|---|---|
| Language | C++ | Rust |
| Memory per sidecar | ~100 MB | ~10-20 MB |
| Feature richness | Very high | Focused on core use cases |
| WebAssembly extensions | Yes | No |
| Learning curve | Steep (xDS, filters) | Gentle |

> 📌 **Remember:** You rarely interact with Envoy directly when using Istio. Istio translates your VirtualService and DestinationRule YAML into Envoy configuration and pushes it to the proxies automatically. You write Istio resources; Istio configures Envoy.

> 💡 **Tip:** Use `istioctl proxy-status` to check if all Envoy sidecars are in sync with the control plane. If a sidecar shows STALE, it may be applying outdated routing rules - this is how stale canary configurations survive pod restarts unexpectedly.
===
---
term: etcd
slug: etcd
cluster: kubernetes
---
A distributed key-value store that serves as Kubernetes' primary backing store for all cluster state and configuration data, making it the single source of truth for the entire control plane including nodes, pods, secrets, and configs.

+++
## etcd — Extended Technical Detail

### What is etcd in Simple Terms?

etcd is the **memory of your entire Kubernetes cluster**. Every object you create — pods, deployments, secrets, configmaps, nodes — is stored in etcd. If etcd goes down or gets corrupted, your entire cluster loses its state. It is the most critical component to protect and back up.

```text
+------------------------------------------+
| kubectl apply -f deployment.yaml         | <- You submit a resource
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| API Server validates the request         | <- Authorisation + validation
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| etcd stores the desired state            | <- Single source of truth
| "5 replicas of trading-api expected"     |    persisted to disk
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Controller Manager reads from etcd       | <- Reconciliation loop begins
| Scheduler reads from etcd               |    to match actual to desired
+------------------------------------------+
```

### What etcd Stores

```text
+-----------------------------+
| Kubernetes Secrets          | <- Base64 encoded (encrypt at rest in prod)
+-----------------------------+
| ConfigMaps                  | <- App configuration data
+-----------------------------+
| Pod and Deployment specs    | <- All workload desired state
+-----------------------------+
| Node registrations          | <- kubelet heartbeats and node status
+-----------------------------+
| RBAC roles and bindings     | <- All access control policies
+-----------------------------+
| Service endpoints           | <- ClusterIP, port mappings
+-----------------------------+
| CRD objects                 | <- Custom resources (Argo, Istio, etc.)
+-----------------------------+
```

### etcd Cluster Architecture — Why 3 or 5 Nodes

etcd uses the Raft consensus protocol. It requires a quorum (majority) of members to be available to accept writes:

```text
+------------------------+    +------------------------+    +------------------------+
| etcd-node-1 (leader)   |    | etcd-node-2 (follower) |    | etcd-node-3 (follower) |
|                        |    |                        |    |                        |
| mumbai-control-1       | -> | mumbai-control-2       | -> | mumbai-control-3       |
| Accepts writes         |    | Replicates from leader |    | Replicates from leader |
+------------------------+    +------------------------+    +------------------------+

3-node cluster:  quorum = 2.  Can survive 1 node failure.
5-node cluster:  quorum = 3.  Can survive 2 node failures.
Single node:     quorum = 1.  Zero fault tolerance — one outage = full cluster loss.
```

### How to Check etcd Health

```bash
# Check etcd pod status in the control plane namespace
kubectl get pods -n kube-system | grep etcd

# Check etcd cluster health using etcdctl (run from a control plane node)
ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  endpoint health

# Expected healthy output:
# https://127.0.0.1:2379 is healthy: successfully committed proposal: took = 3.2ms

# Check all members of the etcd cluster
ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  member list

# Output:
# 3a57933972cb5131, started, mumbai-control-1, https://10.0.1.10:2380, https://10.0.1.10:2379
# 857c7a8d3a27c8b3, started, mumbai-control-2, https://10.0.1.11:2380, https://10.0.1.11:2379
# b6246cfd09d5e09c, started, mumbai-control-3, https://10.0.1.12:2380, https://10.0.1.12:2379
```

### How to Back Up etcd

```bash
# Take a snapshot backup — automate this daily in production
ETCDCTL_API=3 etcdctl snapshot save \
  /backup/etcd-snapshot-$(date +%Y%m%d-%H%M).db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# Verify the snapshot integrity immediately after saving
ETCDCTL_API=3 etcdctl snapshot status \
  /backup/etcd-snapshot-20250610-0200.db \
  --write-out=table

# Output:
# +----------+----------+------------+------------+
# |   HASH   | REVISION | TOTAL KEYS | TOTAL SIZE |
# +----------+----------+------------+------------+
# | fe01cf57 |   198008 |       1521 |     3.7 MB |
# +----------+----------+------------+------------+
```

### How to Restore etcd from Backup

```bash
# Step 1 — Restore the snapshot to a new data directory
ETCDCTL_API=3 etcdctl snapshot restore \
  /backup/etcd-snapshot-20250610-0200.db \
  --data-dir=/var/lib/etcd-restored \
  --name=mumbai-control-1 \
  --initial-cluster="mumbai-control-1=https://10.0.1.10:2380" \
  --initial-advertise-peer-urls=https://10.0.1.10:2380

# Step 2 — Update the etcd static pod manifest to point to the new data dir
# Edit /etc/kubernetes/manifests/etcd.yaml:
# --data-dir=/var/lib/etcd-restored

# Step 3 — kubelet auto-restarts etcd with the restored state
```

### etcd Encryption at Rest

By default, Kubernetes Secrets are stored in etcd as base64 — not encrypted. Enable encryption using an `EncryptionConfiguration`:

```yaml
# /etc/kubernetes/enc/encryption-config.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - aescbc:              # AES-CBC encryption
          keys:
            - name: key1
              secret: <base64-encoded-32-byte-key>
      - identity: {}        # Fallback: existing unencrypted secrets still readable
```

```bash
# Apply by adding this flag to kube-apiserver static pod manifest:
# --encryption-provider-config=/etc/kubernetes/enc/encryption-config.yaml

# Verify a secret is encrypted in etcd (should show gibberish, not base64 text)
ETCDCTL_API=3 etcdctl get \
  /registry/secrets/production/db-password \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key | hexdump -C | head
```

### Troubleshooting Common etcd Problems

| Problem | Symptom | Fix |
| :--- | :--- | :--- |
| etcd pod CrashLoopBackOff | All kubectl commands fail with `etcdserver: no leader` | Check data directory permissions and disk space — etcd stops writing when disk is full |
| etcd leader election loop | Frequent leader changes in member list output | High network latency between control plane nodes — check inter-node latency, etcd needs <10ms |
| Slow API server responses | kubectl commands take 5-30 seconds | etcd has too many keys — run `etcdctl defrag` to compact and defragment the database |
| Snapshot restore failed | `snapshot file doesn't exist` | Wrong path or snapshot corrupted — always run `snapshot status` after saving to validate |
| Secrets visible as plain text in etcd | `etcdctl get` shows base64 text | Encryption at rest not enabled — add `EncryptionConfiguration` to kube-apiserver |

> ⚠️ **Security:** etcd stores Kubernetes Secrets in base64 encoding — not encrypted by default. Anyone with direct etcd access can read all secrets in the cluster. Enable encryption at rest using `EncryptionConfiguration`. For a platform like Zerodha handling financial transaction data and API keys, unencrypted etcd is a critical compliance gap.

> 📌 **Remember:** Always run etcd as a 3-node or 5-node cluster in production for high availability. A single etcd node is a single point of failure for your entire cluster — one node crash means no new pods, no config changes, and no service deployments until it recovers.

> 💡 **Tip:** Set up an automated daily etcd snapshot job via a CronJob that writes to an off-cluster storage bucket (AWS S3 `ap-south-1`, GCS). The snapshot is only useful if it is stored somewhere other than the cluster itself — a cluster-wide failure would destroy snapshots stored on the same nodes.

> 🔴 **Common Mistake:** Running `etcdctl` without the `ETCDCTL_API=3` prefix. The default API version is v2, which uses a different command syntax and will silently return empty results or errors when your cluster is running etcd v3. Always prefix with `ETCDCTL_API=3`.
===
---
term: Fault Injection
slug: fault-injection-mesh
cluster: kubernetes
---
A service mesh feature that deliberately introduces delays or error responses into traffic to test how services respond to failures, without requiring any changes to the services themselves. In Istio, configured via a VirtualService fault block.

+++
### What is Fault Injection

Fault injection is controlled chaos engineering. Instead of waiting for real failures to discover how your system handles them, you intentionally inject failures in a controlled way to test your resilience mechanisms.

A service mesh makes this possible without touching application code. The sidecar proxy introduces the fault at the network level - the target service never receives the request (for abort faults) or receives it with an artificial delay (for delay faults).

### Why Fault Injection Matters

Without fault injection, you discover problems when they happen in production:

    Real failure scenario (discovered at 2 AM):
    Payments service becomes slow → orders service has no timeout →
    orders fills up thread pool → orders goes down → alerts fire

    With fault injection (discovered during testing):
    Inject 5-second delay into payments service →
    observe: does orders service timeout correctly?
    does orders service circuit break?
    does the user experience degrade gracefully?

### Two Types of Faults

**Delay Fault:** Adds artificial latency before forwarding the request

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: payments-service
  namespace: production
spec:
  hosts:
    - payments-service
  http:
    - fault:
        delay:
          percentage:
            value: 10.0    ## inject delay on 10% of requests
          fixedDelay: 5s   ## add 5 seconds of delay
      route:
        - destination:
            host: payments-service
            subset: v1
```

**Abort Fault:** Returns an HTTP error response without forwarding the request

```yaml
    - fault:
        abort:
          percentage:
            value: 5.0     ## abort 5% of requests
          httpStatus: 503  ## return 503 Service Unavailable
      route:
        - destination:
            host: payments-service
            subset: v1
```

### Combining Delay and Abort

You can combine both in a single fault block:

```yaml
    - fault:
        delay:
          percentage:
            value: 50.0
          fixedDelay: 2s
        abort:
          percentage:
            value: 10.0
          httpStatus: 500
```

50% of requests get a 2-second delay. 10% of requests get aborted with 500. Use this to simulate a degraded, partially unavailable service.

### Fault Injection for Testing Circuit Breakers

Fault injection and circuit breaking are designed to work together:

    Step 1: Configure circuit breaker in DestinationRule
      consecutive5xxErrors: 5, baseEjectionTime: 30s

    Step 2: Inject 503 errors via VirtualService fault
      abort 100% of requests with httpStatus: 503

    Step 3: Observe circuit breaker trips after 5 errors
      Kiali shows the pod ejected from rotation

    Step 4: Remove fault injection
      observe: does the circuit close and traffic resume?

This validates your resilience configuration works before a real outage.

### Fault Injection is Istio Only

Linkerd does not support fault injection natively. This is one of the reasons to choose Istio over Linkerd - when your team does chaos engineering or needs to test failure scenarios without modifying application code.

> 📌 **Remember:** Fault injection in a VirtualService affects ALL callers of that service - not just your test requests. Injecting a delay on 100% of requests to payments-service will slow down every service in your cluster that calls it. Use low percentages (1-5%) for production testing, or test in a dedicated test namespace.

> ⚠️ **Security:** Never leave fault injection configured in a production VirtualService after a test. The fault configuration looks identical to normal routing configuration and is easy to forget. Always remove or disable fault blocks after completing your chaos engineering test.
===
===
---
term: Grafana
slug: grafana
cluster: kubernetes
---
An open-source visualisation platform that connects to Prometheus to create real-time dashboards and alert panels. In Kubernetes environments Grafana turns raw PromQL queries into readable charts that make cluster health and pod performance visible across the entire engineering team.

+++
## Grafana — Turning Raw Metrics Into Actionable Dashboards

### What is Grafana in Simple Terms?

Prometheus collects thousands of metrics every 15 seconds but stores them as raw numbers in a time-series database. Reading raw numbers is useless during an incident at 3am. Grafana connects to Prometheus and turns those numbers into visual dashboards — line charts, gauges, heatmaps, and alert panels — so engineers can understand cluster health at a glance.

At Zerodha, during market open at 9:15am when trading volume spikes 50x, the SRE team watches a Grafana dashboard showing pod CPU, request rate, error percentage, and HPA replica count all on one screen. Without Grafana, every metric requires a separate PromQL query typed manually.

### How Grafana Connects to Prometheus

```text
+------------------------------------------+
| Prometheus                               |
| Scrapes metrics every 15 seconds         |
| Stores in time-series database           |
+------------------------------------------+
                    |
                    | PromQL queries
                    | (Grafana asks: "give me CPU usage")
                    v
+------------------------------------------+
| Grafana                                  |
| Runs PromQL queries against Prometheus   |
| Renders results as charts and panels     |
| Refreshes automatically (every 30s)      |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Engineer opens browser                   |
| Sees live dashboard of cluster health    |
| Can drill down into any service or pod   |
+------------------------------------------+
```

### Installing Grafana on Kubernetes

The easiest way is through the `kube-prometheus-stack` Helm chart which installs Prometheus, Grafana, and Alertmanager together:

```bash
helm repo add prometheus-community \
  https://prometheus-community.github.io/helm-charts
helm repo update

helm install kube-prometheus-stack \
  prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set grafana.adminPassword=Mumbai@2024 \
  --set grafana.persistence.enabled=true \
  --set grafana.persistence.size=10Gi

# Verify Grafana is running
kubectl get pods -n monitoring -l app.kubernetes.io/name=grafana
# NAME                                      READY   STATUS
# kube-prometheus-stack-grafana-6d8f9b-xxx  3/3     Running

# Access Grafana in your browser
kubectl port-forward svc/kube-prometheus-stack-grafana \
  3000:80 -n monitoring
# Open http://localhost:3000
# Username: admin | Password: Mumbai@2024
```

### Pre-Built Dashboard IDs to Import Immediately

Grafana has a public dashboard library. Import these by ID in Grafana UI under Dashboards -> Import:

| Dashboard ID | What It Shows | Use It For |
|:---|:---|:---|
| 315 | Kubernetes Cluster Overview | Node health, pod counts, resource pressure |
| 6417 | Kubernetes Pods | CPU, memory, restart count per pod |
| 1860 | Node Exporter Full | Node-level disk, network I/O, CPU steal |
| 13332 | Resource Requests vs Limits | Which pods are over-provisioned or under-provisioned |
| 7249 | Kubernetes Cluster Autoscaler | Node scaling events and decisions |
| 3119 | Kubernetes Deployment | Rolling update status and replica health |

```bash
# Import a dashboard by ID:
# Grafana UI -> Left sidebar -> Dashboards -> Import
# Enter ID -> Load -> Select Prometheus as data source -> Import
```

### Building a Custom Dashboard for Your Service

Every team at Swiggy or Razorpay has their own namespace-scoped dashboard. Here is how to build one:

```bash
# Step 1 — Create a new dashboard
# Grafana UI -> Dashboards -> New Dashboard -> Add Visualisation

# Step 2 — Connect to Prometheus data source
# Select Prometheus from the data source dropdown

# Step 3 — Write PromQL queries for your panels
```

The five most useful panels for any service dashboard:

```bash
# Panel 1 — Request rate (requests per second)
rate(http_requests_total{namespace="production", service="payment-api"}[5m])

# Panel 2 — Error rate percentage (5xx responses)
rate(http_requests_total{namespace="production", status=~"5.."}[5m]) /
rate(http_requests_total{namespace="production"}[5m]) * 100

# Panel 3 — CPU usage per pod
rate(container_cpu_usage_seconds_total{
  namespace="production",
  pod=~"payment-api-.*"
}[5m]) * 100

# Panel 4 — Memory usage per pod (in MB)
container_memory_usage_bytes{
  namespace="production",
  pod=~"payment-api-.*"
} / 1024 / 1024

# Panel 5 — Pod restart count (restarts in last hour)
increase(kube_pod_container_status_restarts_total{
  namespace="production"
}[1h]) > 0
```

### Configuring Alerts in Grafana

Grafana can send alerts when a metric crosses a threshold — before users start complaining:

```bash
# In Grafana UI:
# Open any panel -> Edit -> Alert tab -> Create Alert Rule

# Example: Alert when error rate exceeds 5%
# Condition: WHEN last() OF query(A, 5m, now) IS ABOVE 5
# Evaluate every: 1m
# For: 2m (alert only fires if condition holds for 2 minutes)
# Notification: Send to Slack #prod-alerts channel
```

```yaml
# Or define alerts as code using PrometheusRule CRD
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: payment-api-alerts
  namespace: production
spec:
  groups:
    * name: payment-api
      rules:
        * alert: HighErrorRate
          expr: |
            rate(http_requests_total{status=~"5..", service="payment-api"}[5m]) /
            rate(http_requests_total{service="payment-api"}[5m]) > 0.05
          for: 2m
          labels:
            severity: critical
            team: payments
          annotations:
            summary: "Payment API error rate above 5%"
            description: "Error rate is {{ $value | humanizePercentage }}"
```

### Grafana Key Concepts

| Concept | What It Is |
|:---|:---|
| Dashboard | A collection of panels showing related metrics |
| Panel | A single chart, gauge, table, or stat widget |
| Data Source | Where Grafana fetches data from (Prometheus, Loki, etc.) |
| Variable | A dropdown filter that changes all panels at once (e.g. namespace selector) |
| Annotation | A vertical line on a chart marking a deployment or incident |
| Folder | Organises dashboards by team or service |

### Using Dashboard Variables for Multi-Service Views

Variables let one dashboard serve all namespaces:

```bash
# In Dashboard Settings -> Variables -> Add Variable:
# Name: namespace
# Type: Query
# Query: label_values(kube_pod_info, namespace)
# This creates a dropdown of all namespaces

# Now use $namespace in all PromQL queries:
rate(http_requests_total{namespace="$namespace"}[5m])
# Engineers select their namespace from the dropdown
# All panels filter to that namespace automatically
```

### Troubleshooting Common Grafana Issues

| Problem | Likely Cause | Fix |
|:---|:---|:---|
| No data on panels | Prometheus data source not configured | Settings -> Data Sources -> Add Prometheus -> URL: `http://prometheus:9090` |
| Dashboard shows N/A | PromQL query returns no results | Check metric name with `kubectl exec -it <prometheus-pod> -- promtool query instant` |
| Panels not refreshing | Auto-refresh not set | Dashboard top right -> set refresh interval to 30s |
| Alert not firing | Alertmanager not connected | Check Grafana -> Alerting -> Contact Points are configured |
| Dashboard loads slowly | Too many panels or short time range | Reduce panel count or increase minimum step interval |

```bash
# Check Grafana logs for data source connection errors
kubectl logs -n monitoring \
  -l app.kubernetes.io/name=grafana \
  -c grafana --tail=50

# Restart Grafana if panels stop loading
kubectl rollout restart deployment/kube-prometheus-stack-grafana \
  -n monitoring
```

> 💡 **Tip:** Create a dedicated Grafana folder per team — Payments, Orders, Delivery, Platform. Each squad owns their dashboards. Link the primary dashboard URL directly in the team runbook so engineers hit the right dashboard in under 10 seconds during an incident. At Swiggy scale, finding the right dashboard under pressure costs precious MTTR minutes.

> 📌 **Remember:** Grafana dashboards do not store data — they only visualise what is in Prometheus. If Prometheus has 15 days of retention and you need to investigate an incident from 20 days ago, the data is gone. Set Prometheus retention to at least 30 days and consider long-term storage with Thanos or Grafana Mimir for compliance and capacity planning.

> 🔴 **Common Mistake:** Using the same Grafana dashboard for all environments (dev, staging, production) without namespace variables. Engineers accidentally look at staging metrics while debugging a production incident. Always use dashboard variables so the namespace is explicit — and set the default variable value to `production` so the dangerous environment is always the default view.

> ⚠️ **Security:** Grafana's admin account should never be used by individual engineers. Create organisation-level users with viewer or editor roles. On Razorpay-scale platforms, connect Grafana to your SSO provider (Okta, Google Workspace) so access is controlled by the same identity system as everything else — and revoked automatically when engineers leave the company.
===
---
term: Guaranteed
slug: kubernetes-guaranteed
cluster: kubernetes
---
A Kubernetes QoS Class assigned to pods where every container has CPU and memory requests set exactly equal to their limits. Guaranteed pods receive the highest resource protection and are the last to be evicted when a node runs out of memory.

+++
## Guaranteed QoS — The Highest Protection Level for Critical Workloads

### What is Guaranteed QoS in Simple Terms?

Guaranteed is the highest QoS class Kubernetes assigns. A pod with Guaranteed QoS gets a reserved seat — the node commits that this pod will always have its requested CPU and memory, regardless of what other pods are doing. When the node runs low on memory and starts evicting pods, Guaranteed pods are evicted last.

Use Guaranteed for your most critical workloads — databases, payment processors, trading engines — where eviction means a direct user impact that you cannot accept.

### The Exact Rule for Guaranteed Classification

For a pod to get Guaranteed QoS, EVERY container (including init containers and sidecar containers) must meet ALL of these conditions:

```text
+------------------------------------------+
| Container must have:                     |
|                                          |
| requests.cpu    SET and EQUAL to         |
| limits.cpu                               |
|                                          |
| requests.memory SET and EQUAL to         |
| limits.memory                            |
|                                          |
| If ANY container is missing ANY of these |
| the ENTIRE pod is classified Burstable   |
| not Guaranteed                           |
+------------------------------------------+
```

### A Correctly Configured Guaranteed Pod

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: trading-engine
  namespace: production
spec:
  replicas: 3
  template:
    spec:
      containers:
        # Main container — must have requests == limits
        * name: trading-engine
          image: registry.zerodha.in/trading-engine:v4.2.1
          resources:
            requests:
              cpu: "2"           # 2 full CPU cores requested
              memory: "4Gi"      # 4GB RAM requested
            limits:
              cpu: "2"           # EXACTLY equal to request — Guaranteed
              memory: "4Gi"      # EXACTLY equal to request — Guaranteed

        # Sidecar container — ALSO must have requests == limits
        # If this sidecar has no resources, the whole pod becomes Burstable
        * name: metrics-exporter
          image: prom/statsd-exporter:v0.24.0
          resources:
            requests:
              cpu: "100m"
              memory: "64Mi"
            limits:
              cpu: "100m"        # Equal to request
              memory: "64Mi"     # Equal to request
```

```bash
# Verify the pod got Guaranteed classification
kubectl get pod trading-engine-7d9f8c-xkp2q -n production \
  -o jsonpath='{.status.qosClass}'
# Output: Guaranteed

# If it shows Burstable instead, one container has mismatched values
# Find which container is breaking the rule:
kubectl get pod trading-engine-7d9f8c-xkp2q -n production -o json | \
  jq '.spec.containers[] | {name: .name, resources: .resources}'
```

### When to Use Guaranteed vs Burstable

```text
+------------------------------------------+
| Use Guaranteed QoS for:                  |
|                                          |
| * Databases (PostgreSQL, MySQL)          |
|   Cannot afford eviction — data loss     |
|                                          |
| * Payment processors                     |
|   Eviction = failed transactions         |
|                                          |
| * Trading engines (Zerodha)              |
|   Eviction during market hours = crisis  |
|                                          |
| * Prometheus / AlertManager              |
|   Eviction = monitoring blackout         |
+------------------------------------------+

+------------------------------------------+
| Use Burstable QoS for:                   |
|                                          |
| * Web API servers                        |
|   Can restart quickly, stateless         |
|                                          |
| * Background workers                     |
|   Can retry failed jobs                  |
|                                          |
| * Most microservices                     |
|   Short restart is acceptable            |
+------------------------------------------+
```

### The Cost of Guaranteed — Node Packing Efficiency

Guaranteed QoS has a cost. Because requests equal limits, the scheduler treats the full limit as reserved capacity even if the pod is only using 20% of it. This reduces how many pods fit on a node.

```text
| Node: 16 CPU available
|
| Scenario A — All Burstable:
| * 8 pods with requests=1 CPU, limits=4 CPU
| * Scheduler sees 8 CPU reserved (8 x 1 request)
| * 8 pods fit on the node
| * Pods can burst to 4 CPU each when node is idle
|
| Scenario B — All Guaranteed:
| * 4 pods with requests=4 CPU, limits=4 CPU
| * Scheduler sees 16 CPU reserved (4 x 4 CPU)
| * Only 4 pods fit on the node
| * Node appears full even if pods use only 2 CPU each
```

This is why Guaranteed QoS should be selective — only for truly critical workloads that cannot tolerate eviction. Using Guaranteed everywhere makes your cluster expensive and difficult to pack efficiently.

### Checking All Guaranteed Pods in the Cluster

```bash
# List all Guaranteed pods across all namespaces
kubectl get pods -A -o json | \
  jq -r '.items[] | select(.status.qosClass=="Guaranteed") |
  [.metadata.namespace, .metadata.name] | @tsv' | \
  column -t

# Check QoS class for all pods in a namespace at once
kubectl get pods -n production \
  -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass

# Describe a pod to confirm Guaranteed classification
kubectl describe pod trading-engine-7d9f8c-xkp2q -n production | grep QoS
# QoS Class: Guaranteed
```

### What Happens During Node Eviction With Guaranteed Pods

```text
+------------------------------------------+
| Node memory pressure event               |
| Available memory drops to 180Mi          |
| (below eviction threshold of 200Mi)      |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| kubelet scans all pods by QoS class:     |
|                                          |
| BestEffort pods -> killed immediately    |
|   (analytics-worker, cache-warmer)       |
|                                          |
| If still under pressure:                 |
| Burstable pods -> killed by usage %      |
|   (pods using most above their request)  |
|                                          |
| Last resort only:                        |
| Guaranteed pods -> killed by usage %     |
|   (trading-engine, payment-processor)    |
+------------------------------------------+
```

In practice, on a well-configured cluster with proper ResourceQuotas and LimitRanges, Guaranteed pods should almost never be evicted — the BestEffort and Burstable evictions bring memory below pressure first.

> 📌 **Remember:** If even ONE container in a pod has mismatched requests and limits, the entire pod is classified as Burstable — not Guaranteed. Check every sidecar container, every init container, and every injected sidecar (like Istio's Envoy proxy) — these are often injected automatically and may not have matching requests and limits, silently downgrading your pod from Guaranteed to Burstable.

> 🔴 **Common Mistake:** Setting Guaranteed QoS on every pod in the cluster because it sounds safer. This destroys bin packing efficiency. A node with 32 CPU running 32 Guaranteed pods each requesting 1 CPU appears fully packed to the scheduler — even if every pod is only using 100m. You end up needing 10x more nodes than necessary. Reserve Guaranteed for genuinely critical stateful workloads only.

> 💡 **Tip:** For Istio-enabled clusters at Hotstar or Swiggy scale, the Envoy sidecar is automatically injected into every pod. To maintain Guaranteed QoS on pods with Istio injection, you must also set resources.requests == resources.limits on the injected `istio-proxy` container. Do this by setting global Istio proxy resource values in the Istio operator configuration — otherwise every pod in the mesh is silently downgraded to Burstable.
===
---
term: Helm and Helm Chart
slug: helm-and-helm-chart
cluster: kubernetes
---
A package manager for Kubernetes that bundles all required Kubernetes manifests into a reusable unit called a chart. Helm templates variables at deploy time, enabling the same chart to deploy consistently across dev, staging, and production environments with different configurations.

+++
## Helm — Comprehensive Production Guide

Helm eliminates the chaos of managing 5-6 separate Kubernetes YAML files per service. Instead of manually editing Deployment, Service, Ingress, and ServiceAccount manifests for every deploy, Helm packages them into one versioned chart and applies them with a single command.

> 📌 **Remember:** Helm is to Kubernetes what `npm` is to Node.js — a package manager that handles versioning, upgrades, and rollbacks.

---

## Helm Chart

A chart is the core Helm unit — a folder containing all Kubernetes manifest templates and configuration defaults for one application.

### Chart structure

```bash
my-chart/
├── Chart.yaml           # chart name, version, description
├── values.yaml          # default config values
└── templates/
    ├── deployment.yaml  # pod spec template
    ├── service.yaml     # networking template
    ├── ingress.yaml     # external access template
    └── serviceaccount.yaml
```

### Chart.yaml

```yaml
apiVersion: v2
name: devops-network
description: Helm chart for DevOps Network Next.js app
type: application
version: 0.1.2
appVersion: "1.0.0"
```

> 📌 **Remember:** `version` is the chart version — bump it every time you change templates. `appVersion` is the version of the application itself.

Templates use Go template variables that Helm fills at deploy time:

```yaml
containers:
  - name: {{ .Chart.Name }}
    image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
    ports:
      - containerPort: {{ .Values.service.port }}
    {{- if .Values.extraEnvs }}
    env:
      {{- toYaml .Values.extraEnvs | nindent 12 }}
    {{- end }}
    {{- if .Values.extraVolumeMounts }}
    volumeMounts:
      {{- toYaml .Values.extraVolumeMounts | nindent 12 }}
    {{- end }}
{{- if .Values.extraVolumes }}
volumes:
  {{- toYaml .Values.extraVolumes | nindent 8 }}
{{- end }}
```

> 💡 **Tip:** Always add `extraVolumes` and `extraVolumeMounts` support to your deployment template from the start. Adding them later requires a chart version bump and redeployment.

---

## values.yaml

The default configuration file for a chart. All tunable parameters live here — image tag, replica count, resource limits, env vars. Environment-specific files like `dev.values.yaml` override these defaults at deploy time.

### Base values.yaml

```yaml
replicaCount: 1

image:
  repository: 905418385260.dkr.ecr.ap-south-1.amazonaws.com/my-app
  tag: latest
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 3000

resources:
  limits:
    cpu: 500m
    memory: 512Mi
  requests:
    cpu: 100m
    memory: 256Mi

extraEnvs: []
extraVolumes: []
extraVolumeMounts: []
```

### Environment override — dev.values.yaml

Only include keys you want to override. Everything else falls back to `values.yaml`:

```yaml
ingress:
  enabled: true
  className: nginx
  hosts:
    - host: app.devopsnetwork.in
      paths:
        - path: /
          pathType: ImplementationSpecific

serviceAccount:
  create: true
  name: devops-network-sa
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::905418385260:role/my-irsa-role

extraEnvs:
  - name: NODE_ENV
    value: "production"
  - name: DATABASE_URL
    valueFrom:
      secretKeyRef:
        name: aws-secrets-manager-secret
        key: database-url
```

> 🔴 **Common Mistake:** Putting secrets as plain text in `values.yaml` committed to your repo. Always use `secretKeyRef` pointing to a Kubernetes Secret, and store actual values in AWS Secrets Manager or Vault.

---

## Helm Release

A running instance of a Helm chart deployed to a Kubernetes cluster. The same chart can be installed multiple times as different releases — each with its own name, namespace, and values. Helm tracks each release's revision history, enabling instant upgrades and rollbacks.

### Core release commands

```bash
# Install a new release
helm install devops-network ./chart -f dev.values.yaml -n devops-network

# Upgrade an existing release
helm upgrade devops-network ./chart -f dev.values.yaml -n devops-network

# Install or upgrade (useful in CI pipelines)
helm upgrade --install devops-network ./chart -f dev.values.yaml -n devops-network

# Atomic upgrade — auto rollback on failure
helm upgrade --atomic devops-network ./chart -f prod.values.yaml -n production

# View all releases
helm list -n devops-network

# View revision history
helm history devops-network -n devops-network

# Roll back to a specific revision
helm rollback devops-network 2 -n devops-network

# Remove a release
helm uninstall devops-network -n devops-network
```

### Revision history example

```
REVISION  STATUS    CHART                    DESCRIPTION
1         deployed  devops-network-0.1.0     Install complete
2         deployed  devops-network-0.1.1     Upgrade complete
3         failed    devops-network-0.1.2     Upgrade failed
```

> ⚠️ **Security:** Rollback restores Kubernetes resource config only — Deployment spec, env vars, image tag. It does NOT revert database migrations or external state. Always test rollback in staging before a production incident.

> 💡 **Tip:** Always use `--atomic` in production pipelines. If new pods fail health checks, Helm automatically rolls back to the previous revision without manual intervention.

---

## Helmfile

A declarative wrapper on top of Helm. Instead of running separate `helm upgrade` commands for each environment, Helmfile lets you define all releases, charts, and environment-specific values in one `helmfile.yaml` — deploying everything with a single `helmfile apply` command.

### helmfile.yaml

```yaml
releases:
  - name: devops-network
    chart: oci://905418385260.dkr.ecr.eu-north-1.amazonaws.com/devops-network-helm/devops-network-testing
    version: {{ .StateValues.CHART_VERSION | quote }}
    namespace: devops-network-testing
    installed: true
    values:
      - values.yaml
      - "{{ .Environment.Name }}.values.yaml"
    set:
      - name: image.tag
        value: {{ .StateValues.BUILD_ID | quote }}
```

### Deploy commands

```bash
# Deploy dev environment
helmfile -e dev apply

# Deploy prod environment
helmfile -e prod apply

# Pass dynamic values at runtime (e.g. from CI pipeline)
helmfile -e dev \
  --state-values-set CHART_VERSION="0.1.2" \
  --state-values-set BUILD_ID="1.0.5" \
  apply

# Preview diff before applying (uses helm-diff plugin)
helmfile -e dev diff
```

### How value merging works

Helmfile layers values files in order — later files override earlier ones:

```
values.yaml           ← base defaults (replicas, resources, image repo)
       +
dev.values.yaml       ← environment overrides (ingress host, secrets, env vars)
       =
Final merged config   ← sent to Helm for templating
```

> 📌 **Remember:** Helmfile only upgrades releases that have actual changes — it runs `helm diff` internally and skips unchanged releases. This makes `helmfile apply` safe to run on every pipeline push.

---

## OCI Chart Registry

Helm charts can be stored in any OCI-compatible container registry alongside Docker images. AWS ECR, GitHub Container Registry, and Docker Hub all support OCI chart storage — no separate chart server needed.

### Push chart to ECR

```bash
# Authenticate
aws ecr get-login-password --region ap-south-1 \
  | helm registry login 905418385260.dkr.ecr.ap-south-1.amazonaws.com \
    --username AWS --password-stdin

# Package and push
helm package ./devops-network-chart
helm push devops-network-chart-0.1.2.tgz \
  oci://905418385260.dkr.ecr.ap-south-1.amazonaws.com/devops-network-helm
```

### Reference OCI chart in helmfile.yaml

```yaml
chart: oci://905418385260.dkr.ecr.ap-south-1.amazonaws.com/devops-network-helm/devops-network-chart
version: "0.1.2"
```

> 🔴 **Common Mistake:** Using a flat ECR repo name like `devops-network-helm`. ECR OCI push requires the full nested path — `devops-network-helm/devops-network-chart` as the repository name. Creating the repo with just the parent name will cause a push failure.

---

## Quick Reference

| Command | What it does |
| :--- | :--- |
| `helm install <name> <chart>` | Install a new release |
| `helm upgrade --install <name> <chart>` | Install or upgrade |
| `helm upgrade --atomic <name> <chart>` | Upgrade with auto rollback on failure |
| `helm rollback <name> <revision>` | Restore a previous revision |
| `helm history <name>` | View revision history |
| `helm list -n <namespace>` | List all releases in namespace |
| `helm template <name> <chart>` | Preview rendered YAML without deploying |
| `helm diff upgrade <name> <chart>` | Show diff before upgrading |
| `helmfile -e <env> apply` | Deploy all releases for an environment |
| `helmfile -e <env> diff` | Preview all changes before applying |
===
---
term: HPA
slug: hpa
cluster: kubernetes
---
Horizontal Pod Autoscaler - a Kubernetes controller that automatically scales the number of pod replicas in a Deployment or StatefulSet up or down based on observed CPU utilization, memory usage, or custom application metrics. It eliminates the need to manually adjust replica counts during traffic spikes and quiet periods.

+++
## HPA - Automatic Scaling Based on Real Traffic

### What is HPA in Simple Terms?

HPA is your automatic traffic manager. During Swiggy's dinner rush (7pm–9pm), order volume spikes 10x. HPA detects that CPU is hitting 80%, automatically adds more pods to handle the load, then scales back down at midnight when traffic drops — saving infrastructure costs without any human intervention.

### How HPA Decides to Scale

```text
+--------------------------------------------------+
| HPA controller polls Metrics Server every 15s   | <- continuous monitoring
+--------------------------------------------------+
                        |
                        v
+--------------------------------------------------+
| Current avg CPU across pods: 85%                |
| Target avg CPU configured: 70%                  |
| Pods needed = ceil(current / target * replicas) |
+--------------------------------------------------+
                        |
            +-----------+-----------+
            |                       |
            v                       v
+---------------------+   +---------------------+
| CPU > target        |   | CPU < target         |
| -> Scale UP         |   | -> Scale DOWN        |
| Add pods (up to max)|   | Remove pods (to min) |
+---------------------+   +---------------------+
```

The scale formula Kubernetes uses: `desiredReplicas = ceil(currentReplicas * (currentMetric / targetMetric))`

### Example HPA Manifest

```yaml
# hpa.yaml — autoscale the order-service based on CPU and memory
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: order-service-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: order-service
  minReplicas: 3         # Always keep at least 3 pods — never scale to zero
  maxReplicas: 20        # Hard ceiling — prevents runaway scaling
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70    # Scale when avg CPU across all pods hits 70%
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80    # Also scale if memory pressure builds up
```

### Deployment Must Have Resource Requests Defined

HPA cannot calculate utilization percentage without knowing what the pod requested. This is a mandatory prerequisite:

```yaml
# deployment.yaml — resources.requests MUST be set for HPA to work
spec:
  containers:
    - name: order-service
      image: registry.swiggy.in/order-service:v3.1.0
      resources:
        requests:
          cpu: "250m"        # HPA uses this as the baseline for % calculation
          memory: "256Mi"
        limits:
          cpu: "1000m"
          memory: "512Mi"
```

### Checking HPA Status

```bash
# See current replica count, targets, and scaling activity
kubectl get hpa -n production

# Output:
# NAME                REFERENCE               TARGETS         MINPODS   MAXPODS   REPLICAS
# order-service-hpa   Deployment/order-svc    68%/70%         3         20        8

# Detailed status including last scale event
kubectl describe hpa order-service-hpa -n production

# Watch HPA react to live traffic in real time
kubectl get hpa order-service-hpa -n production -w
```

### Scaling Behavior — Controlling Scale Up and Scale Down Speed

By default, HPA can be aggressive on scale-up and slow on scale-down. You can tune this:

```yaml
# Add behavior block to control scaling velocity
spec:
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0      # Scale up immediately when needed
      policies:
        - type: Pods
          value: 4                        # Add at most 4 pods per scaling event
          periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300    # Wait 5 minutes before scaling down
      policies:
        - type: Percent
          value: 10                       # Remove at most 10% of pods per minute
          periodSeconds: 60
```

The `stabilizationWindowSeconds` on scale-down prevents flapping — HPA won't remove pods immediately after a traffic spike drops, giving headroom for the next wave.

### Troubleshooting HPA

| Symptom | Likely Cause | Fix |
|:--- |:--- |:--- |
| HPA shows `<unknown>/70%` | Metrics Server not installed | Install `metrics-server` in kube-system |
| HPA not scaling up | `resources.requests` not set on deployment | Add CPU/memory requests to pod spec |
| HPA stuck at `minReplicas` | Current CPU below threshold | Check actual usage with `kubectl top pods` |
| HPA scaling too aggressively | No stabilization window | Add `behavior.scaleDown.stabilizationWindowSeconds` |
| Replicas hit `maxReplicas` and stop | Max ceiling reached | Raise `maxReplicas` or investigate pod performance |

```bash
# Verify Metrics Server is working (prerequisite for HPA)
kubectl top pods -n production

# Check why HPA is not scaling — events section is key
kubectl describe hpa order-service-hpa -n production | grep -A 20 Events

# Manually simulate load to test HPA behavior
kubectl run load-gen --image=busybox -it --rm -- \
  /bin/sh -c "while true; do wget -q -O- http://order-service.production; done"
```

> 📌 **Remember:** HPA requires the Metrics Server to be installed in the cluster. Without it, HPA cannot read CPU or memory metrics and will report `<unknown>` targets — staying completely inactive. Run `kubectl top pods` to verify Metrics Server is working before creating any HPA.

> 🔴 **Common Mistake:** Setting `minReplicas: 1` in production. If that single pod is being replaced during a scale-up event, your service has zero availability for the seconds it takes to start a new pod. Always set `minReplicas: 3` or higher for any production workload at Razorpay or PhonePe scale.

> 💡 **Tip:** Set `scaleDown.stabilizationWindowSeconds: 300` in the HPA behavior block. Without this, HPA will remove pods immediately after a traffic spike drops — only to add them back 2 minutes later when the next spike arrives. The stabilization window prevents this flapping and keeps your pod count stable during volatile traffic patterns like Hotstar's live streaming events.

> ⚠️ **Security:** HPA with `maxReplicas` set too high can become a cost explosion vector. A traffic spike — or a DDoS — can trigger HPA to spin up hundreds of pods, consuming all cluster node capacity and triggering expensive cloud autoscaling. Always set a sensible `maxReplicas` ceiling and configure cluster-level resource quotas per namespace to cap total pod resource consumption.
===
---
term: ImagePullBackOff
slug: imagepullbackoff
cluster: kubernetes
---
A Kubernetes pod status indicating the kubelet cannot pull the container image from the registry and is applying exponential backoff delays between retry attempts. It is always caused by one of four things: the image name or tag is wrong, the image does not exist, the registry requires authentication that the cluster does not have, or the registry is unreachable from the node.

+++
## ImagePullBackOff — Why Your Pod Can't Start

### What Is ImagePullBackOff in Simple Terms?

Before a pod can run, Kubernetes must pull the container image onto the node. ImagePullBackOff means that pull is failing — and Kubernetes is retrying with increasing wait times (10s, 20s, 40s... up to 5 minutes) rather than hammering the registry endlessly.

```text
+------------------------------------------+
| Pod scheduled on mumbai-worker-1         | <- Step 1: Scheduler picks a node
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Kubelet tries to pull the image          | <- Step 2: Contacts the registry
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Pull fails                               | <- Step 3: Registry rejects or unreachable
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Status: ErrImagePull                     | <- Step 4: First failure label
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Kubelet retries with backoff timer       | <- Step 5: Retry at 10s, 20s, 40s...
| Status: ImagePullBackOff                 |
+------------------------------------------+
```

> 📌 **Remember:** `ErrImagePull` and `ImagePullBackOff` are the same root problem. `ErrImagePull` is the first attempt, `ImagePullBackOff` is what you see once Kubernetes starts spacing out retries. Always fix the underlying cause — retries will not resolve it on their own.

### The Four Root Causes — In Order of Frequency

```text
+------------------------------------------+
| Cause 1: Wrong image name or tag         | <- Most common. Typo in deployment YAML
+------------------------------------------+
| Cause 2: Image does not exist in registry| <- Tag was deleted or never pushed
+------------------------------------------+
| Cause 3: Missing registry credentials   | <- Private registry, no imagePullSecret
+------------------------------------------+
| Cause 4: Registry unreachable from node | <- Network issue, VPC firewall, DNS
+------------------------------------------+
```

### How to Diagnose — Step by Step

```bash
# Step 1 — Read the exact error message from pod events
kubectl describe pod <pod-name> -n production

# Look for this section at the bottom of the output:
# Events:
#   Type     Reason     Message
#   ----     ------     -------
#   Warning  Failed     Failed to pull image "registry.razorpay.in/api:v2.5":
#                       rpc error: code = Unknown desc = pulling image:
#                       unauthorized: authentication required

# Step 2 — Confirm what image name is in the spec
kubectl get pod <pod-name> -n production \
  -o jsonpath='{.spec.containers[*].image}'
# Output: registry.razorpay.in/api:v2.5
```

### Fix 1 — Wrong Image Name or Tag

The most common cause. A tag that does not exist on the registry returns a `manifest unknown` error.

```yaml
# deployment.yaml — verify these three parts exactly
spec:
  containers:
    - name: api
      image: registry.razorpay.in/api:v2.5.1   # registry / name / tag
      #       ^^^^^^^^^^^^^^^^^  ^^^  ^^^^^
      #       registry host      repo  tag — all three must be exact
```

```bash
# Verify the tag exists in the registry before deploying
# For Docker Hub:
docker pull nginx:1.25-alpine

# For a private ECR registry:
aws ecr describe-images \
  --repository-name api \
  --region ap-south-1 \
  --query 'imageDetails[*].imageTags'
```

### Fix 2 — Private Registry Needs Authentication

When pulling from a private registry (ECR, GCR, self-hosted Harbor), the node needs credentials. These are stored as a Kubernetes Secret of type `kubernetes.io/dockerconfigjson` and referenced in the pod spec as `imagePullSecrets`.

```bash
# Create the registry credential Secret
kubectl create secret docker-registry ecr-credentials \
  --docker-server=905418385260.dkr.ecr.ap-south-1.amazonaws.com \
  --docker-username=AWS \
  --docker-password=$(aws ecr get-login-password --region ap-south-1) \
  -n production
```

```yaml
# deployment.yaml — reference the Secret in the pod spec
spec:
  imagePullSecrets:
    - name: ecr-credentials      # Must exist in the same namespace as the pod
  containers:
    - name: api
      image: 905418385260.dkr.ecr.ap-south-1.amazonaws.com/api:v2.5.1
```

> ⚠️ **Security:** ECR tokens expire every 12 hours. For production clusters at Razorpay or Zerodha, use the `amazon-ecr-credential-helper` or an IRSA-based solution instead of a static Secret — static tokens cause ImagePullBackOff every 12 hours when the token silently expires.

### Fix 3 — Registry Unreachable from Node

If the image name and credentials are correct but the pull still fails, the node cannot reach the registry. This is common when private registries are inside a VPC and worker nodes are in a different subnet.

```bash
# SSH into the affected node and test registry connectivity directly
ssh rahul@10.0.1.50

# Test TCP connectivity to the registry
nc -zv registry.razorpay.in 443
# Expected: Connection to registry.razorpay.in 443 port [tcp/https] succeeded!

# Test DNS resolution of the registry hostname
nslookup registry.razorpay.in
# If this fails, check your VPC DNS settings and /etc/resolv.conf on the node

# Attempt a manual pull from the node
crictl pull registry.razorpay.in/api:v2.5.1
# The error output here is far more detailed than what kubectl shows
```

### Quick Troubleshooting Reference

| Error Message | Root Cause | Fix |
|:---|:---|:---|
| `manifest unknown` | Tag does not exist in the registry | Push the correct tag or fix the tag name in the deployment |
| `unauthorized: authentication required` | Missing or expired credentials | Create or refresh `imagePullSecrets` |
| `pull access denied` | Image is private, wrong credentials | Verify username and password in the docker-registry Secret |
| `no such host` | Registry DNS not resolving on the node | Check node `/etc/resolv.conf` and VPC DNS configuration |
| `connection refused` | Registry unreachable on port 443 | Check firewall rules and security group for the node |
| `context deadline exceeded` | Network timeout to registry | Check VPC route tables, NAT gateway, or proxy config |

```bash
# Full diagnostic sequence — run these in order
# 1. Read the exact error
kubectl describe pod <pod-name> -n production | grep -A 10 Events

# 2. Confirm the image string in the spec
kubectl get pod <pod-name> -n production -o jsonpath='{.spec.containers[*].image}'

# 3. Check if imagePullSecret exists in the right namespace
kubectl get secret ecr-credentials -n production

# 4. Test the secret content is valid
kubectl get secret ecr-credentials -n production \
  -o jsonpath='{.data.\.dockerconfigjson}' | base64 -d | jq

# 5. Force a fresh pull attempt by deleting and recreating the pod
kubectl delete pod <pod-name> -n production
# The deployment controller will recreate it immediately
```

> 🔴 **Common Mistake:** Creating the `imagePullSecrets` Secret in the `default` namespace but deploying the pod to `production`. Secrets are namespace-scoped — the Secret must exist in the same namespace as the pod that references it. A Secret in `default` is completely invisible to pods in `production`.

> 💡 **Tip:** On EKS clusters, attach the `AmazonEC2ContainerRegistryReadOnly` IAM policy to your node group's IAM role. Worker nodes will authenticate to ECR automatically without any `imagePullSecrets` — ECR credentials are handled transparently via instance metadata. This is the cleanest solution for Hotstar or Swiggy scale where dozens of services pull from the same ECR registry.
===
===
---
term: Ingress
slug: ingress
cluster: kubernetes
---
An API object that manages external HTTP and HTTPS access to services inside a cluster. Ingress sits in front of multiple services and acts as a smart router — directing traffic based on hostnames, URL paths, or headers without exposing each service directly to the internet.

+++
## Ingress — The Cluster's Front Door

### What Problem Does Ingress Solve?

Without Ingress, every service you want to expose externally needs its own `LoadBalancer` — and each LoadBalancer provisions a separate cloud IP. For Swiggy running 50+ microservices, that would mean 50 cloud IPs and 50 monthly billing line items.

Ingress fixes this with one entry point that routes smartly:

```text
+------------------------------------------+
| Internet                                 |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Ingress Controller (NGINX / Traefik)     | <- One cloud LoadBalancer IP
+------------------------------------------+
            |                   |
            v                   v
+-----------------+    +------------------+
| /api/orders     |    | /api/payments    |
| order-svc:80    |    | payment-svc:80   |
+-----------------+    +------------------+
```

### Core Components You Need to Know

**Ingress Resource** — The YAML configuration object where you define all routing rules.

**Ingress Controller** — The actual software process that reads those rules and enforces them. Common choices:
* NGINX Ingress Controller (most widely used, works on any cluster)
* Traefik (popular in self-managed clusters)
* AWS ALB Ingress Controller (native for EKS clusters on AWS)

> 📌 **Remember:** Kubernetes does NOT ship with an Ingress Controller by default. Creating an Ingress resource without a controller does absolutely nothing. You must install a controller separately before any Ingress rules take effect.

### A Real Ingress Resource — Explained Line by Line

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: razorpay-routing
  namespace: production
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /   # Strips path prefix before forwarding to backend
spec:
  ingressClassName: nginx                            # Which controller handles this Ingress
  tls:
    - hosts:
        - api.razorpay.in
      secretName: razorpay-tls-cert                 # TLS certificate stored as a Kubernetes Secret
  rules:
    - host: api.razorpay.in
      http:
        paths:
          - path: /payments
            pathType: Prefix                         # Matches /payments, /payments/upi, /payments/refund
            backend:
              service:
                name: payment-service
                port:
                  number: 80
          - path: /accounts
            pathType: Prefix
            backend:
              service:
                name: account-service
                port:
                  number: 80
```

### Path Types — Common Confusion Point

| Type | Behavior | Example |
|:--- |:--- |:--- |
| `Prefix` | Matches any path starting with the value | `/api` matches `/api/v1`, `/api/users` |
| `Exact` | Must match the full path exactly | `/api` only matches `/api` — not `/api/v1` |
| `ImplementationSpecific` | Controller decides the matching behavior | Avoid unless you know exactly what your controller does |

> 🔴 **Common Mistake:** Using `Exact` when you meant `Prefix` causes mysterious 404s on sub-paths. "Why doesn't `/payments/upi` work?" — because your rule says `Exact: /payments`, which only matches the bare `/payments` path and nothing beneath it.

### SSL Termination Flow

```text
+------------------------------------------+
| Browser sends HTTPS request              | <- Encrypted TLS traffic
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Ingress Controller                       | <- Decrypts TLS using the Secret cert
| (handles TLS handshake)                 |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Backend Pod receives plain HTTP          | <- No TLS complexity in app code
+------------------------------------------+
```

The Ingress Controller handles all TLS handshakes. Your backend pods only see plain HTTP traffic — which significantly simplifies your application code and certificate management.

### Multi-Host Routing — One Ingress, Multiple Domains

A single Ingress resource can handle multiple hostnames, which is how PhonePe routes across its microservices:

```yaml
rules:
  - host: api.phonepay.in
    http:
      paths:
        - path: /
          pathType: Prefix
          backend:
            service:
              name: api-gateway
              port:
                number: 80
  - host: admin.phonepay.in
    http:
      paths:
        - path: /
          pathType: Prefix
          backend:
            service:
              name: admin-portal
              port:
                number: 80
```

### Quick Troubleshooting Commands

| Scenario | Command |
|:--- |:--- |
| List all Ingress rules across namespaces | `kubectl get ingress -A` |
| Inspect routing config in detail | `kubectl describe ingress razorpay-routing -n production` |
| Check Ingress Controller logs | `kubectl logs -n ingress-nginx deploy/ingress-nginx-controller` |
| Verify TLS certificate is attached | `kubectl get secret razorpay-tls-cert -n production` |
| Test path routing from inside cluster | `kubectl run curl --image=curlimages/curl -it --rm -- curl http://payment-service/payments` |

> ⚠️ **Security:** Never expose the Kubernetes API server, internal dashboards (Kubernetes Dashboard, Argo CD), or monitoring UIs (Grafana) via Ingress without authentication middleware. NGINX Ingress supports `nginx.ingress.kubernetes.io/auth-url` and `auth-signin` annotations for OAuth2 proxy integration — use them on every internal tool exposed externally.

> 💡 **Tip:** Add `nginx.ingress.kubernetes.io/ssl-redirect: "true"` as an annotation to automatically redirect all HTTP traffic to HTTPS. Without this, both HTTP and HTTPS routes work — a common compliance issue on Razorpay-scale fintech platforms that require encrypted-only traffic.
===
---
term: kube-proxy
slug: kube-proxy
cluster: kubernetes
---
A network proxy that runs on every Kubernetes node, maintaining iptables or IPVS rules to enable Service-based load balancing and routing of network traffic to the correct pod endpoints across the cluster.

+++
## kube-proxy — Extended Technical Detail

### What is kube-proxy in Simple Terms?

When you create a Kubernetes Service with a ClusterIP, that IP address is virtual — no actual network interface has it. kube-proxy is the component that makes that virtual IP work by **programming routing rules on every node** so traffic sent to the Service IP gets forwarded to a real, live pod IP.

```text
+------------------------------------------+
| Service created: payments-svc            |
| ClusterIP: 10.96.45.200, port 3000       | <- Virtual IP — no interface owns this
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| kube-proxy watches API server            | <- Detects new Service and its Endpoints
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| kube-proxy writes rules on EVERY node   |
|                                          |
| 10.96.45.200:3000 -> 10.244.1.15:3000   | <- pod-1 on mumbai-worker-1
|                   -> 10.244.2.8:3000    | <- pod-2 on mumbai-worker-2
|                   -> 10.244.3.22:3000   | <- pod-3 on mumbai-worker-3
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Any pod on any node reaches Service IP   | <- Transparent load balancing
+------------------------------------------+
```

### kube-proxy Modes — iptables vs IPVS

```text
+------------------------+          +------------------------------+
| iptables mode          |          | IPVS mode                    |
| (default)              |          | (high-performance)           |
|                        |          |                              |
| Linear chain scan      | <------> | Hash table lookup            |
| O(n) per packet        |          | O(1) per packet              |
|                        |          |                              |
| Sufficient up to       |          | Required for 1000+ Services  |
| ~1000 Services         |          | (PhonePe, Razorpay scale)    |
|                        |          |                              |
| No load balance algos  |          | Round-robin, least-conn,     |
|                        |          | source-hash available        |
+------------------------+          +------------------------------+
```

### Check kube-proxy Status and Mode

```bash
# kube-proxy runs as a DaemonSet — one pod per node
kubectl get pods -n kube-system -l k8s-app=kube-proxy -o wide

# Output:
# NAME               READY  STATUS   NODE
# kube-proxy-4xj9p   1/1   Running  mumbai-worker-1
# kube-proxy-7kmnz   1/1   Running  mumbai-worker-2
# kube-proxy-9plvw   1/1   Running  mumbai-worker-3

# Check which mode kube-proxy is running in
kubectl logs -n kube-system kube-proxy-4xj9p | grep -i "using\|proxier"
# Output: Using iptables Proxier

# View the iptables rules kube-proxy has written for a Service
iptables -t nat -L KUBE-SERVICES | grep 10.96.45.200
```

### Switching kube-proxy to IPVS Mode

```yaml
# Edit the kube-proxy ConfigMap to switch to IPVS
kubectl edit configmap kube-proxy -n kube-system

# Find and update the mode field:
apiVersion: v1
kind: ConfigMap
metadata:
  name: kube-proxy
  namespace: kube-system
data:
  config.conf: |
    apiVersion: kubeproxy.config.k8s.io/v1alpha1
    kind: KubeProxyConfiguration
    mode: "ipvs"              # Change from "" or "iptables" to "ipvs"
    ipvs:
      scheduler: "rr"         # Round-robin (options: rr, lc, dh, sh, sed, nq)
```

```bash
# After editing the ConfigMap, restart all kube-proxy pods to pick up the change
kubectl rollout restart daemonset kube-proxy -n kube-system

# Verify the switch worked
kubectl logs -n kube-system kube-proxy-4xj9p | grep -i "using\|proxier"
# Output: Using ipvs Proxier

# View the IPVS virtual server table
ipvsadm -Ln | grep 10.96.45.200
```

### How kube-proxy Handles Pod Churn

When pods are added or removed (deployments scale up/down, rolling updates), kube-proxy updates rules in real time:

```text
+------------------------------------------+
| Deployment scales from 3 to 5 replicas  | <- kubectl scale or HPA triggers
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| API Server updates Endpoints object      | <- New pod IPs added to endpoint slice
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| kube-proxy detects Endpoints change      | <- Watches API server continuously
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| iptables/IPVS rules updated on all nodes | <- New pods immediately receive traffic
+------------------------------------------+
```

### What kube-proxy Does NOT Handle

```text
+-----------------------------+
| kube-proxy handles          | <- ClusterIP, NodePort, LoadBalancer (internal rules)
+-----------------------------+
| NOT handled by kube-proxy   | <- Ingress traffic routing
+-----------------------------+
| NOT handled by kube-proxy   | <- DNS resolution (that is CoreDNS)
+-----------------------------+
| NOT handled by kube-proxy   | <- NetworkPolicy enforcement (that is CNI: Calico/Cilium)
+-----------------------------+
| NOT handled by kube-proxy   | <- Pod-to-pod routing across nodes (that is CNI overlay)
+-----------------------------+
```

### Troubleshooting Common kube-proxy Problems

| Problem | Symptom | Fix |
| :--- | :--- | :--- |
| Service ClusterIP unreachable | `curl 10.96.45.200:3000` times out from inside a pod | kube-proxy pod may be crashing — check `kubectl logs -n kube-system kube-proxy-xxxxx` |
| kube-proxy pod in CrashLoopBackOff | Logs show `failed to sync iptables rules` | Check if the node has `iptables` or `ip_tables` kernel module loaded: `lsmod | grep ip_tables` |
| IPVS mode not activating | Logs show fallback to iptables despite config change | IPVS kernel modules not loaded — run `modprobe ip_vs ip_vs_rr ip_vs_wrr ip_vs_sh` on the node |
| Stale routing after pod deletion | Traffic to deleted pod IP causes connection refused | kube-proxy sync delay — check `--iptables-sync-period` flag (default 30s); reduce to 10s for high-churn workloads |
| NodePort not accessible externally | Internal ClusterIP works but NodePort times out | Firewall or security group blocking the NodePort range (30000-32767) — open the range on the cloud provider |

> 💡 **Tip:** For high-traffic clusters like PhonePe's payment processing nodes handling 1000+ Services, switch kube-proxy to IPVS mode. IPVS uses hash tables instead of linear iptables chains — at 5000 Services, iptables packet processing can add milliseconds of latency per request while IPVS stays at sub-millisecond.

> 📌 **Remember:** kube-proxy does not handle Ingress traffic. It only manages internal cluster Service routing (ClusterIP, NodePort, LoadBalancer backend rules). External traffic routing from the internet into the cluster is handled by the Ingress Controller (NGINX, Traefik) and the cloud provider's load balancer.

> ⚠️ **Security:** On Razorpay's production cluster, kube-proxy's iptables rules are a critical security boundary. Any node compromise that gives an attacker root access allows them to modify iptables rules directly — redirecting Service traffic to attacker-controlled pods. Use NodeRestriction admission and audit logging on the kube-proxy ConfigMap to detect tampering.

> 🔴 **Common Mistake:** Disabling kube-proxy entirely when adopting eBPF-based CNIs (like Cilium) without enabling Cilium's kube-proxy replacement mode first. Removing kube-proxy with no replacement leaves all Service ClusterIPs non-functional — a full cluster networking outage. Always enable `kubeProxyReplacement: strict` in Cilium config before removing the kube-proxy DaemonSet.
===
---
term: Kubelet
slug: kubelet
cluster: kubernetes
---
The primary node agent in Kubernetes that runs on every worker node, responsible for ensuring containers described in PodSpecs are running, healthy, and reporting status back to the control plane.

+++
## Kubelet — Extended Technical Detail

### What is the Kubelet in Simple Terms?

Think of the kubelet as the **local manager on every worker node**. The Kubernetes control plane (API server) sends orders — "run this pod with these containers." The kubelet on each node receives those orders and makes sure they are actually executed on that specific machine.

```text
+------------------------------------------+
| Kubernetes API Server                    | <- Control plane — issues PodSpecs
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Kubelet (on each worker node)            | <- Watches API, enforces PodSpecs locally
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Container Runtime (containerd)           | <- Actually starts/stops containers
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Running Pod                              | <- Final result: container is alive
+------------------------------------------+
```

### What the Kubelet Does (Reconciliation Loop)

The kubelet runs a continuous reconciliation loop — comparing the desired state from the API server against the actual state on the node:

| Step | Action |
|:--- |:--- |
| 1. Watch | Polls the API server for PodSpecs assigned to its node |
| 2. Pull | Pulls container images if not already cached on the node |
| 3. Start | Starts containers via the container runtime (containerd) |
| 4. Probe | Runs liveness and readiness probes at configured intervals |
| 5. Report | Sends pod status updates back to the API server |
| 6. Evict | Evicts pods when the node hits memory or disk pressure thresholds |

### How to Check Kubelet Status on a Node

```bash
# SSH into a worker node
ssh rahul@mumbai-prod-node-1

# Check if kubelet service is running
sudo systemctl status kubelet

# View live kubelet logs (last 10 minutes)
sudo journalctl -u kubelet -f --since "10 minutes ago"

# Check kubelet version and config
kubelet --version
sudo cat /var/lib/kubelet/config.yaml
```

### Node NotReady — The Most Common Kubelet Issue

```bash
# Spot a NotReady node from the control plane
kubectl get nodes
# NAME                    STATUS     ROLES    AGE
# mumbai-prod-node-1      Ready      <none>   12d
# mumbai-prod-node-2      NotReady   <none>   12d   <- problem node

# Get details on why it is NotReady
kubectl describe node mumbai-prod-node-2
# Look for these conditions at the bottom:
# MemoryPressure    False
# DiskPressure      True   <- disk is full
# PIDPressure       False
# Ready             False  <- kubelet stopped reporting

# SSH into the node and restart kubelet
ssh rahul@10.0.1.51
sudo systemctl restart kubelet
sudo systemctl status kubelet
```

### Kubelet Eviction — When Nodes Run Low on Resources

The kubelet automatically evicts pods when the node hits resource pressure thresholds. These defaults can be tuned in the kubelet config:

```yaml
# /var/lib/kubelet/config.yaml — kubelet eviction thresholds
evictionHard:
  memory.available: "200Mi"      # Evict pods if less than 200Mi RAM free
  nodefs.available: "10%"        # Evict if disk drops below 10%
  nodefs.inodesFree: "5%"        # Evict if inodes drop below 5%
evictionSoft:
  memory.available: "500Mi"      # Warn first, then evict after grace period
evictionSoftGracePeriod:
  memory.available: "1m30s"      # Give pods 90 seconds before forced eviction
```

### Kubelet Probes — How Pods Get Health-Checked

The kubelet is responsible for running three types of probes against containers:

```text
+---------------------------+     +---------------------------+     +---------------------------+
| Liveness Probe            |     | Readiness Probe           |     | Startup Probe             |
|                           |     |                           |     |                           |
| Is the app still alive?   |     | Is the app ready to recv  |     | Did the app start OK?     |
| Fail -> kubelet restarts  |     | traffic? Fail -> removed  |     | Replaces liveness during  |
| the container             |     | from Service endpoints    |     | slow init containers      |
+---------------------------+     +---------------------------+     +---------------------------+
```

```yaml
# Example: all three probes on a Razorpay payment API container
containers:
  - name: payment-api
    image: registry.razorpay.in/payment-api:v2.4.1
    startupProbe:
      httpGet:
        path: /healthz
        port: 8080
      failureThreshold: 30        # Allow up to 30 x 10s = 5 minutes to start
      periodSeconds: 10
    livenessProbe:
      httpGet:
        path: /healthz
        port: 8080
      initialDelaySeconds: 5
      periodSeconds: 15
      failureThreshold: 3         # Restart container after 3 consecutive failures
    readinessProbe:
      httpGet:
        path: /ready
        port: 8080
      periodSeconds: 10
      failureThreshold: 2         # Remove from load balancer after 2 failures
```

### Kubelet Troubleshooting Reference

| Symptom | Likely Cause | Fix |
|:--- |:--- |:--- |
| Node shows `NotReady` | Kubelet crashed or lost API connectivity | `systemctl restart kubelet` on the node |
| `DiskPressure` on node | `/var/lib/kubelet` or `/var/log` full | Clear old images: `crictl rmi --prune` |
| `MemoryPressure` on node | Too many pods, no resource limits set | Add LimitRange to namespaces |
| Pods evicted unexpectedly | Kubelet hit eviction threshold | Check `kubectl describe node` for pressure conditions |
| `container runtime is down` | containerd service crashed | `systemctl restart containerd` then `systemctl restart kubelet` |

> 📌 **Remember:** If a node shows `NotReady`, the kubelet on that node has either crashed or lost connectivity to the API server. SSH into the node and run `sudo systemctl status kubelet` immediately — do not wait for the node to self-recover.

> ⚠️ **Security:** The kubelet exposes port 10250 (read-write API). Unauthorized access to port 10250 gives full control over every pod on that node — including exec into running containers. Always firewall this port and restrict access to the API server and monitoring agents only. Port 10255 (read-only, deprecated) should be disabled entirely.

> 💡 **Tip:** On Hotstar-scale clusters running 500+ nodes, kubelet log noise can be overwhelming. Use `sudo journalctl -u kubelet --since "5 minutes ago" | grep -E "ERROR|WARN|evict"` to filter signal from noise fast during an incident.

> 🔴 **Common Mistake:** Restarting a node to fix a NotReady status without first draining it. Always run `kubectl drain mumbai-prod-node-2 --ignore-daemonsets --delete-emptydir-data` before rebooting a node — otherwise all pods on it are hard-killed with no graceful termination.
===
---
term: LimitRange
slug: kubernetes-limitrange
cluster: kubernetes
---
A namespace-scoped policy that sets default, minimum, and maximum resource constraints for individual containers and pods within a namespace. While ResourceQuota caps the total consumption of a namespace, LimitRange enforces boundaries at the per-container level — automatically injecting default requests/limits into pods that don't specify them.

+++
## LimitRange — Guardrails for Individual Containers

### LimitRange vs ResourceQuota — The Key Difference

These two objects are complementary, not competing. Use both together:

```text
+--------------------------------------------+
| ResourceQuota                              | <- Namespace ceiling
| "This entire namespace can use at most     |
|  32 CPU and 64Gi memory total"             |
+--------------------------------------------+
                      |
                      v
+--------------------------------------------+
| LimitRange                                 | <- Per-container guardrails
| "Each individual container must use        |
|  between 100m and 4 CPU"                   |
+--------------------------------------------+
```

ResourceQuota without LimitRange means a single container could claim all 32 CPU at once. LimitRange without ResourceQuota means you have per-container safety but no namespace ceiling. A Razorpay payments namespace running 30 microservices needs both.

### A Production-Grade LimitRange

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: payments-container-limits
  namespace: payments-prod
spec:
  limits:
    # ── Per Container Limits ──
    - type: Container
      default:                     # Auto-injected limits if container specifies none
        cpu: "500m"
        memory: "512Mi"
      defaultRequest:              # Auto-injected requests if container specifies none
        cpu: "100m"
        memory: "128Mi"
      max:                         # No container can exceed this ceiling
        cpu: "4"
        memory: "8Gi"
      min:                         # No container can go below this floor
        cpu: "50m"
        memory: "64Mi"

    # ── Per Pod Limits ──
    - type: Pod
      max:
        cpu: "8"                   # Total CPU across all containers in one pod
        memory: "16Gi"

    # ── Per PersistentVolumeClaim Limits ──
    - type: PersistentVolumeClaim
      max:
        storage: 100Gi             # No single PVC can claim more than 100Gi
      min:
        storage: 1Gi
```

### The Auto-Injection Superpower

The most underused feature of LimitRange: if a pod is created **without** resource requests or limits, the kubelet automatically injects the `default` and `defaultRequest` values from the LimitRange before scheduling.

```text
+------------------------------------------+
| Developer submits pod with no resources  | <- Simple spec, no resources block
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Kubernetes Admission Controller          | <- Intercepts the create request
| checks namespace LimitRange             |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| LimitRange auto-injects defaults         | <- requests: 100m CPU, 128Mi RAM
|                                          |    limits:   500m CPU, 512Mi RAM
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Pod scheduled with safe resource bounds  | <- Protects the node and other pods
+------------------------------------------+
```

Before and after auto-injection in practice:

```yaml
# Developer submits this minimal pod spec — no resources block at all:
containers:
  - name: api
    image: registry.razorpay.in/api:v2.1

# Kubernetes applies LimitRange and the pod actually runs as:
containers:
  - name: api
    image: registry.razorpay.in/api:v2.1
    resources:
      requests:
        cpu: "100m"        # <- Auto-injected from defaultRequest
        memory: "128Mi"    # <- Auto-injected from defaultRequest
      limits:
        cpu: "500m"        # <- Auto-injected from default
        memory: "512Mi"    # <- Auto-injected from default
```

### Validating LimitRange Is Working

```bash
# Inspect the active LimitRange in a namespace
kubectl describe limitrange payments-container-limits -n payments-prod

# Deploy a pod without any resource spec
kubectl run test-pod --image=nginx -n payments-prod

# Verify LimitRange injected defaults
kubectl get pod test-pod -n payments-prod -o yaml | grep -A 12 resources:
# Should show auto-injected cpu and memory values

# Check if a pod was rejected for violating min/max
kubectl get events -n payments-prod | grep LimitRangeError

# Clean up test pod
kubectl delete pod test-pod -n payments-prod
```

### LimitRange Troubleshooting Reference

| Symptom | Likely Cause | Fix |
|:--- |:--- |:--- |
| Pod rejected: `exceeds max limit` | Container requests exceed LimitRange max | Lower the container's resource request or raise LimitRange max |
| Pod rejected: `below min limit` | Container request set too low | Remove the explicit request and let LimitRange inject defaults |
| LimitRange not injecting defaults | Pod already specifies resources explicitly | LimitRange only injects when the field is completely absent |
| OOMKilled after LimitRange applied | Default memory limit is too low for the workload | Increase `default.memory` in LimitRange or set explicit limits on that container |
| All pods in namespace failing admission | `default.cpu` exceeds `max.cpu` | Fix the LimitRange — default must be ≤ max |

> 💡 **Tip:** LimitRange is especially useful when onboarding new teams onto a shared cluster at CRED or Zerodha. New engineers can write simple pod specs without worrying about resource tuning — LimitRange ensures they always get sane defaults and cannot accidentally starve neighbouring services.

> 🔴 **Common Mistake:** Setting `max.cpu` in LimitRange lower than the `default.cpu` value. This creates an impossible constraint — the auto-injected default immediately violates the max, and every pod without explicit resources is rejected at admission. Always verify: `default ≤ max` and `defaultRequest ≤ default`.

> 📌 **Remember:** LimitRange is namespace-scoped. You must create one per namespace that needs guardrails. A LimitRange in `payments-prod` has zero effect on pods in `orders-prod`.

> ⚠️ **Security:** Without a LimitRange, any pod in a namespace can consume unbounded CPU and memory — one misconfigured deployment can starve every other service on the node. Always apply a LimitRange to every production namespace before allowing teams to deploy.
===
---
term: Mutual TLS (mTLS)
slug: mtls-service-mesh
cluster: kubernetes
---
A two-way TLS authentication protocol where both the client and the server verify each other's identity before any communication begins. In a service mesh, mTLS is automatically applied between all services without application code changes.

+++
### What is Mutual TLS

Regular TLS is one-sided. When your browser connects to a bank website, you verify the bank's identity (via its certificate) but the bank does not cryptographically verify yours. Mutual TLS adds the other direction - both sides verify each other.

    Regular TLS:
    Client connects → verifies Server certificate → encrypted tunnel
    Server does NOT verify Client identity

    Mutual TLS:
    Client connects → verifies Server certificate
    Server verifies Client certificate → encrypted tunnel
    Both sides authenticated before any data flows

### Why mTLS Matters Inside Kubernetes

Without mTLS, traffic between pods inside a Kubernetes cluster is plain text. Anyone with access to the cluster network - a compromised pod, a misconfigured network policy, a malicious container - can read that traffic.

    Without mTLS:
    orders-service → (plain HTTP, readable by anyone) → payments-service

    With mTLS:
    orders-service → (encrypted, both sides verified) → payments-service

At Zerodha, internal services pass financial transaction data between them. Without mTLS, that data travels in plain text on the internal Kubernetes network - a serious compliance and security risk.

### How mTLS Works Without Touching Your Code

The service mesh handles mTLS in the sidecar proxies. Your application code opens a plain HTTP connection to the target service. The sidecar intercepts that connection and performs the mTLS handshake with the target service's sidecar - transparently.

    Your app: opens plain HTTP to payments-service:8080
          |
    Your sidecar: intercepts, holds a cert from mesh CA
          |
    mTLS handshake: your sidecar verifies payments-service sidecar cert
          |              payments-service sidecar verifies your cert
          |
    Encrypted tunnel established between sidecars
          |
    payments-service sidecar: decrypts, delivers plain HTTP to payments app

Neither application knows about the mTLS handshake. Neither application code changes.

### Configuring mTLS in Istio

```yaml
## Enforce mTLS across the entire production namespace
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    mode: STRICT   ## only encrypted traffic accepted
```

Two modes:

    STRICT:      only mTLS traffic accepted, plain HTTP rejected
    PERMISSIVE:  both mTLS and plain HTTP accepted

Use PERMISSIVE during migration (some services may not have sidecars yet). Switch to STRICT once all services have sidecars injected.

### Certificate Management

Istio manages its own Certificate Authority (CA) built into istiod. Certificates are:
* Issued automatically when a pod starts
* Rotated every 24 hours automatically
* Tied to the Kubernetes Service Account identity of the pod

You never manage these certificates manually.

> 📌 **Remember:** mTLS in a service mesh encrypts the connection between sidecars - not between applications. Your application still opens plain HTTP. The encryption tunnel is between the two sidecar proxies. This is why no code changes are needed.

> ⚠️ **Security:** Never enable STRICT mTLS on an existing cluster without first verifying all pods in the namespace have sidecars injected. Any pod without a sidecar will immediately lose the ability to communicate with other services in the namespace.
===
---
term: Namespace
slug: namespace
cluster: kubernetes
---
A Kubernetes mechanism for partitioning cluster resources into isolated virtual segments. Namespaces allow multiple teams, projects, or environments to share the same physical cluster while maintaining logical separation of workloads, access controls, and resource quotas. They do not provide network isolation by themselves — that requires Network Policies.

+++
## Namespace — Splitting One Cluster into Many Worlds

### The Real-World Analogy

Think of a Kubernetes cluster as an office building. Namespaces are the individual company floors. Different teams share the same physical building (cluster resources) but have their own locked floors, separate directories (service discovery), and different access cards (RBAC).

```text
+------------------------------------------+
| Cluster: mumbai-prod-cluster             |
+------------------------------------------+
         |           |           |
         v           v           v
+-------------+ +-----------+ +-----------+
| frontend-   | | backend-  | | monitoring|
| team        | | team      | |           |
|             | |           | |           |
| web-app-1   | | api-svc-1 | | prometheus|
| web-svc     | | db-secret | | grafana   |
+-------------+ +-----------+ +-----------+
         |
         v
+------------------------------------------+
| kube-system  (Kubernetes internals)      | <- Never delete anything here
| coredns, kube-proxy, metrics-server      |
+------------------------------------------+
```

### Default Namespaces That Ship with Kubernetes

| Namespace | Purpose | Touch it? |
|:--- |:--- |:--- |
| `default` | Where workloads go if you don't specify a namespace | Avoid for production — too easy to create clutter |
| `kube-system` | Kubernetes control plane components (DNS, proxy, scheduler) | Never delete anything here |
| `kube-public` | Publicly readable cluster data, rarely used | Leave it alone |
| `kube-node-lease` | Node heartbeat tracking objects | Leave it alone |

> 🔴 **Common Mistake:** Running everything in the `default` namespace in production. One accidental `kubectl delete pod --all` with no `-n` flag wipes your entire production workload. Use dedicated namespaces per team or environment — always.

### Creating and Switching Namespaces

```bash
# Create a namespace imperatively
kubectl create namespace payments-team

# Or with a manifest (preferred for GitOps workflows)
kubectl apply -f - <<EOF
apiVersion: v1
kind: Namespace
metadata:
  name: payments-team
  labels:
    team: payments
    environment: production
EOF

# Run commands scoped to a specific namespace
kubectl get pods -n payments-team

# Set your kubeconfig default namespace so you stop typing -n every time
kubectl config set-context --current --namespace=payments-team

# Confirm which namespace your context is using
kubectl config view --minify | grep namespace
```

### What Namespaces Isolate — and What They Don't

```text
+------------------------------------------+
| Namespaces DO isolate:                   |
|                                          |
|  * Resource names (two teams can each   |
|    have a Service called api-svc)        |
|  * RBAC policies (dev access to         |
|    frontend-team only)                   |
|  * ResourceQuotas (cap backend-team     |
|    to 16 CPU total)                      |
|  * Secrets and ConfigMaps               |
+------------------------------------------+

+------------------------------------------+
| Namespaces do NOT isolate:               |
|                                          |
|  * Network traffic — pods in different  |
|    namespaces can still talk freely      |
|  * Node assignment — all namespaces     |
|    share the same physical nodes         |
|  * StorageClasses, Nodes, PVs —        |
|    these are cluster-scoped             |
+------------------------------------------+
```

> 📌 **Remember:** For true network isolation between namespaces, you need NetworkPolicies with a deny-all default rule. Namespaces alone are organizational containers — they provide zero network security.

### Attaching a ResourceQuota to a Namespace

This is how Zerodha's platform team prevents one trading service team from consuming all cluster resources:

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: payments-team-quota
  namespace: payments-team
spec:
  hard:
    requests.cpu: "8"          # Total CPU requests across all pods in this namespace
    requests.memory: 16Gi      # Total memory requests
    limits.cpu: "16"           # Total CPU limits ceiling
    limits.memory: 32Gi        # Total memory limits ceiling
    pods: "50"                 # Maximum number of pods allowed
    secrets: "20"              # Maximum number of Secrets
    services: "10"             # Maximum number of Services
```

```bash
# Check current quota usage vs limits
kubectl describe quota payments-team-quota -n payments-team

# Output:
# Resource          Used    Hard
# --------          ----    ----
# limits.cpu        6       16
# limits.memory     12Gi    32Gi
# pods              18      50
```

### Cross-Namespace Service Discovery

Namespaces create separate DNS zones. Services in different namespaces are still reachable, but require the full DNS name:

```bash
# Short name — only works within the SAME namespace
curl http://api-svc:8080

# Full DNS name — works from ANY namespace in the cluster
curl http://api-svc.backend-team.svc.cluster.local:8080

# Format: <service-name>.<namespace>.svc.cluster.local:<port>

# Real examples:
curl http://payment-service.payments-team.svc.cluster.local:8080
curl http://redis.cache.svc.cluster.local:6379
curl http://postgres-0.postgres.production.svc.cluster.local:5432
```

> 🔴 **Common Mistake:** Using the short service name from a different namespace and wondering why the connection times out. `curl http://api-svc` from `frontend-team` tries to resolve `api-svc` in the `frontend-team` namespace — and finds nothing. Always use the full DNS name for cross-namespace communication.

> 💡 **Tip:** Use namespace labels consistently (`team: payments`, `environment: production`) from day one. Monitoring tools like Prometheus and log aggregators like Loki use these labels to automatically scope metrics and logs per team — retroactively adding labels to a cluster with 30+ namespaces is painful.

> ⚠️ **Security:** Apply a default deny-all NetworkPolicy to every new namespace immediately after creation. This forces engineers to explicitly declare which services can communicate — preventing accidental data exposure between payment and analytics namespaces on a CRED-scale shared cluster.
===
---
term: OOMKilled
slug: oomkilled
cluster: kubernetes
---
A pod termination status in Kubernetes that occurs when a container exceeds its configured memory limit, causing the Linux kernel to forcefully terminate the process. Exit code is always 137.

+++
## OOMKilled — Extended Technical Detail

### What Does OOMKilled Mean in Simple Terms?

OOM stands for **Out Of Memory**. When your container tries to use more RAM than its configured limit, the Linux kernel steps in and forcefully kills the process — no warning, no graceful shutdown. Think of it like a security guard at a Swiggy data centre saying: "You were allocated 512MB of memory, you tried to take 800MB, you are out."

```text
+------------------------------------------+
| Container Memory Limit: 512Mi            | <- Set in deployment.yaml
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Container reaches 512Mi usage            | <- Memory pressure event
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Linux kernel sends SIGKILL (signal 9)    | <- Instant hard kill, no grace period
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Pod status: OOMKilled, Exit Code: 137    | <- Kubelet reports to API server
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Kubelet restarts the container           | <- If restartPolicy: Always (default)
+------------------------------------------+
```

### Why Exit Code 137?

137 = 128 + 9. In Linux, when a process is killed by a signal, the exit code is 128 + signal number. Signal 9 is `SIGKILL` — the kernel's hard kill signal. Unlike `SIGTERM` (signal 15, graceful shutdown), `SIGKILL` cannot be caught, blocked, or ignored by the process.

| Signal | Number | Exit Code | Meaning |
|:--- |:--- |:--- |:--- |
| SIGTERM | 15 | 143 | Graceful shutdown requested — app can handle it |
| SIGKILL | 9 | 137 | Hard kill by kernel — OOMKilled or `kill -9` |
| SIGSEGV | 11 | 139 | Segmentation fault — bad memory access in app code |

### How to Confirm OOMKilled

```bash
# Describe the pod and look for OOMKilled under Last State
kubectl describe pod api-server-7d9f8b-xkp2q -n production

# Look for this exact block in the output:
# Last State:     Terminated
#   Reason:       OOMKilled
#   Exit Code:    137
#   Started:      Mon, 12 Feb 2024 14:22:01 +0530
#   Finished:     Mon, 12 Feb 2024 14:22:01 +0530

# Quick one-liner to extract exit code directly
kubectl get pod api-server-7d9f8b-xkp2q -n production \
  -o jsonpath='{.status.containerStatuses[0].lastState.terminated.exitCode}'
# Output: 137

# Check all pods in a namespace for recent OOMKills
kubectl get pods -n production -o json | \
  jq '.items[] | select(.status.containerStatuses[]?.lastState.terminated.reason=="OOMKilled") | .metadata.name'
```

### Correct Memory Configuration

```yaml
# deployment.yaml — correct memory resource configuration
containers:
  - name: api-server
    image: registry.razorpay.in/api-server:v2.4.1
    resources:
      requests:
        memory: "256Mi"    # Minimum guaranteed memory reserved on the node
        cpu: "200m"
      limits:
        memory: "512Mi"    # Hard ceiling — exceed this = OOMKilled instantly
        cpu: "1000m"
```

```text
+-----------------------------+
| limits.memory: 512Mi        | <- Hard ceiling — kernel kills at this threshold
+-----------------------------+
| requests.memory: 256Mi      | <- Guaranteed reservation on the node
+-----------------------------+
| Actual usage: varies        | <- Should stay between request and limit
+-----------------------------+
```

### How to Find the Right Memory Limit

Never guess memory limits. Observe real usage first, then add headroom:

```bash
# Watch live memory usage across all pods in a namespace
kubectl top pods -n production

# Sort by memory descending to find the biggest consumers
kubectl top pods -n production --sort-by=memory

# Get a specific pod's current memory usage
kubectl top pod api-server-7d9f8b-xkp2q -n production

# Formula: set limit = peak observed usage + 30% headroom
# Example: peak = 380Mi -> limit = 380 * 1.3 = ~500Mi -> round up to 512Mi
```

### Language-Specific Memory Tuning

OOMKills are especially common for runtimes that manage their own heap and do not respect container memory limits automatically:

```bash
# Node.js — heap limit defaults to ~1.5GB regardless of container limit
# Set max-old-space-size to 75-80% of your memory limit
# Container limit: 512Mi -> Node heap max: 400MB
containers:
  - name: node-api
    image: registry.razorpay.in/node-api:v3.1.0
    env:
      - name: NODE_OPTIONS
        value: "--max-old-space-size=400"
    resources:
      limits:
        memory: "512Mi"

# Java — JVM sets heap to 25% of total system RAM, not container limit
# Use XX:MaxRAMPercentage instead of -Xmx for container-aware heap sizing
containers:
  - name: java-service
    image: registry.hotstar.com/stream-api:v1.8.2
    env:
      - name: JAVA_OPTS
        value: "-XX:MaxRAMPercentage=75.0"
    resources:
      limits:
        memory: "2Gi"
```

### OOMKilled Troubleshooting Reference

| Symptom | Likely Cause | Fix |
|:--- |:--- |:--- |
| Exit code 137, reason OOMKilled | Memory limit set too low | Run `kubectl top pod`, measure peak, add 30% headroom |
| OOMKill on every deploy despite high limit | Memory leak in application code | Profile the app — heap grows unbounded |
| OOMKill only under traffic spikes | Limit too tight for peak load | Use HPA to scale out before memory pressure hits |
| Node-level OOMKill (whole node) | No memory limits set on pods | Apply LimitRange to all namespaces immediately |
| Java app OOMKilled despite large limit | JVM heap not bounded to container | Add `-XX:MaxRAMPercentage=75.0` to JAVA_OPTS |

> 💡 **Tip:** For Node.js apps, always set `NODE_OPTIONS=--max-old-space-size` to 75–80% of your memory limit. A container limited to 512Mi should have `--max-old-space-size=400` — this lets Node.js trigger its own GC before the kernel kills the process.

> 🔴 **Common Mistake:** Setting `limits.memory` equal to `requests.memory` with zero headroom. Any traffic spike or GC pause that pushes usage even 1MB over the limit will OOMKill the pod instantly. Always set limits at least 30–50% above requests.

> 📌 **Remember:** OOMKilled pods restart immediately if `restartPolicy: Always` (the default). If your pod is in CrashLoopBackOff with exit code 137, the fix is almost always to raise the memory limit — not to keep restarting it.

> ⚠️ **Security:** If a container is repeatedly OOMKilled despite seemingly reasonable limits, investigate for a memory leak or an injection attack that is causing unbounded data accumulation. Sudden memory spikes that trigger OOMKills on Zerodha-scale trading platforms during market open are often the first indicator of a runaway query or payload exploit.
===
---
term: PersistentVolumeClaim
slug: persistentvolumeclaim
cluster: kubernetes
---
A user's formal request for storage in Kubernetes that binds to an available PersistentVolume, abstracting the underlying storage provider and allowing pods to consume durable storage independently of their own lifecycle.

+++
## PersistentVolumeClaim — Extended Technical Detail

### What is a PVC in Simple Terms?

Think of a PersistentVolume (PV) as a physical hard drive in the data centre. A PersistentVolumeClaim (PVC) is your **ticket to reserve that hard drive** for your pod. You say "I need 50GB of fast SSD storage" and Kubernetes finds a matching PV and binds them together.

### PVC Lifecycle

```text
+------------------------------------------+
| Admin creates PersistentVolume           | <- Static provisioning, or StorageClass
| (or StorageClass auto-provisions one)    |    handles this automatically
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Developer creates PersistentVolumeClaim  | <- Specifies size, access mode,
| (requests storage size + type)           |    and StorageClass
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Kubernetes binds PVC to matching PV      | <- Binding is exclusive — one PVC
|                                          |    to one PV only
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Pod mounts the PVC as a volume           | <- Pod references PVC by name
|                                          |    in its volumes spec
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Data persists even if pod restarts       | <- Survives pod deletion, rescheduling,
| or gets deleted                          |    and node replacement
+------------------------------------------+
```

### Access Modes Explained

```text
+------------------------+    +------------------------+    +------------------------+
| ReadWriteOnce (RWO)    |    | ReadOnlyMany (ROX)     |    | ReadWriteMany (RWX)    |
|                        |    |                        |    |                        |
| One node can read      |    | Many nodes can read    |    | Many nodes can read    |
| and write              |    | simultaneously         |    | AND write              |
|                        |    |                        |    |                        |
| Use for: databases     |    | Use for: static        |    | Use for: shared file   |
| (MySQL, Postgres)      |    | config, read caches    |    | storage (NFS, EFS)     |
+------------------------+    +------------------------+    +------------------------+
```

### Example PVC and Pod

```yaml
# pvc.yaml — request 50GB SSD storage for a MySQL database
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-data-pvc
  namespace: production
spec:
  accessModes:
    - ReadWriteOnce         # Only one node can mount this for read-write
  storageClassName: gp3-encrypted
  resources:
    requests:
      storage: 50Gi
---
# pod.yaml — mount the PVC inside the MySQL container
spec:
  containers:
    - name: mysql
      image: mysql:8.0
      volumeMounts:
        - name: mysql-storage
          mountPath: /var/lib/mysql   # MySQL data directory inside the container
  volumes:
    - name: mysql-storage
      persistentVolumeClaim:
        claimName: mysql-data-pvc     # Reference the PVC by name
```

### StorageClass and Dynamic Provisioning

Most production clusters use dynamic provisioning — no admin needs to pre-create PVs. The StorageClass defines the provisioner and disk type:

```yaml
# storageclass.yaml — production-grade encrypted SSD StorageClass for AWS
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3-encrypted
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  encrypted: "true"
  iops: "3000"
  throughput: "125"
reclaimPolicy: Retain           # CRITICAL: Retain disk after PVC deletion
allowVolumeExpansion: true      # Allow resizing without pod restart
volumeBindingMode: WaitForFirstConsumer  # Provision in the same AZ as the pod
```

> 💡 **Tip:** Always use a StorageClass with `reclaimPolicy: Retain` for production databases. This prevents the underlying disk from being automatically deleted if the PVC is accidentally removed. You can always manually delete the PV after confirming the data is no longer needed.

### Checking PVC Status and Binding

```bash
# List all PVCs across all namespaces
kubectl get pvc -A

# Check PVC binding status and which PV it's bound to
kubectl get pvc mysql-data-pvc -n production
# NAME             STATUS   VOLUME                                     CAPACITY   ACCESS MODES
# mysql-data-pvc   Bound    pvc-3a8f2c1d-4b5e-11ee-9a2f-0a1b2c3d4e5f   50Gi       RWO

# Describe for full details including events
kubectl describe pvc mysql-data-pvc -n production

# Check if PV is retained after PVC deletion
kubectl get pv | grep Released
# A Released PV can be manually reclaimed and rebound
```

### Resizing a PVC

```bash
# Step 1: Edit the PVC to request more storage (StorageClass must allow expansion)
kubectl patch pvc mysql-data-pvc -n production \
  -p '{"spec":{"resources":{"requests":{"storage":"100Gi"}}}}'

# Step 2: The CSI driver expands the underlying disk automatically
# Step 3: Verify the resize completed
kubectl get pvc mysql-data-pvc -n production
# Capacity should now show 100Gi
```

### Troubleshooting Common PVC Problems

| Problem | Symptom | Fix |
| :--- | :--- | :--- |
| PVC stuck in Pending | `STATUS: Pending` indefinitely | No matching PV or StorageClass — check `kubectl describe pvc` events for the exact mismatch |
| Pod stuck in ContainerCreating | Pod never starts | PVC is not yet bound — check `kubectl get pvc` and ensure STATUS is Bound |
| PVC deleted, data lost | Data unrecoverable | StorageClass had `reclaimPolicy: Delete` — switch to `Retain` for all production StorageClasses |
| PVC resize fails | Capacity unchanged after patch | StorageClass does not have `allowVolumeExpansion: true` — update the StorageClass and retry |
| Wrong AZ binding | Pod and PV in different AZs | Set `volumeBindingMode: WaitForFirstConsumer` on StorageClass to pin PV to pod's AZ |

> 🔴 **Common Mistake:** Using `accessModes: ReadWriteMany` for databases. Most cloud block storage (AWS EBS, GCP Persistent Disk) does not support RWX mode — the PVC will stay in Pending forever. Use RWX only for shared file storage like NFS or AWS EFS.

> ⚠️ **Security:** Never store Kubernetes Secrets or TLS certificates inside a PVC. Use the Secret object or an external secrets manager (AWS Secrets Manager, Vault). A PVC with `ReadWriteMany` on a shared NFS mount means every pod in the cluster with the right claim can read every file on that volume.

> 📌 **Remember:** A PVC is namespace-scoped, but a PV is cluster-scoped. A PVC in `payments-prod` can only bind to a cluster-level PV — it cannot bind to a PV in another namespace. This is why StorageClass dynamic provisioning exists: it creates a fresh PV per PVC automatically without admin involvement.
===
---
term: Pod
slug: pod
cluster: kubernetes
---
The smallest deployable unit in Kubernetes — a group of one or more containers that share the same network namespace, storage volumes, and lifecycle. Every container in Kubernetes runs inside a pod, and every pod gets its own unique IP address inside the cluster.

+++
## Pod — The Building Block of Everything in Kubernetes

### What is a Pod in Simple Terms?

Before Kubernetes, you ran Docker containers directly. In Kubernetes, you never run a container directly — you always run a Pod, which wraps the container. Think of a Pod as a small wrapper that says: here is my container, here is the network it uses, here is the storage it needs, and here is how healthy it should stay.

Every single workload in Kubernetes — whether it is a web server, a database, a batch job, or a background worker — runs as a pod.

```text
+------------------------------------------+
| Pod  IP: 10.244.1.15                     |
|                                          |
|  +------------------+                   |
|  | Container        |  (your app)       |
|  | nginx:1.25       |                   |
|  | port 80          |                   |
|  +------------------+                   |
|                                          |
|  Shared storage volumes                  |
|  Shared network namespace                |
|  Shared lifecycle                        |
+------------------------------------------+
          |
          | Scheduled onto
          v
+------------------------------------------+
| Worker Node (mumbai-prod-node-1)         |
+------------------------------------------+
```

### Why Pods Exist — The Problem They Solve

Some applications need two processes to run together and share resources. A web server and a log shipping agent for example. They need to share the same log files on disk. Running them as separate Docker containers on separate IPs makes sharing files complicated.

A Pod solves this — put both containers in the same pod and they automatically share the same filesystem volumes and the same localhost network. The log agent reads files written by the web server directly.

```text
+------------------------------------------+
| Pod (10.244.1.15)                        |
|                                          |
|  +------------------+                   |
|  | nginx container  |  writes logs      |
|  | port 80          |  to /var/log      |
|  +------------------+                   |
|          |                               |
|          | shared volume (/var/log)      |
|          v                               |
|  +------------------+                   |
|  | fluentd sidecar  |  reads logs       |
|  | (log shipper)    |  from /var/log    |
|  +------------------+                   |
|                                          |
| Both containers talk via localhost       |
| Both share the same IP address           |
+------------------------------------------+
```

### Pod Lifecycle — What Happens From Creation to Deletion

```text
+------------------------------------------+
| Pending                                  |
| Pod accepted, waiting for a node         |
| Containers not started yet               |
| Image being pulled, resources reserved   |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Running                                  |
| Pod is on a node                         |
| At least 1 container is actively running |
+------------------------------------------+
                    |
          +---------+---------+
          |                   |
          v                   v
+------------------+  +------------------+
| Succeeded        |  | Failed           |
| All containers   |  | At least one     |
| exited with 0    |  | container exited |
| (batch jobs)     |  | with non-zero    |
+------------------+  +------------------+
```

There is also a special state:

```text
+------------------------------------------+
| Unknown                                  |
| Node lost contact with API server        |
| Node is likely down or unreachable       |
+------------------------------------------+
```

### A Complete Pod Specification Explained

You rarely create pods directly — you use Deployments. But understanding the full pod spec is essential because Deployments wrap this exact structure.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: payment-api
  namespace: production
  labels:
    app: payment-api        # Labels are how Services find this pod
    version: v3.1.0
    team: payments
spec:
  # -- Container Definition --------------------------
  containers:
    * name: payment-api
      image: registry.razorpay.in/payment-api:v3.1.0
      ports:
        * containerPort: 8080
          name: http

      # Environment variables
      env:
        * name: NODE_ENV
          value: "production"
        * name: DB_HOST
          value: "10.0.1.50"
        * name: DB_PASSWORD     # Injected from a Secret — never hardcode passwords
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: password

      # Resource requests and limits
      resources:
        requests:
          cpu: "250m"      # Scheduler reserves this on the node
          memory: "256Mi"  # Scheduler reserves this on the node
        limits:
          cpu: "1000m"     # Container throttled if exceeded
          memory: "512Mi"  # Container killed (OOMKilled) if exceeded

      # Health checks
      readinessProbe:          # Is this pod ready to receive traffic?
        httpGet:
          path: /health
          port: 8080
        initialDelaySeconds: 10  # Wait 10s before first check
        periodSeconds: 5         # Check every 5 seconds
        failureThreshold: 3      # Remove from Service after 3 failures

      livenessProbe:           # Should Kubernetes restart this container?
        httpGet:
          path: /health
          port: 8080
        initialDelaySeconds: 20
        periodSeconds: 15
        failureThreshold: 3    # Restart container after 3 consecutive failures

      # Volume mounts — where volumes appear inside the container
      volumeMounts:
        * name: config-vol
          mountPath: /app/config
        * name: tmp-dir
          mountPath: /tmp

  # -- Volumes ---------------------------------------
  volumes:
    * name: config-vol
      configMap:
        name: payment-api-config   # Contents of this ConfigMap appear at /app/config
    * name: tmp-dir
      emptyDir: {}                 # Temporary scratch space, wiped when pod dies

  # -- Scheduling Controls ---------------------------
  serviceAccountName: payment-processor  # RBAC identity for this pod
  restartPolicy: Always                  # Always restart crashed containers
                                         # (default for Deployments)
```

### Multi-Container Pods — When to Use Them

Most pods have one container. Multi-container pods are used for specific patterns:

**Sidecar Pattern — extending the main container**

```yaml
spec:
  containers:
    * name: api-server          # Main container — the application
      image: registry.swiggy.in/api:v2.1.0
      ports:
        * containerPort: 8080

    * name: log-shipper         # Sidecar — ships logs to Elasticsearch
      image: fluent/fluent-bit:2.1
      volumeMounts:
        * name: log-vol
          mountPath: /var/log/app
  volumes:
    * name: log-vol
      emptyDir: {}              # Both containers share this volume
                                # api-server writes logs, log-shipper reads them
```

**Init Container Pattern — run setup before the main container starts**

Init containers run and complete before the main container starts. Use them for database migrations, config file generation, or waiting for a dependency to be ready.

```yaml
spec:
  initContainers:
    * name: wait-for-db         # Must complete before main container starts
      image: busybox:1.35
      command:
        * sh
        * -c
        * |
          until nc -z postgres.production 5432; do
            echo "Waiting for PostgreSQL..."
            sleep 2
          done
          echo "PostgreSQL is ready!"

    * name: run-migrations      # Runs after wait-for-db completes
      image: registry.razorpay.in/api:v3.1.0
      command: ["node", "scripts/migrate.js"]

  containers:
    * name: api                 # Only starts after BOTH init containers finish
      image: registry.razorpay.in/api:v3.1.0
      ports:
        * containerPort: 8080
```

### Why You Should Almost Never Create Pods Directly

Pods created directly (without a Deployment) are mortal — if the pod crashes or the node it runs on dies, the pod is gone forever. Kubernetes does not replace it.

```text
+------------------------------------------+
| Direct Pod (kubectl apply pod.yaml)      |
|                                          |
| Node dies   ->  Pod is GONE FOREVER      |
| Pod crashes ->  Pod is GONE FOREVER      |
| Manual reapply required every time       |
+------------------------------------------+

+------------------------------------------+
| Pod inside a Deployment                  |
|                                          |
| Node dies   ->  New pod on another node  |
| Pod crashes ->  New pod started auto     |
| Deployment always maintains desired count|
+------------------------------------------+
```

Only create bare pods for: one-off debugging sessions, short-lived test runs, or when learning Kubernetes. For everything in production, use a Deployment, StatefulSet, DaemonSet, or Job.

### How to Run and Inspect Pods

```bash
# Create a pod from a YAML file
kubectl apply -f pod.yaml

# List all pods in a namespace
kubectl get pods -n production

# List pods with their node assignment and IP addresses
kubectl get pods -n production -o wide
# NAME              READY   STATUS    NODE              IP
# payment-api-xyz   1/1     Running   mumbai-worker-1   10.244.1.15

# Watch pods in real time (useful during deployments)
kubectl get pods -n production --watch

# Get detailed information about a pod
kubectl describe pod payment-api-xyz -n production
# Shows: events, conditions, container statuses, volumes, resource usage

# Get pod logs
kubectl logs payment-api-xyz -n production

# Follow logs in real time
kubectl logs -f payment-api-xyz -n production

# Get logs from a specific container in a multi-container pod
kubectl logs payment-api-xyz -c log-shipper -n production

# Get logs from the PREVIOUS crashed container instance
kubectl logs payment-api-xyz -n production --previous

# Execute a command inside a running container
kubectl exec -it payment-api-xyz -n production -- sh

# Run a one-off debug pod and auto-delete it after exiting
kubectl run debug \
  --image=busybox:1.35 \
  -it --rm \
  -n production \
  -- sh
```

### Pod Conditions — What They Mean

```bash
# Check pod conditions
kubectl describe pod payment-api-xyz -n production | grep -A 10 Conditions

# Output:
# Conditions:
#   Type              Status
#   Initialized       True   <- init containers all completed
#   Ready             True   <- readinessProbe is passing
#   ContainersReady   True   <- all containers are running
#   PodScheduled      True   <- node was found and pod was placed

# If Ready = False, the pod is running but NOT receiving traffic
# The Service will not route requests to it until Ready = True
```

### Common Pod Status Values and What to Do

| Status | Meaning | First Step |
|:---|:---|:---|
| `Pending` | No node assigned yet | `kubectl describe pod` — check Events section for scheduling failures |
| `ContainerCreating` | Node assigned, pulling image | `kubectl describe pod` — check if image pull is failing |
| `Running` | All containers running | Normal — check readiness if traffic is not reaching it |
| `CrashLoopBackOff` | Container keeps crashing | `kubectl logs --previous` — read the crash output |
| `OOMKilled` | Container exceeded memory limit | `kubectl top pod` — measure usage and raise the memory limit |
| `ImagePullBackOff` | Cannot pull the container image | Check image name, tag, and registry credentials |
| `Terminating` | Pod is being deleted | Normal during rolling updates — stuck Terminating means a finalizer issue |
| `Evicted` | Node ran out of resources | Node memory or disk pressure — check `kubectl describe node` |

### Troubleshooting Reference

| Problem | Command |
|:---|:---|
| Pod stuck in Pending | `kubectl describe pod <name> -n <ns>` — look at Events |
| Container keeps crashing | `kubectl logs <name> -n <ns> --previous` |
| Pod running but not receiving traffic | `kubectl describe pod <name>` — check Ready condition |
| Cannot connect to a pod | `kubectl exec -it <name> -- curl localhost:8080` |
| Find which node a pod is on | `kubectl get pod <name> -o wide` |
| See all pods on a specific node | `kubectl get pods -A --field-selector spec.nodeName=<node>` |
| Check resource usage | `kubectl top pod <name> -n <ns>` |

> 📌 **Remember:** A pod getting an IP address does not mean it is ready. A pod is only ready when its `readinessProbe` passes. Until then, the Service will not route traffic to it. Always check the Ready column — `1/1` means ready, `0/1` means the container is running but the readiness probe is failing.

> 💡 **Tip:** Use `kubectl run debug --image=busybox -it --rm -- sh` to spin up a temporary debug pod inside the cluster. From inside this pod you can test DNS resolution, check connectivity to other services, and verify network policies — all from within the cluster network exactly as other pods experience it.

> 🔴 **Common Mistake:** Creating pods directly with `kubectl apply -f pod.yaml` in production. When the node dies, the pod is gone permanently. Always use a Deployment for stateless apps and a StatefulSet for stateful apps — these controllers automatically recreate pods when they are lost.

> ⚠️ **Security:** Every pod automatically gets a ServiceAccount token mounted at `/var/run/secrets/kubernetes.io/serviceaccount/token`. Any code running inside the pod can use this token to call the Kubernetes API. If your application does not need to call the Kubernetes API, set `automountServiceAccountToken: false` in the pod spec to remove the token entirely — this prevents a compromised pod from being used to query cluster state.
===
---
term: PodDisruptionBudget
slug: poddisruptionbudget
cluster: kubernetes
---
A Kubernetes policy object that limits the number of pods of a replicated application that can be simultaneously down during voluntary disruptions like node drains, cluster upgrades, or autoscaling events, ensuring minimum availability is always maintained.

+++
## PodDisruptionBudget — Extended Technical Detail

### What is a PodDisruptionBudget in Simple Terms?

When you drain a node for maintenance, Kubernetes starts evicting pods. Without a PodDisruptionBudget (PDB), it could evict ALL pods of your payments service simultaneously — causing a full outage. A PDB tells Kubernetes: **"Never take down more than 1 pod at a time. Always keep at least 2 running."**

### Voluntary vs Involuntary Disruptions

```text
+------------------------------------------+    +------------------------------------------+
| Voluntary Disruptions                    |    | Involuntary Disruptions                  |
| (PDB PROTECTS against these)             |    | (PDB CANNOT protect against these)       |
|                                          |    |                                          |
| * kubectl drain node                     |    | * Node hardware failure                  |
| * Cluster version upgrades               |    | * Out-of-memory kernel kill              |
| * Node autoscaling (scale down)          |    | * Network partition                      |
| * Manual pod eviction via API            |    | * Cloud provider AZ outage               |
+------------------------------------------+    +------------------------------------------+
```

### How a PDB Works During a Node Drain

```text
+------------------------------------------+
| Zerodha: 5 trading-api pods across nodes | <- minAvailable: 4 is set in PDB
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| kubectl drain mumbai-worker-2            | <- Operator runs maintenance drain
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Evict pod-1 (4 remaining) ALLOWED        | <- PDB check: 4 >= minAvailable(4), OK
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Evict pod-2 (3 remaining) BLOCKED        | <- PDB check: 3 < minAvailable(4), DENIED
| Kubernetes waits for pod-1 to reschedule |    Drain pauses here automatically
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| pod-1 rescheduled on worker-3 (5 again) |
| Evict pod-2 now ALLOWED (4 remaining)   | <- PDB allows eviction to resume
+------------------------------------------+
```

### Example PodDisruptionBudget

```yaml
# pdb.yaml — protect the trading API from mass evictions during drain
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: trading-api-pdb
  namespace: production
spec:
  minAvailable: 4       # Always keep at least 4 pods running
  selector:
    matchLabels:
      app: trading-api  # Targets pods with this label
```

### minAvailable vs maxUnavailable

```text
+---------------------------+          +---------------------------+
| minAvailable: 4           |          | maxUnavailable: 1         |
|                           |          |                           |
| Absolute guarantee:       |          | Relative disruption cap:  |
| at least 4 pods must be   | <------> | at most 1 pod can be down |
| Running at all times      |          | at any given time         |
|                           |          |                           |
| Good for: fixed SLA pods  |          | Good for: scaling apps    |
| (trading, payments)       |          | where replica count grows |
+---------------------------+          +---------------------------+
```

```yaml
# Alternative — cap disruptions as a percentage
spec:
  maxUnavailable: "20%"   # At most 20% of pods can be down simultaneously
  selector:
    matchLabels:
      app: trading-api
```

### Percentage-Based PDB for Auto-Scaling Services

For Hotstar-style services where replica count spikes during IPL, percentage-based PDBs scale with the deployment:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: stream-api-pdb
  namespace: streaming-prod
spec:
  minAvailable: "80%"     # Always keep 80% of pods running regardless of replica count
  selector:
    matchLabels:
      app: stream-api
```

### Checking PDB Status

```bash
# List all PDBs in a namespace
kubectl get pdb -n production

# NAME               MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
# trading-api-pdb    4               N/A               1                     12d

# ALLOWED DISRUPTIONS = current replicas - minAvailable
# If this is 0, the cluster CANNOT evict any pod from this deployment right now

# Describe for full details
kubectl describe pdb trading-api-pdb -n production

# Check if a drain is being blocked by a PDB
kubectl drain mumbai-worker-2 --ignore-daemonsets --delete-emptydir-data
# If blocked, output shows: Cannot evict pod as it would violate the pod's disruption budget
```

### Troubleshooting Common PDB Problems

| Problem | Symptom | Fix |
| :--- | :--- | :--- |
| Node drain stuck forever | `drain` command hangs, never completes | PDB `ALLOWED DISRUPTIONS` is 0 — a pod is not healthy enough to allow eviction. Fix the unhealthy pod first |
| PDB blocks cluster upgrade | Upgrade stalls on a node | Check if `minAvailable` equals replica count — reduce minAvailable by 1 temporarily |
| PDB not protecting pods | All pods evicted despite PDB | Selector `matchLabels` doesn't match pod labels — verify with `kubectl get pods -l app=trading-api` |
| Disruption budget confusing value | ALLOWED DISRUPTIONS shows 0 unexpectedly | One or more pods in the selector are not in Running state — PDB won't allow disruptions when replicas are already below threshold |
| PDB set on single-replica pod | Drain is permanently blocked | Never set `minAvailable: 1` on a Deployment with only 1 replica — scale to 2 first, then drain |

> 📌 **Remember:** PDBs only protect against **voluntary** disruptions — planned maintenance, node drains, cluster upgrades. They cannot prevent involuntary disruptions like a node crashing due to hardware failure or a kernel OOM kill.

> 💡 **Tip:** Always pair a PDB with a Deployment that has `replicas >= minAvailable + 1`. If you set `minAvailable: 5` but only have 5 replicas, `ALLOWED DISRUPTIONS` will be 0 and no node can ever be drained. The safe formula is: `replicas = minAvailable + number_of_nodes_you_drain_at_once`.

> ⚠️ **Security:** A PDB with `minAvailable: 1` on a payment processing pod means 99% of pods could be evicted simultaneously during a hostile API call to the eviction endpoint. Always combine PDBs with RBAC restrictions on `pods/eviction` for sensitive workloads.

> 🔴 **Common Mistake:** Setting `minAvailable` equal to the total replica count (e.g., `minAvailable: 5` with 5 replicas). This sets `ALLOWED DISRUPTIONS` to 0 permanently — the cluster can never drain any node, blocking all future upgrades, maintenance, and autoscaler scale-downs.
===
---
term: Prometheus
slug: prometheus
cluster: kubernetes
---
An open-source monitoring system that collects time-series metrics by scraping HTTP endpoints every 15 seconds. In Kubernetes it is the standard tool for collecting pod CPU, memory, request rates, and error rates — storing them locally and providing PromQL for querying.

+++
## Prometheus — The Metrics Engine of Every Kubernetes Cluster

### What is Prometheus in Simple Terms?

Before Prometheus, monitoring meant applications pushing metrics to a central server. Prometheus flipped this — it pulls (scrapes) metrics from your applications on a schedule. Every 15 seconds, Prometheus visits every configured target, fetches its `/metrics` endpoint, and stores the numbers in its time-series database.

At Zerodha, Prometheus scrapes 500+ pods every 15 seconds — collecting CPU usage, request latency, order processing rates, and database query times. This data powers the Grafana dashboards that SREs watch during market hours and the alerts that wake engineers up when error rates spike.

### How Prometheus Works — The Pull Model

```text
+------------------------------------------+
| Prometheus (every 15 seconds)            |
+------------------------------------------+
          |           |           |
          | HTTP GET  | HTTP GET  | HTTP GET
          | /metrics  | /metrics  | /metrics
          v           v           v
+----------+  +----------+  +-------------------+
| Pod A    |  | Pod B    |  | Node Exporter     |
| payment  |  | order    |  | (on each node)    |
| :8080    |  | :8080    |  | :9100             |
| /metrics |  | /metrics |  | /metrics          |
+----------+  +----------+  +-------------------+

Each /metrics endpoint returns:
http_requests_total{method="GET", status="200"} 47832
http_requests_total{method="POST", status="500"} 12
process_memory_bytes 268435456
```

### Installing Prometheus on Kubernetes

The standard installation is through the `kube-prometheus-stack` Helm chart which installs the full observability stack:

```bash
helm repo add prometheus-community \
  https://prometheus-community.github.io/helm-charts
helm repo update

kubectl create namespace monitoring

helm install kube-prometheus-stack \
  prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set prometheus.prometheusSpec.retention=30d \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.storageClassName=gp3 \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.resources.requests.storage=100Gi

# Verify all components are running
kubectl get pods -n monitoring
# prometheus-kube-prometheus-stack-prometheus-0    2/2  Running
# alertmanager-kube-prometheus-stack-alertmanager-0  2/2  Running
# kube-prometheus-stack-grafana-xxx               3/3  Running
# kube-prometheus-stack-kube-state-metrics-xxx    1/1  Running
# kube-prometheus-stack-node-exporter-xxx         2/2  Running (one per node)

# Access the Prometheus web UI
kubectl port-forward svc/prometheus-operated 9090:9090 -n monitoring
# Open http://localhost:9090
```

### Key Components That Come With the Stack

```text
+------------------------------------------+
| kube-state-metrics                       |
| Exposes Kubernetes object state as       |
| metrics: pod counts, deployment health,  |
| node conditions, PVC status              |
| Target: /metrics on port 8080            |
+------------------------------------------+

+------------------------------------------+
| Node Exporter (DaemonSet)                |
| Exposes host-level metrics from every    |
| node: CPU, memory, disk I/O, network,    |
| filesystem usage                         |
| Target: /metrics on port 9100 per node   |
+------------------------------------------+

+------------------------------------------+
| cAdvisor (built into kubelet)            |
| Exposes container-level metrics:         |
| container CPU, memory, filesystem        |
| Target: kubelet /metrics/cadvisor        |
+------------------------------------------+
```

### Configuring Prometheus to Scrape Your Application

Prometheus uses `ServiceMonitor` CRD objects to know which services to scrape. You do not edit Prometheus config directly:

```yaml
# Step 1 — Add /metrics endpoint to your application
# Example: Node.js with prom-client library

# In your Node.js app:
# const client = require('prom-client')
# const register = new client.Registry()
# client.collectDefaultMetrics({ register })
# app.get('/metrics', async (req, res) => {
#   res.set('Content-Type', register.contentType)
#   res.send(await register.metrics())
# })

# Step 2 — Create a ServiceMonitor to tell Prometheus about your service
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: payment-api
  namespace: production
  labels:
    release: kube-prometheus-stack  # Must match Prometheus serviceMonitorSelector
spec:
  selector:
    matchLabels:
      app: payment-api              # Selects your Service
  endpoints:
    * port: http                    # Named port on the Service
      path: /metrics                # Where metrics are exposed
      interval: 15s                 # Scrape frequency
      scrapeTimeout: 10s            # Timeout per scrape
  namespaceSelector:
    matchNames:
      * production
```

```bash
# Verify Prometheus discovered your target
kubectl port-forward svc/prometheus-operated 9090:9090 -n monitoring
# Open http://localhost:9090/targets
# Your service should appear with state=UP

# If it shows DOWN, check:
# 1. ServiceMonitor label matches Prometheus serviceMonitorSelector
# 2. Service port name matches ServiceMonitor endpoint port
# 3. /metrics endpoint returns valid Prometheus format
```

### Prometheus Storage and Retention

```bash
# Check current storage usage
kubectl exec -it prometheus-kube-prometheus-stack-prometheus-0 \
  -n monitoring -- \
  df -h /prometheus

# Check retention configuration
kubectl get prometheus kube-prometheus-stack-prometheus \
  -n monitoring -o yaml | grep retention
# retentionSize: 80GB  (delete oldest data when storage hits 80GB)
# retention: 30d        (delete data older than 30 days)

# Compact and defrag the database if it becomes slow
kubectl exec -it prometheus-kube-prometheus-stack-prometheus-0 \
  -n monitoring -- \
  promtool tsdb analyze /prometheus
```

### Essential Prometheus Operational Commands

```bash
# Check which targets Prometheus is scraping (and their health)
# http://localhost:9090/targets after port-forward

# Check active alert rules
kubectl get prometheusrule -A

# View Prometheus configuration
kubectl get secret prometheus-kube-prometheus-stack-prometheus \
  -n monitoring -o jsonpath='{.data.prometheus\.yaml\.gz}' | \
  base64 -d | gunzip

# Force Prometheus to reload configuration
kubectl exec -it prometheus-kube-prometheus-stack-prometheus-0 \
  -n monitoring -- \
  kill -HUP 1

# Check Prometheus logs for scrape errors
kubectl logs prometheus-kube-prometheus-stack-prometheus-0 \
  -n monitoring -c prometheus --tail=50 | grep -i error
```

### Troubleshooting Common Prometheus Issues

| Problem | Likely Cause | Fix |
|:---|:---|:---|
| Target shows DOWN | Pod not exposing /metrics correctly | `kubectl exec -it <pod> -- curl localhost:8080/metrics` |
| ServiceMonitor not discovered | Label selector mismatch | Check ServiceMonitor has `release: kube-prometheus-stack` label |
| High memory usage on Prometheus | Too many high-cardinality metrics | Check for label explosion: `kubectl exec prometheus -- promtool tsdb analyze /prometheus` |
| Slow queries in Grafana | Prometheus not enough memory | Increase `prometheusSpec.resources.limits.memory` in Helm values |
| Missing metrics after pod restart | Scrape interval too long | Reduce `interval: 15s` — metrics lost between restarts are normal |

> 📌 **Remember:** Prometheus stores data locally — it is not replicated or distributed by default. If the Prometheus pod is deleted or its persistent volume is lost, all historical metrics are gone. Always use `storageSpec` with a PersistentVolumeClaim and `reclaimPolicy: Retain` so the data survives pod restarts and accidental PVC deletion.

> 💡 **Tip:** Avoid high-cardinality labels in your custom metrics. A label that has thousands of unique values (like a user ID or request ID) creates thousands of separate time series — each consuming storage and memory in Prometheus. Good labels have low cardinality: `status` (5-10 values), `method` (5-10 values), `service` (tens of values). Bad labels: `user_id`, `request_id`, `session_token`.

> 🔴 **Common Mistake:** Using Prometheus for long-term storage beyond 30 days. Prometheus is designed for short-to-medium term storage. For compliance requirements, capacity planning, or year-over-year comparisons at Razorpay or Hotstar scale, add Thanos or Grafana Mimir as a long-term storage backend. These write Prometheus data to object storage (S3) for unlimited retention at low cost.

> ⚠️ **Security:** The Prometheus web UI at port 9090 and the metrics endpoints on your pods should never be exposed to the public internet. Metrics data reveals internal service names, error patterns, and infrastructure topology that attackers can use for reconnaissance. Always firewall the port-forward to localhost and use Kubernetes NetworkPolicies to restrict which pods can access the Prometheus service.
===
---
term: PromQL
slug: promql
cluster: kubernetes
---
Prometheus Query Language — the functional query language used to select, filter, aggregate, and calculate metrics stored in Prometheus. PromQL is used to build Grafana dashboard panels, define alert thresholds in PrometheusRule objects, and explore live metric data in the Prometheus web UI.

+++
## PromQL — Querying Your Kubernetes Metrics

### What is PromQL in Simple Terms?

PromQL is the language you use to ask questions of Prometheus. Questions like: what is the average CPU usage of all payment-api pods over the last 5 minutes? Which pods have restarted more than 3 times in the last hour? What percentage of requests are returning 5xx errors right now?

Every panel in a Grafana dashboard, every alert rule in Alertmanager, and every metric you see in the Prometheus web UI is powered by a PromQL query. Understanding PromQL is the difference between having monitoring and understanding what your monitoring is telling you.

### The Core Data Types in PromQL

```text
+------------------------------------------+
| Instant Vector                           |
| A set of time series with ONE value each |
| at a specific point in time              |
|                                          |
| Example: http_requests_total             |
| Returns: current counter value per pod  |
+------------------------------------------+

+------------------------------------------+
| Range Vector                             |
| A set of time series with a RANGE of    |
| values over a time window               |
|                                          |
| Example: http_requests_total[5m]         |
| Returns: all values in last 5 minutes   |
| Used with: rate(), increase(), delta()  |
+------------------------------------------+

+------------------------------------------+
| Scalar                                   |
| A single number with no labels           |
|                                          |
| Example: 3.14                            |
| Used in: mathematical expressions        |
+------------------------------------------+
```

### Building PromQL Queries — Step by Step

```bash
# Step 1 — Select a metric by name
http_requests_total
# Returns: all time series with this metric name
# Includes ALL labels: namespace, pod, status, method, etc.

# Step 2 — Filter with label matchers
http_requests_total{namespace="production", service="payment-api"}
# Returns: only payment-api time series in production namespace

# Label matcher operators:
# =  exact match
# != not equal
# =~ regex match     (e.g. status=~"5.." matches 500, 501, 502...)
# !~ regex not match (e.g. status!~"2.." excludes 200, 201, 202...)

# Step 3 — Apply a function
rate(http_requests_total{namespace="production"}[5m])
# rate() calculates: (value now - value 5m ago) / 300 seconds
# Result: requests per SECOND averaged over the last 5 minutes
# This is the correct way to query counters

# Step 4 — Aggregate across labels
sum(rate(http_requests_total{namespace="production"}[5m]))
# sum() adds up the per-second rate across all pods
# Result: total requests per second for all production pods combined

# Step 5 — Group by label
sum by (pod) (rate(http_requests_total{namespace="production"}[5m]))
# Result: requests per second broken down per individual pod
# Shows which pods are handling more or less traffic
```

### The Functions You Will Use Most

```bash
# rate() — per-second rate of a counter over a time window
# Use for: request rates, error rates, bytes transferred
rate(http_requests_total[5m])

# increase() — total increase of a counter over a time window
# Use for: total events (restarts, errors) in a period
increase(kube_pod_container_status_restarts_total[1h])
# How many times did this pod restart in the last hour?

# irate() — per-second rate using only the last two data points
# Use for: real-time spikes (more sensitive, more noisy)
irate(http_requests_total[5m])

# avg_over_time() — average of a gauge over a time window
# Use for: average memory usage over the last 30 minutes
avg_over_time(container_memory_usage_bytes{pod="payment-api-xyz"}[30m])

# topk() — top N time series by value
# Use for: which pods are using the most memory?
topk(5, container_memory_usage_bytes{namespace="production"})

# histogram_quantile() — calculate percentile from histogram
# Use for: P99 latency, P95 request duration
histogram_quantile(0.99,
  sum by (le) (
    rate(http_request_duration_seconds_bucket{service="payment-api"}[5m])
  )
)
# Returns: 99th percentile latency for payment-api over last 5 minutes
```

### Production-Ready PromQL Queries for Kubernetes

```bash
# -- Pod Health Queries -----------------------------

# Pods that are NOT running (stuck Pending, Failed, Unknown)
kube_pod_status_phase{phase!="Running", namespace="production"} == 1

# Pods with high restart count (flapping or CrashLoopBackOff)
rate(kube_pod_container_status_restarts_total{
  namespace="production"
}[30m]) * 1800 > 3
# Restarts more than 3 times in the last 30 minutes

# Pods that are not ready (passing liveness but failing readiness)
kube_pod_status_ready{condition="false", namespace="production"} == 1

# -- Resource Usage Queries -------------------------

# CPU usage as percentage of request (shows over-provisioning)
sum by (pod) (
  rate(container_cpu_usage_seconds_total{namespace="production"}[5m])
) /
sum by (pod) (
  kube_pod_container_resource_requests{
    resource="cpu", namespace="production"
  }
) * 100

# Memory usage as percentage of limit (shows pods near OOMKill)
container_memory_usage_bytes{namespace="production"} /
container_spec_memory_limit_bytes{namespace="production"} * 100
# Alert when this exceeds 85%

# Nodes approaching memory capacity
(node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) /
node_memory_MemTotal_bytes * 100 > 85

# -- Traffic and Error Queries ---------------------

# HTTP error rate percentage per service
sum by (service) (
  rate(http_requests_total{status=~"5..", namespace="production"}[5m])
) /
sum by (service) (
  rate(http_requests_total{namespace="production"}[5m])
) * 100

# P99 API latency per service
histogram_quantile(0.99,
  sum by (service, le) (
    rate(http_request_duration_seconds_bucket{namespace="production"}[5m])
  )
) * 1000
# Result in milliseconds

# -- Scaling Queries -------------------------------

# HPA current vs desired replicas (shows scaling activity)
kube_horizontalpodautoscaler_status_current_replicas
  / kube_horizontalpodautoscaler_spec_max_replicas
# Values close to 1.0 mean the HPA is near its ceiling

# Pending pods (not enough capacity — CA should kick in)
kube_pod_status_phase{phase="Pending"} == 1
```

### Common PromQL Mistakes to Avoid

```bash
# WRONG — querying a counter directly (shows total since start, not rate)
http_requests_total{service="payment-api"}
# Returns: 47,832,091 (meaningless cumulative count)

# CORRECT — use rate() to get per-second throughput
rate(http_requests_total{service="payment-api"}[5m])
# Returns: 245.3 (requests per second over last 5 minutes)

# WRONG — using irate() for alert rules (too noisy)
irate(http_requests_total[5m]) > 500
# irate() spikes on single data point anomalies — alert fires and resolves constantly

# CORRECT — use rate() for alert rules (smoothed average)
rate(http_requests_total[5m]) > 500
# rate() averages over the full window — stable, reliable alerting

# WRONG — forgetting by() clause when summing across pods
sum(container_memory_usage_bytes{namespace="production"})
# Returns: one number (total memory for all pods combined)
# You lose which pod is causing the problem

# CORRECT — add by (pod) to keep pod-level granularity
sum by (pod) (container_memory_usage_bytes{namespace="production"})
# Returns: memory per pod — now you can see which pod is the problem
```

### Testing PromQL Queries

```bash
# Access the Prometheus web UI for interactive query testing
kubectl port-forward svc/prometheus-operated 9090:9090 -n monitoring
# Open http://localhost:9090
# Use the Graph tab to test queries and visualise results

# Query Prometheus from the command line
kubectl exec -it prometheus-kube-prometheus-stack-prometheus-0 \
  -n monitoring -- \
  promtool query instant http://localhost:9090 \
  'rate(http_requests_total{namespace="production"}[5m])'
```

> 💡 **Tip:** Always use `rate()` over a 5-minute window as your default time window for dashboard panels — it provides a smooth curve without too much lag. For alerting rules, use `rate()` over 5 minutes with a `for: 2m` clause so the alert only fires if the condition holds for 2 minutes continuously, preventing false alerts from single-point metric spikes.

> 📌 **Remember:** PromQL metrics from Kubernetes have many labels — namespace, pod, container, node, service. Always filter by namespace first in every query (`namespace="production"`) otherwise you get metrics from all namespaces mixed together, which makes graphs unreadable and alert thresholds meaningless.

> 🔴 **Common Mistake:** Querying `container_memory_usage_bytes` to alert on memory pressure. This metric includes cache memory which Linux can reclaim at any time. It shows higher than actual memory pressure. Use `container_memory_working_set_bytes` instead — this is the metric the kubelet itself uses for OOMKill decisions and eviction calculations. It excludes reclaimable cache and gives you the true memory pressure number.

> ⚠️ **Security:** Never embed Prometheus or Grafana access tokens directly in PromQL queries or dashboard JSON that gets committed to Git. Use Grafana data source variables for credentials and store sensitive values in Kubernetes Secrets referenced by the Grafana deployment — not hardcoded in dashboard configuration files.
===
---
term: QoS Class
slug: qos-class
cluster: kubernetes
---
A Quality of Service classification that Kubernetes automatically assigns to every pod based on its resource requests and limits configuration. QoS Class determines the eviction priority when a node runs low on memory — pods with lower QoS Class are evicted first to protect higher-priority pods.

+++
## QoS Class — Understanding Kubernetes Pod Eviction Priority

### What is QoS Class in Simple Terms?

QoS Class answers a single critical question: when this node runs out of memory and the kubelet must kill some pods to survive — which pods die first?

Kubernetes assigns every pod one of three QoS classes automatically by looking at how its resource requests and limits are configured. You never set the QoS class directly — it is always derived from your resource configuration. Getting resource configuration right means getting eviction priority right.

### The Three QoS Classes

```text
+------------------------------------------+
| GUARANTEED                               |
| requests.cpu    == limits.cpu            |
| requests.memory == limits.memory         |
| (for EVERY container in the pod)         |
|                                          |
| Eviction priority: LAST                  |
| Use for: databases, payment processors   |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| BURSTABLE                                |
| At least one container has requests set  |
| requests != limits (or only requests)    |
|                                          |
| Eviction priority: SECOND                |
| Use for: most application workloads      |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| BESTEFFORT                               |
| No containers have any requests          |
| or limits set at all                     |
|                                          |
| Eviction priority: FIRST                 |
| Never use in production                  |
+------------------------------------------+
```

### How Each QoS Class Gets Assigned — Decision Logic

```text
+------------------------------------------+
| Does EVERY container have:               |
| requests.cpu == limits.cpu AND           |
| requests.memory == limits.memory?        |
+------------------------------------------+
            |               |
           YES              NO
            v               v
+------------------+  +------------------------------------------+
| GUARANTEED       |  | Does ANY container have requests set?    |
+------------------+  +------------------------------------------+
                                  |               |
                                 YES              NO
                                  v               v
                       +------------------+  +------------------+
                       | BURSTABLE        |  | BESTEFFORT       |
                       +------------------+  +------------------+
```

### Checking QoS Class of Pods

```bash
# Check QoS class of a specific pod
kubectl get pod payment-api-7d9f8c-xkp2q -n production \
  -o jsonpath='{.status.qosClass}'
# Output: Guaranteed | Burstable | BestEffort

# View QoS class for all pods in a namespace at once
kubectl get pods -n production \
  -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass
# NAME                    QOS
# payment-api-7d9f8c-xkp  Guaranteed
# order-api-6b8d4a-ab1cd  Burstable
# analytics-worker-zx9lp  BestEffort  <- this should not be in production

# Find all BestEffort pods cluster-wide (these need fixing)
kubectl get pods -A -o json | \
  jq -r '.items[] | select(.status.qosClass=="BestEffort") |
  [.metadata.namespace, .metadata.name] | @tsv' | column -t

# Find all Guaranteed pods cluster-wide
kubectl get pods -A -o json | \
  jq -r '.items[] | select(.status.qosClass=="Guaranteed") |
  [.metadata.namespace, .metadata.name] | @tsv' | column -t
```

### How Eviction Actually Works During Node Memory Pressure

```text
+------------------------------------------+
| Node: mumbai-prod-node-2                 |
| Total memory: 16Gi                       |
| Available memory drops to 150Mi          |
| (below eviction threshold of 200Mi)      |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| kubelet eviction begins:                 |
|                                          |
| STEP 1: Kill all BestEffort pods         |
| -> analytics-job killed (exit 137)       |
| -> cache-warmer killed (exit 137)        |
|                                          |
| Is memory now above threshold?           |
+------------------------------------------+
            |               |
           YES              NO
            v               v
+------------------+  +------------------------------------------+
| Eviction stops   |  | STEP 2: Kill Burstable pods              |
| Pods stay alive  |  | Kills pod using most ABOVE its request   |
+------------------+  | -> order-api (380Mi used, 256Mi request) |
                       |    killed first                          |
                       +------------------------------------------+
                                   |
                       Is memory now above threshold?
                                   |
                                   NO
                                   v
                       +------------------------------------------+
                       | STEP 3: Kill Guaranteed pods             |
                       | Kills pod using most of its request      |
                       | (last resort — cluster is in crisis)     |
                       +------------------------------------------+
```

### The Connection Between QoS Class and Node Pressure

```bash
# Check current node memory pressure conditions
kubectl describe node mumbai-prod-node-2 | grep -A 5 Conditions
# Conditions:
#   MemoryPressure   False   <- Good — no evictions happening
#   DiskPressure     False
#   PIDPressure      False
#   Ready            True

# If MemoryPressure = True, check recent evictions
kubectl get events -n production | grep -i evict
# LAST SEEN   REASON    MESSAGE
# 2m          Evicted   The node was low on resource: memory.
#                       analytics-worker was evicted (BestEffort)
```

### Quick Reference — Resource Config to QoS Class

| Resource Configuration | QoS Class Assigned |
|:---|:---|
| No requests, no limits on any container | BestEffort |
| Requests set, no limits on any container | Burstable |
| Requests set, limits different from requests | Burstable |
| Requests set, limits same on some containers but not all | Burstable |
| Requests exactly equal to limits on ALL containers | Guaranteed |

> 📌 **Remember:** QoS Class is read-only — you cannot set it directly in your YAML. It is always derived by Kubernetes from your resource configuration. The only way to control your QoS class is by carefully configuring resource requests and limits on every container in the pod.

> 💡 **Tip:** Run `kubectl get pods -n production -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass` as a quick audit in every production namespace. Any BestEffort pod you see needs immediate attention — find the Deployment it belongs to and add resource configuration before a traffic spike causes a node pressure event that kills it unexpectedly.

> 🔴 **Common Mistake:** Injected sidecars breaking Guaranteed QoS silently. If you use Istio or Linkerd, a sidecar proxy container is injected into every pod automatically. This injected container may have requests that differ from limits — silently downgrading your pod from Guaranteed to Burstable without any warning. Always check `kubectl get pod -o jsonpath='{.status.qosClass}'` after deploying to confirm the actual QoS class, not what you intended.
===
---
term: RBAC
slug: kubernetes-rbac
cluster: kubernetes
---
Role-Based Access Control — Kubernetes's built-in authorization system that controls who (users, groups, or ServiceAccounts) can perform what actions (get, list, create, delete) on which resources (pods, secrets, deployments) within the cluster. RBAC is enforced through four objects: Role, ClusterRole, RoleBinding, and ClusterRoleBinding.

+++
## RBAC — Controlling Who Can Do What in Kubernetes

### The Four RBAC Objects — Explained Simply

```text
+---------------------------+     +---------------------------+     +---------------------------+
| WHO                       |     | WHAT (permissions)        |     | SCOPE                     |
|                           |     |                           |     |                           |
| ServiceAccount            |     | Role                      |     | One namespace only        |
| User                      | --> | ClusterRole               | --> | Entire cluster            |
| Group                     |     |                           |     |                           |
+---------------------------+     +---------------------------+     +---------------------------+

Binding objects connect WHO to WHAT:
+------------------------------------------+
| RoleBinding        -> Role or ClusterRole in ONE namespace   |
| ClusterRoleBinding -> ClusterRole across ALL namespaces      |
+------------------------------------------+
```

### A Concrete Team Setup — PhonePe Multi-Team Cluster

PhonePe has three teams sharing one cluster, each with different access needs:

```text
+------------------------+    +------------------------+    +------------------------+
| payments-team          |    | platform-team          |    | ci-bot                 |
|                        |    |                        |    |                        |
| manage pods/deploys    |    | read across all        |    | update deployments     |
| in their namespace     |    | namespaces to debug    |    | (image tags) only      |
| only                   |    |                        |    |                        |
+------------------------+    +------------------------+    +------------------------+
```

```yaml
# ── SCENARIO 1: Namespace-scoped developer access ──
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: developer
  namespace: payments-prod
rules:
  - apiGroups: ["apps", ""]
    resources: ["deployments", "pods", "services", "configmaps"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
  - apiGroups: [""]
    resources: ["secrets"]
    verbs: ["get", "list"]              # Can READ secrets, not create or delete them
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: payments-developer-binding
  namespace: payments-prod
subjects:
  - kind: User
    name: rahul@devops.in               # A specific engineer
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: developer
  apiGroup: rbac.authorization.k8s.io
```

```yaml
# ── SCENARIO 2: Cluster-wide read-only for platform team ──
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: platform-readonly
rules:
  - apiGroups: ["*"]
    resources: ["*"]
    verbs: ["get", "list", "watch"]     # Read everything, touch nothing
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: platform-team-binding
subjects:
  - kind: Group
    name: platform-engineers            # Entire group — not individual users
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: platform-readonly
  apiGroup: rbac.authorization.k8s.io
```

```yaml
# ── SCENARIO 3: CI bot — only update deployments ──
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: ci-deployer
  namespace: payments-prod
rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "patch", "update"]   # Just enough to update image tags
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: ci-bot-binding
  namespace: payments-prod
subjects:
  - kind: ServiceAccount
    name: github-actions-bot
    namespace: payments-prod
roleRef:
  kind: Role
  name: ci-deployer
  apiGroup: rbac.authorization.k8s.io
```

### The Verbs Cheatsheet

| Verb | What it allows |
|:--- |:--- |
| `get` | Read a specific named resource |
| `list` | List all resources of a type |
| `watch` | Stream changes to resources in real-time |
| `create` | Create new resources |
| `update` | Replace an entire resource object |
| `patch` | Modify specific fields of a resource |
| `delete` | Delete a single resource |
| `deletecollection` | Delete all resources matching a selector |
| `*` | All verbs — full admin access, use sparingly |

### How RBAC Request Evaluation Works

```text
+------------------------------------------+
| kubectl request arrives at API server    | <- e.g. rahul tries to delete a Secret
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Authentication: who is making this call? | <- Certificate, token, or kubeconfig
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Authorization: is this action allowed?   | <- RBAC checks Role/ClusterRole rules
+------------------------------------------+
            |               |
            v               v
    +------------+    +------------+
    | ALLOWED    |    | FORBIDDEN  |
    | 200 OK     |    | 403 Error  |
    +------------+    +------------+
```

### Testing RBAC Without Guessing

```bash
# Can the GitHub Actions SA update deployments in payments-prod?
kubectl auth can-i update deployments \
  --as=system:serviceaccount:payments-prod:github-actions-bot \
  -n payments-prod
# Output: yes

# Can it delete pods? (should be no)
kubectl auth can-i delete pods \
  --as=system:serviceaccount:payments-prod:github-actions-bot \
  -n payments-prod
# Output: no

# Full dump of everything YOUR current user can do in a namespace
kubectl auth can-i --list -n payments-prod

# List all RoleBindings in a namespace to audit who has what
kubectl get rolebindings -n payments-prod -o wide

# Find all ClusterRoleBindings that grant cluster-admin
kubectl get clusterrolebindings -o json | \
  jq '.items[] | select(.roleRef.name=="cluster-admin") | .subjects'
```

### Common RBAC Mistakes

| Mistake | Consequence | Fix |
|:--- |:--- |:--- |
| Using `ClusterRoleBinding` for team access | Team can read secrets in all namespaces | Use `RoleBinding` scoped to their namespace only |
| Granting `*` verbs on `*` resources | Full cluster admin for app pods | List exact verbs and resources — least privilege |
| Forgetting the `apiGroups` field | Rules silently do not apply | Use `""` for core resources, `"apps"` for Deployments |
| Binding `cluster-admin` to CI service accounts | Compromised pipeline = full cluster takeover | Create a minimal `ci-deployer` Role with only patch/update on deployments |
| Not auditing RBAC after team changes | Departed engineers retain access | Audit bindings quarterly with `kubectl get rolebindings -A` |

> ⚠️ **Security:** Never grant `*` verbs on `secrets` to non-admin users or service accounts. Secrets contain database passwords, API keys, and TLS certificates. On a Zerodha-scale trading platform, a compromised pod with secret read access can exfiltrate every downstream service credential in minutes.

> 💡 **Tip:** Run `kubectl auth can-i --list -n <namespace>` to get a full dump of what your current user is allowed to do. This is the fastest way to debug a `403 Forbidden` error in a CI pipeline without reading through 10 YAML files.

> 📌 **Remember:** `RoleBinding` can reference a `ClusterRole` — and this is intentional. Define a `ClusterRole` with standard developer permissions once, then bind it per-namespace with individual `RoleBindings`. This avoids duplicating Role YAML across every team namespace.

> 🔴 **Common Mistake:** Granting `cluster-admin` to service accounts used by CI tools like GitHub Actions or ArgoCD. If the pipeline is compromised, the attacker has unrestricted access to the entire cluster. Always create a minimal `ci-deployer` Role with exactly the verbs the pipeline needs — nothing more.
===
---
term: ResourceQuota
slug: kubernetes-resourcequota
cluster: kubernetes
---
A namespace-scoped Kubernetes object that enforces hard upper limits on the total amount of compute resources (CPU, memory) and API objects (pods, secrets, services) that can exist within a namespace. ResourceQuotas protect shared clusters from a single team or runaway workload consuming all available resources.

+++
## ResourceQuota — Capping What Each Team Can Consume

### Why This Matters in Shared Clusters

Without quotas on a multi-tenant cluster, one team running a memory leak can OOMKill every other team's pods by exhausting node memory. At Razorpay, where multiple teams share the same production cluster, ResourceQuotas are the enforcement boundary between teams.

```text
+----------------------------------------------------+
| mumbai-prod-cluster  (total: 128 CPU, 512Gi RAM)   |
+----------------------------------------------------+
        |               |               |
        v               v               v
+---------------+ +---------------+ +---------------+
| payments-team | | risk-team     | | data-team     |
| namespace     | | namespace     | | namespace     |
|               | |               | |               |
| Quota:        | | Quota:        | | Quota:        |
| 32 CPU        | | 16 CPU        | | 64 CPU        |
| 128Gi RAM     | | 64Gi RAM      | | 256Gi RAM     |
| 100 pods      | | 50 pods       | | 200 pods      |
+---------------+ +---------------+ +---------------+
```

### A Complete ResourceQuota Manifest

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: payments-team-quota
  namespace: payments-prod
spec:
  hard:
    # ── Compute Resources ──
    requests.cpu: "32"               # Total CPU requests across ALL pods in namespace
    requests.memory: 128Gi           # Total memory requests across ALL pods
    limits.cpu: "64"                 # Total CPU limits across ALL pods
    limits.memory: 256Gi             # Total memory limits across ALL pods
    # ── Object Count Limits ──
    pods: "100"                      # Max number of pods
    services: "20"                   # Max number of Services
    secrets: "50"                    # Max number of Secrets
    configmaps: "30"                 # Max number of ConfigMaps
    persistentvolumeclaims: "20"     # Max number of PVCs
    # ── Service Type Limits ──
    services.loadbalancers: "3"      # Limit expensive cloud load balancers
    services.nodeports: "0"          # Block NodePort services entirely
```

### What Happens When a Quota Is Hit

```text
+------------------------------------------+
| kubectl apply -f new-deployment.yaml     | <- Team tries to deploy
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Admission Controller checks quota        | <- Checks: used + requested <= hard
+------------------------------------------+
            |               |
            v               v
+------------------+    +------------------------------------------+
| UNDER QUOTA      |    | QUOTA EXCEEDED                           |
| Pod created OK   |    | Error: exceeded quota: payments-team-    |
|                  |    | quota, requested: requests.memory=4Gi,   |
|                  |    | used: requests.memory=126Gi,             |
|                  |    | limited: requests.memory=128Gi           |
+------------------+    +------------------------------------------+
```

```bash
# What the error looks like in practice
kubectl apply -f new-deployment.yaml
# Error from server (Forbidden): pods "api-server-xyz" is forbidden:
# exceeded quota: payments-team-quota, requested: requests.memory=4Gi,
# used: requests.memory=126Gi, limited: requests.memory=128Gi
```

The pod goes into `Pending` and won't schedule until other pods are removed or the quota is raised.

### ResourceQuota Requires Resource Requests on Every Pod

> 📌 **Remember:** If a namespace has a ResourceQuota for CPU or memory, **every pod in that namespace MUST specify resource requests and limits**. Pods without requests will be rejected outright — even if the namespace has plenty of quota headroom remaining.

```yaml
# This pod will be REJECTED if the namespace has a CPU/memory quota
containers:
  - name: api
    image: api:latest
    # Missing resources block -> rejected with "must specify requests" error

# This pod will be ACCEPTED
containers:
  - name: api
    image: api:latest
    resources:
      requests:
        cpu: "500m"
        memory: "512Mi"
      limits:
        cpu: "1"
        memory: "1Gi"
```

### Viewing Quota Usage

```bash
# Summary view — all quotas in a namespace
kubectl get quota -n payments-prod

# Detailed usage breakdown — see used vs hard for every resource
kubectl describe quota payments-team-quota -n payments-prod
# Resource                Used   Hard
# --------                ----   ----
# limits.cpu              28     64
# limits.memory           96Gi   256Gi
# persistentvolumeclaims  14     20
# pods                    67     100
# requests.cpu            14     32
# requests.memory         48Gi   128Gi
# secrets                 31     50
# services                12     20
# services.loadbalancers  2      3
# services.nodeports      0      0

# Check quota across all namespaces at once
kubectl get quota -A
```

### ResourceQuota vs LimitRange — How They Work Together

```text
+------------------------------------------+
| ResourceQuota                            | <- Namespace ceiling:
|                                          |    "This namespace gets 32 CPU total"
| Enforced at: admission time              |
| Scope: entire namespace                  |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| LimitRange                               | <- Per-container guardrails:
|                                          |    "Each container: 100m-4 CPU"
| Enforced at: admission time              |
| Scope: individual container              |
+------------------------------------------+
```

Use both together. ResourceQuota without LimitRange means a single container can claim all 32 CPU in one pod. LimitRange without ResourceQuota means per-container limits are set but the namespace has no ceiling — 1000 small pods could still exhaust the cluster.

### Troubleshooting Common ResourceQuota Problems

| Problem | Symptom | Fix |
| :--- | :--- | :--- |
| New pods rejected with Forbidden | `exceeded quota` error on `kubectl apply` | Check `kubectl describe quota` to see which resource is exhausted — scale down unused deployments or request a quota increase |
| Pod rejected with "must specify requests" | `failed quota` even when under limits | Namespace has ResourceQuota but pod spec has no `resources` block — add explicit CPU and memory requests |
| Quota shows 0 used but pods exist | Old quota object not matching namespace | Quota `metadata.namespace` doesn't match the namespace you're deploying into — verify with `kubectl get quota -A` |
| Services.nodeports: 0 but NodePort needed | Service creation blocked | Request a quota change or use an Ingress instead of NodePort — NodePorts are blocked intentionally in multi-tenant clusters |
| Quota raised but pod still pending | Pod stuck after quota increase | The pod was rejected before the quota increase — delete and reapply the pod after the quota is updated |

> 💡 **Tip:** Set up a Prometheus alert when any namespace hits 80% of its quota. At 100%, new deployments silently fail — which is very confusing during an incident when you're trying to scale up your pods to handle a traffic spike.

> ⚠️ **Security:** Use `services.nodeports: "0"` in production quotas to block NodePort services across all team namespaces. NodePorts expose services directly on the node's public IP — on a shared cluster like Razorpay's, this bypasses all ingress-level authentication and rate limiting.

> 🔴 **Common Mistake:** Setting a quota only on `requests.cpu` and `requests.memory` but not on `limits.cpu` and `limits.memory`. A developer can set `requests: 100m` but `limits: 64 CPU` on a single container — the quota passes (requests are under the cap), but the container can burst and consume the entire node.
===
---
term: Retry Policy
slug: retry-policy-mesh
cluster: kubernetes
---
A service mesh configuration that automatically retries failed requests to a destination without application code changes. In Istio, retry policies are defined per route in a VirtualService, specifying the number of attempts, per-attempt timeout, and which error conditions trigger a retry.

+++
### What is a Retry Policy

Without a retry policy, if a network hiccup causes a request to fail, the calling service receives an error and must handle it in application code. With a retry policy, the sidecar proxy automatically retries the request transparently - the application may never know the first attempt failed.

    Without retry policy:
    orders-service → request to payments-service fails (connection reset)
    orders-service receives error → must handle it in application code

    With retry policy (configured in VirtualService):
    orders-service → request to payments-service fails
    orders-service sidecar automatically retries 2 more times
    third attempt succeeds → response returned to orders-service
    orders-service never saw the failures

### Configuring Retries in Istio

Retry configuration lives inside the VirtualService, at the route level:

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: payments-service
  namespace: production
spec:
  hosts:
    - payments-service
  http:
    - route:
        - destination:
            host: payments-service
            subset: v1
      timeout: 10s          ## total time budget for all attempts combined
      retries:
        attempts: 3         ## try up to 3 times total (1 initial + 2 retries)
        perTryTimeout: 3s   ## each individual attempt gets 3 seconds
        retryOn: 5xx,connect-failure,retriable-4xx
```

### What retryOn Conditions Mean

    5xx:                retry on any 5xx response code
    connect-failure:    retry if connection to service fails
    retriable-4xx:      retry on 409 Conflict responses
    reset:              retry on TCP reset
    gateway-error:      retry on 502, 503, 504 responses
    retriable-status-codes: specify exact status codes

Not all errors should be retried:
* 4xx client errors (400, 401, 403, 404) should generally NOT be retried
* POST requests that are not idempotent should NOT be retried (could cause duplicate processing)
* 5xx server errors on idempotent endpoints can safely be retried

### Retry Budget and Retries in Linkerd

Linkerd uses "retry budgets" instead of per-request retry counts. A retry budget allows a total percentage of additional requests to be retried:

```yaml
## Linkerd retry budget (in ServiceProfile)
spec:
  retryBudget:
    retryRatio: 0.2       ## allow up to 20% additional retries
    minRetriesPerSecond: 10
    ttl: 10s
```

This prevents retry storms - if every request retries 3 times during an outage, your traffic amplifies 3x at exactly the worst moment. A budget caps the total retry volume.

### Retry and Idempotency

Only retry idempotent operations safely:

    Safe to retry: GET, HEAD, OPTIONS, PUT (replace), DELETE
    Unsafe to retry: POST, PATCH (without idempotency key)

    At Razorpay: payment initiation POST requests must NOT be retried
    without an idempotency key - duplicate payment requests are unacceptable.
    GET requests for payment status are safe to retry.

> 📌 **Remember:** The `timeout` in a VirtualService is the TOTAL time budget for ALL attempts including retries. With `timeout: 10s` and `attempts: 3` with `perTryTimeout: 3s` - three successful 3-second attempts would take 9 seconds total, within the 10-second budget. A slowdown causing each attempt to hit 3.5 seconds would exhaust the budget at 2 attempts.

> 🔴 **Common Mistake:** Setting retries on POST endpoints that create resources without checking for idempotency. If the first attempt succeeds but the response is lost in transit, a retry creates a duplicate resource. Use idempotency keys or only retry explicitly safe HTTP methods.
===
---
term: Rolling Update
slug: rolling-update
cluster: kubernetes
---
A Kubernetes deployment strategy that replaces old pods with new ones gradually — one at a time or in small batches — ensuring pods are always running and serving traffic throughout the entire update. The default zero-downtime release strategy for Kubernetes Deployments.

+++
## Rolling Update — The Default Zero-Downtime Release Strategy

### What is a Rolling Update in Simple Terms?

A rolling update replaces your old version with a new version one pod at a time, while always keeping enough pods running to serve traffic. Users never see downtime because there is always at least one healthy pod available throughout the entire update process.

Before Kubernetes, deploying a new version meant stopping the old version and starting the new one — causing downtime. Rolling update eliminates this by overlapping the old and new versions. While a new pod starts up and passes health checks, the old pods keep serving traffic. Only once the new pod is confirmed healthy does an old pod get terminated.

```text
Before update — 3 pods on v1:
+----------+  +----------+  +----------+
| Pod 1    |  | Pod 2    |  | Pod 3    |
| v1.0     |  | v1.0     |  | v1.0     |
| Serving  |  | Serving  |  | Serving  |
+----------+  +----------+  +----------+

Step 1 — maxSurge=1 creates a new pod:
+----------+  +----------+  +----------+  +----------+
| Pod 1    |  | Pod 2    |  | Pod 3    |  | Pod 4    |
| v1.0     |  | v1.0     |  | v1.0     |  | v2.0     |
| Serving  |  | Serving  |  | Serving  |  | Starting |
+----------+  +----------+  +----------+  +----------+

Step 2 — Pod 4 passes readinessProbe, Pod 1 terminated:
+----------+  +----------+  +----------+
| Pod 2    |  | Pod 3    |  | Pod 4    |
| v1.0     |  | v1.0     |  | v2.0     |
| Serving  |  | Serving  |  | Serving  |
+----------+  +----------+  +----------+

Step 3 — New pod created for Pod 2, Pod 2 terminated:
+----------+  +----------+  +----------+
| Pod 3    |  | Pod 4    |  | Pod 5    |
| v1.0     |  | v2.0     |  | v2.0     |
| Serving  |  | Serving  |  | Serving  |
+----------+  +----------+  +----------+

Step 4 — New pod created for Pod 3, Pod 3 terminated:
+----------+  +----------+  +----------+
| Pod 4    |  | Pod 5    |  | Pod 6    |
| v2.0     |  | v2.0     |  | v2.0     |
| Serving  |  | Serving  |  | Serving  |
+----------+  +----------+  +----------+

Update complete — 3 pods on v2, zero downtime throughout.
```

### Configuring Rolling Update Strategy

The rolling update configuration lives inside the Deployment spec:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-api
  namespace: production
spec:
  replicas: 6
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 2        # Create up to 2 extra pods above desired count
                         # During update: up to 8 pods exist (6 desired + 2 surge)
                         # Speeds up the update (2 pods replaced at once)
                         # Can be an absolute number or a percentage: "33%"

      maxUnavailable: 0  # Never reduce below desired count
                         # Guarantees 6 pods always serving traffic
                         # NEVER set this above 0 for production services
                         # Can be an absolute number or a percentage
  template:
    spec:
      containers:
        * name: payment-api
          image: registry.razorpay.in/payment-api:v3.1.0
          readinessProbe:       # CRITICAL: controls when new pods receive traffic
            httpGet:            # Rolling update WAITS for this to pass
              path: /health     # before proceeding to the next pod
              port: 8080
            initialDelaySeconds: 15   # Wait 15s before first health check
            periodSeconds: 5          # Check every 5 seconds
            successThreshold: 1       # One success = ready
            failureThreshold: 3       # Three failures = remove from Service
          livenessProbe:        # Controls when Kubernetes restarts a container
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 15
            failureThreshold: 3
```

### Understanding maxSurge and maxUnavailable

```text
| replicas: 10 | maxSurge: 2 | maxUnavailable: 0
|
| During update:
| Minimum pods: 10 - 0 = 10 (maxUnavailable=0 means never go below 10)
| Maximum pods: 10 + 2 = 12 (maxSurge=2 allows 2 extra)
|
| Update pace: replaces 2 pods at a time (maxSurge=2)
| Total time: 5 batches of 2 = faster rollout
| Safety: never below 10 pods serving traffic

| replicas: 10 | maxSurge: 1 | maxUnavailable: 1
|
| During update:
| Minimum pods: 10 - 1 = 9 (can drop to 9 pods serving traffic)
| Maximum pods: 10 + 1 = 11
|
| This means 10% less capacity during the update
| Acceptable only if you have enough headroom in your remaining pods
```

### Triggering and Monitoring Rolling Updates

```bash
# Trigger a rolling update by changing the image tag
kubectl set image deployment/payment-api \
  payment-api=registry.razorpay.in/payment-api:v3.2.0 \
  -n production

# OR update the deployment YAML and apply it
# kubectl apply -f deployment.yaml

# Watch the rollout in real time
kubectl rollout status deployment/payment-api -n production
# Waiting for deployment "payment-api" rollout to finish:
# 2 out of 6 new replicas have been updated...
# 4 out of 6 new replicas have been updated...
# 6 out of 6 new replicas have been updated...
# Waiting for 3 old replicas to be terminated...
# deployment "payment-api" successfully rolled out

# Watch individual pods being replaced
kubectl get pods -n production -l app=payment-api --watch
# NAME                        READY   STATUS
# payment-api-7d9f8c-xkp2q   1/1     Running    <- old pod
# payment-api-7d9f8c-ab1cd   1/1     Running    <- old pod
# payment-api-6b8d4a-mnp7r   0/1     Pending    <- new pod starting
# payment-api-6b8d4a-mnp7r   1/1     Running    <- new pod ready
# payment-api-7d9f8c-xkp2q   1/1     Terminating <- old pod dying

# Check the revision history of all rollouts
kubectl rollout history deployment/payment-api -n production
# REVISION  CHANGE-CAUSE
# 1         Initial deployment v3.0.0
# 2         Updated to v3.1.0
# 3         Updated to v3.2.0

# Instantly rollback to the previous version
kubectl rollout undo deployment/payment-api -n production

# Rollback to a specific revision
kubectl rollout undo deployment/payment-api \
  --to-revision=2 \
  -n production
```

### Pausing a Rolling Update Mid-Way for Canary Testing

You can pause a rolling update after a few pods have been replaced to test the new version before completing the rollout:

```bash
# Start the update
kubectl set image deployment/payment-api \
  payment-api=registry.razorpay.in/payment-api:v3.2.0 \
  -n production

# Immediately pause it after 1-2 pods are replaced
kubectl rollout pause deployment/payment-api -n production

# Now 1-2 pods are on v3.2.0, rest are still on v3.1.0
# Monitor the new pods: check logs, check Grafana error rates
kubectl get pods -n production -l app=payment-api
# Some pods show the new image, some show the old

# If the new pods look good, resume the rollout
kubectl rollout resume deployment/payment-api -n production

# If the new pods have problems, rollback before more pods are updated
kubectl rollout undo deployment/payment-api -n production
```

### Force Restart All Pods Without Changing the Image

```bash
# Useful when a ConfigMap or Secret was updated
# Restarts all pods with rolling update strategy (zero downtime)
kubectl rollout restart deployment/payment-api -n production

# Watch the restart happen
kubectl rollout status deployment/payment-api -n production
```

### Troubleshooting a Stuck Rolling Update

```bash
# Rolling update stuck — some pods are in Pending or new pods not becoming Ready

# Step 1 — Check why new pods are not becoming Ready
kubectl get pods -n production -l app=payment-api
# Look for pods showing 0/1 Ready for more than 2 minutes

# Step 2 — Describe the stuck pod for events
kubectl describe pod payment-api-6b8d4a-mnp7r -n production
# Events section will show:
# Readiness probe failed: HTTP probe failed with statuscode: 500
# <- The readinessProbe is failing — new version has a bug

# Step 3 — Check the new pod logs
kubectl logs payment-api-6b8d4a-mnp7r -n production
# Look for startup errors or missing configuration

# Step 4 — Rollback immediately to stop the broken version spreading
kubectl rollout undo deployment/payment-api -n production

# Step 5 — Verify rollback completed
kubectl rollout status deployment/payment-api -n production
```

> 📌 **Remember:** The `readinessProbe` is the most important safety mechanism in a rolling update. Kubernetes does NOT replace the next pod until the new pod passes the readiness probe. Without a readiness probe, Kubernetes assumes the container is ready the moment it starts — which may be 30 seconds before your application has finished connecting to the database and warming up its cache. Always define a readiness probe that truly reflects whether the application can handle requests.

> 💡 **Tip:** Annotate your deployments with the change reason using `kubernetes.io/change-cause` before each rollout. This makes `kubectl rollout history` show meaningful messages like "v3.2.0 — added UPI retry logic" instead of blank lines. During an incident when you need to rollback to a specific revision, knowing which revision number corresponds to which release is critical.

> 🔴 **Common Mistake:** Setting `maxUnavailable: 25%` (or any non-zero value) for production services that cannot tolerate reduced capacity. During a rolling update with 10 replicas and `maxUnavailable: 25%`, Kubernetes immediately terminates 2-3 old pods before any new pods are ready — briefly serving 70-75% of your normal capacity. During a traffic spike this causes request failures. Always set `maxUnavailable: 0` for any production service with strict availability requirements.

> ⚠️ **Security:** Rolling updates work best when your new application version is backward compatible with the running version — both reading from the same database schema, accepting the same request formats, and publishing to the same message queue topics. During the update, both v1 and v2 pods run simultaneously and handle requests. If v2 changes a database schema that v1 cannot read, the rolling update causes data corruption. Always use backward-compatible changes or coordinate database migrations separately from application deployments.
===
---
term: Service Mesh
slug: service-mesh
cluster: kubernetes
---
A dedicated infrastructure layer that handles all service-to-service communication in a microservices architecture. It adds security, observability, and reliability to inter-service traffic without requiring any changes to application code.

+++
### What is a Service Mesh

When you run 20 or 40 microservices on Kubernetes, every service needs to talk to other services reliably and securely. Without a service mesh, each team implements their own retry logic, their own timeout handling, their own metrics collection, and their own encryption - in every language their service is written in. Change the retry policy and you update 40 services.

A service mesh moves all of that networking logic out of application code and into a dedicated infrastructure layer that runs alongside your services transparently.

    Your application code
          |
    Service Mesh layer (handles: mTLS, retries, metrics, routing)
          |
    Kubernetes networking (handles: packet delivery, DNS)
          |
    Physical or cloud network

### What a Service Mesh Provides

    Security:      mTLS between every service, automatic certificate rotation
    Observability: latency, error rate, request volume per service pair
    Reliability:   automatic retries, timeouts, circuit breaking
    Traffic control: weighted routing, canary releases, header-based routing

None of these require any changes to the applications themselves. The mesh intercepts traffic at the network layer using the Sidecar Proxy pattern.

### How It Works

A service mesh has two parts that work together:

    Data Plane: the sidecar proxies running alongside every pod
      - handles actual traffic flow
      - enforces mTLS, collects metrics, applies routing rules

    Control Plane: the central brain (istiod in Istio)
      - pushes configuration to all sidecars
      - manages certificate issuance and rotation
      - never sees actual service traffic

### When to Use a Service Mesh

A service mesh adds operational complexity. It is the right choice when:

* You have 10 or more services and managing networking logic per-service is painful
* You need mTLS between services for security compliance
* You need traffic splitting for safe deployments (canary releases)
* You need unified observability across all service communication

For two or three services, a service mesh is likely over-engineering.

### Istio vs Linkerd

The two most widely used service meshes on Kubernetes:

| | Istio | Linkerd |
|---|---|---|
| Sidecar proxy | Envoy | Rust-based (lightweight) |
| Complexity | High - 50+ CRDs | Low - focused feature set |
| Resource overhead | Higher | Lower |
| Best for | Large teams, advanced routing | Fast setup, lower overhead |

> 📌 **Remember:** A service mesh solves networking problems - it is not a replacement for Kubernetes Services, Ingress, or your application's own business logic. It sits below your application code and above the raw Kubernetes network layer.

> 🔴 **Common Mistake:** Installing a service mesh on a small cluster without accounting for sidecar memory. Each Envoy sidecar takes 50-100 MB. On a 100-pod cluster that is 5-10 GB of overhead just for the mesh layer.
===
---
term: ServiceAccount
slug: kubernetes-serviceaccount
cluster: kubernetes
---
A Kubernetes identity assigned to pods that controls what API operations the pod is permitted to perform within the cluster. Every pod runs under a ServiceAccount — if you don't specify one, Kubernetes automatically assigns the `default` ServiceAccount. ServiceAccounts are the foundation of pod-level RBAC: they are bound to Roles and ClusterRoles to grant or restrict cluster API access.

+++
## ServiceAccount — Giving Pods Their Own Identity

### Why Pods Need an Identity

Your application pods often need to talk to the Kubernetes API — to discover other services, watch ConfigMaps for config reloads, or scale other workloads. The cluster needs to know: who is this pod, and what is it allowed to do?

ServiceAccounts are the answer. Think of them as IAM roles for pods.

```text
+------------------------------------------+
| Pod (running your app)                   | <- "I am serviceaccount:
|                                          |    payment-processor"
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Kubernetes API Server                    | <- Receives request with
|                                          |    Bearer token from pod
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| RBAC Authorization Check                 | <- Does payment-processor
|                                          |    have GET on secrets?
+------------------------------------------+
            |               |
            v               v
    +------------+    +------------+
    | ALLOWED    |    | DENIED     |
    | 200 OK     |    | 403 Error  |
    +------------+    +------------+
```

### The Default ServiceAccount Problem

Every namespace gets a `default` ServiceAccount automatically. If you don't set `serviceAccountName` in your pod spec, your pods use this default SA.

```text
+------------------------------------------+
| Namespace: payments-prod                 |
|                                          |
|  default ServiceAccount (auto-created)   | <- ALL pods use this unless
|                                          |    you specify otherwise
|  payments-api pod  ──> default SA        |
|  fraud-checker pod ──> default SA        | <- Both pods share the same
|  batch-job pod     ──> default SA        |    identity and permissions
+------------------------------------------+
```

> ⚠️ **Security:** In older clusters, the `default` SA often has broad permissions inherited from cluster-admin bindings added during setup. In production, always create dedicated ServiceAccounts with the minimum permissions each workload actually needs — never rely on the default SA.

### Creating a Scoped ServiceAccount — Real Example

This example sets up a ServiceAccount for a Prometheus pod that needs to scrape metrics endpoints across the cluster:

```yaml
# 1. Create the ServiceAccount
apiVersion: v1
kind: ServiceAccount
metadata:
  name: prometheus-scraper
  namespace: monitoring
---
# 2. Create a ClusterRole with exactly the permissions needed
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: prometheus-metrics-reader
rules:
  - apiGroups: [""]
    resources: ["nodes", "pods", "services", "endpoints"]
    verbs: ["get", "list", "watch"]   # Read-only — cannot create or delete
  - apiGroups: [""]
    resources: ["nodes/metrics"]
    verbs: ["get"]
---
# 3. Bind the ClusterRole to the ServiceAccount
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: prometheus-scraper-binding
subjects:
  - kind: ServiceAccount
    name: prometheus-scraper
    namespace: monitoring
roleRef:
  kind: ClusterRole
  name: prometheus-metrics-reader
  apiGroup: rbac.authorization.k8s.io
---
# 4. Assign the ServiceAccount to the pod
apiVersion: apps/v1
kind: Deployment
metadata:
  name: prometheus
  namespace: monitoring
spec:
  template:
    spec:
      serviceAccountName: prometheus-scraper  # <- This is what links pod to SA
      containers:
        - name: prometheus
          image: prom/prometheus:v2.48.0
```

### How the Token Gets Into the Pod

Kubernetes automatically mounts the ServiceAccount token into every pod as a projected volume:

```text
+------------------------------------------+
| Pod filesystem                           |
|                                          |
| /var/run/secrets/                        |
|   kubernetes.io/                         |
|     serviceaccount/                      |
|       token        <- JWT Bearer token   |
|       ca.crt       <- API server CA cert |
|       namespace    <- Current namespace  |
+------------------------------------------+
```

```bash
# Read the token from inside a running pod
kubectl exec -it api-server-7d9f8b -n production -- \
  cat /var/run/secrets/kubernetes.io/serviceaccount/token

# Use the token to call the Kubernetes API from inside the pod
TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
curl -k -H "Authorization: Bearer $TOKEN" \
  https://kubernetes.default.svc/api/v1/namespaces/production/pods

# Inspect the token's contents (decoded JWT)
kubectl create token prometheus-scraper -n monitoring --duration=1h | \
  cut -d. -f2 | base64 -d 2>/dev/null | jq
```

### Disabling Auto-Mount for Non-API Pods

Most application pods don't need Kubernetes API access at all. Disabling the token mount reduces the attack surface — a compromised pod cannot use the token to probe the API:

```yaml
spec:
  serviceAccountName: payments-api-sa
  automountServiceAccountToken: false   # Don't mount the token — app doesn't need it
  containers:
    - name: payments-api
      image: registry.razorpay.in/payments-api:v3.1.2
```

### Troubleshooting Common ServiceAccount Problems

| Problem | Symptom | Fix |
| :--- | :--- | :--- |
| Pod gets 403 calling the API | `Error: Forbidden` in app logs | SA lacks the required verb — check with `kubectl auth can-i` as the SA |
| Pod stuck in `Pending` | `ServiceAccount not found` event | SA not created before the pod — create SA first, then deploy |
| Prometheus scraping fails | `403 Forbidden` on `/metrics` | ClusterRoleBinding is in wrong namespace or references wrong SA name |
| Token expired in long-running pods | API calls start failing after 24h | Use projected service account tokens with `expirationSeconds: 86400` and enable token rotation |
| CI bot has too much access | Blast radius concern | Replace cluster-admin SA with a minimal `ci-deployer` Role bound only to `deployments/patch` |

> 💡 **Tip:** At Swiggy's scale, every microservice has its own dedicated ServiceAccount with the least-privilege permissions it actually needs. This means a compromised payment pod cannot read secrets from the delivery namespace — the blast radius is contained to one workload.

> 📌 **Remember:** `kubectl auth can-i get pods --as=system:serviceaccount:monitoring:prometheus-scraper` is the fastest way to verify what a ServiceAccount is allowed to do without deploying anything. Always test this before going to production.

> 🔴 **Common Mistake:** Creating a ServiceAccount but forgetting to add `serviceAccountName` to the pod spec. The pod silently falls back to the `default` SA instead of the scoped one — and you won't notice until a permission error surfaces in production.

### Quick Reference

| Command | Purpose |
| :--- | :--- |
| `kubectl get serviceaccounts -n <ns>` | List all SAs in a namespace |
| `kubectl describe sa <name> -n <ns>` | See mounted secrets and token references |
| `kubectl create token <sa-name> -n <ns>` | Generate a short-lived token for testing |
| `kubectl auth can-i get pods --as=system:serviceaccount:<ns>:<sa>` | Test what an SA is allowed to do |
| `kubectl get rolebindings -n <ns> -o wide` | See which SAs are bound to which roles |
===
---
term: Sidecar Injection
slug: sidecar-injection
cluster: kubernetes
---
The automatic process by which a service mesh adds a proxy container to every new pod created in a labeled namespace. Triggered by a Kubernetes mutating admission webhook - no changes to application manifests are required.

+++
### What is Sidecar Injection

Sidecar injection is how the service mesh gets its proxy container into every pod automatically. You do not add the sidecar to your Deployment YAML. You label the namespace, and Kubernetes does the rest.

    Developer creates a Deployment
          |
          v
    Pod creation request sent to Kubernetes API server
          |
          v
    Mutating Admission Webhook intercepts the request
    (installed by the service mesh during setup)
          |
          v
    Webhook adds the sidecar proxy container to the pod spec
          |
          v
    Pod starts with two containers: app + sidecar

### Enabling Injection

Injection is controlled at the namespace level with a label:

```bash
## Enable automatic sidecar injection for the production namespace
kubectl label namespace production istio-injection=enabled

## Verify the label is applied
kubectl get namespace production --show-labels
```

After labeling, every new pod created in that namespace automatically gets the sidecar. Existing pods are not affected - they must be restarted to get the sidecar injected.

### Verifying Injection Worked

After deploying a pod to a labeled namespace, check the container count:

```bash
kubectl get pods -n production

## Correct output after injection:
## NAME                  READY   STATUS    RESTARTS
## orders-api-abc-xyz    2/2     Running   0

## 2/2 means: app container + sidecar both running
## 1/1 means: injection did not happen - check namespace label
```

### Manual Injection

You can also inject the sidecar manually for specific pods without labeling the namespace:

```bash
## Inject sidecar into a specific deployment manifest
istioctl kube-inject -f deployment.yaml | kubectl apply -f -
```

### Injection and mTLS

Sidecar injection is a prerequisite for mTLS. If a pod does not have a sidecar, it cannot participate in mTLS. This is why you must use PERMISSIVE mode during migration - pods without sidecars would fail all communication in STRICT mode.

    Namespace with label → pods get sidecars → mTLS capable
    Namespace without label → pods have no sidecars → mTLS not possible

> 📌 **Remember:** Labeling a namespace only affects NEW pods. If you label a namespace and existing pods are already running, those pods still have no sidecar. You must delete and recreate them (or roll the deployment) to trigger injection.

> 🔴 **Common Mistake:** Labeling kube-system, istio-system, or kube-public for sidecar injection. These namespaces contain core cluster components that will break if their traffic is intercepted by mesh proxies. Only label application namespaces.
===
---
term: Sidecar Proxy
slug: sidecar-proxy
cluster: kubernetes
---
A proxy container automatically injected into every pod in a service mesh. It intercepts all inbound and outbound traffic for the pod, enabling the mesh to apply encryption, retry logic, metrics collection, and routing rules without touching application code.

+++
### What is a Sidecar Proxy

The sidecar proxy is the mechanism that makes a service mesh work without application changes. When a pod is created in a mesh-enabled namespace, a second container is automatically injected into it alongside the application container. This second container is the sidecar proxy.

    Pod (before mesh)          Pod (after mesh injection)
    +------------------+       +------------------+
    |   Your app       |       |   Your app       |
    |   container      |       |   container      |
    +------------------+       +------------------+
                               |   Sidecar proxy  |
                               |   (auto-injected)|
                               +------------------+

The sidecar and your app share the same network namespace. The sidecar uses iptables rules to intercept all traffic coming in and going out of the pod - your app never knows the proxy is there.

### The Secretary Analogy

Think of the sidecar proxy as a secretary sitting outside every meeting room. Every letter going into the room passes through the secretary first. Every letter going out passes through the secretary too. The people inside the room do not know the secretary is there - they just send and receive as normal.

The secretary:
* Logs every letter (metrics and tracing)
* Checks credentials before delivery (mTLS)
* Can hold back letters if the room is too busy (circuit breaking)
* Can route urgent letters to a backup room (failover)

### What the Sidecar Proxy Does

    Inbound traffic:
    External request → Sidecar → validates mTLS certificate → App receives request

    Outbound traffic:
    App sends request → Sidecar intercepts → applies retry/timeout/routing → forwards

    The app opens plain HTTP. The sidecar upgrades to mTLS automatically.
    The app receives plain HTTP. The sidecar decrypted the mTLS response.

### Proxy Implementations

    Istio:   Envoy proxy (C++, feature-rich, higher memory usage)
    Linkerd: Rust-based micro-proxy (lightweight, lower overhead, fewer features)

### Relationship to Control Plane and Data Plane

The sidecar proxy IS the data plane. All sidecars running in your cluster together form the data plane - this is where actual traffic flows. The Control Plane (istiod) pushes configuration to these sidecars and tells them what policies to apply.

> 📌 **Remember:** The sidecar proxy intercepts traffic using iptables rules at the pod network namespace level. This happens transparently - no code changes in the application, no special libraries, no SDK required.

> 🔴 **Common Mistake:** Injecting sidecars into system namespaces like kube-system or istio-system. These system pods were not designed to have their traffic intercepted. Sidecar injection in system namespaces can break DNS, core control plane functions, and other critical cluster components.
===
---
term: StatefulSet
slug: kubernetes-statefulset
cluster: kubernetes
---
A Kubernetes workload controller designed for applications that require stable, persistent identity across pod restarts — such as databases, message queues, and distributed stores. Unlike Deployments, each StatefulSet pod gets a predictable name, dedicated storage, and starts/stops in a guaranteed sequential order.

+++
## StatefulSet — Running Stateful Apps in Kubernetes

### Why Deployments Break for Databases

A standard Deployment treats all pods as identical and disposable. Pod names are random (`postgres-7d9f8c-xkqzp`), storage is not guaranteed to follow a pod, and all pods can start or die simultaneously.

For a PostgreSQL primary-replica setup at Zerodha, this is catastrophic:

```text
+------------------------------------------+
| Deployment (WRONG for databases)         |
|                                          |
| postgres-7d9f8c-xkqzp  <- random name   | <- If pod dies, new pod gets
| postgres-7d9f8c-ab1cd  <- random name   |    a different random name.
|                                          |    Replicas lose their target.
| Shared PVC: postgres-data                | <- Two pods writing to the same
|   ^ both pods mount this                |    disk = data corruption
+------------------------------------------+

+------------------------------------------+
| StatefulSet (CORRECT for databases)      |
|                                          |
| postgres-0  <- stable, permanent name   | <- Always the primary.
| postgres-1  <- stable, permanent name   |    Replicas always know where
| postgres-2  <- stable, permanent name   |    to replicate from.
|                                          |
| postgres-data-0  <- dedicated PVC       | <- Each pod owns its own disk.
| postgres-data-1  <- dedicated PVC       |    PVC survives pod restarts.
| postgres-data-2  <- dedicated PVC       |
+------------------------------------------+
```

### The Three Guarantees StatefulSet Provides

**1. Stable Network Identity**

Each pod gets a permanent DNS name that never changes, even after restarts:

```text
+------------------------------------------+
| DNS record format:                       |
|                                          |
| <pod-name>.<headless-svc>.<ns>.svc.cluster.local
|                                          |
| postgres-0.postgres-svc.production.svc.cluster.local
| postgres-1.postgres-svc.production.svc.cluster.local
| postgres-2.postgres-svc.production.svc.cluster.local
+------------------------------------------+
```

**2. Ordered Startup and Shutdown**

```text
+------------+     +------------+     +------------+
| postgres-0 |     | postgres-1 |     | postgres-2 |
|            |     |            |     |            |
| Starts 1st | --> | Starts 2nd | --> | Starts 3rd |
| (primary)  |     | (Running?) |     | (Running?) |
+------------+     +------------+     +------------+

Shutdown order is reversed:
postgres-2 stops -> postgres-1 stops -> postgres-0 stops (primary last)
```

**3. Persistent Volume Per Pod**

Each pod gets its own PVC via `volumeClaimTemplates`. The PVC survives pod deletion — when the pod recreates, it reattaches to the same volume automatically.

### A Real StatefulSet Manifest — Redis Cluster

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: redis
  namespace: production
spec:
  serviceName: redis-headless           # Must reference a Headless Service
  replicas: 3
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
        - name: redis
          image: redis:7.2-alpine
          ports:
            - containerPort: 6379
          volumeMounts:
            - name: redis-data
              mountPath: /data          # Each pod mounts its own /data volume
          resources:
            requests:
              memory: "256Mi"
              cpu: "100m"
            limits:
              memory: "512Mi"
              cpu: "500m"
  volumeClaimTemplates:                 # This is what makes it a StatefulSet
    - metadata:
        name: redis-data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: gp3-encrypted
        resources:
          requests:
            storage: 10Gi              # Each of 3 pods gets its own 10Gi PVC
                                       # Total: 30Gi provisioned automatically
```

### Headless Service — The Required Companion

StatefulSets require a Headless Service (`clusterIP: None`) to assign stable DNS records to each individual pod:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: redis-headless
  namespace: production
spec:
  clusterIP: None          # "Headless" — no virtual IP, just DNS per pod
  selector:
    app: redis
  ports:
    - port: 6379
      name: redis
```

```text
+------------------------------------------+    +------------------------------------------+
| Regular Service (clusterIP: 10.96.0.5)  |    | Headless Service (clusterIP: None)       |
|                                          |    |                                          |
| DNS: redis-svc.production.svc...         |    | DNS: redis-0.redis-headless.production.. |
| Routes to ANY redis pod (random)         |    | DNS: redis-1.redis-headless.production.. |
| Good for stateless read balancing        |    | Routes to SPECIFIC pod (by ordinal)      |
|                                          |    | Required for primary-replica topology    |
+------------------------------------------+    +------------------------------------------+
```

> 📌 **Remember:** Without the Headless Service, pods don't get their individual DNS records. The `serviceName` in your StatefulSet spec MUST exactly match the Headless Service `metadata.name` — a mismatch means pods start but DNS never resolves.

### Managing StatefulSet Pods

```bash
# List all pods — notice the stable ordinal names
kubectl get pods -n production -l app=redis
# NAME      READY   STATUS    RESTARTS   AGE
# redis-0   1/1     Running   0          5d
# redis-1   1/1     Running   0          5d
# redis-2   1/1     Running   0          5d

# List the auto-created PVCs (one per pod)
kubectl get pvc -n production -l app=redis
# NAME               STATUS   VOLUME                     CAPACITY
# redis-data-redis-0 Bound    pvc-3a8f2c1d-...           10Gi
# redis-data-redis-1 Bound    pvc-5c2e4b1a-...           10Gi
# redis-data-redis-2 Bound    pvc-7d3f9c2b-...           10Gi

# Scale up — redis-3 will be created with its own PVC
kubectl scale statefulset redis --replicas=4 -n production

# Rolling update (in reverse order: 2, 1, 0)
kubectl rollout status statefulset/redis -n production
```

### StatefulSet vs Deployment — Decision Guide

| Factor | Use Deployment | Use StatefulSet |
| :--- | :--- | :--- |
| App stores state to disk | No | Yes |
| Pods need unique identity | No | Yes |
| All pods are interchangeable | Yes | No |
| Startup order matters | No | Yes |
| Examples | API servers, web frontends | PostgreSQL, Kafka, Elasticsearch, Redis Cluster, ZooKeeper |

### Troubleshooting Common StatefulSet Problems

| Problem | Symptom | Fix |
| :--- | :--- | :--- |
| Pod stuck in `Pending` | `redis-1` never starts | `redis-0` is not yet in `Running` state — fix the first pod before others proceed |
| PVC not binding | `redis-data-redis-0` stuck in `Pending` | StorageClass missing or wrong AZ — check `kubectl describe pvc redis-data-redis-0` events |
| Pod recreated but lost data | Data empty after restart | Pod reattached to wrong PVC — verify PVC name matches pod ordinal exactly |
| Headless Service DNS not resolving | `nslookup redis-0.redis-headless` fails | `serviceName` in StatefulSet spec doesn't match the Headless Service name |
| Scale-down left orphan PVCs | PVCs remain after `replicas: 1` | StatefulSet never auto-deletes PVCs on scale-down — delete manually after confirming data is safe |

> 🔴 **Common Mistake:** Running a database as a Deployment with a single shared PVC. When the pod reschedules to a different node, the `ReadWriteOnce` PVC cannot follow to a different node, leaving the pod permanently stuck in `Pending`.

> ⚠️ **Security:** Never run StatefulSet pods as `root` inside the container. A pod breakout on a database StatefulSet with root access can corrupt data or exfiltrate the entire volume. Always set `securityContext.runAsNonRoot: true` and `readOnlyRootFilesystem: true` on StatefulSet containers.

> 💡 **Tip:** When upgrading StatefulSets (e.g., Redis version bump), use `updateStrategy: RollingUpdate` with `partition: 2` to canary-test the upgrade on only the last pod first. Once verified healthy, set `partition: 0` to roll out to all pods.
===
---
term: Taint
slug: taint
cluster: kubernetes
---
A key-value property applied to a Kubernetes node that repels pods from being scheduled onto it unless the pod explicitly declares a matching Toleration, enabling controlled and dedicated workload placement.

+++
## Taint — Extended Technical Detail

### What is a Taint in Simple Terms?

A taint is like putting a **"No Entry" sign** on a node. By default, no pod will be scheduled on a tainted node. Only pods that explicitly say "I am allowed to go here" (via a Toleration) will be scheduled there.

```text
+------------------------------------------+
| Without Taint                            |
|                                          |
| gpu-node-1  <- any pod can land here    | <- Regular API pods, batch jobs,
| gpu-node-2  <- any pod can land here    |    and GPU workloads all compete
|                                          |    for expensive GPU nodes
+------------------------------------------+

+------------------------------------------+
| With Taint: workload=gpu:NoSchedule      |
|                                          |
| gpu-node-1  [TAINTED]                   | <- Only pods with matching
| gpu-node-2  [TAINTED]                   |    Toleration can land here.
|                                          |    API pods are repelled.
+------------------------------------------+
```

### Real Use Case

At Hotstar, GPU nodes for video transcoding are expensive (10x the cost of regular nodes). Tainting them ensures only transcoding pods run there — not regular API pods accidentally consuming GPU capacity during a traffic spike.

### Taint Effects — The Three Modes

```text
+------------------------+    +------------------------+    +------------------------+
| NoSchedule             |    | PreferNoSchedule       |    | NoExecute              |
|                        |    |                        |    |                        |
| New pods without       |    | Kubernetes will TRY    |    | New pods repelled AND  |
| Toleration will NOT    |    | to avoid this node     |    | existing pods without  |
| be scheduled here      |    | but may use it if no   |    | Toleration are EVICTED |
|                        |    | other node is free     |    |                        |
| Existing pods: safe    |    | Existing pods: safe    |    | Use for: maintenance   |
| Use for: isolation     |    | Use for: soft hints    |    | and node draining      |
+------------------------+    +------------------------+    +------------------------+
```

### How to Add a Taint to a Node

```bash
# Taint a node — only GPU workloads allowed
kubectl taint nodes gpu-node-1 workload=gpu:NoSchedule
# Taint format: key=value:effect

# Taint for node maintenance — evicts non-tolerating pods immediately
kubectl taint nodes mumbai-worker-3 maintenance=patching:NoExecute

# Taint without a value (key-only taint)
kubectl taint nodes gpu-node-1 dedicated:NoSchedule

# Verify the taint was applied
kubectl describe node gpu-node-1 | grep -A 5 Taints
# Taints: workload=gpu:NoSchedule
```

### How to Remove a Taint

```bash
# Add a minus sign at the end to remove — exact key=value:effect match required
kubectl taint nodes gpu-node-1 workload=gpu:NoSchedule-

# Remove a key-only taint
kubectl taint nodes gpu-node-1 dedicated:NoSchedule-

# Verify taint is gone
kubectl describe node gpu-node-1 | grep Taints
# Taints: <none>
```

### The Matching Toleration in Pod Spec

A taint does nothing without a matching Toleration in the pod spec:

```yaml
# deployment.yaml — GPU transcoding pod that tolerates the taint
apiVersion: apps/v1
kind: Deployment
metadata:
  name: video-transcoder
  namespace: streaming-prod
spec:
  template:
    spec:
      tolerations:
        - key: "workload"
          operator: "Equal"
          value: "gpu"
          effect: "NoSchedule"    # Must match the taint effect exactly
      nodeSelector:
        workload: gpu             # Also add nodeSelector to PREFER GPU nodes
      containers:
        - name: transcoder
          image: registry.hotstar.in/transcoder:v4.2.1
          resources:
            limits:
              nvidia.com/gpu: "1"  # Request 1 GPU
```

### How to View Taints on All Nodes

```bash
# Custom column output — quick overview
kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints

# Full taint details including key, value, effect
kubectl get nodes -o json | \
  jq '.items[] | {name: .metadata.name, taints: .spec.taints}'

# Check a specific node
kubectl describe node mumbai-worker-3 | grep -A 10 Taints
```

### Taint + Toleration + NodeAffinity — The Complete Pattern

For hard node dedication (only GPU pods on GPU nodes, and GPU pods ONLY on GPU nodes), combine all three:

```yaml
spec:
  tolerations:
    - key: "workload"
      operator: "Equal"
      value: "gpu"
      effect: "NoSchedule"
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: workload
                operator: In
                values: ["gpu"]
```

```text
+------------------------------------------+
| Taint on node                            | <- Repels non-GPU pods
+------------------------------------------+
| Toleration on pod                        | <- Allows GPU pod past the repel
+------------------------------------------+
| NodeAffinity on pod                      | <- Ensures GPU pod goes ONLY to
|                                          |    GPU nodes (not just tolerates)
+------------------------------------------+
```

### Troubleshooting Common Taint Problems

| Problem | Symptom | Fix |
| :--- | :--- | :--- |
| Pod stuck in `Pending` with taint | `0/5 nodes are available: 5 node(s) had taint` | Pod missing Toleration — add matching `tolerations` block to pod spec |
| Toleration set but pod still Pending | Pod has Toleration but won't schedule | Toleration `effect` doesn't match taint `effect` — they must be identical |
| Non-GPU pods landing on GPU nodes | Cost spike on GPU instance billing | Taint is set but pods have a catch-all Toleration (`operator: Exists`) — scope the Toleration to a specific key and value |
| NoExecute evicting critical pods | Running pods evicted unexpectedly | Wrong node tainted — verify `kubectl get nodes` names before applying `NoExecute` |
| Taint not removed after maintenance | Node still repelling pods after patch | Forgot the trailing `-` in `kubectl taint` remove command — re-run with `-` suffix |

> 📌 **Remember:** Taints and Tolerations work together. A taint on a node does nothing unless the pod also has the matching Toleration. Forgetting the Toleration means the pod stays in `Pending` forever — and `kubectl describe pod` will show `node(s) had taint` in the Events section.

> 💡 **Tip:** Use `NoExecute` taint effect during node maintenance. It automatically evicts all non-tolerating pods, so you can safely patch the node without running `kubectl drain` manually. The system daemonsets (kube-proxy, CNI) always have built-in Tolerations for system taints and will not be evicted.

> ⚠️ **Security:** On PCI-DSS workloads like Razorpay's card processing pods, use `NoSchedule` taints on dedicated nodes to ensure no other workload can co-reside on those nodes. Co-tenancy on the same node means potential side-channel attacks via shared CPU caches — taint-based isolation is a critical compliance control.

> 🔴 **Common Mistake:** Using `operator: Exists` without a `key` in a Toleration. This creates a wildcard Toleration that matches ALL taints on ALL nodes — effectively defeating every taint in the cluster for that pod. Always scope Tolerations to a specific `key`.
===
---
term: Toleration
slug: toleration
cluster: kubernetes
---
A pod-level configuration in Kubernetes that allows the scheduler to place a pod onto a node that carries a matching Taint, enabling specific workloads to run on dedicated or restricted nodes.

+++
## Toleration — Extended Technical Detail

### What is a Toleration in Simple Terms?

A Toleration is the pod's way of saying **"I am allowed on that restricted node."** It is the matching key to the Taint lock on the node. Without a Toleration, a pod is automatically repelled by any node that carries a matching Taint.

```text
+------------------------------------------+
| Node: gpu-node-1                         |
| Taint: workload=gpu:NoSchedule           | <- Node repels all pods by default
+------------------------------------------+

+------------------------------------------+
| Regular API Pod                          |
| No Toleration                            | <- REPELLED — stays on untainted nodes
+------------------------------------------+

+------------------------------------------+
| GPU Transcoding Pod                      |
| Toleration: workload=gpu:NoSchedule      | <- ALLOWED — can land on tainted node
+------------------------------------------+
```

### Toleration in a Pod Spec

```yaml
# Pod spec for a GPU encoding job that tolerates the GPU node taint
apiVersion: v1
kind: Pod
metadata:
  name: video-encoder
  namespace: streaming-prod
spec:
  tolerations:
    - key: "workload"
      operator: "Equal"
      value: "gpu"
      effect: "NoSchedule"   # Must match the taint effect exactly
  containers:
    - name: encoder
      image: registry.hotstar.in/video-encoder:v3.1.0
      resources:
        limits:
          nvidia.com/gpu: 1
```

### Toleration Operators — Equal vs Exists

```text
+------------------------+          +------------------------------+
| operator: Equal        |          | operator: Exists             |
|                        |          |                              |
| key=workload           | <------> | key=workload                 |
| value=gpu              |          | (value is ignored)           |
| effect=NoSchedule      |          | effect=NoSchedule            |
|                        |          |                              |
| Matches ONLY taints    |          | Matches ANY taint with       |
| where key=workload     |          | key=workload regardless      |
| AND value=gpu          |          | of its value                 |
+------------------------+          +------------------------------+
```

```bash
# Equal — key AND value must both match the taint exactly
tolerations:
  - key: "workload"
    operator: "Equal"
    value: "gpu"
    effect: "NoSchedule"

# Exists — only the key needs to match, value is ignored
tolerations:
  - key: "workload"
    operator: "Exists"
    effect: "NoSchedule"

# Universal — tolerates ALL taints on ALL nodes (empty key + Exists)
tolerations:
  - operator: "Exists"   # No key — matches every taint in the cluster
```

### Toleration with tolerationSeconds (for NoExecute)

When a node gets a `NoExecute` taint (e.g., during a node failure), Kubernetes evicts pods that don't tolerate it. You can delay eviction using `tolerationSeconds`:

```yaml
spec:
  tolerations:
    - key: "node.kubernetes.io/not-ready"
      operator: "Exists"
      effect: "NoExecute"
      tolerationSeconds: 300   # Stay on the node for 5 minutes before eviction
                               # Useful for Zerodha's trading pods during brief node blips
```

```text
+------------------------------------------+
| Node becomes NotReady                    | <- Hardware hiccup on mumbai-worker-3
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| NoExecute taint auto-applied             | <- Kubernetes adds system taint
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Pod with tolerationSeconds: 300          | <- Waits 5 min before evicting
| Pod without tolerationSeconds            | <- Evicted immediately
+------------------------------------------+
```

### Toleration + NodeAffinity — The Complete Pattern

A Toleration only allows a pod onto a tainted node — it does not guarantee the pod lands there. To ensure the pod goes exclusively to the intended node, combine Toleration with NodeAffinity:

```yaml
# deployment.yaml — video transcoder exclusively on GPU nodes at Hotstar
spec:
  tolerations:
    - key: "workload"
      operator: "Equal"
      value: "gpu"
      effect: "NoSchedule"       # Step 1: Allow past the taint repel
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: workload
                operator: In
                values: ["gpu"]  # Step 2: Pin to GPU nodes only
  containers:
    - name: transcoder
      image: registry.hotstar.in/transcoder:v4.2.1
      resources:
        limits:
          nvidia.com/gpu: "1"
```

```text
+------------------------------------------+
| Toleration on pod                        | <- Unlocks the tainted node
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| NodeAffinity on pod                      | <- Forces pod to GPU nodes only
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| GPU node exclusively runs GPU workloads  | <- Isolation achieved
+------------------------------------------+
```

### System Tolerations on DaemonSets

Critical system DaemonSets (kube-proxy, CNI, log collectors) automatically carry built-in Tolerations so they run on every node including tainted ones:

```bash
# Check the built-in tolerations on a system DaemonSet
kubectl get daemonset kube-proxy -n kube-system -o yaml | grep -A 20 tolerations

# Output — kube-proxy tolerates everything
# tolerations:
# - operator: Exists    <-- matches ALL taints, runs everywhere
```

### Troubleshooting Common Toleration Problems

| Problem | Symptom | Fix |
| :--- | :--- | :--- |
| Pod stuck in Pending | `0/5 nodes available: node(s) had taint` | Pod is missing a Toleration — add `tolerations` block with matching key, value, and effect |
| Toleration set but pod still Pending | Pod has Toleration but won't schedule | Toleration `effect` doesn't match taint `effect` — they must be identical |
| Pod not landing on intended node | Pod schedules on random untainted nodes | Toleration allows the node but doesn't pin the pod — add `nodeAffinity` or `nodeSelector` |
| Non-GPU pods landing on GPU nodes | Cost spike on GPU instance billing | Pod has `operator: Exists` with no key — wildcard Toleration bypasses all taints |
| Pod evicted unexpectedly after node event | Running pod disappears during node hiccup | Missing `tolerationSeconds` on `NoExecute` Toleration — add a grace period |

> 💡 **Tip:** Use `operator: Exists` with an empty key to create a pod that tolerates ALL taints on ALL nodes — useful for critical system DaemonSets like log collectors (Fluentd, Filebeat) that must run on every node including tainted GPU and dedicated nodes.

> 📌 **Remember:** A Toleration is permission, not a directive. It tells Kubernetes "this pod is allowed on tainted nodes" — but without a `nodeAffinity` or `nodeSelector`, the scheduler may still place the pod on a cheaper untainted node. Always pair Toleration with affinity rules for hard node dedication.

> ⚠️ **Security:** At Razorpay, PCI-DSS compliance requires that card-processing pods run only on dedicated, isolated nodes. Set `operator: Equal` with the exact taint key and value — never `operator: Exists` — to prevent these pods from accidentally tolerating unintended taints and landing on shared infrastructure.

> 🔴 **Common Mistake:** Using `operator: Exists` without a `key` in a Toleration. This is a wildcard that matches every taint on every node in the cluster — effectively defeating all taint-based isolation for that pod. Always scope Tolerations to a specific `key` unless you explicitly need universal placement (system DaemonSets only).
===
---
term: Traffic Splitting
slug: traffic-splitting-mesh
cluster: kubernetes
---
A service mesh capability that routes a specified percentage of requests to different versions of a service simultaneously. Used for canary releases, A/B testing, and blue-green deployments without changing replica counts.

+++
### What is Traffic Splitting

Traffic splitting sends a portion of live requests to a new version of a service before fully rolling it out. This lets you validate the new version with real traffic and real users before committing to a full deployment.

    All traffic → v1 (safe, proven, production)

    During canary:
    95% of traffic → v1
    5% of traffic  → v2 (new version being tested)

    After validation:
    100% of traffic → v2

### Without a Service Mesh

Without a service mesh, traffic splitting in Kubernetes requires adjusting replica counts to approximate percentages:

    Want 5% to v2:
    Deploy 1 pod of v2, 19 pods of v1
    Kubernetes Service distributes requests proportionally
    5% → v2, 95% → v1 (approximately)

Problems:
* 1 pod of v2 for 5% means you run 20 total pods for what should be 10
* You cannot get below 5% without running more than 20 pods
* Cannot control by header, user segment, or any other attribute

### With Istio Traffic Splitting

Istio uses a VirtualService to set exact traffic weights and a DestinationRule to define which pods belong to which version:

```yaml
## VirtualService: controls the traffic split
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: restaurant-service
  namespace: production
spec:
  hosts:
    - restaurant-service
  http:
    - route:
        - destination:
            host: restaurant-service
            subset: v1
          weight: 95
        - destination:
            host: restaurant-service
            subset: v2
          weight: 5
```

```yaml
## DestinationRule: defines which pods are v1 and v2
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: restaurant-service
  namespace: production
spec:
  host: restaurant-service
  subsets:
    - name: v1
      labels:
        version: "v1"
    - name: v2
      labels:
        version: "v2"
```

The weights are exact - 5% of requests go to v2 regardless of how many pods each version has.

### Header-Based Traffic Splitting

For internal testing without affecting customers:

```yaml
http:
  - match:
      - headers:
          x-canary:
            exact: "true"
    route:
      - destination:
          host: restaurant-service
          subset: v2
  - route:
      - destination:
          host: restaurant-service
          subset: v1
```

QA engineers add the x-canary: true header in their requests. All other requests go to v1.

### Rollback

To roll back a canary deployment, set v1 weight to 100 and v2 to 0. Or delete the VirtualService entirely to return to default Kubernetes Service routing.

> 📌 **Remember:** Both VirtualService and DestinationRule are required for traffic splitting. VirtualService defines the weights and routes. DestinationRule defines which pods are in each subset. Applying one without the other causes 503 errors.

> 💡 **Tip:** During a canary, watch error rate and p99 latency for v2 in Kiali. If both look healthy after your monitoring window, gradually increase v2 weight: 5% → 25% → 50% → 100%. If errors spike at any step, immediately set v2 weight to 0.
===
---
term: VirtualService
slug: virtualservice-istio
cluster: kubernetes
---
An Istio custom resource that defines how requests are routed to services. It replaces the default Kubernetes Service routing with precise traffic rules - including weighted splits, header matching, retries, timeouts, and fault injection.

+++
### What is a VirtualService

A Kubernetes Service by default routes requests to all matching pods equally, round-robin. A VirtualService changes this - it intercepts routing at the sidecar level and applies more sophisticated rules before forwarding.

    Without VirtualService:
    Request to orders-service → Kubernetes Service → random pod (round-robin)

    With VirtualService:
    Request to orders-service → Envoy sidecar reads VirtualService rules
    → if header x-canary: true → route to v2 subset
    → else if 10% probability → route to v2 subset
    → else → route to v1 subset

### VirtualService Structure

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: orders-service
  namespace: production
spec:
  hosts:
    - orders-service    ## which service this applies to
  http:
    - match:            ## optional matching rules
        - headers:
            x-canary:
              exact: "true"
      route:
        - destination:
            host: orders-service
            subset: v2  ## defined in DestinationRule
    - route:            ## default route (no match required)
        - destination:
            host: orders-service
            subset: v1
          weight: 90
        - destination:
            host: orders-service
            subset: v2
          weight: 10
```

### What You Can Match On

    HTTP method:     GET, POST, PUT, DELETE
    URI path:        prefix, exact, regex
    Headers:         exact value, prefix, regex
    Query params:    exact value, regex
    Source labels:   which calling service triggers this rule

### What You Can Do in the Route

    Weight:          exact percentage to each destination (must sum to 100)
    Timeout:         maximum time to wait for a response
    Retries:         how many times to retry on failure, which errors trigger retry
    Fault injection: inject delays or errors for chaos testing

```yaml
## Example with timeout and retries
http:
  - route:
      - destination:
          host: payments-service
          subset: v1
    timeout: 3s
    retries:
      attempts: 3
      perTryTimeout: 1s
      retryOn: 5xx,connect-failure
```

### VirtualService Requires DestinationRule for Subsets

If your VirtualService references subset names (v1, v2), you must have a DestinationRule that defines those subsets. Missing DestinationRule causes 503 errors immediately.

```bash
## Check for configuration issues before applying
istioctl analyze virtualservice.yaml
```

> 📌 **Remember:** VirtualService controls HOW traffic is routed. DestinationRule controls WHERE traffic goes (which pods are in each subset) and WHAT policies apply (circuit breaking, connection limits). You need both for traffic splitting to work.

> 🔴 **Common Mistake:** Applying a VirtualService that references subset v2 before creating the DestinationRule that defines v2. Istio returns 503 for all traffic matching that route. Always apply the DestinationRule first, or use `istioctl analyze` to catch this error before deployment.
===
