---
title: "Runtime Security and Detection Engineering"
slug: "runtime-security-detection-engineering"
tags: "EBPF,FALCO,TETRAGON,MITRE-ATTACK,SIGMA,SIEM,ELASTICSEARCH,AUDITD,OPENTELEMETRY,INCIDENT-RESPONSE,K​UBERNETES,DEVSECOPS"
description: "Build a production-grade runtime security and detection pipeline -covering eBPF fundamentals, Falco syscall-based threat detection with custom rules, Tetragon eBPF enforcement, MITRE ATT&CK mapping for Cloud and Containers, Sigma rules and SIEM conversion, Elasticsearch SIEM with alert correlation and noise reduction, auditd Linux syscall monitoring, OpenTelemetry for security observability, and automated incident response runbooks."
primaryKeyword: "runtime security detection engineering Falco eBPF MITRE ATT&CK Sigma SIEM"
---

## Introduction

Shift-left security catches vulnerabilities before deployment. Runtime security catches what slips through — and everything that happens after code reaches production. Containers get compromised, credentials get stolen, attackers move laterally, and misconfigured workloads get exploited at runtime. None of those events are visible to a static scanner.

Runtime security and detection engineering is the discipline of observing everything that happens inside running systems — syscalls, file access, network connections, process executions — and turning that observation into alerts, investigations, and automated responses.

Topics covered:
- eBPF — the technology powering modern runtime observability
- Falco — syscall-based threat detection for containers and Kubernetes
- Tetragon — eBPF-powered runtime enforcement with Cilium
- MITRE ATT&CK for Cloud and Containers — mapping detections to the threat landscape
- Sigma rules — vendor-agnostic detection logic
- SIEM with Elasticsearch — ingesting, correlating, and querying security events
- Alert correlation and noise reduction
- auditd — Linux syscall monitoring
- OpenTelemetry for security observability
- Incident response automation and runbooks

---

## eBPF — The Technology Behind Modern Runtime Security

eBPF (extended Berkeley Packet Filter) allows programs to run safely inside the Linux kernel without modifying kernel source code or loading kernel modules. For security, this means observing every syscall, network packet, file access, and process event — with minimal overhead and no blind spots.

```
Traditional monitoring:
  Application → OS kernel → [no visibility here] → hardware

eBPF monitoring:
  Application → OS kernel → eBPF program hooks at kernel events → security tool
                                ↑
                    Sees everything: syscalls, network, files, processes
                    Cannot be bypassed by user-space code
                    Kernel verifier ensures the eBPF program is safe
```

Why eBPF matters for security:

```
1. Kernel-level visibility
   An attacker who compromises a container cannot hide from eBPF
   The container runtime sits above the kernel — eBPF is in the kernel

2. Low overhead
   eBPF filtering happens before data reaches user space
   Only relevant events are forwarded to your security tool
   Typically <1% CPU overhead even at high event rates

3. No TOCTOU attacks
   Time-Of-Check-Time-Of-Use: traditional tools check a file, then use it
   eBPF enforces at the kernel syscall level — the check and use are atomic

4. Kubernetes-aware context
   eBPF tools like Tetragon correlate kernel events with pod/namespace/label metadata
   A syscall is attributed to "payments/processor" not just "pid 1234"
```

---

## Falco — Syscall-Based Threat Detection

Falco is the CNCF standard for runtime security. It monitors Linux syscalls and Kubernetes audit logs, evaluates them against a rules engine, and generates alerts when something suspicious happens.

### How Falco Works

```
Process in container makes a syscall (e.g., execve, open, connect)
    ↓
Falco's kernel driver (eBPF or kernel module) captures the event
    ↓
Event enriched with container/pod/namespace metadata
    ↓
Rules engine evaluates: does this match a rule condition?
    ↓
Alert generated with output fields: user, command, container, image, etc.
```

### Installing Falco on Kubernetes

```bash
# Install Falco with Helm — eBPF driver (preferred, no kernel module needed)
helm repo add falcosecurity https://falcosecurity.github.io/charts
helm repo update

helm install falco falcosecurity/falco \
  --namespace falco \
  --create-namespace \
  --set driver.kind=ebpf \
  --set falcosidekick.enabled=true \
  --set falcosidekick.webui.enabled=true \
  --set tty=true

# Verify Falco is running
kubectl get pods -n falco
kubectl logs -n falco daemonset/falco | grep "Falco initialized" | tail -1
```

### Understanding Falco Rules

A Falco rule has four components: condition, output, priority, and tags.

```yaml
# rules/custom-rules.yaml

# Rule 1: Detect shell spawned inside a container
# This catches most post-exploitation scenarios — attacker gets RCE, spawns bash
- rule: Shell Spawned in Container
  desc: >
    A shell was spawned inside a container. This is unusual for production
    workloads and may indicate a compromise or debugging session.
  condition: >
    container
    and proc.name in (shell_binaries)
    and not container.image.repository in (allowed_shell_images)
    and not proc.pname in (shell_binaries)
  output: >
    Shell spawned in container
    (user=%user.name user_loginuid=%user.loginuid
     image=%container.image.repository
     container=%container.name
     shell=%proc.name parent=%proc.pname
     cmdline=%proc.cmdline)
  priority: WARNING
  tags: [container, shell, MITRE_TA0002_execution]

# Rule 2: Detect write to sensitive file paths
- rule: Write to Sensitive File
  desc: Detect writes to files that should never change at runtime
  condition: >
    open_write
    and fd.name in (/etc/passwd, /etc/shadow, /etc/sudoers, /etc/hosts)
    and not proc.name in (passwd, shadow, useradd, usermod)
  output: >
    Sensitive file opened for writing
    (user=%user.name command=%proc.cmdline file=%fd.name
     container=%container.name image=%container.image.repository)
  priority: ERROR
  tags: [filesystem, MITRE_TA0003_persistence, MITRE_T1098_account_manipulation]

# Rule 3: Detect outbound connection to unexpected port from container
- rule: Unexpected Outbound Connection
  desc: Container made an outbound connection to an unusual port
  condition: >
    outbound
    and container
    and not fd.sport in (allowed_outbound_ports)
    and not container.image.repository in (network_tools_images)
  output: >
    Unexpected outbound connection from container
    (user=%user.name command=%proc.cmdline
     connection=%fd.name container=%container.name
     image=%container.image.repository)
  priority: NOTICE
  tags: [network, MITRE_TA0010_exfiltration]

# Rule 4: Detect privilege escalation — setuid binary executed
- rule: Setuid Binary Executed
  desc: >
    A setuid binary was executed inside a container. Attackers use setuid
    binaries to escalate from container user to root.
  condition: >
    container
    and proc.is_suid_exe = true
    and not proc.name in (allowed_setuid_binaries)
  output: >
    Setuid binary executed in container
    (user=%user.name binary=%proc.name parent=%proc.pname
     container=%container.name image=%container.image.repository)
  priority: WARNING
  tags: [container, privilege_escalation, MITRE_TA0004_privilege_escalation]
```

### Falco Macros and Lists

Macros and lists keep rules readable and maintainable:

```yaml
# Reusable lists
- list: shell_binaries
  items: [bash, csh, ksh, sh, tcsh, zsh, dash]

- list: allowed_shell_images
  items: [debug-tools, busybox]

- list: allowed_outbound_ports
  items: [80, 443, 8080, 8443, 5432, 6379, 9200]

- list: allowed_setuid_binaries
  items: [ping, su, sudo]

# Reusable macros
- macro: container
  condition: container.id != host

- macro: outbound
  condition: >
    (evt.type = connect and evt.dir = <)
    and fd.typechar = 4
    and fd.connected = true

- macro: open_write
  condition: >
    (evt.type in (open, openat, openat2)
     and evt.is_open_write = true
     and fd.typechar = 'f'
     and fd.num >= 0)
```

### Production Rule Tuning

New Falco deployments generate many false positives. Tuning is not about turning off rules — it is about scoping them to your actual threat model:

```yaml
# Before tuning: alerts on ALL containers writing to /proc
- rule: Write below root
  condition: open_write and fd.name startswith /proc

# After tuning: exclude known-good paths, scope to containers
- rule: Write below root
  condition: >
    open_write
    and fd.name startswith /proc
    and container
    and not fd.name in (/proc/self/fd, /proc/self/attr/current)
    and not container.image.repository in (monitoring_images)
  except:
  - name: known_write_paths
    fields: [proc.name, fd.name]
    values:
    - [fluentd, /proc/*/net/dev]      # Log collector reads proc
    - [node-exporter, /proc/stat]     # Metrics collector reads proc

# Severity tuning — not every alert is the same urgency
# Development environments: WARNING on most rules
# Staging: ERROR on rules that are CRITICAL in production
# Production: CRITICAL rules page the on-call engineer immediately
```

### Falco Output — Forwarding to SIEM

```bash
# falco.yaml — configure outputs
outputs:
  stdout_output:
    enabled: true
  file_output:
    enabled: true
    keep_alive: false
    filename: /var/log/falco/events.log
  http_output:
    enabled: true
    url: http://falcosidekick:2801   # Falcosidekick forwards to Elasticsearch, Slack, etc.
    user_agent: falcosecurity/falco

# Falcosidekick routes alerts to multiple destinations simultaneously
# helm values for falcosidekick
config:
  elasticsearch:
    hostport: http://elasticsearch:9200
    index: falco-events
    type: _doc
  slack:
    webhookurl: https://hooks.slack.com/services/...
    minimumpriority: warning
  pagerduty:
    apikey: <pagerduty-api-key>
    minimumpriority: critical
```

---

## Tetragon — eBPF Runtime Enforcement

Falco detects and alerts. Tetragon can detect **and enforce** — blocking malicious actions at the kernel level before they complete, eliminating the window between detection and response (the TOCTOU gap).

### Installing Tetragon

```bash
# Install Tetragon alongside Falco (complementary tools)
helm repo add cilium https://helm.cilium.io
helm repo update

helm install tetragon cilium/tetragon \
  --namespace kube-system \
  --set tetragon.exportFilename=/var/run/cilium/tetragon/tetragon.log

kubectl rollout status -n kube-system daemonset/tetragon -w
```

### Tetragon Tracing Policies

Tetragon uses `TracingPolicy` CRDs to define what to observe and what to enforce:

```yaml
# Policy 1: Monitor all process executions in a specific namespace
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: monitor-exec-payments
spec:
  kprobes:
  - call: "sys_execve"
    syscall: true
    args:
    - index: 0
      type: "string"   # filename
    - index: 1
      type: "string_array"   # argv
    selectors:
    - matchNamespaces:
      - namespace: Mnt
        values:
        - "/payments"   # Only in payments namespace mounts
---
# Policy 2: BLOCK binary execution from /tmp (common malware drop location)
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: block-tmp-execution
spec:
  kprobes:
  - call: "sys_execve"
    syscall: true
    args:
    - index: 0
      type: "string"
    selectors:
    - matchArgs:
      - index: 0
        operator: "Prefix"
        values:
        - "/tmp/"
        - "/dev/shm/"
      matchActions:
      - action: Sigkill   # Kill the process immediately at kernel level
---
# Policy 3: Monitor sensitive file access
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: monitor-sensitive-files
spec:
  kprobes:
  - call: "sys_openat"
    syscall: true
    args:
    - index: 1
      type: "string"   # filename
    selectors:
    - matchArgs:
      - index: 1
        operator: "Postfix"
        values:
        - "/etc/passwd"
        - "/etc/shadow"
        - "/.aws/credentials"
        - "/.ssh/id_rsa"
```

### Reading Tetragon Events

```bash
# Watch process events in real time
kubectl exec -n kube-system daemonset/tetragon -- \
  tetra getevents -o compact --pods my-app

# Sample output:
# 🚀 process  payments/processor  /bin/python app.py
# 📬 open     payments/processor  /etc/ssl/certs/ca-certificates.crt
# 🌐 connect  payments/processor  tcp 10.0.1.15:5432  [postgres]
# 💥 process  payments/processor  /tmp/malware  ← BLOCKED by policy

# JSON output for SIEM ingestion
kubectl exec -n kube-system daemonset/tetragon -- \
  tetra getevents --output json | jq '{
    time: .time,
    type: .process_exec.process.binary // .process_kprobe.function_name,
    pod: .process_exec.process.pod.name // .process_kprobe.process.pod.name,
    namespace: .process_exec.process.pod.namespace,
    binary: .process_exec.process.binary,
    arguments: .process_exec.process.arguments
  }'
```

---

## MITRE ATT&CK for Cloud and Containers

MITRE ATT&CK is a knowledge base of adversary tactics and techniques observed in real attacks. The Cloud and Container matrices map these techniques to cloud-native environments — giving detection engineers a structured framework for coverage.

### Container ATT&CK Matrix — Key Techniques

```
Initial Access
├── T1190  Exploit Public-Facing Application (vulnerable API exposed)
├── T1133  External Remote Services (exposed Kubernetes API)
└── T1078  Valid Accounts (stolen service account token)

Execution
├── T1059  Command and Scripting Interpreter (bash in container)
├── T1204.003 Malicious Image (backdoored container image)
└── T1609  Container Administration Command (kubectl exec)

Persistence
├── T1525  Implant Internal Image (backdoor pushed to registry)
├── T1078  Valid Accounts (create new service account)
└── T1053  Scheduled Task/Job (CronJob created in cluster)

Privilege Escalation
├── T1611  Escape to Host (privileged container, hostPath mount)
├── T1548  Abuse Elevation Control Mechanism (sudo, setuid)
└── T1134  Access Token Manipulation (steal service account token)

Defense Evasion
├── T1070  Indicator Removal (delete audit logs, Falco logs)
├── T1562.001 Disable or Modify Tools (kill Falco process)
└── T1036  Masquerading (rename binary to look like system process)

Credential Access
├── T1552.001 Credentials in Files (read .env, mounted secrets)
├── T1528  Steal Application Access Token (read K8s SA token)
└── T1212  Exploitation for Credential Access

Lateral Movement
├── T1021  Remote Services (SSH to other pods using stolen keys)
└── T1210  Exploitation of Remote Services (pivot from compromised pod)

Exfiltration
├── T1041  Exfiltration Over C2 Channel
└── T1537  Transfer Data to Cloud Account
```

### Mapping Falco Rules to ATT&CK

```yaml
# Detection coverage mapping — which rules cover which techniques

# T1611: Escape to Host
- rule: Privileged Container Launched
  condition: >
    container_started
    and container.privileged = true
    and not container.image.repository in (allowed_privileged_images)
  tags: [MITRE_T1611_container_escape]

# T1552.001: Credentials in Files
- rule: Sensitive File Read in Container
  condition: >
    open_read
    and container
    and fd.name in (
      /root/.aws/credentials,
      /home/*/.aws/credentials,
      /etc/kubernetes/admin.conf,
      /var/run/secrets/kubernetes.io/serviceaccount/token
    )
    and not proc.name in (aws, kubectl, node)
  tags: [MITRE_T1552_unsecured_credentials]

# T1562.001: Disable Security Tools
- rule: Falco Process Killed
  condition: >
    (evt.type = kill or evt.type = tkill)
    and proc.name = falco
  output: >
    Attempt to kill Falco security process detected
    (user=%user.name command=%proc.cmdline)
  priority: CRITICAL
  tags: [MITRE_T1562_impair_defenses]
```

### ATT&CK Navigator for Coverage Gaps

```bash
# Export your Falco rule tags to visualize ATT&CK coverage
# Parse all enabled rules and extract MITRE tags
grep -r "MITRE_T" /etc/falco/rules/ \
  | grep -oP 'MITRE_T\d+[\w.]*' \
  | sort -u \
  | sed 's/MITRE_//' \
  | tr '\n' ',' > covered_techniques.txt

# Upload to MITRE ATT&CK Navigator (https://mitre-attack.github.io/attack-navigator/)
# to visualize your detection coverage heatmap and identify gaps
```

---

## Sigma Rules — Vendor-Agnostic Detection Logic

Sigma is to log files what Snort is to network traffic — a generic, open signature format for sharing detection logic. Write a rule once, convert it to any SIEM's query language.

### Sigma Rule Structure

```yaml
# rules/container-escape.yml
title: Container Escape via Privileged Mount
id: 4f8b2c1a-9e3d-4f2b-8a1c-5e6f7a8b9c0d
status: experimental
description: >
  Detects a container accessing host filesystem paths via a privileged mount,
  which is a common container escape technique.
references:
  - https://attack.mitre.org/techniques/T1611/
author: DevSecOps Team
date: 2024/01/15
tags:
  - attack.privilege_escalation
  - attack.t1611
logsource:
  product: falco
  category: process_creation
detection:
  selection:
    proc.name:
      - bash
      - sh
      - python
      - perl
  selection_path:
    fd.name|startswith:
      - '/host/'
      - '/proc/1/'   # Accessing PID 1 from container = host process access
  condition: selection and selection_path
falsepositives:
  - Debug containers with intentional host access
level: high
```

```yaml
# rules/k8s-rbac-abuse.yml
title: Kubernetes ClusterRole with Wildcard Permissions Created
id: 7c3a9b2e-1f4d-4c8a-9b2e-3f5a7c9b1e2f
status: stable
description: >
  A ClusterRole granting wildcard permissions was created. This grants
  the subject full control over all Kubernetes resources.
references:
  - https://attack.mitre.org/techniques/T1078/
author: DevSecOps Team
date: 2024/01/15
tags:
  - attack.privilege_escalation
  - attack.t1078
logsource:
  product: kubernetes
  service: audit
detection:
  selection:
    objectRef.resource: clusterroles
    verb: create
    requestObject.rules|contains:
      - '"*"'   # Wildcard verb or resource
  condition: selection
falsepositives:
  - Intentional admin role creation during cluster setup
level: critical
```

### Converting Sigma Rules to SIEM Queries

```bash
# Install sigma-cli
pip install sigma-cli

# Install backend for your SIEM
sigma plugin install elasticsearch   # For Elasticsearch/OpenSearch
sigma plugin install splunk          # For Splunk
sigma plugin install qradar          # For IBM QRadar

# Convert a rule to Elasticsearch query
sigma convert \
  --target elasticsearch \
  --pipeline ecs_windows \
  rules/container-escape.yml

# Output:
# {"query": {"bool": {"must": [{"terms": {"process.name": ["bash","sh","python","perl"]}}, {"prefix": {"file.path": "/host/"}}]}}}

# Convert an entire rules directory
sigma convert \
  --target elasticsearch \
  --pipeline ecs_kubernetes \
  --output-format ndjson \
  rules/ > elasticsearch-rules.ndjson

# Load converted rules into Elasticsearch detection engine
curl -X POST "http://elasticsearch:9200/_security/detection_engine/rules/_import" \
  -H "Content-Type: application/ndjson" \
  --data-binary @elasticsearch-rules.ndjson
```

### Building a Custom Sigma Rule from a Threat Report

When a threat intelligence report describes a new attack technique, convert it to a Sigma rule:

```yaml
# Scenario: Threat report describes attackers using curl to exfiltrate data
# from compromised Kubernetes pods to external C2 servers

title: Data Exfiltration via curl from Container
id: 2b4d6f8a-0c2e-4g6i-8k0m-2o4q6s8u0w2y
status: experimental
description: >
  Detects curl being used inside a container to make outbound connections
  to non-internal IP ranges. May indicate data exfiltration.
logsource:
  product: falco
  category: network_connection
detection:
  selection_process:
    proc.name: curl
  filter_internal:
    fd.rip|cidr:
      - '10.0.0.0/8'
      - '172.16.0.0/12'
      - '192.168.0.0/16'
      - '127.0.0.0/8'
  condition: selection_process and not filter_internal
falsepositives:
  - Legitimate external API calls from curl-based health checks
level: medium
tags:
  - attack.exfiltration
  - attack.t1041
```

---

## SIEM with Elasticsearch — Ingest, Correlate, Query

A SIEM (Security Information and Event Management) system centralizes security events from all sources — Falco, CloudTrail, VPC Flow Logs, application logs — into a single store where they can be correlated, searched, and alerted on.

### Ingesting Security Events

```bash
# Deploy Elasticsearch + Kibana for SIEM
helm repo add elastic https://helm.elastic.co
helm repo update

helm install elasticsearch elastic/elasticsearch \
  --namespace security \
  --create-namespace \
  --set replicas=3 \
  --set resources.requests.memory=2Gi \
  --set security.enabled=true

helm install kibana elastic/kibana \
  --namespace security \
  --set security.enabled=true

# Install Filebeat to collect logs from Falco, auditd, and containers
helm install filebeat elastic/filebeat \
  --namespace security \
  --values filebeat-values.yaml
```

```yaml
# filebeat-values.yaml
daemonset:
  filebeatConfig:
    filebeat.yml: |
      filebeat.inputs:
        # Falco events
        - type: log
          paths:
            - /var/log/falco/events.log
          fields:
            source: falco
            category: runtime_security
          fields_under_root: true
          json.keys_under_root: true
          json.add_error_key: true

        # Kubernetes audit logs
        - type: log
          paths:
            - /var/log/kubernetes/audit.log
          fields:
            source: k8s_audit
          json.keys_under_root: true

        # auditd logs
        - type: log
          paths:
            - /var/log/audit/audit.log
          fields:
            source: auditd

      output.elasticsearch:
        hosts: ['elasticsearch:9200']
        protocol: https
        username: ${ELASTICSEARCH_USERNAME}
        password: ${ELASTICSEARCH_PASSWORD}
        index: "security-events-%{+yyyy.MM.dd}"

      setup.kibana:
        host: "kibana:5601"
```

### Elasticsearch Detection Rules

```bash
# Create a detection rule in Elasticsearch Security
curl -X POST "https://elasticsearch:9200/api/detection_engine/rules" \
  -H "Content-Type: application/json" \
  -H "kbn-xsrf: true" \
  -d '{
    "type": "query",
    "name": "Shell Spawned in Container",
    "description": "Falco detected a shell spawned inside a container",
    "severity": "high",
    "risk_score": 73,
    "query": "source:falco AND rule:\"Shell Spawned in Container\"",
    "index": ["security-events-*"],
    "interval": "5m",
    "from": "now-6m",
    "enabled": true,
    "tags": ["container", "MITRE T1059"],
    "threat": [{
      "framework": "MITRE ATT&CK",
      "tactic": {
        "id": "TA0002",
        "name": "Execution",
        "reference": "https://attack.mitre.org/tactics/TA0002/"
      },
      "technique": [{
        "id": "T1059",
        "name": "Command and Scripting Interpreter",
        "reference": "https://attack.mitre.org/techniques/T1059/"
      }]
    }]
  }'
```

### Useful Security Queries

```bash
# Query 1: Find all CRITICAL Falco alerts in the last 24 hours
curl -X GET "https://elasticsearch:9200/security-events-*/_search" \
  -H "Content-Type: application/json" \
  -d '{
    "query": {
      "bool": {
        "must": [
          {"term": {"source": "falco"}},
          {"term": {"priority": "CRITICAL"}},
          {"range": {"@timestamp": {"gte": "now-24h"}}}
        ]
      }
    },
    "aggs": {
      "by_rule": {
        "terms": {"field": "rule.keyword", "size": 20}
      },
      "by_container": {
        "terms": {"field": "container_name.keyword", "size": 20}
      }
    },
    "sort": [{"@timestamp": {"order": "desc"}}],
    "size": 50
  }'

# Query 2: Detect potential lateral movement — same user, multiple hosts in 10 minutes
curl -X GET "https://elasticsearch:9200/security-events-*/_search" \
  -H "Content-Type: application/json" \
  -d '{
    "query": {
      "bool": {
        "must": [
          {"term": {"source": "k8s_audit"}},
          {"term": {"verb": "exec"}},
          {"range": {"@timestamp": {"gte": "now-10m"}}}
        ]
      }
    },
    "aggs": {
      "by_user": {
        "terms": {"field": "user.username.keyword"},
        "aggs": {
          "distinct_pods": {
            "cardinality": {"field": "objectRef.name.keyword"}
          }
        }
      }
    }
  }'
# Investigate users with distinct_pods > 3 in 10 minutes — lateral movement indicator

# Query 3: Find containers that accessed AWS credentials files
curl -X GET "https://elasticsearch:9200/security-events-*/_search" \
  -H "Content-Type: application/json" \
  -d '{
    "query": {
      "bool": {
        "must": [
          {"term": {"source": "falco"}},
          {"wildcard": {"fd_name": "*.aws*"}}
        ]
      }
    }
  }'
```

---

## Alert Correlation and Noise Reduction

A raw SIEM ingesting 4,000 alerts per day is not useful. Detection engineering converts that volume into actionable signals by enriching and correlating events.

### The Problem with Raw Alerts

```
Without correlation:
  Alert 1: Failed SSH login — host-01 — 09:14:32
  Alert 2: Failed SSH login — host-01 — 09:14:33
  Alert 3: Failed SSH login — host-01 — 09:14:34
  ... (500 more)
  Alert 503: Successful SSH login — host-01 — 09:15:02
  Alert 504: New user created — host-01 — 09:15:15
  Alert 505: /etc/sudoers modified — host-01 — 09:15:22

Analyst sees: 505 separate alerts. No clear story.

With correlation:
  CASE: SSH brute force followed by successful login and privilege escalation
  Timeline:
    09:14:32 → 09:15:02  500 failed SSH attempts from 192.168.1.100
    09:15:02              Successful login as "admin"
    09:15:15              New user "backdoor" created
    09:15:22              /etc/sudoers modified — backdoor added to sudoers
  Risk score: 95 (CRITICAL)
  Assigned to: on-call security engineer
```

### Correlation Rules in Elasticsearch

```json
# Elasticsearch correlation rule — brute force followed by success
{
  "type": "eql",
  "name": "SSH Brute Force Followed by Success",
  "query": "sequence by host.name with maxspan=5m
    [authentication where event.outcome == \"failure\" and
     process.name == \"sshd\"] with runs=5
    [authentication where event.outcome == \"success\" and
     process.name == \"sshd\"]",
  "severity": "high",
  "risk_score": 85,
  "interval": "5m"
}
```

```python
# Python correlation script — correlate events across sources
from elasticsearch import Elasticsearch
from datetime import datetime, timedelta
import json

es = Elasticsearch("https://elasticsearch:9200", 
                   basic_auth=("user", "password"))

def find_attack_chains(time_window_minutes=10):
    """Find events that form a potential attack chain within a time window"""
    
    cutoff = datetime.utcnow() - timedelta(minutes=time_window_minutes)
    
    # Step 1: Find pods with Falco CRITICAL alerts
    falco_query = {
        "query": {
            "bool": {
                "must": [
                    {"term": {"source": "falco"}},
                    {"terms": {"priority": ["CRITICAL", "ERROR"]}},
                    {"range": {"@timestamp": {"gte": cutoff.isoformat()}}}
                ]
            }
        }
    }
    falco_hits = es.search(index="security-events-*", body=falco_query)
    
    attack_chains = []
    
    for hit in falco_hits["hits"]["hits"]:
        pod = hit["_source"].get("container_name")
        namespace = hit["_source"].get("k8s_ns")
        timestamp = hit["_source"].get("@timestamp")
        
        if not pod:
            continue
        
        # Step 2: Check if the same pod had suspicious network activity
        network_query = {
            "query": {
                "bool": {
                    "must": [
                        {"term": {"source": "falco"}},
                        {"term": {"container_name.keyword": pod}},
                        {"term": {"rule": "Unexpected Outbound Connection"}},
                        {"range": {"@timestamp": {"gte": cutoff.isoformat()}}}
                    ]
                }
            }
        }
        network_hits = es.search(index="security-events-*", body=network_query)
        
        if network_hits["hits"]["total"]["value"] > 0:
            attack_chains.append({
                "pod": pod,
                "namespace": namespace,
                "initial_alert": hit["_source"].get("rule"),
                "network_events": network_hits["hits"]["total"]["value"],
                "risk": "HIGH — Execution + Network activity in same pod",
                "timestamp": timestamp
            })
    
    return attack_chains

chains = find_attack_chains()
for chain in chains:
    print(f"ATTACK CHAIN DETECTED: {json.dumps(chain, indent=2)}")
```

### Risk Scoring

Not all alerts of the same priority are equal. Risk scoring combines:

```python
def calculate_risk_score(event):
    """Score an alert based on context, not just raw severity"""
    score = 0
    
    # Base score from Falco priority
    priority_scores = {
        "CRITICAL": 80, "ERROR": 60, "WARNING": 40, "NOTICE": 20
    }
    score += priority_scores.get(event.get("priority", "NOTICE"), 20)
    
    # Asset criticality — production pods score higher
    namespace = event.get("k8s_ns", "")
    if "production" in namespace or "prod" in namespace:
        score += 20
    elif "staging" in namespace:
        score += 10
    
    # MITRE ATT&CK tactic bonus — persistence and exfiltration are worse
    tags = event.get("tags", [])
    high_impact_tactics = ["persistence", "exfiltration", "privilege_escalation", "lateral_movement"]
    if any(t in str(tags).lower() for t in high_impact_tactics):
        score += 15
    
    # First time this rule fired for this pod — new behavior
    if event.get("first_occurrence", False):
        score += 10
    
    return min(score, 100)   # Cap at 100
```

---

## auditd — Linux Syscall Monitoring

`auditd` is the Linux kernel audit framework. It records syscall activity to a local file that can be forwarded to a SIEM. Falco and Tetragon provide real-time detection; auditd provides the forensic trail needed for incident investigation.

```bash
# Install and start auditd
yum install -y audit   # RHEL/CentOS
apt-get install -y auditd   # Debian/Ubuntu

systemctl enable auditd
systemctl start auditd

# Audit rules — /etc/audit/rules.d/security.rules

# Rule 1: Monitor all authentication events
-w /etc/pam.d/ -p wa -k authentication
-w /etc/nsswitch.conf -p wa -k authentication
-w /etc/pam.conf -p wa -k authentication

# Rule 2: Monitor privileged commands — any command with setuid/setgid
-a always,exit -F arch=b64 -F euid=0 -F auid!=unset -S execve -k privileged-commands
-a always,exit -F arch=b32 -F euid=0 -F auid!=unset -S execve -k privileged-commands

# Rule 3: Monitor file modifications to critical files
-w /etc/passwd -p wa -k identity-change
-w /etc/shadow -p wa -k identity-change
-w /etc/sudoers -p wa -k privileged-access
-w /etc/ssh/sshd_config -p wa -k ssh-config

# Rule 4: Monitor network configuration changes
-a always,exit -F arch=b64 -S sethostname -S setdomainname -k network-modifications
-w /etc/hosts -p wa -k network-modifications
-w /etc/network/ -p wa -k network-modifications

# Rule 5: Monitor Docker/container activity
-w /usr/bin/docker -p x -k container-activity
-w /usr/bin/kubectl -p x -k k8s-activity
-w /var/lib/docker/ -p wa -k docker-files

# Apply the rules
auditctl -R /etc/audit/rules.d/security.rules

# Search audit log for privilege escalation attempts
ausearch -k privileged-access --start today | aureport --summary

# Search for suspicious kubectl exec commands
ausearch -k k8s-activity -i | grep "exec"

# Generate a summary report
aureport --summary --start today
```

---

## OpenTelemetry for Security Observability

OpenTelemetry (OTel) provides vendor-neutral instrumentation for traces, metrics, and logs. In a security context, it bridges the gap between application observability and security detection — giving you the application-layer context that eBPF tools lack.

### Security-Relevant OTel Instrumentation

```python
# Python application instrumented with OTel for security events
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
import logging

# Configure OTel tracer
tracer_provider = TracerProvider()
tracer_provider.add_span_processor(
    BatchSpanProcessor(OTLPSpanExporter(endpoint="otel-collector:4317"))
)
trace.set_tracer_provider(tracer_provider)
tracer = trace.get_tracer(__name__)

# Security-enriched span — include user context for audit trail
def process_payment(payment_data, user_id, source_ip):
    with tracer.start_as_current_span("process_payment") as span:
        # Security-relevant attributes on every span
        span.set_attribute("user.id", user_id)
        span.set_attribute("user.source_ip", source_ip)
        span.set_attribute("payment.amount", payment_data["amount"])
        span.set_attribute("payment.currency", payment_data["currency"])
        
        # Record security events as span events
        if payment_data["amount"] > 10000:
            span.add_event("high_value_transaction", {
                "threshold": 10000,
                "amount": payment_data["amount"],
                "risk": "requires_review"
            })
        
        # If something suspicious happens — mark the span
        if is_suspicious_pattern(payment_data):
            span.set_attribute("security.anomaly", True)
            span.set_attribute("security.anomaly_type", "unusual_velocity")
            logging.warning(f"Suspicious pattern detected for user {user_id}")
        
        return execute_payment(payment_data)
```

```yaml
# OTel Collector configuration — route security events to SIEM
# /etc/otel-collector/config.yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  # Filter for security-relevant spans
  filter/security:
    traces:
      span:
        - 'attributes["security.anomaly"] == true'
        - 'attributes["http.status_code"] >= 400'
        - 'name == "authentication"'

  # Add environment context
  resource:
    attributes:
      - key: deployment.environment
        value: production
        action: upsert

exporters:
  # Security events → Elasticsearch SIEM
  elasticsearch/security:
    endpoints: ["https://elasticsearch:9200"]
    index: "otel-security-%{+yyyy.MM.dd}"
    auth:
      authenticator: basicauth/security

  # All traces → observability backend
  otlp/observability:
    endpoint: jaeger:4317

service:
  pipelines:
    traces/security:
      receivers: [otlp]
      processors: [filter/security, resource]
      exporters: [elasticsearch/security]
    traces/all:
      receivers: [otlp]
      processors: [resource]
      exporters: [otlp/observability]
```

---

## Incident Response Automation and Runbooks

Detection without response is just expensive logging. The response side of detection engineering is automated runbooks — structured workflows that execute when a detection fires.

### What a Good Runbook Contains

```
1. Trigger              What alert activates this runbook
2. Impact assessment    Which systems, which users, what data is at risk
3. Immediate actions    Non-destructive steps — contain, isolate, preserve evidence
4. Investigation steps  What to look for, what queries to run
5. Remediation          How to fix the issue
6. Verification         How to confirm the threat is removed
7. Communication        Who to notify, what to say
8. Post-incident        What to log, what to improve
```

### Automated Response with Falco + GitHub Actions

```yaml
# .github/workflows/incident-response.yml
name: Automated Incident Response

on:
  repository_dispatch:
    types: [falco-critical-alert]

jobs:
  respond:
    runs-on: ubuntu-latest
    steps:
      - name: Parse alert
        id: parse
        run: |
          echo "RULE=${{ github.event.client_payload.rule }}" >> $GITHUB_ENV
          echo "POD=${{ github.event.client_payload.pod }}" >> $GITHUB_ENV
          echo "NAMESPACE=${{ github.event.client_payload.namespace }}" >> $GITHUB_ENV
          echo "IMAGE=${{ github.event.client_payload.image }}" >> $GITHUB_ENV

      - name: Collect evidence (non-destructive)
        run: |
          # Capture pod state before any action
          kubectl describe pod ${{ env.POD }} -n ${{ env.NAMESPACE }} > pod-state.txt
          kubectl get events -n ${{ env.NAMESPACE }} --sort-by='.lastTimestamp' >> pod-state.txt
          kubectl logs ${{ env.POD }} -n ${{ env.NAMESPACE }} --tail=500 > pod-logs.txt

      - name: Isolate pod (network policy)
        if: env.RULE == 'Shell Spawned in Container'
        run: |
          # Apply deny-all network policy to isolate the compromised pod
          cat << EOF | kubectl apply -f -
          apiVersion: networking.k8s.io/v1
          kind: NetworkPolicy
          metadata:
            name: isolate-${{ env.POD }}
            namespace: ${{ env.NAMESPACE }}
          spec:
            podSelector:
              matchLabels:
                kubernetes.io/name: ${{ env.POD }}
            policyTypes: [Ingress, Egress]
          EOF

      - name: Create incident ticket
        uses: actions/github-script@v7
        with:
          script: |
            github.rest.issues.create({
              owner: context.repo.owner,
              repo: context.repo.repo,
              title: `[SECURITY] ${process.env.RULE} in ${process.env.NAMESPACE}/${process.env.POD}`,
              body: `
              ## Security Incident
              **Rule:** ${process.env.RULE}
              **Pod:** ${process.env.POD}
              **Namespace:** ${process.env.NAMESPACE}
              **Image:** ${process.env.IMAGE}
              **Time:** ${new Date().toISOString()}

              ## Automated Actions Taken
              - [ ] Evidence collected (pod state, logs)
              - [ ] Pod network isolated via NetworkPolicy
              - [ ] Alert sent to Slack #security-incidents

              ## Required Manual Actions
              - [ ] Review pod-logs.txt for signs of compromise
              - [ ] Check if same image is running elsewhere
              - [ ] Determine if data exfiltration occurred
              - [ ] Update incident status
              `,
              labels: ['security', 'incident', 'auto-created']
            })

      - name: Notify security team
        uses: slackapi/slack-github-action@v1
        with:
          channel-id: 'security-incidents'
          payload: |
            {
              "text": ":rotating_light: SECURITY INCIDENT",
              "blocks": [{
                "type": "section",
                "text": {
                  "type": "mrkdwn",
                  "text": "*Rule:* ${{ env.RULE }}\n*Pod:* ${{ env.NAMESPACE }}/${{ env.POD }}\n*Image:* ${{ env.IMAGE }}\n*Actions:* Pod isolated, ticket created"
                }
              }]
            }
        env:
          SLACK_BOT_TOKEN: ${{ secrets.SLACK_BOT_TOKEN }}
```

### Falcosidekick Webhook to Trigger Automation

```yaml
# Configure Falcosidekick to call your automation webhook on CRITICAL alerts
# helm values for falcosidekick
config:
  webhook:
    address: https://automation.company.internal/incident-response
    minimumpriority: critical
    customHeaders:
      Authorization: Bearer ${WEBHOOK_TOKEN}

  # Also post to Slack for human review
  slack:
    webhookurl: https://hooks.slack.com/services/...
    minimumpriority: warning
    messageformat: |
      {
        "text": ":rotating_light: Falco Alert: {{ .Rule }}",
        "attachments": [{
          "color": "danger",
          "fields": [
            {"title": "Priority", "value": "{{ .Priority }}", "short": true},
            {"title": "Container", "value": "{{ index .OutputFields \"container.name\" }}", "short": true},
            {"title": "Namespace", "value": "{{ index .OutputFields \"k8s.ns.name\" }}", "short": true},
            {"title": "Command", "value": "{{ index .OutputFields \"proc.cmdline\" }}", "short": false}
          ]
        }]
      }
```

---

## 💻 Lab: Build a Detection Pipeline

### Prerequisites
- Kubernetes cluster with Helm
- kubectl configured
- Python 3 with `requests` and `elasticsearch` packages

### Part 1: Deploy Falco and Trigger Alerts

```bash
# Step 1: Install Falco with eBPF driver
helm repo add falcosecurity https://falcosecurity.github.io/charts
helm repo update

helm install falco falcosecurity/falco \
  --namespace falco --create-namespace \
  --set driver.kind=ebpf \
  --set tty=true \
  --set falcosidekick.enabled=true

kubectl get pods -n falco -w
# Wait until all pods are Running

# Step 2: Create a custom rule
cat > /tmp/custom-rules.yaml << 'EOF'
customRules:
  lab-rules.yaml: |-
    - rule: Lab Shell in Container
      desc: Shell spawned inside a container (lab detection)
      condition: container and proc.name in (bash, sh) and not container.image.repository contains "falco"
      output: >
        Shell spawned (user=%user.name container=%container.name
        image=%container.image.repository command=%proc.cmdline)
      priority: WARNING
      tags: [lab, shell, MITRE_T1059]
EOF

helm upgrade falco falcosecurity/falco \
  --namespace falco \
  -f /tmp/custom-rules.yaml

# Step 3: Trigger the detection
kubectl run shell-test \
  --image=ubuntu:22.04 \
  --restart=Never \
  -- bash -c "echo 'This is a test shell execution' && sleep 5"

# Step 4: Check for the alert
kubectl logs -n falco daemonset/falco | grep "Lab Shell in Container"
# You should see the alert with container name, image, and command

kubectl delete pod shell-test
```

### Part 2: Write and Convert a Sigma Rule

```bash
# Step 1: Write a Sigma rule for your lab detection
cat > /tmp/lab-shell-detection.yml << 'EOF'
title: Shell Spawned in Container (Lab)
id: a1b2c3d4-e5f6-7890-abcd-ef1234567890
status: experimental
description: Detects shell processes spawned inside containers
author: Lab Student
date: 2024/01/15
tags:
  - attack.execution
  - attack.t1059
logsource:
  product: falco
  category: process_creation
detection:
  selection:
    rule: "Lab Shell in Container"
    priority: WARNING
  condition: selection
level: medium
falsepositives:
  - Debug containers
EOF

# Step 2: Install sigma-cli and convert the rule
pip install sigma-cli
sigma plugin install elasticsearch

# Convert to Elasticsearch query
sigma convert \
  --target elasticsearch \
  --output-format json \
  /tmp/lab-shell-detection.yml

# Step 3: Verify the converted query makes sense
# It should produce a query filtering for Falco events matching the rule name
```

### Part 3: MITRE ATT&CK Coverage Audit

```bash
# Step 1: Count how many ATT&CK techniques your Falco rules cover
# (run against the default Falco rules directory)
kubectl exec -n falco daemonset/falco -- \
  grep -r "MITRE_T" /etc/falco/rules/ 2>/dev/null \
  | grep -oP 'MITRE_T[\d.]+' \
  | sort -u

# Step 2: List which Container ATT&CK tactics have NO coverage
# These are your detection gaps:
cat << 'EOF'
Container ATT&CK tactics to check:
T1190  - Initial Access: Exploit Public-Facing App
T1609  - Execution: Container Admin Command
T1611  - Privilege Escalation: Escape to Host
T1562  - Defense Evasion: Impair Defenses
T1552  - Credential Access: Unsecured Credentials
T1041  - Exfiltration: Exfiltration Over C2 Channel

For each technique above:
  1. Search your Falco rules for a matching tag
  2. If missing → write a new rule
  3. Test the rule by simulating the technique in a lab container
EOF

# Step 3: Simulate a credential access attempt and verify detection
# (safe lab simulation — reading a fake credential file)
kubectl run cred-test \
  --image=ubuntu:22.04 \
  --restart=Never \
  -- bash -c "cat /run/secrets/kubernetes.io/serviceaccount/token | head -c 50; sleep 5"

kubectl logs -n falco daemonset/falco | grep -i "credential\|token\|cred-test"
kubectl delete pod cred-test
```

---

## Summary

Runtime security and detection engineering closes the gap between shift-left scanning and real-world threats. The key components:

**eBPF** provides kernel-level visibility with near-zero overhead. Attackers cannot hide from it because it operates below the container runtime.

**Falco** watches syscalls and generates alerts when behavior deviates from expected patterns. Rules map directly to MITRE ATT&CK techniques, giving detections a structured threat context.

**Tetragon** adds enforcement — blocking malicious actions at the kernel level before they complete, eliminating the window between detection and damage.

**MITRE ATT&CK** gives detection engineers a common vocabulary and a gap analysis framework. If a tactic column in the Container matrix has no coverage, you have a blind spot.

**Sigma rules** decouple detection logic from SIEM vendor. Write once, deploy everywhere. The community's 3,000+ rule library is a head start on coverage.

**SIEM + correlation** converts thousands of raw events into a handful of actionable cases. Context — asset criticality, user history, threat intel — separates real signals from noise.

**Runbooks** ensure every alert triggers a defined, documented response. Automated runbooks remove human latency from containment steps. Manual runbooks ensure every on-call engineer follows the same process at 3 AM.

Together, these form a detection-in-depth strategy: multiple independent layers, each catching what the others miss, all feeding into a centralized investigation and response workflow.

