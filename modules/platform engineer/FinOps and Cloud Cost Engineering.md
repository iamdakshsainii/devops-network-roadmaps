---
title: "FinOps and Cloud Cost Engineering"
slug: "finops-cloud-cost-engineering-kubernetes"
tags: "FINOPS,KUBECOST,KARPENTER,SPOT-INSTANCES,COST-OPTIMIZATION,VPA,RIGHTSIZING,KUBERNETES,CLOUD-COST,CHARGEBACK"
description: "Master FinOps for Kubernetes — understand unit economics, implement cost visibility with Kubecost, cut EC2 costs 60-70% with Karpenter and Spot instances, and right-size workloads to eliminate waste."
primaryKeyword: "FinOps Kubernetes cost optimization Kubecost Karpenter Spot instances"
---

## Why FinOps Matters — The Problem Nobody Wants to Talk About

It is 2pm on a Tuesday. Your CFO walks over with last month's AWS bill. "Why did cloud spend go up 40%?" You stare at the invoice — EC2, EKS, NAT Gateway, data transfer, something called Elastic Load Balancing — and you have no idea which of your fifteen applications caused the spike.

This happens at every Indian product company at some point. Zerodha, Razorpay, Swiggy — they all faced it. Kubernetes made deployments easy but created a cost attribution nightmare. When everything runs as pods on shared nodes in shared clusters, the clean lines between "your application" and "my application" disappear into a blur of resource requests and cluster overhead.

The deeper problem: most teams are running Kubernetes clusters at 12% average CPU utilisation. They are paying for 100% and using 12%. The rest is either idle capacity, over-provisioned pods, or missing Spot coverage.

**FinOps** is the discipline that fixes this. It brings together engineering, finance, and business teams to answer three questions:

* What is actually running and what does it cost?
* Is the cost proportional to the value it delivers?
* What can be eliminated, rightsized, or discounted?

This module teaches you the tools and patterns to answer all three.

---

## The FinOps Framework — Inform, Optimize, Operate

The FinOps Foundation defines three phases that teams cycle through continuously. Understanding this cycle prevents the most common mistake: jumping to cost cuts before you understand what you are cutting.

```
INFORM → OPTIMIZE → OPERATE → back to INFORM
```

**Inform** — Get visibility before doing anything else. You cannot optimise what you cannot see. This phase is about understanding where money is going: which namespaces, which teams, which services, which cloud resources.

**Optimize** — Once you have visibility, identify what to change. Rightsizing over-provisioned pods. Moving workloads to Spot instances. Purchasing Reserved Instances for stable baseline workloads. Eliminating idle resources.

**Operate** — Implement the changes, measure the results, and build accountability. Give teams ownership of their costs. Set budgets and alerts. Make cost a first-class concern in every deployment decision.

> 📌 **Remember:** Most teams start at Optimize — buying commitments, switching to Spot, rightsizing — without going through Inform first. This is how you accidentally cut the wrong thing and break production. Always spend at least two weeks in Inform mode before touching anything.

---

## Unit Economics — What Good Cost Looks Like

Raw cloud spend is a meaningless number without context. ₹50L per month — is that good or bad? It depends entirely on what that money produces.

**Unit economics** is the cost of delivering one unit of product value:

```
Cost per active user      = Total infra spend ÷ Monthly active users
Cost per API request      = API tier spend ÷ Monthly API requests
Cost per payment          = Payment service spend ÷ Payments processed
Cost per order            = Backend spend ÷ Orders fulfilled
```

This is how mature engineering teams at Swiggy and PhonePe think about infrastructure cost — not as an absolute number but as a ratio against business output.

**Example — a healthy vs unhealthy trend:**

```
Month 1:
  MAU: 500,000
  Infra spend: ₹20L
  Cost per MAU: ₹4.00

Month 2:
  MAU: 600,000 (+20%)
  Infra spend: ₹30L (+50%)
  Cost per MAU: ₹5.00  ← Getting worse

Month 3:
  MAU: 700,000 (+17%)
  Infra spend: ₹31L (+3%)
  Cost per MAU: ₹4.43  ← Getting better (rightsizing worked)
```

The first metric tells you the cloud bill went up. The second tells you whether you are becoming more or less efficient as you scale. They are completely different questions.

### Showback vs Chargeback

Before implementing cost attribution, understand what you are actually trying to achieve.

**Showback** — Show teams how much their applications cost without affecting their budgets. Informational only. Goal: awareness and behaviour change through transparency. This is where everyone should start.

**Chargeback** — Costs actually flow into team budgets. Real money changes hands. This requires defensible accuracy because teams will challenge charges they do not understand.

> 💡 **Tip:** Start with showback. Run it for 2-3 months before considering chargeback. In that time you will find attribution gaps, fix labelling issues, and build team trust in the numbers. Chargeback before accuracy is established destroys team relationships faster than any cost savings justify.

---

## Cost Attribution — Making Sense of Shared Infrastructure

The hardest part of Kubernetes FinOps is that shared infrastructure costs genuinely cannot be cleanly attributed to individual applications. Trying to force perfect attribution creates false precision.

### What Can Be Directly Attributed

| Cost Type | Attribution Method |
|:---|:---|
| Pod compute (CPU + memory) | Namespace resource consumption |
| Persistent volumes | PVC per application |
| RDS / managed databases | Tagged per application |
| ElastiCache / Redis | Tagged per application |
| S3 buckets | Tagged per application |

### What Cannot Be Cleanly Attributed

| Shared Cost | Why It Is Shared |
|:---|:---|
| EKS control plane ($73/month) | One cluster, all applications benefit |
| Cluster Autoscaler | Scales nodes for everyone |
| Nginx Ingress Controller | Routes traffic for all services |
| CoreDNS, kube-proxy | Kubernetes system services |
| Prometheus, Grafana | Monitoring for all teams |
| NAT Gateway | Outbound internet for all pods |
| Idle/headroom capacity | Reserved for spikes, not any one app |

### The Proportional Allocation Formula

Rather than forcing attribution of shared costs, distribute them proportionally based on each application's share of directly attributable costs.

```
Direct Attribution (70% of spend):
  payment-service:    ₹4.2L  (20%)
  order-service:      ₹6.3L  (30%)
  user-service:       ₹4.2L  (20%)
  restaurant-service: ₹6.3L  (30%)
  Total:              ₹21L

Shared Costs (30% of spend):
  EKS control plane, ingress, monitoring, idle: ₹9L

Each service's share of shared costs = their % of direct costs × ₹9L
  payment-service: 20% × ₹9L = ₹1.8L
  order-service:   30% × ₹9L = ₹2.7L

Final total per service:
  payment-service:    ₹4.2L + ₹1.8L = ₹6.0L
  order-service:      ₹6.3L + ₹2.7L = ₹9.0L
```

This model is honest, defensible, and easy to explain. It acknowledges that shared infrastructure exists rather than pretending everything can be attributed to individual pods.

---

## Tagging Strategy — The Foundation of Everything

Cost attribution breaks down without consistent resource tagging. A tag applied to 80% of resources is nearly useless — you will always be chasing the untagged 20%.

### Mandatory Tags for Every Resource

```yaml
## Apply to all Kubernetes workloads
labels:
  team: platform                    ## owning team
  app: payment-service              ## application name
  environment: production           ## prod / staging / dev
  cost-center: engineering          ## for finance allocation

## Apply to all AWS resources (EC2, RDS, S3, etc.)
tags:
  Team: platform
  Application: payment-service
  Environment: production
  CostCenter: engineering
  ManagedBy: terraform
```

### Namespace-Based Attribution — The Simplest Approach

The cleanest attribution model uses one namespace per application. Each application owns its namespace. Everything in that namespace is attributed to that application. No complex label matching required.

```bash
## View resource consumption per namespace
kubectl top pods -n production --sort-by=cpu
kubectl top pods -n production --sort-by=memory

## Check resource requests (what you are paying for)
kubectl get pods -n production -o custom-columns=\
NAME:.metadata.name,\
CPU_REQ:.spec.containers[0].resources.requests.cpu,\
MEM_REQ:.spec.containers[0].resources.requests.memory
```

---

## Kubecost — Cost Visibility for Kubernetes

Kubecost is the standard tool for Kubernetes cost monitoring. It breaks down spending by namespace, deployment, service, and label — giving you the visibility that the AWS bill alone cannot provide.

### Installing Kubecost

```bash
## Add Kubecost Helm repository
helm repo add kubecost https://kubecost.github.io/kubecost/
helm repo update

## Install Kubecost
helm install kubecost kubecost/kubecost \
  --namespace kubecost \
  --create-namespace \
  --set global.clusterId="production-cluster"

## Wait for pods to be ready
kubectl get pods -n kubecost -w

## Access the dashboard
kubectl port-forward -n kubecost svc/kubecost-frontend 9090:9090
## Open: http://localhost:9090
```

### Production Kubecost Configuration

```yaml
## kubecost-values.yaml
global:
  clusterId: "production-cluster"

## Persistent storage so cost history survives pod restarts
localStore:
  persistentVolume:
    enabled: true
    size: 32Gi

## Enable network cost tracking
networkCosts:
  enabled: true

## Saved reports for monthly reviews
savedReports:
  enabled: true
  reports:
    - title: "Production namespace costs — 30 days"
      window: "30d"
      aggregateBy: "namespace"
      idle: "separate"

## Budget alerts
notifications:
  alertConfigs:
    globalSlackWebhookUrl: "https://hooks.slack.com/services/xxx"
    alerts:
      ## Alert when production spend exceeds ₹50K/day
      - type: budget
        threshold: 50000
        window: 1d
        aggregation: namespace
        filter: production

      ## Alert when efficiency drops below 50%
      - type: efficiency
        efficiencyThreshold: 0.5
        spendThreshold: 10000
        window: 24h
        aggregation: namespace
        filter: production
```

### Label Your Workloads for Kubecost Attribution

```yaml
## Add these labels to every Deployment for accurate team-level reporting
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-service
  namespace: production
  labels:
    app: payment-service
    team: payments
    environment: production
    cost-center: CC-001
spec:
  template:
    metadata:
      labels:
        ## Labels on pods are what Kubecost reads for allocation
        app: payment-service
        team: payments
        environment: production
        cost-center: CC-001
    spec:
      containers:
      - name: payment-service
        resources:
          ## Always set requests — Kubecost uses these for cost calculation
          ## Missing requests = inaccurate cost attribution
          requests:
            cpu: "500m"
            memory: "512Mi"
          limits:
            cpu: "1000m"
            memory: "1Gi"
```

### Querying Kubecost via API

```bash
## Get namespace costs for the last 30 days
curl -s "http://localhost:9090/model/allocation?window=30d&aggregate=namespace" | \
  jq '.data[0] | to_entries | .[] | {namespace: .key, cost: .value.totalCost}'

## Get team-level costs using label aggregation
curl -s "http://localhost:9090/model/allocation?window=30d&aggregate=label:team" | \
  jq '.data[0] | to_entries | .[] | {team: .key, cost: .value.totalCost}'

## Get rightsizing recommendations
curl -s "http://localhost:9090/model/savings/requestSizingV2?window=7d" | \
  jq '.recommendations[] | {container: .containerName, savings: .monthlySavings}'
```

### Understanding Kubecost Efficiency Score

Kubecost calculates an efficiency score for each workload:

```
Efficiency = (Actual Usage) ÷ (Resource Requests) × 100%

90-100%  → Excellent. Resources well utilised.
70-89%   → Good. Minor optimisation possible.
50-69%   → Fair. Rightsizing recommended.
Below 50% → Poor. Significant over-provisioning. Act now.
```

A cluster-wide efficiency below 50% is common and means you are paying for roughly twice what you actually need. This is where the biggest savings come from.

---

## VPA and Goldilocks — Rightsizing Pod Resources

Over-provisioning is the biggest source of waste in Kubernetes. Most engineers set resource requests generously "just to be safe" and never revisit them. The result: pods requesting 1 CPU that use 100m on average.

### The Vertical Pod Autoscaler (VPA)

VPA analyses actual resource usage and recommends (or automatically applies) correct resource requests and limits.

```bash
## Install VPA
kubectl apply -f https://github.com/kubernetes/autoscaler/releases/latest/download/vertical-pod-autoscaler.yaml

## Create a VPA for the payment-service
```

```yaml
## payment-service-vpa.yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: payment-service-vpa
  namespace: production
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: payment-service

  updatePolicy:
    ## Recommendation modes:
    ## Off → only recommend, never change (safest for production)
    ## Initial → apply on pod creation only
    ## Auto → change running pods (use with caution in production)
    updateMode: "Off"

  resourcePolicy:
    containerPolicies:
    - containerName: payment-service
      ## Set bounds so VPA doesn't recommend absurdly small or large values
      minAllowed:
        cpu: "100m"
        memory: "128Mi"
      maxAllowed:
        cpu: "4"
        memory: "8Gi"
```

```bash
## Check VPA recommendations after a few days of data collection
kubectl describe vpa payment-service-vpa -n production

## Output shows:
## Recommendation:
##   Container Recommendations:
##     Container Name:  payment-service
##     Lower Bound:     cpu: 120m    memory: 200Mi
##     Target:          cpu: 250m    memory: 384Mi   ← apply this
##     Upper Bound:     cpu: 500m    memory: 800Mi
```

### Goldilocks — Team-Friendly VPA Recommendations

Goldilocks runs VPA in recommendation mode across all namespaces and presents a web UI showing current vs recommended resources for every deployment. It is the easiest way to give development teams rightsizing data without requiring them to understand VPA directly.

```bash
## Install Goldilocks
helm repo add fairwinds-stable https://charts.fairwinds.com/stable
helm install goldilocks fairwinds-stable/goldilocks \
  --namespace goldilocks \
  --create-namespace

## Enable Goldilocks for a namespace
kubectl label namespace production goldilocks.fairwinds.com/enabled=true

## Access the Goldilocks dashboard
kubectl port-forward -n goldilocks svc/goldilocks-dashboard 8080:80
## Open: http://localhost:8080
```

The Goldilocks dashboard shows a table for every deployment: current CPU request, recommended CPU request, current memory request, recommended memory request, and the estimated monthly saving from applying the recommendation.

---

## Karpenter — Cost-Aware Node Provisioning

The Cluster Autoscaler scales nodes but uses pre-defined node groups. Karpenter is smarter — it reads pod scheduling requirements and provisions exactly the right instance type for each workload, then consolidates and removes underutilised nodes automatically.

**Why Karpenter saves money:**

```
Without Karpenter (Cluster Autoscaler):
  Pod needs 4 CPU, 8GB RAM
  Node group has m5.xlarge (4 CPU, 16GB RAM) — provisions it
  60% of memory wasted
  Node never consolidates unless empty

With Karpenter:
  Pod needs 4 CPU, 8GB RAM
  Karpenter scans all available instance types
  Provisions c5.xlarge (4 CPU, 8GB RAM) — exact fit
  Zero waste
  Automatically consolidates underutilised nodes
```

### Installing Karpenter on EKS

```bash
## Set environment variables
export CLUSTER_NAME="production"
export AWS_DEFAULT_REGION="ap-south-1"
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

## Create Karpenter IAM role (required for node provisioning permissions)
## See official Karpenter docs for full IAM setup

## Install Karpenter with Helm
helm repo add karpenter https://charts.karpenter.sh
helm repo update

helm install karpenter oci://public.ecr.aws/karpenter/karpenter \
  --version "1.0.0" \
  --namespace kube-system \
  --set settings.clusterName=${CLUSTER_NAME} \
  --set settings.interruptionQueue=${CLUSTER_NAME}
```

### NodePool — Define What Karpenter Can Provision

```yaml
## general-nodepool.yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: general
spec:
  template:
    spec:
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default

      requirements:
        ## Allow x86 and ARM (Graviton) for flexibility and cost
        - key: kubernetes.io/arch
          operator: In
          values: ["amd64", "arm64"]

        ## Allow both Spot and On-Demand
        ## Karpenter picks Spot when available, falls back to On-Demand
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot", "on-demand"]

        ## Allow diverse instance families — critical for Spot availability
        ## More choices = lower interruption risk
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["c", "m", "r"]

        ## Exclude very large instances to prevent cost spikes
        - key: karpenter.k8s.aws/instance-size
          operator: NotIn
          values: ["metal", "32xlarge", "48xlarge"]

  ## Auto-consolidate underutilised nodes
  disruption:
    consolidationPolicy: WhenUnderutilized
    consolidateAfter: 30s

  ## Safety limit — never provision more than this
  limits:
    cpu: "1000"
    memory: "2000Gi"
---
## EC2NodeClass — defines the AMI, subnets, security groups
apiVersion: karpenter.k8s.aws/v1
kind: EC2NodeClass
metadata:
  name: default
spec:
  amiFamily: AL2023
  role: "KarpenterNodeRole-production"
  subnetSelectorTerms:
    - tags:
        karpenter.sh/discovery: "production"
  securityGroupSelectorTerms:
    - tags:
        karpenter.sh/discovery: "production"
  tags:
    ManagedBy: karpenter
    Environment: production
```

### Karpenter Consolidation — Automatic Cost Reduction

Consolidation is the most powerful Karpenter feature. When pods leave nodes (scaled down, deleted, moved), Karpenter detects underutilised nodes and moves remaining pods to other nodes, then terminates the empty nodes.

```bash
## Watch Karpenter make consolidation decisions
kubectl logs -n kube-system -l app.kubernetes.io/name=karpenter --follow | \
  grep -i "consolidat"

## Sample output:
## INFO  disrupting via consolidation delete,
##       terminating 3 candidates:
##       ip-10-0-1-45/m5.xlarge/spot,
##       ip-10-0-1-67/m5.large/spot,
##       ip-10-0-2-12/c5.large/spot
## → 3 nodes terminated, workloads moved to existing nodes
## → ₹15,000/month saved
```

### Separate NodePools for Different Workloads

Use multiple NodePools to ensure the right instance types for each workload type:

```yaml
## spot-nodepool.yaml — for stateless, fault-tolerant workloads
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: spot-optimised
spec:
  template:
    spec:
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default
      requirements:
        ## Spot only for this pool
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot"]
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["c", "m", "r", "t"]
      ## Taint this node pool — only pods that tolerate this run here
      taints:
        - key: capacity-type
          value: spot
          effect: NoSchedule
  disruption:
    consolidationPolicy: WhenUnderutilized
    consolidateAfter: 30s
  weight: 10    ## prefer this pool over general
```

```yaml
## Pod that runs on Spot nodes
spec:
  tolerations:
    - key: capacity-type
      value: spot
      effect: NoSchedule
  ## Also prefer Spot nodes via affinity
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          preference:
            matchExpressions:
              - key: karpenter.sh/capacity-type
                operator: In
                values: ["spot"]
```

---

## Spot Instances — 60-70% EC2 Cost Reduction

AWS Spot Instances are spare EC2 capacity sold at 60-90% discount compared to On-Demand pricing. The trade-off: AWS can reclaim them with a 2-minute warning when capacity is needed.

For the right workloads, Spot is one of the highest-ROI optimisations available. Indian product companies like Razorpay and Swiggy run large portions of their batch and stateless workloads on Spot, saving crores annually.

### Which Workloads Are Right for Spot

```
GOOD for Spot:
  ✅ Stateless API services with multiple replicas
  ✅ Batch processing jobs (data pipelines, report generation)
  ✅ CI/CD build runners
  ✅ ML training jobs (with checkpointing)
  ✅ Development and staging environments
  ✅ Background workers and queue processors

BAD for Spot:
  ❌ Stateful applications (databases, Kafka, Zookeeper)
  ❌ Single-replica services (no redundancy = outage on interruption)
  ❌ Long-running jobs without checkpointing
  ❌ Services with strict latency SLAs
```

### Handling Spot Interruptions in Kubernetes

When AWS reclaims a Spot Instance, it sends a 2-minute interruption warning. Karpenter handles this automatically — it receives the interruption notice via an SQS queue, cordons the node, drains pods gracefully, and launches a replacement.

```bash
## Enable Karpenter interruption handling (configure SQS queue)
## When set up, Karpenter handles the entire lifecycle automatically:
## 1. Receives interruption warning via SQS
## 2. Cordons the node (stops new pods scheduling there)
## 3. Drains pods gracefully (respects PodDisruptionBudgets)
## 4. Launches replacement node before interruption occurs
## 5. Terminates the interrupted node

## Monitor interruption events
kubectl get events -n kube-system | grep -i "spot\|interrupt"
```

### PodDisruptionBudget — Protect Services During Interruptions

Always define PodDisruptionBudgets for services running on Spot to ensure at least one pod remains available during interruptions:

```yaml
## pdb-payment-service.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: payment-service-pdb
  namespace: production
spec:
  ## At least 1 pod must always be available during disruptions
  minAvailable: 1
  selector:
    matchLabels:
      app: payment-service
```

```yaml
## For higher availability — ensure 80% of pods are always available
spec:
  minAvailable: "80%"
  selector:
    matchLabels:
      app: order-service
```

### Spot Best Practices — Diversity is Safety

The more instance types you allow, the less likely your Spot nodes get interrupted simultaneously:

```
Single instance type (dangerous):
  All nodes = m5.large
  If m5.large capacity drops → all pods evicted simultaneously

Diverse instance types (safe):
  Nodes = mix of m5.large, m5a.large, m5n.large, c5.large, c5a.large
  If one pool is reclaimed → pods move to other pools
  Zero downtime even under heavy interruption
```

---

## ResourceQuotas and LimitRanges — Cost Governance

Without limits, one team can consume the entire cluster's resources. ResourceQuotas enforce team-level caps. LimitRanges enforce pod-level defaults to prevent pods from running without resource requests.

```yaml
## namespace-quota.yaml
## Applied per team namespace to enforce spending limits
apiVersion: v1
kind: ResourceQuota
metadata:
  name: payments-team-quota
  namespace: payments-production
spec:
  hard:
    ## Compute limits
    requests.cpu: "20"           ## team can request up to 20 CPU cores
    limits.cpu: "40"
    requests.memory: "40Gi"
    limits.memory: "80Gi"

    ## Storage limits
    requests.storage: "500Gi"
    persistentvolumeclaims: "20"

    ## Pod count limit to prevent runaway scaling
    pods: "100"
---
## limitrange.yaml
## Ensure every pod has resource requests
## Without this, pods with no requests get 0 cost in Kubecost → invisible waste
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: payments-production
spec:
  limits:
    ## Default requests for pods that don't specify any
    - type: Container
      default:
        cpu: "500m"
        memory: "512Mi"
      defaultRequest:
        cpu: "100m"
        memory: "128Mi"
      ## Enforce minimum resource requests
      min:
        cpu: "50m"
        memory: "64Mi"
      ## Enforce maximum to prevent one pod consuming everything
      max:
        cpu: "8"
        memory: "16Gi"
```

---

## Chargeback Model — Making Teams Accountable

Once showback is established and teams trust the numbers, implement chargeback to create real accountability.

### Monthly Cost Report per Team

```python
## generate_cost_report.py
## Queries Kubecost API and generates monthly cost report

import requests
import json
from datetime import datetime

KUBECOST_URL = "http://localhost:9090"

def get_team_costs(window="30d"):
    """Get costs aggregated by team label"""
    response = requests.get(
        f"{KUBECOST_URL}/model/allocation",
        params={
            "window": window,
            "aggregate": "label:team",
            "accumulate": "true",
            ## Distribute shared costs proportionally
            "shareNamespaces": "kube-system,monitoring,ingress-nginx",
            "shareIdle": "true"
        }
    )
    return response.json()

def format_inr(amount_usd):
    """Convert USD to INR (approximate)"""
    return f"₹{amount_usd * 83:,.0f}"

costs = get_team_costs()
print(f"\n{'='*60}")
print(f"Monthly Cloud Cost Report — {datetime.now().strftime('%B %Y')}")
print(f"{'='*60}\n")

for allocation_set in costs["data"]:
    teams = sorted(
        allocation_set.items(),
        key=lambda x: x[1]["totalCost"],
        reverse=True
    )
    for team, data in teams:
        if team == "__idle__":
            continue
        print(f"Team: {team:<20} Cost: {format_inr(data['totalCost']):<15} "
              f"Efficiency: {data['cpuEfficiency']:.0%}")

print(f"\n{'='*60}")
```

### Budget Alerts via Kubecost

```yaml
## kubecost-alerts.yaml
notifications:
  alertConfigs:
    frontendUrl: http://kubecost.internal:9090
    globalSlackWebhookUrl: "${SLACK_WEBHOOK_URL}"
    globalAlertEmails:
      - platform-team@razorpay.com

    alerts:
      ## Team budget alert — fires at 80% of monthly budget
      - type: budget
        threshold: 40000    ## ₹40K/day = ₹12L/month budget
        window: 1d
        aggregation: label:team
        filter: payments

      ## Anomaly detection — unusual cost spikes
      - type: spendChange
        window: 1d
        relativeThreshold: 0.3    ## alert if spend jumps >30%
        baselineWindow: 7d
        aggregation: namespace
        filter: production

      ## Weekly cost summary to all team leads
      - type: recurringUpdate
        window: 7d
        aggregation: label:team
```

---

## Common Production Mistakes

❌ **Optimising before establishing visibility**
💥 A team switches everything to Spot instances to save money. A stateful Kafka broker was accidentally running without a StatefulSet — it gets interrupted, loses data, takes 4 hours to recover. ₹50K saved on compute, ₹5L lost in engineering time and incident response.
✅ Run Inform phase for at least 2 weeks. Know exactly what is running before touching instance types.

---

❌ **No resource requests on pods**
💥 A developer deploys a pod without any `resources.requests`. Kubernetes schedules it on any node. The pod consumes 4 CPU cores unexpectedly. Other pods on the same node get throttled. Kubecost shows zero cost for this pod because it has no requests. The waste is completely invisible.
✅ Use a LimitRange to enforce default resource requests on every namespace. Every pod must declare what it needs.

---

❌ **Spot instances for single-replica services**
💥 The user-service runs as a single replica on a Spot node. AWS reclaims the instance. User logins fail for 90 seconds until a replacement starts. This happens twice in one week.
✅ Minimum 2 replicas for any service on Spot. Set a PodDisruptionBudget ensuring `minAvailable: 1`. Karpenter handles the rest.

---

❌ **Too few instance types in Spot NodePool**
💥 A NodePool allows only `m5.large`. AWS has high demand for m5.large in ap-south-1a. All Spot nodes get interrupted simultaneously. Karpenter cannot find replacement capacity. Pods stay pending for 20 minutes.
✅ Allow at minimum 5-10 instance types across multiple families (m5, m5a, m5n, c5, c5a). More instance types = lower interruption risk. Spread across availability zones.

---

❌ **Rightsizing production pods based on average usage**
💥 CPU average is 100m, so requests are cut from 500m to 100m. During a traffic spike, pods need 400m. They get CPU throttled. P99 latency spikes from 50ms to 2 seconds. The payment service degrades during peak Diwali traffic.
✅ Size based on P95 or P99 usage, not average. Leave buffer for spikes. Karpenter provisions correctly-sized nodes — you are not paying for wasted headroom.

---

❌ **Chargeback before accurate attribution**
💥 A team receives a ₹2L charge for a service they think uses ₹50K. They cannot understand the difference. They dispute it. Engineering leadership gets involved. Two months of meetings. Cost culture is poisoned before it starts.
✅ Run showback for 3 months, have teams validate their numbers, fix labelling gaps, then introduce chargeback with team buy-in.

---

## Debugging Playbook — When Costs Are Higher Than Expected

**Step 1 — Identify the top cost drivers**

```bash
## Top namespaces by cost (last 7 days)
curl -s "http://localhost:9090/model/allocation?window=7d&aggregate=namespace" | \
  jq -r '.data[0] | to_entries | sort_by(-.value.totalCost) | .[:10] | .[] |
  "\(.key): $\(.value.totalCost | . * 100 | round / 100)"'

## Top deployments by cost
curl -s "http://localhost:9090/model/allocation?window=7d&aggregate=deployment" | \
  jq -r '.data[0] | to_entries | sort_by(-.value.totalCost) | .[:10] | .[] |
  "\(.key): $\(.value.totalCost | . * 100 | round / 100)"'
```

**Step 2 — Check for over-provisioned pods**

```bash
## Find pods with low CPU efficiency (using <30% of what they request)
curl -s "http://localhost:9090/model/allocation?window=7d&aggregate=pod" | \
  jq -r '.data[0] | to_entries | .[] |
  select(.value.cpuEfficiency < 0.3 and .value.cpuCost > 10) |
  "\(.key): efficiency=\(.value.cpuEfficiency | . * 100 | round)%, cost=$\(.value.cpuCost | . * 100 | round / 100)"'

## Check VPA recommendations
kubectl describe vpa --all-namespaces | grep -A 5 "Target:"
```

**Step 3 — Find idle resources**

```bash
## Find pods with no traffic (potential abandoned workloads)
## These appear in Kubecost Savings → Abandoned Workloads

## Find PVCs not attached to any pod (paying for storage nobody uses)
kubectl get pvc --all-namespaces | grep -v Bound

## Find unused LoadBalancer services
kubectl get svc --all-namespaces | grep LoadBalancer
## Cross-reference each against actual traffic in Grafana
```

**Step 4 — Check Karpenter is consolidating**

```bash
## If nodes are not being consolidated, check Karpenter logs
kubectl logs -n kube-system -l app.kubernetes.io/name=karpenter \
  --tail=100 | grep -i "consolid"

## Check if nodes have the do-not-disrupt annotation
kubectl get nodes -o json | jq '.items[] |
  select(.metadata.annotations["karpenter.sh/do-not-disrupt"] != null) |
  .metadata.name'

## Manually trigger consolidation check
kubectl delete pod -l app.kubernetes.io/name=karpenter -n kube-system
```

**Step 5 — Verify Spot coverage**

```bash
## Check what percentage of nodes are Spot vs On-Demand
kubectl get nodes -L karpenter.sh/capacity-type | \
  awk 'NR>1 {print $NF}' | sort | uniq -c

## Output:
## 12 on-demand
##  8 spot
## ← Only 40% Spot coverage. Should be 70-80% for stateless workloads.
```

---

## 💻 Hands-On Project — Build a Cost-Optimised Cluster

This project implements a complete FinOps setup: Kubecost for visibility, Karpenter for cost-aware provisioning, VPA for rightsizing recommendations, and ResourceQuotas for governance.

### What You Are Building

```
Production EKS cluster
        |
        ├── Karpenter (replaces Cluster Autoscaler)
        |     ├── Spot NodePool (stateless workloads, 70% cheaper)
        |     └── On-Demand NodePool (stateful workloads, stable)
        |
        ├── Kubecost (cost visibility)
        |     ├── Namespace cost allocation
        |     ├── Team-label cost reports
        |     └── Budget alerts to Slack
        |
        ├── Goldilocks/VPA (rightsizing recommendations)
        |
        └── ResourceQuotas (governance per namespace)
```

### Step 1 — Deploy Sample Workloads with Proper Labels

```yaml
## payment-service.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-service
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: payment-service
  template:
    metadata:
      labels:
        app: payment-service
        team: payments
        environment: production
        cost-center: CC-001
    spec:
      ## Allow scheduling on Spot nodes
      tolerations:
        - key: capacity-type
          value: spot
          effect: NoSchedule
      containers:
      - name: payment-service
        image: nginx:latest    ## placeholder
        resources:
          requests:
            cpu: "500m"
            memory: "512Mi"
          limits:
            cpu: "1000m"
            memory: "1Gi"
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: payment-service-pdb
  namespace: production
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: payment-service
```

### Step 2 — Apply ResourceQuota

```bash
kubectl apply -f - <<EOF
apiVersion: v1
kind: ResourceQuota
metadata:
  name: production-quota
  namespace: production
spec:
  hard:
    requests.cpu: "50"
    requests.memory: "100Gi"
    pods: "200"
    persistentvolumeclaims: "50"
---
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: production
spec:
  limits:
    - type: Container
      default:
        cpu: "500m"
        memory: "512Mi"
      defaultRequest:
        cpu: "100m"
        memory: "128Mi"
      min:
        cpu: "50m"
        memory: "64Mi"
      max:
        cpu: "8"
        memory: "16Gi"
EOF
```

### Step 3 — Enable VPA Recommendations

```bash
## Enable Goldilocks for production namespace
kubectl label namespace production goldilocks.fairwinds.com/enabled=true

## After 24-48 hours, check recommendations
kubectl port-forward -n goldilocks svc/goldilocks-dashboard 8080:80
## Open http://localhost:8080
## Review CPU and memory recommendations for each deployment
## Apply the ones that show >30% savings potential
```

### Step 4 — Review Cost Reports

```bash
## After Kubecost has been running for 7 days
## Check team cost breakdown
curl -s "http://localhost:9090/model/allocation?window=7d&aggregate=label:team&accumulate=true" | \
  jq -r '.data[0] | to_entries | sort_by(-.value.totalCost) | .[] |
  "Team: \(.key) | Cost: $\(.value.totalCost | . * 100 | round / 100) | CPU Efficiency: \(.value.cpuEfficiency * 100 | round)%"'

## Check for rightsizing opportunities
curl -s "http://localhost:9090/model/savings/requestSizingV2?window=7d" | \
  jq -r '.recommendations | sort_by(-.monthlySavings) | .[:5] | .[] |
  "Container: \(.containerName) | Monthly Savings: $\(.monthlySavings | . * 100 | round / 100)"'
```

### Step 5 — Calculate Your Savings

```bash
## Measure cost before and after Karpenter + rightsizing
## Compare the Kubecost 7-day report from week 1 vs week 4

## Expected results from following this module:
## Karpenter Spot coverage:    -60% on compute costs
## Rightsizing over-provisioned pods: -20-30% on remaining compute
## Eliminating idle resources: -10-15%
## Combined:                   40-60% total infrastructure cost reduction

echo "FinOps setup complete"
echo "Check Kubecost dashboard at http://localhost:9090"
echo "Review weekly cost trends in the Allocations tab"
echo "Set up Slack alerts for budget overruns"
```

### What You Have Built

* Karpenter provisioning right-sized Spot instances automatically
* Kubecost providing real-time cost visibility per namespace and team
* VPA recommendations helping engineers right-size pod resources
* ResourceQuotas preventing any team from consuming runaway resources
* PodDisruptionBudgets protecting services during Spot interruptions
* Budget alerts catching cost spikes before they become incidents

This is the FinOps foundation that Razorpay, Zerodha, and Swiggy operate at scale. The same principles work whether your cluster costs ₹5L/month or ₹5Cr/month — the tools and approach are identical.

