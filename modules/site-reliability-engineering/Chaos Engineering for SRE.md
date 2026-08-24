---
title: "Chaos Engineering for SRE"
slug: "chaos-engineering-sre"
tags: "CHAOS-ENGINEERING,CHAOS-MESH,LITMUSCHAOS,GAME-DAY,KUBERNETES"
description: "Learn to break systems on purpose - Chaos Mesh, LitmusChaos, Game Days, and FMEA to find weaknesses before they become 2am incidents."
primaryKeyword: "chaos engineering kubernetes"
---

## Understanding Why Chaos Engineering Exists

Your service has three replicas. Your dashboards are green. Everyone assumes that if
one pod dies, the other two absorb the traffic without anyone noticing. Nobody has
ever actually tested that assumption.

Then one night, a node gets drained for a routine upgrade. The pod that dies happens
to be the one holding a stale connection pool. The other two replicas were already
running close to their connection limit. The service falls over, and the team spends
forty minutes discovering something that a five-minute experiment in staging would
have shown a month earlier.

This is the entire premise of **chaos engineering**. Every distributed system contains
assumptions nobody has verified. Chaos engineering finds them on a Tuesday afternoon
with an engineer watching a dashboard, instead of finding them during an actual outage
with a customer watching a broken app.

As covered in the distributed systems module, cascading failures and retry storms are
theoretical failure modes until you have actually watched one happen. Chaos
engineering is how you watch one happen on your own terms.

> 📌 **Remember:** Chaos engineering does not create fragility. It reveals fragility
> that was already there. The system was never as reliable as the green dashboard
> suggested - chaos just makes that visible before a real incident does.

## Building the Steady State Hypothesis

Before you break anything, you need a precise definition of "working". This is the
**steady state hypothesis** - a measurable, specific statement of what normal looks
like, expressed in the same metrics you already use for SLOs.

A vague hypothesis like "the service should stay up" is useless because you cannot
tell if it passed or failed. A good hypothesis is falsifiable and specific:

"We believe p99 latency for the checkout API stays below 500ms and error rate stays
below 0.5% when one payments-service pod out of three is killed."

### Why you must define this before touching anything

Without a steady state hypothesis, chaos engineering becomes what practitioners call
chaos tourism - randomly breaking things and eyeballing whether it "feels okay". You
cannot detect a 15% latency regression by eyeballing a dashboard. You can detect it
by comparing a specific number against a specific threshold you wrote down in advance.

### Why observability comes first

You cannot run chaos experiments on a system with no SLOs and no dashboards. If you
do not know what normal p99 latency is, you cannot tell whether killing a pod made it
worse. This is why chaos engineering is a Section 9 topic - it depends on the
observability and SLO work covered earlier in this roadmap.

> 🔴 **Common Mistake:** Teams run their first chaos experiment directly in production
> before proving the approach works in staging. Start in staging, build confidence in
> your tooling and your rollback process, then move to production with a small blast
> radius. Production chaos without a staging track record is how you turn a controlled
> experiment into an actual incident.

## Controlling Blast Radius

**Blast radius** is the scope of what your experiment can affect - how many pods, how
many services, how many users. Every chaos experiment must have its blast radius
decided before the experiment starts, not discovered during it.

Start small and expand only after you have confidence:

    Week 1:  1 pod, staging, off-peak hours
    Week 3:  1 pod, production, off-peak hours
    Week 6:  1 AZ, production, business hours
    Week 12: automated nightly chaos in staging

* This progression matters more than the tools. A team that jumps straight to killing
  an entire availability zone in production on day one is not doing chaos engineering
  - it is doing an incident with extra steps.

* Always have a stop button. Every experiment needs a way to abort immediately if the
  steady state hypothesis is violated in a way that threatens real users.

> ⚠️ **Security:** Never run an unbounded chaos experiment against production without
> an automatic abort condition tied to your SLO dashboards. A NetworkPartition
> experiment with no timeout and no kill switch can turn a five-minute test into a
> multi-hour outage if the person running it steps away.

## Running Game Days

A **Game Day** is a scheduled team exercise where the SRE team deliberately triggers a
failure scenario and runs the full incident response process against it - not just
testing whether the system survives, but testing whether the humans and the runbooks
do too.

This is the difference between a chaos experiment and a Game Day. A chaos experiment
tests the system. A Game Day tests the system and the response process together,
using the same incident commander structure and communication cadence covered in the
incident management module.

### What a Game Day actually looks like

1. Pick a scenario in advance - "primary database pod is killed during business hours"
2. Do not tell the on-call engineer exactly when it will happen (but do tell them a
   Game Day is scheduled that week - this is not a surprise attack on morale)
3. Trigger the failure using Chaos Mesh or LitmusChaos
4. Run the real incident process - declare severity, assign an incident commander,
   use the real Slack channels
5. Resolve it, then write a Game Day report - not a postmortem, but structured the
   same way: what worked, what surprised the team, what runbook was missing

> 💡 **Tip:** The most valuable output of a Game Day is usually not "the system
> handled it fine" - it is discovering that the runbook links to a Grafana dashboard
> that was deleted six months ago, or that nobody remembers the Slack command to page
> the database team.

## Understanding the Chaos Maturity Model

Teams do not start with automated production chaos. The **Chaos Maturity Model**
describes the realistic progression most SRE organisations follow.

| Stage | What it looks like | Typical duration |
|:---|:---|:---|
| Ad-hoc | Manual pod kills, one engineer, staging only | First 1-2 months |
| Structured | Documented hypotheses, scheduled Game Days | Months 2-6 |
| Automated staging | Nightly chaos runs via LitmusChaos in CI | Months 6-12 |
| Continuous production | Automated chaos with auto-abort in production | 12+ months |

Trying to skip stages is the single most common reason chaos engineering initiatives
fail. A team with no Game Day experience that tries to run continuous automated
production chaos on month one will produce real incidents, not learning.

## Running Experiments with Chaos Mesh

**Chaos Mesh** is a Kubernetes-native chaos engineering platform. It runs as a
controller inside your cluster and lets you define experiments as Kubernetes custom
resources - the same declarative model you already use for Deployments and Services.

### How it is built

    +------------------+       +-------------------+
    |  chaos-controller |------>|   chaos-daemon    |
    |  -manager          |      |   (per node,      |
    |  (schedules and    |      |   DaemonSet)      |
    |   watches CRDs)    |      +---------+---------+
    +------------------+                 |
                                          v
                                +-------------------+
                                |  Target pod(s)    |
                                |  fault injected   |
                                +-------------------+

* This diagram shows the two-part architecture: the controller-manager reads your
  experiment YAML and decides what to do, and the chaos-daemon running on every node
  actually performs the fault injection at the kernel or container runtime level.

> **Note:** The chaos-daemon needs privileged access on each node because injecting
> network delay or corrupting I/O requires manipulating things below the container
> boundary - network interfaces, cgroups, syscalls. This is why Chaos Mesh
> installation requires elevated RBAC permissions.

### Pod fault experiments

* **PodKill** - immediately terminates the target pod, simulating a hard crash or
  node failure. Kubernetes reschedules it per your normal pod lifecycle.
* **PodFailure** - makes the pod unavailable for a set duration without deleting it,
  simulating a hung or unresponsive process.
* **ContainerKill** - kills one container inside a multi-container pod, useful for
  testing sidecar failure independently from the main application container.

```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: PodChaos
metadata:
  name: payments-pod-kill
  namespace: prod-mumbai
spec:
  action: pod-kill
  mode: one          ## target exactly one matching pod
  selector:
    namespaces:
      - prod-mumbai
    labelSelectors:
      app: payments-service
  scheduler:
    cron: "@every 1m"   ## fire once, one minute after apply
```

> **Note:** `mode: one` picks a single random pod matching the selector. Other
> options include `all` (every matching pod), `fixed` (an exact count), and
> `fixed-percent` (a percentage of matching pods) - start with `one` until you trust
> the blast radius.

### Network fault experiments

* **NetworkDelay** - adds latency to traffic between services, testing whether
  timeouts and circuit breakers actually trigger the way you designed them to.
* **NetworkPartition** - fully blocks traffic between two sets of pods, simulating a
  network split without killing anything.
* **NetworkCorrupt** and **NetworkLoss** - corrupt or drop a percentage of packets,
  testing retry logic and idempotency under unreliable transport.

```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: checkout-to-payments-delay
  namespace: prod-mumbai
spec:
  action: delay
  mode: all
  selector:
    labelSelectors:
      app: checkout-service
  delay:
    latency: "500ms"
    jitter: "50ms"     ## small random variance so all requests aren't identical
  direction: to
  target:
    selector:
      labelSelectors:
        app: payments-service
    mode: all
  duration: "5m"
```

### Stress and DNS fault experiments

* **CPUStressor** and **MemoryStressor** - simulate a noisy neighbour node under
  resource pressure, testing whether your resource requests and limits actually
  protect your workload the way you assumed.
* **DNS fault** - makes lookups fail for specific domains, testing whether your
  service degrades gracefully or hangs when DNS resolution breaks.
* **IO fault** - injects disk latency or errors, testing whether your storage path
  handles slow or failing writes without corrupting data.

### Composing Chaos Workflows

A single experiment tests one failure. Real incidents are rarely one thing - a
**Chaos Workflow** chains multiple experiments in sequence to test compound failure,
closer to how production actually breaks.

Example: kill the database primary, then while the cluster is electing a new leader,
inject 300ms of network delay on the follower - testing whether your failover path
still meets its SLO under simultaneous degraded conditions, not just a clean failover.

## Using LitmusChaos for Scheduled Automation

Where Chaos Mesh is built for interactive, one-off experiments run by an engineer at
a keyboard, **LitmusChaos** is built for the automated, scheduled end of the maturity
model.

* **Git-based chaos runbooks** - experiments are defined as YAML and stored in your
  Git repository, version-controlled and reviewed through pull requests, the same
  GitOps discipline covered in the toil elimination module.
* **Scheduling** - LitmusChaos can run experiments nightly in staging automatically,
  so regressions in resilience get caught continuously instead of only during
  quarterly Game Days.
* **Grafana integration** - experiment results plot alongside your SLO dashboards, so
  you can see exactly how each experiment affected the metrics you actually care
  about.

> 💡 **Tip:** Use Chaos Mesh when an engineer is actively running and watching an
> experiment. Use LitmusChaos when you want chaos to run unattended on a schedule.
> Most mature teams end up using both for different purposes.

## Prioritising Experiments with FMEA

You cannot chaos-test everything at once. **FMEA** - Failure Mode and Effects
Analysis - is a systematic worksheet for deciding what to test first.

For every component and dependency in your architecture, FMEA asks three questions:
what can fail, how likely is that failure, and how severe is the impact if it does.

| Component | Failure mode | Likelihood (1-5) | Impact (1-5) | Priority |
|:---|:---|:---|:---|:---|
| Payments pod | OOMKilled under load | 4 | 5 | 20 |
| Redis cache | Connection pool exhaustion | 3 | 4 | 12 |
| DNS resolver | CoreDNS pod unavailable | 2 | 5 | 10 |
| Log shipper | Disk full on node | 3 | 2 | 6 |

Multiply likelihood by impact to get priority - the payments pod OOM scenario gets
tested first, the log shipper disk issue waits.

### Discovering hidden dependencies

Building the FMEA worksheet often surfaces dependencies the team did not know
existed - a service quietly calling a third-party geolocation API on every request,
or a cron job that only the original author remembers exists. This dependency
mapping exercise is frequently more valuable than the chaos experiments it leads to.

## Building the Hands-On Lab

This lab assumes a Kubernetes cluster with the payments-service example used
throughout this roadmap, plus Prometheus and Grafana already configured per the
observability module.

1. Deploy Chaos Mesh on your cluster, then run a PodKill experiment against a
   3-replica service while a k6 load test runs against it - confirm the service
   stays within SLO and document the result

```bash
## Install Chaos Mesh via Helm into its own namespace
helm repo add chaos-mesh https://charts.chaos-mesh.org
helm install chaos-mesh chaos-mesh/chaos-mesh \
  -n chaos-testing --create-namespace

## Apply the PodKill experiment defined earlier in this module
kubectl apply -f payments-pod-kill.yaml

## Watch pod restarts in another terminal while k6 runs
kubectl get pods -n prod-mumbai -w
```

> **Note:** Run the k6 load test in a third terminal while step 1 executes, so you
> have real traffic and real p99 numbers to compare against your steady state
> hypothesis, not an idle cluster.

2. Inject 500ms of network delay between checkout-service and payments-service, watch
   the SLO dashboard show the latency breach, and confirm the circuit breaker opens

```bash
## Apply the NetworkChaos delay experiment
kubectl apply -f checkout-to-payments-delay.yaml

## Tail circuit breaker state changes in the application logs
kubectl logs -n prod-mumbai -l app=checkout-service -f | grep circuit
```

3. Write a complete hypothesis for a database failover scenario, run it by killing
   the primary, and record steady state before and after

```bash
## Kill the current CloudNativePG primary pod
kubectl delete pod -n prod-mumbai postgres-cluster-1 --grace-period=0
```

> ⚠️ **Security:** `--grace-period=0` forces immediate deletion and skips graceful
> shutdown. Only use this deliberately in a chaos experiment - never as a routine way
> to delete production pods, since it can leave in-flight writes in an inconsistent
> state.

4. Conduct a simplified Game Day around a zone failure scenario, run the real
   incident response process, and write the Game Day report including surprises

5. Build a chaos results dashboard in Grafana using LitmusChaos experiment data,
   showing experiment history and SLO impact trend over 30 days

## Quick Reference

| Tool / Concept | Use it for |
|:---|:---|
| Chaos Mesh PodKill | Simulating hard crash or node failure |
| Chaos Mesh NetworkDelay | Testing timeouts and circuit breakers |
| Chaos Mesh NetworkPartition | Simulating a network split |
| LitmusChaos | Scheduled, unattended, Git-versioned experiments |
| FMEA worksheet | Deciding which experiment to run first |
| Game Day | Testing the response process, not just the system |

## Common Mistakes

Running chaos experiments without SLOs defined first is the most common failure -
without a steady state hypothesis tied to real metrics, there is no way to tell
whether an experiment actually violated normal behaviour or the dashboard just looked
noisy that day. Define your SLOs before you define your first experiment.

Jumping straight to production chaos before proving the approach in staging causes
real incidents disguised as experiments. Build confidence with staging PodKill
experiments, confirm your tooling and rollback process work, then graduate to
production with a small blast radius and an automatic abort tied to SLO burn rate.

Running an experiment with no written hypothesis is chaos tourism, not chaos
engineering - it produces a vague feeling that "it seemed fine" instead of a
falsifiable answer. Write the hypothesis, the metric, and the threshold before you
apply the YAML.

Forgetting to clean up experiments is a recurring operational mistake. Chaos Mesh
experiments with a `scheduler.cron` field keep firing indefinitely until explicitly
deleted - a NetworkDelay experiment left running after the test window ends looks
exactly like a real production incident to whoever is on call that week.

Skipping stages in the maturity model - going from zero Game Days directly to
automated continuous production chaos - produces real outages instead of learning.
Teams need the ad-hoc and structured stages to build the operational muscle before
automation removes the human in the loop.

Treating FMEA as a one-time document rather than a living worksheet means it goes
stale. Architecture changes, new dependencies appear, and a priority list from a year
ago no longer reflects where the actual risk is - revisit it quarterly.

Confusing a chaos experiment with a Game Day leads teams to think they have tested
their incident response when they have only tested their system. A PodKill experiment
that nobody responds to manually tells you nothing about whether your on-call
engineer knows which runbook to open.

