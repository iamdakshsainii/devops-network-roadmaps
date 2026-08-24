---
title: "Incident Management and On-Call for SRE"
slug: "incident-management-sre"
tags: "INCIDENT-MANAGEMENT,ON-CALL,POSTMORTEM,SRE,KUBERNETES"
description: "Learn to run incidents like a senior SRE - severity triage, the 6-step debugging method, blameless postmortems, and healthy on-call."
primaryKeyword: "incident management for SRE"
---

## Understanding Why Most Incidents Go Wrong Before Anyone Touches Code

It is 2 AM. Checkout is throwing 500s at Zerodha. Three engineers join the call.
One starts restarting pods. Another starts querying the database directly on
production. A third is messaging the CEO. Twenty minutes later nobody agrees on
what actually broke, and one of the "fixes" just made it worse.

This is not a technology failure. It is a process failure. The service was fine
enough to run - the response was not. This module teaches the process senior SREs
use so that an incident stays a single incident, not three.

### Why technical skill alone does not save you at 2 AM

Under pressure, humans skip steps. You forget to check what changed. You start
fixing before you understand blast radius. You make an assumption and never
verify it. A structured process exists specifically to catch you doing this -
it is scaffolding for a brain that is running on adrenaline and two hours of sleep.

### Where this fits in the reliability system you are building

<cite index="2-70">Incidents are normal in complex systems.</cite> The measure of a good SRE team is not
the absence of incidents - it is how fast they detect, how systematically they
respond, and whether the same failure ever happens twice. This module connects
directly to the SLOs module (an incident is, by definition, unacceptable burn
against your error budget) and to the Kubernetes reliability module (many of the
failure modes you will investigate live there).

---

## Understanding Incident Severity Levels

Not every alert is a 2 AM phone call. A severity system exists so that everyone -
engineering, support, leadership - agrees on how urgently to respond without
arguing about it mid-incident.

### Why severity needs hard numbers, not vibes

"This feels bad" is not a severity level. If severity is subjective, two people
paged for the same incident will respond with different urgency, and your
postmortem will spend more time on "should this have been a P1" than on the
actual failure.

**Severity** is a pre-agreed classification of incident impact, decided by
concrete criteria - not a debate that happens during the incident.

### An example four-level severity model

There is no single universal severity standard across SRE teams - some use
SEV-1/2/3, some use P0-P4, some define the criteria differently. What matters
is that your organisation picks one model and defines it with concrete
criteria in advance. The table below is a common, usable example.

| Level | Criteria | Response |
|:---|:---|:---|
| P0 | Total outage, data loss risk, or major revenue impact | Page immediately, IC required |
| P1 | Significant feature broken, large user segment affected, SLO breach in progress | Page immediately, IC required |
| P2 | Degraded experience, small user segment, workaround exists | Page during business hours or fast-follow |
| P3 | Minor issue, no user impact yet, cosmetic or internal-only | Ticket, no page |

> 📌 **Remember:** Organisations should define their own severity criteria
> based on customer impact, business impact, data integrity, and urgency -
> then apply those criteria consistently instead of debating severity mid-incident.

### A hypothetical example - a food-delivery platform

Picture a food-delivery platform with a policy like the one above. Under that
specific policy, a payment gateway affecting 40% of checkout attempts would
likely be classified P0 - revenue impact, a large user segment, and a
fast-burning error budget. A single restaurant's menu images failing to load
would likely be P3. The actual classification always depends on total traffic,
affected regions, duration, and whether a workaround exists - that is exactly
why the criteria need to be written down in advance, not decided in the moment.

---

## Understanding the Incident Commander Role

### What it is

The **incident commander** (IC) is the one person who owns coordination during
an incident - who is talking to whom, what has been tried, what happens next.
The IC does not have to be the person who fixes the bug.

### Why this separation exists

If the same person is debugging the database AND answering the CEO's Slack
messages AND deciding when to declare "resolved," something gets dropped.
Usually it is the debugging. Splitting "who coordinates" from "who fixes" lets
the fixer stay heads-down while the IC manages everything else.

### When to use it

A common and recommended policy is to name an IC within the first few minutes
for any P0 or P1 incident. For P2/P3, one engineer can usually wear both hats.
Adjust the threshold to what your team's incident volume and severity model
actually need.

> 🔴 **Common Mistake:** Assuming the most senior engineer on the call should
> automatically be IC. The best IC is often not the best debugger - it is
> whoever can stay calm, ask "what's the blast radius" repeatedly, and keep the
> channel organised. Pick for the skill, not the seniority.

---

## Understanding the First Five Minutes

### What actually happens when an alert fires

The instinct is to start fixing immediately. Resist it. The first five minutes
should answer two questions before a single change is made: what is the blast
radius, and what do the dashboards already say.

### Why touching things first makes debugging harder

If you restart a service before checking dashboards, you have just erased the
evidence you needed to diagnose the real problem. A restart can mask symptoms
without fixing the cause, and now your metrics show a discontinuity that has
nothing to do with the actual bug.

### The concrete first-five-minutes checklist

* Define blast radius - what is broken, what is not, how many users affected right now
* Open dashboards before touching anything - metrics first
* Declare severity and name an IC if P0/P1
* Open a dedicated incident channel

```text
## Example first message in an incident channel (illustrative, fintech-style)
[P1] Checkout error rate at 12%, started 02:14 IST
IC: @priya
Dashboards: <link>
Fix channel: #inc-2847-fix
```

> **Note:** A dedicated fix channel separate from the main incident channel
> keeps debugging chatter from drowning out status updates - covered next.

---

## Understanding Communication Cadence During an Incident

### What it is

A predictable rhythm of updates - for example, internal updates every 15
minutes for a major incident, plus external status page updates in plain
language - so that stakeholders are not repeatedly interrupting the IC to ask
"any update?"

### Why cadence beats ad-hoc updates

Without a cadence, silence gets interpreted as "nothing is happening" even when
the team is heads-down on the actual fix. Establish a cadence appropriate to
the severity and pace of the incident - a fast-moving P0 may need updates
every 5 minutes, while a stable P1 investigation may only need one every 30.
The point is predictability, not a specific number.

### War room discipline

For larger incidents, separating coordination and status updates from
detailed technical investigation can reduce noise and confusion. One common
pattern:

* Only the IC posts status in the main incident channel
* Technical back-and-forth happens in a separate fix channel
* Decisions are stated explicitly - "Decision: rolling back deploy #4471" - not implied

Smaller teams sometimes use a single channel plus a pinned incident document
instead - the specific mechanism matters less than keeping status updates
separate from raw debugging chatter.

> ⚠️ **Security:** Never paste customer PII, tokens, or credentials into an
> incident channel, even temporarily for debugging. Redact before pasting logs.

### Internal vs external language

Internal: "Redis connection pool exhausted after the 14:02 deploy, rolling back."
External (status page, illustrative example for a live-streaming platform):
"Some users may experience slow loading of live scores. We are actively
working on a fix."

---

## Understanding the Six-Step Debugging Method

This is the core operational skill of this module. Every real incident, no
matter the technology, follows the same six steps.

    +----------------------------------------------------+
    | 1. Define blast radius                              |
    | 2. Check dashboards (metrics -> logs -> traces)      |
    | 3. Correlate timeline against changes                |
    | 4. Narrow scope (service/region/instance/customer)   |
    | 5. Hypothesis -> test -> confirm or reject            |
    | 6. Fix, verify, THEN declare resolved                |
    +----------------------------------------------------+

### Step 1 - Define blast radius

**Blast radius** is the actual scope of what is broken - which services, which
regions, which percentage of users. Get this before anything else, because it
determines severity and who needs to be paged.

### Step 2 - Check dashboards, following the strongest signal

A useful default order is metrics first, since they are fastest to read and
show you *where* to look, then logs to see *what* is happening in that area,
then traces to see *why* a specific request is slow. Treat this as a starting
point, not a mandatory sequence - if a trace or a log line immediately points
at the cause, follow that signal instead of working through the order
mechanically.

### Step 3 - Correlate the timeline

Line up the anomaly start time against recent deployments, configuration
changes, dependency changes, and traffic shifts - these are the highest-value
things to correlate against the incident timeline. Not every incident starts
this way; some originate from certificate expiry, a cloud provider issue,
slow resource exhaustion, or a latent bug with no recent trigger. Recent
changes are simply the fastest thing to rule in or out first.

> 💡 **Tip:** Keep a shared deploy log with exact timestamps. "What changed in
> the last hour" should be a 10-second lookup, not a Slack archaeology dig.

### Step 4 - Narrow scope

Is this every pod, one zone, one instance type, one customer, or truly
systemic? A failure isolated to `ap-south-1b` points somewhere very different
than a failure across every region.

### Step 5 - Hypothesis-driven investigation

Form a specific, falsifiable hypothesis - "the new deploy added a synchronous
call to a slow endpoint" - then test it before changing production. Guessing
and changing things randomly is how one incident becomes three.

### Step 6 - Fix, verify, then declare resolved

Make the smallest change that addresses the confirmed cause. Watch the metrics
recover. Only declare resolved once the dashboard confirms it - not once the
fix has been deployed.

> 🔴 **Common Mistake:** Declaring an incident resolved the moment the deploy
> finishes, without watching metrics actually recover. Metrics take time to
> reflect reality - wait for confirmation, not hope.

---

## Understanding Blameless Postmortems

### What a postmortem is

A **postmortem** is the written record of an incident - what happened, why,
and what will change so it does not happen again. **Blameless** means it
identifies systemic and process causes, never a person, as the root cause.

### Why blameless is not just being nice

If postmortems assign blame, engineers start hiding mistakes, hedging timelines,
and leaving out the wrong turns they took. That destroys the one thing a
postmortem is for - an honest record you can learn from. Human error should be
investigated in the context of the system, safeguards, tooling, procedures,
and conditions that allowed it to cause impact - not treated as a standalone
root cause.

### The structure every postmortem needs

* Summary - one paragraph, what broke and impact
* Impact - users affected, duration, revenue/SLO impact
* Timeline - including wrong hypotheses and failed fixes, not just the correct path
* Root cause - the systemic reason, explored using a technique such as five
  whys, fault-tree analysis, or a causal timeline
* Contributing factors - things that made it worse or slower to detect
* Action items - specific owner, specific deliverable, specific deadline

> 📌 **Remember:** A timeline that hides the wrong turns is not honest and is
> much less useful. The 20 minutes spent chasing a red herring teaches the next
> on-call engineer something real - do not delete it.

### Five whys applied to an example scenario

Five whys is the most common starting technique because it is fast and needs
no special tooling - repeatedly ask "why" until you reach something systemic
you can actually fix. For more complex, multi-cause incidents, fault-tree
analysis or a full causal timeline can surface interacting factors that a
single why-chain misses.

```text
Incident: Checkout API returned 500s for 12 minutes

Why 1: The API pod ran out of memory and crashed
Why 2: A new feature loaded the full product catalog into memory per request
Why 3: Code review did not catch the missing pagination
Why 4: The PR template has no reliability checklist item
Why 5: No process requires reliability review for high-traffic endpoints

Root cause: No reliability gate exists for changes to high-traffic paths
Action item: Add a reliability checklist item to PR template, owner: @arjun,
due: next sprint
```

> 🔴 **Common Mistake:** Stopping at "the engineer forgot to paginate the
> query." That is Why 2, not the root cause. Keep asking why until you reach
> something systemic you can actually fix.

### Action items that actually close

"Improve monitoring" is not an action item - nobody can tell when it is done.
"Add a p99 latency alert on the checkout endpoint at 500ms, owner: @meera,
due: Friday" is an action item.

---

## Understanding On-Call Health

A team can run perfect incident response and still burn out if on-call itself
is unhealthy. This section is about keeping the on-call rotation sustainable.

### Alert fatigue - what it is and how it develops

**Alert fatigue** happens when so many low-value alerts fire that engineers
start ignoring pages, including real ones. It develops silently - each noisy
alert seems reasonable on its own, but the cumulative pager load erodes trust
in the system.

Measure it with:
* Pages per shift
* Noise ratio - percentage of pages that needed no action
* After-hours pages specifically, since these cost the most

### On-call metrics that indicate health

| Metric | What it tells you |
|:---|:---|
| MTTR | How fast the team restores service after detection |
| MTTD | How fast the team notices something is wrong |
| Pages per shift | Whether the rotation is sustainable |
| Escalation rate | Whether the first responder usually needs help |
| After-hours pages | The real cost to engineer wellbeing |

### On-call handoff - what belongs in it

* Active issues still being tracked
* Recent changes that could still be causing problems
* Expected traffic events - a CRED campaign launching tomorrow, for example
* Known flaky alerts that are noisy but not yet fixed

> 💡 **Tip:** A five-minute handoff call beats a wall of text. The incoming
> on-call engineer should be able to ask "wait, what does that mean" in real time.

### Toil from on-call

Classify every page: did it need a human judgment call, or should it have been
automated away entirely? Pages that are purely mechanical - "collect logs and
file a ticket whenever this specific known alert fires" - belong on the
automation backlog, not on a human pager.

---

## Building the Hands-On Incident Response Lab

This lab uses a single, consistent scenario throughout: a bad deployment
introduces a memory leak, the pod gets OOMKilled, checkout starts erroring,
and the fix is a rollback to the last known-good revision.

    Deploy v2
       |
    memory usage climbs
       |
    OOMKilled
       |
    checkout errors
       |
    incident declared
       |
    six-step method identifies the deploy
       |
    rollback
       |
    verify recovery

1. Set up a simulated broken microservices environment (or use a staging
   cluster). Deploy a "v1" baseline, then deploy a "v2" that intentionally
   leaks memory per request.

```bash
## Deploy the known-good baseline first
kubectl apply -f incident-lab/checkout-v1.yaml -n incident-lab

## Roll out the faulty version that leaks memory per request
kubectl apply -f incident-lab/checkout-v2-leak.yaml -n incident-lab
```

2. Generate load so the leak has something to disrupt, and note the exact
   time the v2 rollout completed. This step needs a ConfigMap holding the k6
   script, mounted into the load-generator pod - the script does not exist
   inside the base k6 image on its own.

```bash
## Create a ConfigMap from a local k6 script file
kubectl create configmap checkout-load-script \
  --from-file=checkout-load.js -n incident-lab

## Run k6, mounting the ConfigMap as a volume at /scripts
kubectl run load-gen --image=grafana/k6 -n incident-lab \
  --restart=Never --overrides='
{
  "spec": {
    "containers": [{
      "name": "load-gen",
      "image": "grafana/k6",
      "args": ["run", "/scripts/checkout-load.js"],
      "volumeMounts": [{"name": "script", "mountPath": "/scripts"}]
    }],
    "volumes": [{
      "name": "script",
      "configMap": {"name": "checkout-load-script"}
    }]
  }
}'
```

3. Apply the six-step method start to finish. Time yourself from alert to
   resolution and write down every step you take - including wrong turns.

```bash
## Step 2 of the method: check dashboards before touching anything
kubectl top pods -n incident-lab   ## quick CPU/memory snapshot
```

> **Note:** `kubectl top` needs the metrics-server add-on running in the
> cluster. If it returns nothing, that is itself diagnostic information -
> metrics pipeline may be part of the problem.

4. Once you have a confirmed hypothesis, apply the smallest possible fix and
   watch metrics recover before declaring resolved.

```bash
## Confirmed hypothesis: the v2 deploy leaks memory - roll back to v1
kubectl rollout undo deployment/checkout -n incident-lab
kubectl rollout status deployment/checkout -n incident-lab
```

**Expected output when successful:**

```text
deployment "checkout" successfully rolled out
```

5. Write a full blameless postmortem for what you just ran - summary, impact,
   honest timeline with wrong turns, five-whys root cause, and action items
   with real owners and dates.

6. Audit 20 sample Prometheus alert rules from your staging cluster. Classify
   each as actionable, noisy, or redundant, and propose changes that materially
   reduce non-actionable pages while preserving coverage of every known
   failure scenario.

7. Take any 10-step manual runbook you use today and convert it into a Python
   script with a dry-run mode, structured logging, and a Slack notification
   on completion - this moves toil off a human pager.

> 🔴 **Common Mistake:** Automatically restarting a pod the moment its
> readiness probe fails. A readiness failure means "stop sending this pod
> traffic," not "this pod is broken." Kubernetes can safely keep it running
> while it recovers - reacting to readiness failure with a restart can kill
> pods that were about to self-heal. Start automation with a safe,
> non-destructive action like diagnostics collection, and only add
> remediation once you understand the failure pattern well.

```python
def collect_diagnostics_and_file_ticket(pod_name, dry_run=True):
    """
    Collect logs and events for a pod stuck in CrashLoopBackOff, then
    file an incident ticket with the findings attached.
    dry_run=True only logs the intended action, does not file anything.
    """
    # Gather evidence first - this step is always safe to run
    logs = get_pod_logs(pod_name, tail_lines=200)
    events = get_pod_events(pod_name)

    # Never take a ticket-filing or destructive action without an explicit flag
    if dry_run:
        logging.info(f"[DRY RUN] Would file ticket for: {pod_name}")
        return
    # Real ticket filing only happens when dry_run is explicitly False
    file_ticket(pod_name, logs=logs, events=events)
    logging.info(f"Filed diagnostic ticket for: {pod_name}")
```

8. Build a small on-call health view in Grafana using sample data - pages per
   day by severity, MTTR trend over 90 days, and alert noise ratio.

---

## Quick Reference

| Concept | Key fact |
|:---|:---|
| Severity | Define your own P0-P3 criteria in advance, apply them consistently |
| IC role | Coordinates, does not have to fix |
| Dashboard order | Metrics -> logs -> traces is a default, follow the strongest signal |
| Postmortem | Blameless, includes wrong turns, action items have owners + dates |
| Alert fatigue | Track pages/shift, noise ratio, after-hours pages |
| Toil pages | Anything purely mechanical belongs in automation, not on a pager |

### Common mistakes

Making changes before defining blast radius is the fastest way to turn one
incident into two - a restart or config change applied blind can erase the
evidence you needed and introduce a second, unrelated failure. Postmortems
that identify a person as the root cause teach the whole team to hide mistakes
next time, which makes future incidents slower to diagnose, not faster. Action
items with no owner or deadline almost never close - they sit in a backlog
forever and the same failure repeats a few months later. Silencing a noisy
alert instead of fixing what makes it noisy trades short-term peace for a
pager nobody trusts, which is exactly how real pages start getting ignored.

