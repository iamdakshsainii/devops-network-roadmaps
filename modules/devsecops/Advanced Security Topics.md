---
title: "Advanced Security Topics"
slug: "advanced-security-topics"
tags: "DEVSECOPS,SUPPLY-CHAIN,CILIUM,CIS-BENCHMARKS,SECURITY-CHAOS"
description: "Master supply chain security, secrets detection, fuzzing, threat modeling, chaos engineering, eBPF policies, zero-day response, and CIS benchmarks."
primaryKeyword: "advanced DevSecOps security topics"
---

## Understanding Why the Build Pipeline is Now the Attack Surface

Three years ago a Razorpay engineer would have said: "We scan our running containers. We rotate our secrets. We are secure." Then SolarWinds happened. Then XZ Utils. Then log4shell. In all three cases, the attacker did not break into the running application. They broke into something earlier - the build system, the open source dependency, the update mechanism. The application was compromised before a single line of your code ran.

This is the shift that defines advanced DevSecOps. The perimeter is no longer the network edge or the container boundary. It is the entire chain from developer laptop to production deployment. Every link in that chain is an attack surface: your developer's git commit, your CI runner, your base image, your third-party library, your artifact registry. If any link is compromised and you cannot detect it, your production system is compromised too.

This module covers the eight topics that close those gaps. Each one maps to a real class of attack that has hit production systems at companies like Zerodha, Swiggy, and Hotstar. By the end, you will have working commands for every control and understand exactly what each one prevents.

    Developer commit
          |
          v
    Build pipeline (CI runner)      <- XZ Utils attack vector
          |
          v
    Third-party dependencies        <- log4shell attack vector
          |
          v
    Artifact registry
          |
          v
    Deployment to Kubernetes        <- supply chain attack lands here
          |
          v
    Running production system

---

## Securing the Software Supply Chain with SLSA and Sigstore

### What supply chain attacks are and why they are so dangerous

A **supply chain attack** does not target your application directly. It targets something your application trusts - a build tool, a dependency, a CI plugin, an update server. Once that trusted component is compromised, the attacker gets a free ride into every system that uses it.

The SolarWinds attack in 2020 compromised the build server of a network monitoring company. A malicious update was signed with the company's legitimate certificate and pushed to 18,000 customers including government agencies. Nobody's perimeter defenses fired because the software looked completely legitimate. The XZ Utils attack in 2024 targeted a compression library used by SSH on most Linux systems. An attacker spent two years building trust in the open source project before inserting a backdoor. It was caught only by accident.

The industry's answer to this class of attack has two parts: **SLSA** (Supply-chain Levels for Software Artifacts) proves how trustworthy your build process is, and **Sigstore** cryptographically proves that a specific artifact came from a specific build and has not been modified since.

### Understanding SLSA levels and what each one proves

**SLSA** (pronounced "salsa") is a framework from Google that defines four levels of supply chain integrity. Think of it like a certification for your build process - higher levels mean an attacker needs to compromise more things simultaneously to tamper with your artifact.

| Level | What it proves |
|:------|:--------------|
| SLSA 1 | Build process is documented and produces a provenance record |
| SLSA 2 | Build is version-controlled and the provenance is signed by the build service |
| SLSA 3 | Build runs in an isolated, hardened environment - no human can modify the build mid-run |
| SLSA 4 | Two-person review of all build changes, hermetic reproducible builds |

Most teams should target SLSA 2 or 3. SLSA 4 is for critical infrastructure like payment processors.

The provenance record answers three questions: What source code went in? Which build system ran it? What came out? Without provenance, you cannot answer any of these after an incident.

### Signing container images with Cosign

**Cosign** is the signing tool from the Sigstore project. It attaches a cryptographic signature to a container image so anyone can verify it was built by your CI pipeline and has not been modified since. Think of it like a wax seal on a letter - if the seal is intact, the letter has not been opened.

```bash
## Install cosign
curl -O https://github.com/sigstore/cosign/releases/latest/download/cosign-linux-amd64
chmod +x cosign-linux-amd64
sudo mv cosign-linux-amd64 /usr/local/bin/cosign

## Keyless signing using OIDC identity from GitHub Actions
## This runs inside your CI pipeline -- no long-lived keys to manage
cosign sign --yes registry.razorpay.internal/payment-service:v2.4.1

## Verify the signature before deploying
cosign verify \
  --certificate-identity="https://github.com/razorpay/payment-service/.github/workflows/build.yml@refs/heads/main" \
  --certificate-oidc-issuer="https://token.actions.githubusercontent.com" \
  registry.razorpay.internal/payment-service:v2.4.1
```

> **Note:** Keyless signing means Cosign uses your CI pipeline's OIDC token (a short-lived identity token from GitHub Actions) instead of a long-lived signing key. The signature is tied to the specific workflow file that ran it. An attacker cannot forge this without compromising your GitHub Actions environment.

The **Rekor transparency log** is a public, append-only ledger that records every signature. When you sign an image, the signature is written to Rekor. When you verify, Rekor is checked. This means even if an attacker signed a malicious image with a stolen key, the signature timestamp would be visible in the public log.

### Generating and scanning SBOMs with Syft and Grype

A **Software Bill of Materials (SBOM)** is a complete list of every library, package, and component inside your container image - like an ingredients list for software. Without an SBOM, when a new CVE drops you have to manually check every service to see if it uses the affected library. With an SBOM, you query it in seconds.

```bash
## Install Syft
curl -sSfL https://raw.githubusercontent.com/anchore/syft/main/install.sh | sh -s -- -b /usr/local/bin

## Generate SBOM for a container image in CycloneDX format
## CycloneDX is the industry standard format supported by most vulnerability scanners
syft registry.razorpay.internal/payment-service:v2.4.1 -o cyclonedx-json > payment-service-sbom.json

## Install Grype
curl -sSfL https://raw.githubusercontent.com/anchore/grype/main/install.sh | sh -s -- -b /usr/local/bin

## Scan the SBOM for CVEs -- fail if any CRITICAL vulnerabilities found
grype sbom:payment-service-sbom.json --fail-on critical

## Scan a running image directly (Grype generates the SBOM internally)
grype registry.razorpay.internal/payment-service:v2.4.1 -o table
```

> **Note:** `--fail-on critical` exits with a non-zero code if any CRITICAL CVE is found. Put this in your CI pipeline promotion gate - an image with a CRITICAL CVE never reaches the production registry.

When log4shell dropped in December 2021, teams without SBOMs spent days manually auditing every service. Teams with SBOMs ran one grep command: `cat *.json | grep log4j` and had a complete impact list in minutes.

> 💡 **Tip:** Attach the SBOM to the container image as an OCI attestation using `cosign attest`. This keeps the SBOM co-located with the image in the registry and makes it impossible to lose or separate from the artifact it describes.

> 🔴 **Common Mistake:** Generating the SBOM from the Dockerfile rather than the final built image. The Dockerfile lists what you intended to install. The built image contains what actually got installed, including transitive dependencies pulled in by your package manager. Always generate the SBOM from the final image.

---

## Detecting and Preventing Hardcoded Secrets

### Why secrets end up in code and why it keeps happening

Secrets end up in code for one reason: it is the path of least resistance. A developer needs a database password to test locally. They put it in a `.env` file. Three months later they commit the `.env` file by mistake. Or they hardcode an API key in a script "just for testing" and forget to remove it before pushing. Or a legacy service has a secret baked into its config from 2019 that nobody noticed.

The dangerous part is that git history is permanent. Even if you delete the secret from the latest commit, it still exists in every commit before the deletion. Anyone who clones the repository can run `git log -p` and find it. GitHub's own research found that millions of secrets are committed to public repositories every year, and automated bots scan for them within seconds of a push.

The fix has three layers: stop secrets before they commit (pre-commit hooks), scan every push on the server (CI scanning), and audit historical commits for secrets that slipped through (retrospective scanning).

### Setting up Gitleaks as a pre-commit hook

**Gitleaks** is a fast secrets scanner that checks your staged files before they are committed. It uses both pattern matching (looking for strings that look like AWS keys, GitHub tokens, private keys) and entropy analysis (looking for high-randomness strings that are likely secrets even if they do not match a known pattern).

```bash
## Install Gitleaks
wget https://github.com/gitleaks/gitleaks/releases/latest/download/gitleaks_linux_x64.tar.gz
tar -xzf gitleaks_linux_x64.tar.gz
sudo mv gitleaks /usr/local/bin/

## Install pre-commit framework (manages hooks across languages)
pip install pre-commit

## Create .pre-commit-config.yaml in your repository root
cat > .pre-commit-config.yaml << 'EOF'
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.18.0
    hooks:
      - id: gitleaks
EOF

## Install the hook into .git/hooks/pre-commit
pre-commit install

## Test it -- create a file with a fake AWS key and try to commit
echo 'AWS_SECRET_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY' > test-secret.txt
git add test-secret.txt
git commit -m "test"
## Gitleaks will block the commit and print: "leaks found: 1"
```

> **Note:** Gitleaks uses a `.gitleaks.toml` config file where you can add allowlists for known false positives - for example, test fixtures that look like secrets but are intentionally fake. Without an allowlist, developers will start ignoring the hook because of noise, which defeats the purpose entirely.

### Scanning git history for old secrets with TruffleHog

**TruffleHog** specialises in deep git history scanning. Unlike Gitleaks which scans staged files, TruffleHog walks every commit in the repository history and checks for secrets that were committed and later deleted. A secret deleted from the codebase six months ago may still be valid and actively exploitable.

```bash
## Install TruffleHog
curl -sSfL https://raw.githubusercontent.com/trufflesecurity/trufflehog/main/scripts/install.sh | sh -s -- -b /usr/local/bin

## Scan entire git history of a repository
## --only-verified checks if found secrets are actually valid (makes API calls to verify)
trufflehog git file://. --only-verified

## Scan a specific GitHub repository
trufflehog github --repo=https://github.com/swiggy-internal/order-service

## Scan only commits since a specific date (faster for large repos)
trufflehog git file://. --since-commit=HEAD~100
```

> ⚠️ **Security:** When TruffleHog finds a secret with `--only-verified`, it means the secret is still active and callable. Revoke it immediately before doing anything else - before committing a fix, before investigating how it got there, before telling anyone. A live secret in a public repo can be stolen within seconds of discovery.

### What to do when a secret is found

The instinct when you find a secret in git history is to delete the commit or rewrite history with `git filter-branch`. This is wrong. Deleting the commit does not revoke the secret. The secret may already have been cloned, cached, or exploited. The correct sequence is:

1. Revoke the secret immediately with the service provider (rotate the AWS key, invalidate the GitHub token)
2. Check access logs for the service the secret belongs to - look for unexpected API calls
3. Replace the secret with a new one injected from Vault or Secrets Manager
4. Clean git history with `git filter-repo` (the modern replacement for filter-branch)
5. Force-push the cleaned history and require all team members to re-clone

> 📌 **Remember:** Cleaning git history does not protect you if the repository was ever public or if it was cloned before the cleanup. Treat every discovered secret as already compromised. Revocation is the only real fix.

---

## Fuzzing and Advanced Dynamic Testing

### What fuzzing is and why scanners miss what fuzzing finds

**Fuzzing** is the practice of throwing massive amounts of unexpected, malformed, and random input at a program to find crashes, hangs, and unexpected behaviour. It finds bugs that no human would think to test and that static analysis tools cannot detect - because they require the code to actually run with bad input to manifest.

Think of a lock picker versus a security auditor reading the lock's design specs. The auditor reads the blueprints and says "this looks secure." The lock picker tries ten thousand different key combinations until one accidentally works. Fuzzing is the lock picker.

SAST tools like SonarQube find issues by reading code without running it. They are excellent for SQL injection patterns and hardcoded secrets. They cannot find: buffer overflows that only happen with a 65537-byte input, JSON parsers that crash on a specific Unicode sequence, or authentication bypasses that only trigger when two specific fields are set simultaneously. Fuzzing finds all of these.

### AFL++ for binary and native code fuzzing

**AFL++** (American Fuzzy Lop plus plus) is the most widely used fuzzer for C and C++ programs. It instruments the target binary so it can measure which code paths each input reaches, then mutates inputs to maximise coverage. When it finds an input that causes a crash, it saves it as a test case.

```bash
## Install AFL++
sudo apt-get install -y afl++

## Compile your target with AFL++ instrumentation
## afl-clang-fast is a wrapper around clang that adds coverage tracking
afl-clang-fast -o target_fuzz target.c

## Create a seed corpus -- small valid inputs AFL++ will mutate
mkdir corpus
echo "valid_input" > corpus/seed1
echo '{"user": "rahul"}' > corpus/seed2

## Run the fuzzer -- -i is input corpus, -o is output directory for crashes
afl-fuzz -i corpus -o findings -- ./target_fuzz @@
## @@ is replaced by AFL++ with the path to each mutated input file
```

> **Note:** AFL++ uses coverage-guided mutation - it tracks which branches in the code each input reaches, then deliberately mutates inputs to reach new branches. This is far more efficient than pure random fuzzing because it actively explores unexplored code paths.

### API fuzzing with RESTler

Most DevSecOps teams work with APIs not binary programs. **RESTler** from Microsoft is a stateful REST API fuzzer that reads your OpenAPI specification and automatically generates sequences of API calls with unexpected values to find authentication bypasses, injection flaws, and logic errors.

```bash
## Install RESTler (requires Docker)
docker pull mcr.microsoft.com/restler/restler:latest

## Run RESTler against a running API
## --grammar_file is generated from your OpenAPI spec
docker run --rm \
  -v $(pwd)/api-spec:/spec \
  mcr.microsoft.com/restler/restler:latest \
  fuzz \
  --target_ip 10.0.1.50 \       ## your API server IP
  --target_port 8080 \
  --openapi_spec /spec/openapi.json \
  --time_budget 1               ## run for 1 hour
```

> 💡 **Tip:** Run RESTler in your staging environment, not production. It will make thousands of API calls including attempts to create, modify, and delete resources. Run it after every major API change, not on every PR - the run time is too long for PR gates.

> 🔴 **Common Mistake:** Fuzzing only happy-path inputs. The most dangerous bugs are found at boundaries - maximum field lengths, null bytes, extremely large numbers, Unicode edge cases, and empty strings. Seed your corpus with these boundary values explicitly rather than relying on AFL++ to discover them through mutation.

### Fuzzing a Python JSON parser with Atheris

Most Swiggy and Razorpay services process JSON from external sources - order payloads, webhook bodies, configuration files. A JSON parser that crashes on unexpected input is a denial-of-service vulnerability. **Atheris** is Google's Python fuzzing library that works like AFL++ but targets Python code directly, without needing to compile anything.

```python
## json_fuzzer.py
## Fuzz a JSON parsing function to find inputs that cause crashes or hangs

import atheris
import sys
import json

def parse_order_payload(data):
    """
    Simulate the order service JSON parser.
    In production this would be your actual request parsing logic.
    """
    try:
        parsed = json.loads(data)

        ## Simulate the kind of field access your application does
        if isinstance(parsed, dict):
            order_id  = parsed.get("order_id", "")
            amount    = float(parsed.get("amount", 0))    ## crashes if amount is non-numeric
            items     = parsed.get("items", [])
            item_count= len(items)                        ## crashes if items is not iterable

            ## Simulate nested access that could fail on unexpected structure
            if items:
                first_item = items[0]
                if isinstance(first_item, dict):
                    price = float(first_item.get("price", 0))

    except (ValueError, TypeError, OverflowError):
        pass    ## expected exceptions -- not a bug
    ## Any other unhandled exception is a potential bug Atheris will report

def fuzz_one_input(data):
    """
    Entry point Atheris calls for each generated input.
    data is raw bytes -- decode before passing to the parser.
    """
    try:
        text = data.decode("utf-8", errors="ignore")
        parse_order_payload(text)
    except Exception as e:
        ## Unexpected exceptions crash Atheris and save the input as a finding
        raise

if __name__ == "__main__":
    ## Seed corpus -- valid JSON inputs Atheris will mutate
    ## More varied seeds = better coverage faster
    atheris.Setup(sys.argv, fuzz_one_input)
    atheris.Fuzz()
```

```bash
## Install Atheris
pip install atheris

## Run the fuzzer -- it will print findings and save crash inputs to ./crash-*
python json_fuzzer.py -runs=100000   ## run 100,000 iterations

## If a crash is found, reproduce it with the saved input
python json_fuzzer.py crash-abc123   ## replay the specific crash input
```

> **Note:** Atheris instruments your Python code using libFuzzer under the hood, tracking which code branches each input reaches and mutating inputs to hit new branches. The `except (ValueError, TypeError, OverflowError)` block above is intentional - these are expected from malformed JSON. You only want to catch truly unexpected exceptions like `AttributeError` or `RecursionError` that indicate a logic bug in your parser.

---

## Threat Modeling at Scale

### Why per-feature threat modeling breaks down at 50 engineers

STRIDE threat modeling works well when one team owns one service and a senior engineer can review every new feature. At Razorpay scale - 200 engineers across 80 microservices, with dozens of features shipping every week - manual threat modeling creates a bottleneck. Either security reviews every PR and becomes the blocker, or threat modeling gets skipped entirely.

The answer is to embed threat modeling into the engineering process as a structured, repeatable activity rather than an ad-hoc security review. This means templates, tooling, and clear triggers for when a threat model is required.

### STRIDE at the system level for microservices

You have already used STRIDE at the application level in the Foundations module. At the microservice level, STRIDE applies to data flows between services, not just user inputs. Every arrow in your service mesh diagram is a threat surface.

The six STRIDE threats mapped to microservice scenarios:

| Threat | Microservice example |
|:-------|:--------------------|
| Spoofing | Service A claims to be Service B when calling the payment API |
| Tampering | Message in Kafka queue modified between producer and consumer |
| Repudiation | No audit log of which service triggered a refund |
| Info Disclosure | Internal service error messages leaked to external API response |
| Denial of Service | One service floods another with retries during an outage |
| Elevation of Privilege | Order service calls admin endpoint it should not have access to |

The tool that makes this scalable is a **Data Flow Diagram (DFD)**. Draw every service, every data store, and every external actor. Draw every arrow showing data movement. Every arrow that crosses a trust boundary needs a threat model entry.

    External User
          |
          | HTTPS (trust boundary: internet -> DMZ)
          v
    API Gateway  -----> Auth Service
          |                   |
          | (trust boundary:  | JWT validation
          |  DMZ -> internal) |
          v                   v
    Order Service  ------> Payment Service
          |                   |
          v                   v
    orders_db           payments_db
    (trust boundary:    (trust boundary:
     service -> data)    service -> data)

Every arrow crossing a boundary gets STRIDE applied. This makes threat modeling systematic rather than dependent on one person's memory.

### Automating threat model generation with the Microsoft Threat Modeling Tool

The **Microsoft Threat Modeling Tool** is a free desktop application that lets you draw DFDs and automatically generates STRIDE threats for every data flow. For each threat it generates, you record a mitigation and mark it as addressed or accepted.

**pytm** is a Python library that defines architecture as code and generates both the DFD diagram and the full STRIDE threat list automatically. The reason it beats a spreadsheet for engineering teams is simple: it lives in the repository alongside the service code, gets reviewed in pull requests, and stays in sync with architecture changes. A spreadsheet gets updated once and then drifts. For teams already doing everything as code -- infrastructure, pipelines, policies -- pytm fits naturally into that workflow.

```bash
## For teams preferring CLI-based threat modeling, pytm is a Python library
pip install pytm

## Define your architecture as code -- pytm generates the DFD and threats
cat > threat_model.py << 'EOF'
from pytm import TM, Server, Datastore, Dataflow, Boundary, Actor

tm = TM("Swiggy Order Service")

internet = Boundary("Internet")
internal = Boundary("Internal Network")

user     = Actor("Customer", inBoundary=internet)
api_gw   = Server("API Gateway", inBoundary=internet)
order_svc= Server("Order Service", inBoundary=internal)
orders_db= Datastore("Orders DB", inBoundary=internal)

## Define data flows -- each flow gets STRIDE threats automatically generated
Dataflow(user, api_gw, "Place Order", protocol="HTTPS")
Dataflow(api_gw, order_svc, "Forward Order", protocol="HTTP")
Dataflow(order_svc, orders_db, "Write Order", protocol="SQL")

tm.process()
EOF

python threat_model.py --report report.html
```

> **Note:** `pytm` generates an HTML threat report listing every STRIDE threat for every data flow you defined. It also generates a visual DFD diagram. The output is a living document - check it into your repository alongside the service code so threat models evolve with the architecture.

> 📌 **Remember:** A threat model is only useful if it includes mitigations. For every threat listed, record: is this mitigated? How? Or is it accepted as a known risk? An unreviewed threat model is worse than no threat model - it gives false confidence.

---

## Testing Your Defenses with Security Chaos Engineering

### What security chaos engineering is and why you need it

Your Falco rules are deployed. Your network policies are in place. Your IR runbook is written. But have you ever actually verified that Falco fires when someone executes a shell inside a container? Have you confirmed your on-call engineer can follow the runbook under pressure at 2 AM? Have you checked whether your network policy actually blocks lateral movement or just claims to?

**Security Chaos Engineering** answers these questions by deliberately attacking your own systems in a controlled way to measure whether your defenses actually work. The core principle is simple: defenses that have never been tested under realistic conditions should be treated as untested. Detection rules that have never fired may be broken. IR runbooks that have never been executed have gaps.

Netflix pioneered this approach with their Game Days - scheduled sessions where engineers deliberately break production systems to find gaps before attackers do. Security Chaos Engineering applies the same discipline to security controls.

### Testing detection coverage with Atomic Red Team

**Atomic Red Team** is a library of small, contained attack simulations mapped to the MITRE ATT&CK framework. Each "atomic test" simulates one specific attacker technique - running a shell in a container, dumping credentials from memory, making unexpected outbound connections - in a controlled, reversible way.

```bash
## Install Atomic Red Team (PowerShell on Linux via pwsh)
sudo apt-get install -y powershell
pwsh -Command "Install-Module -Name invoke-atomicredteam -Force"

## List all available tests for the T1059.004 technique
## T1059.004 = Unix Shell execution (common post-exploitation step)
pwsh -Command "Invoke-AtomicTest T1059.004 -ShowDetailsBrief"

## Run the test and see if Falco detects it
## First, watch Falco logs in another terminal: sudo journalctl -fu falco
pwsh -Command "Invoke-AtomicTest T1059.004 -TestNumbers 1"
```

> **Note:** T1059.004 is the MITRE ATT&CK technique ID for "Unix Shell." Every Atomic Red Team test is mapped to a technique ID. This makes it easy to cross-reference: if Falco has a rule for T1059.004 and the test does not trigger it, the rule is broken and needs fixing.

If installing PowerShell on Linux is not practical for your environment, the same detection tests can be simulated directly with bash. The goal is identical - trigger the kernel event that Falco monitors, then verify the alert fires.

```bash
## Bash-native simulation -- no PowerShell required
## These commands simulate the most common attacker techniques

## Simulate T1059.004: shell execution inside a running container
## Watch for Falco alert: "Terminal shell in container"
kubectl exec -n production deploy/order-service -- /bin/bash -c "id && whoami"

## Simulate T1046: network service scanning (unexpected outbound connection)
## Watch for Falco alert: "Unexpected outbound connection"
kubectl exec -n production deploy/order-service -- \
  curl -s --max-time 3 http://169.254.169.254/latest/meta-data/ || true
## 169.254.169.254 is the AWS metadata endpoint -- a common attacker target

## Simulate T1070.003: clearing shell history (covering tracks)
## Watch for Falco alert: "Shell history tampering"
kubectl exec -n production deploy/order-service -- \
  /bin/bash -c "history -c && unset HISTFILE"

## Check Falco caught all three within 30 seconds
sleep 5
kubectl logs -n falco daemonset/falco --since=1m | grep -E "shell|outbound|history"
```

> 📌 **Remember:** Run these bash simulations with the on-call engineer watching the Falco dashboard in real time. The point is not just to confirm the alert fires - it is to confirm the engineer sees it, understands it, and knows which runbook to follow. The human response is as important as the technical detection.

A security chaos test follows four steps: define a hypothesis, run the attack simulation, measure the detection, and record the result.

```python
## detection_validator.py
## Runs an attack simulation and checks whether the expected alert fired

import subprocess
import time
import requests

def run_detection_test(test_name, attack_command, alert_keyword, wait_seconds=10):
    """
    Run an attack simulation and verify the expected alert appeared in the SIEM.
    Returns True if the detection fired, False if it was missed.

    Args:
        test_name     : Human-readable name of the test
        attack_command: Shell command that simulates the attack
        alert_keyword : String to search for in alert logs
        wait_seconds  : How long to wait for the alert to appear
    """
    print(f"\n[TEST] {test_name}")
    print(f"  Running: {attack_command}")

    ## Execute the attack simulation
    subprocess.run(attack_command, shell=True, capture_output=True)

    ## Wait for the detection pipeline to process the event
    time.sleep(wait_seconds)

    ## Query your SIEM API for the expected alert
    ## Replace with your actual SIEM endpoint (Elasticsearch, Splunk, etc.)
    response = requests.get(
        "http://elasticsearch.internal:9200/falco-alerts/_search",
        json={"query": {"match": {"rule": alert_keyword}}},
        timeout=10
    )

    hits = response.json()["hits"]["total"]["value"]

    if hits > 0:
        print(f"  PASS -- alert fired ({hits} events)")
        return True
    else:
        print(f"  FAIL -- no alert found for keyword: {alert_keyword}")
        return False


## Run a detection validation suite
tests = [
    {
        "name"     : "Shell spawned inside container",
        "command"  : "kubectl exec deployment/order-service -- /bin/bash -c 'id'",
        "keyword"  : "Terminal shell in container"
    },
    {
        "name"     : "Unexpected outbound connection",
        "command"  : "kubectl exec deployment/order-service -- curl http://10.0.99.1:4444",
        "keyword"  : "Unexpected outbound connection"
    },
]

results = [run_detection_test(**t) for t in tests]
passed  = sum(results)
print(f"\nResults: {passed}/{len(results)} detections validated")

if passed < len(results):
    print("ACTION REQUIRED: Fix broken detection rules before next release")
    exit(1)
```

> 💡 **Tip:** Run detection validation tests on a schedule - weekly at minimum. Falco rules can break silently after a kernel upgrade or a change to the container runtime. You want to discover a broken detection rule in a scheduled test, not during a real incident.

> 🔴 **Common Mistake:** Running chaos tests in production without notifying the on-call team. The point of security chaos engineering is to measure defenses, not to create real incidents. Always run tests in staging first, and when running in production, coordinate with the on-call engineer so they know the alerts they are seeing are simulated.

---

## Implementing eBPF Network Policies with Cilium

### Why standard Kubernetes NetworkPolicy is not enough

The standard Kubernetes `NetworkPolicy` resource operates at Layer 3 and Layer 4 - it can allow or block traffic based on IP address, port number, and protocol. A policy that says "allow port 443 from the frontend namespace" is about as specific as it gets.

The problem is that everything interesting happens at Layer 7 - the HTTP, gRPC, or Kafka protocol level. Your payment service listens on port 8080. A standard NetworkPolicy can allow all traffic to port 8080. But it cannot say: allow GET /api/v1/health but block POST /api/v1/admin. That distinction requires L7 awareness, and standard NetworkPolicy has none.

**Cilium** solves this using **eBPF** - a Linux kernel technology that lets you run custom programs inside the kernel without modifying kernel source code. Cilium loads eBPF programs that inspect every network packet at the kernel level, giving it full visibility into HTTP methods, paths, headers, DNS queries, and gRPC service names.

### Installing Cilium on a Kubernetes cluster

```bash
## Install Cilium CLI
curl -L --remote-name-all https://github.com/cilium/cilium-cli/releases/latest/download/cilium-linux-amd64.tar.gz
sudo tar xzvfC cilium-linux-amd64.tar.gz /usr/local/bin

## Install Cilium on the cluster (replaces kube-proxy and existing CNI)
cilium install --version 1.15.0

## Verify Cilium is running correctly
cilium status --wait

## Enable Hubble (network observability layer)
cilium hubble enable --ui

## View live traffic flows -- observe before you write policies
cilium hubble observe --follow
```

> ⚠️ **Security:** Installing Cilium replaces your existing CNI plugin (Flannel, Calico, etc.) and kube-proxy entirely. Every running pod loses network connectivity during the transition. In production, this requires a scheduled maintenance window, a tested rollback plan, and coordination with all teams running workloads on the cluster. On a new cluster, install Cilium from day one to avoid this migration entirely -- that is the recommended path.

### Writing HTTP-aware CiliumNetworkPolicy

This is where Cilium's power becomes concrete. Instead of allowing port 8080, you allow specific HTTP methods and paths. Everything else is denied.

```yaml
## cilium-payment-policy.yaml
## Allow only legitimate traffic to the payment service
## Deny all other requests at the kernel level before they reach the application
apiVersion: "cilium.io/v2"
kind: CiliumNetworkPolicy
metadata:
  name: payment-service-l7-policy
  namespace: production
spec:
  endpointSelector:
    matchLabels:
      app: payment-service          ## applies to pods with this label

  ingress:
    ## Allow health checks from the load balancer
    - fromEndpoints:
        - matchLabels:
            app: load-balancer
      toPorts:
        - ports:
            - port: "8080"
              protocol: TCP
          rules:
            http:
              - method: "GET"
                path: "/health"     ## only the health endpoint

    ## Allow order service to initiate payments -- specific paths only
    - fromEndpoints:
        - matchLabels:
            app: order-service
      toPorts:
        - ports:
            - port: "8080"
              protocol: TCP
          rules:
            http:
              - method: "POST"
                path: "/api/v1/payments"     ## create payment
              - method: "GET"
                path: "/api/v1/payments/.*"  ## get payment status (regex)

  ## Deny everything not explicitly allowed above
  ## (Cilium default deny when ingress rules are specified)
```

```bash
## Apply the policy
kubectl apply -f cilium-payment-policy.yaml

## Test that allowed traffic works
kubectl exec -n production deploy/order-service -- \
  curl -X POST http://payment-service:8080/api/v1/payments

## Test that denied traffic is blocked
kubectl exec -n production deploy/order-service -- \
  curl -X DELETE http://payment-service:8080/api/v1/payments/123
## This should return: command terminated with exit code 1
```

### Observing traffic flows with Hubble before writing policies

The biggest mistake when writing network policies is writing them blind - guessing which services talk to which endpoints and getting it wrong. **Hubble** is Cilium's observability layer. It records every network flow in your cluster so you can see what is actually happening before you write a single policy.

```bash
## Watch live flows for the payment service namespace
hubble observe \
  --namespace production \
  --label app=payment-service \
  --follow

## Show flows that were dropped (policy violations)
hubble observe \
  --namespace production \
  --verdict DROPPED

## Get a summary of which services are talking to payment-service
hubble observe \
  --namespace production \
  --label app=payment-service \
  --output json | jq '.source.labels'
```

> 💡 **Tip:** Run Hubble in observe mode for at least one full business cycle (one weekday with peak traffic) before writing policies. You will discover service-to-service calls that are not documented anywhere - internal health checks, log shippers, monitoring agents. Missing any of these in your policy will cause an outage when you enforce it.

---

## Responding to Zero-Day Vulnerabilities

### The difference between a zero-day and a known CVE

A **zero-day** is a vulnerability that has no patch available yet - the vendor either does not know about it or has not released a fix. A **known CVE** is a vulnerability that has been publicly disclosed and usually has a patch available. The response playbook is completely different.

For a known CVE: check if you are affected, apply the patch, done. For a zero-day: there is no patch. You need to contain the blast radius using controls that exist right now, communicate to stakeholders, and prepare to move very fast when a patch is released.

### The first 24 hours of a zero-day response

When log4shell dropped in December 2021, most teams had no idea how many services used log4j or which versions. The teams that responded quickly had three things the slow teams did not: an SBOM for every service, a clear communication channel for security incidents, and a practiced response process.

The first 24 hours follow this sequence:

    Hour 0-2: ASSESS
    Read the advisory -- understand the attack vector and severity
    Query SBOMs to find all affected services
              |
              v
    Hour 2-6: CONTAIN
    Apply virtual patches (WAF rules, network blocks)
    Disable affected features if possible
    Increase monitoring and alerting sensitivity
              |
              v
    Hour 6-12: COMMUNICATE
    Notify stakeholders -- internal and external as required
    Set up war room with all affected team leads
    Establish patch ETA with vendors
              |
              v
    Hour 12-24: PREPARE TO PATCH
    Test patch in staging
    Prepare deployment runbook
    Stage rollback plan

### Using your SBOM to assess blast radius in minutes

```bash
## When a zero-day drops for a library, query all your SBOMs immediately
## Example: finding all services using a vulnerable version of a library

## Store SBOMs in a central directory (or an artifact registry)
ls /sbom-store/
## payment-service-sbom.json  order-service-sbom.json  user-service-sbom.json

## Search all SBOMs for the affected package
## This finds every service using log4j version 2.x (the vulnerable range)
grep -l '"name": "log4j"' /sbom-store/*.json | while read sbom; do
  echo "=== $sbom ==="
  jq '.components[] | select(.name == "log4j") | {name, version}' "$sbom"
done
```

> **Note:** `jq` is a command-line JSON processor. `.components[]` iterates over every component in the SBOM, `select(.name == "log4j")` filters to only log4j entries, and `{name, version}` extracts just the name and version fields. This gives you a complete impact list across all your services in seconds.

### Virtual patching while waiting for vendor fixes

**Virtual patching** means adding a control layer in front of the vulnerable service that blocks the attack vector without changing the application code. For web vulnerabilities this is a WAF rule. For network-based attacks this is a firewall rule or network policy.

```bash
## Example: WAF rule to block log4shell JNDI injection attempts
## Add this to AWS WAF while waiting for the log4j patch

aws wafv2 update-web-acl \
  --name "prod-waf" \
  --scope REGIONAL \
  --region ap-south-1 \
  --rules file://log4shell-block-rule.json

## log4shell-block-rule.json blocks requests containing JNDI lookup strings
cat log4shell-block-rule.json
```

```json
[
  {
    "Name": "BlockLog4Shell",
    "Priority": 1,
    "Action": { "Block": {} },
    "Statement": {
      "ByteMatchStatement": {
        "SearchString": "${jndi:",
        "FieldToMatch": { "AllQueryArguments": {} },
        "TextTransformations": [
          { "Priority": 0, "Type": "URL_DECODE" },
          { "Priority": 1, "Type": "LOWERCASE" }
        ],
        "PositionalConstraint": "CONTAINS"
      }
    },
    "VisibilityConfig": {
      "SampledRequestsEnabled": true,
      "CloudWatchMetricsEnabled": true,
      "MetricName": "BlockLog4Shell"
    }
  }
]
```

> ⚠️ **Security:** Virtual patches are temporary controls, not permanent fixes. Track every virtual patch as a ticket with a defined expiry date tied to vendor patch release. Teams that deploy virtual patches and forget about them end up running them for years after the actual patch was available.

---

## Automating Compliance with CIS Benchmarks

### What CIS Benchmarks are and why they matter for audits

The **Center for Internet Security (CIS)** publishes detailed configuration guides for every major platform - Linux, Docker, Kubernetes, AWS, and more. Each benchmark lists specific settings, their recommended values, and the rationale for each. Think of it as a checklist written by the world's security community for each platform, updated as new attack techniques emerge.

CIS Benchmarks matter for two reasons. First, they represent genuine security value - following them closes real vulnerabilities. Second, they are what auditors use when evaluating your security posture. When a SOC 2 auditor asks "how do you harden your Kubernetes nodes?", the answer "we follow the CIS Kubernetes Benchmark and verify it with kube-bench" is one they understand and trust.

**DISA STIG** (Defense Information Systems Agency Security Technical Implementation Guide) is the US government's equivalent - stricter than CIS, required for government contracts, and follows the same configuration-checking approach.

### Running kube-bench for Kubernetes CIS compliance

**kube-bench** is an open-source tool that automatically checks your Kubernetes cluster against the CIS Kubernetes Benchmark. It runs checks for the API server, scheduler, controller manager, etcd, and worker nodes.

```bash
## Run kube-bench as a Kubernetes Job (runs on the node itself for full access)
kubectl apply -f https://raw.githubusercontent.com/aquasecurity/kube-bench/main/job.yaml

## Wait for the job to complete
kubectl wait --for=condition=complete job/kube-bench --timeout=120s

## View the results
kubectl logs job/kube-bench

## Save results to a file for audit evidence
kubectl logs job/kube-bench > kube-bench-report-$(date +%Y%m%d).txt
```

The output looks like this:

```text
[INFO] 1 Master Node Security Configuration
[INFO] 1.1 API Server
[PASS] 1.1.1 Ensure that the --anonymous-auth argument is set to false
[FAIL] 1.1.2 Ensure that the --token-auth-file parameter is not set
[WARN] 1.1.3 Ensure that the --DenyServiceExternalIPs is not set
...
[INFO] == Summary ==
34 checks PASS
9 checks FAIL
5 checks WARN
```

> **Note:** Every FAIL in kube-bench output has a remediation guide. Run `kubectl logs job/kube-bench | grep -A3 "\[FAIL\]"` to see the remediation for each failure. Most FAIL items can be fixed by adding a flag to the API server manifest in `/etc/kubernetes/manifests/kube-apiserver.yaml`.

### Running OpenSCAP for Linux node hardening

**OpenSCAP** checks Linux nodes against the CIS Benchmark or DISA STIG. It runs on the node itself and produces a detailed HTML report showing every check and its result.

```bash
## Install OpenSCAP on Ubuntu
sudo apt-get install -y openscap-scanner ssg-base ssg-debderived

## Download the Ubuntu SCAP content
wget https://security-metadata.canonical.com/oval/com.ubuntu.$(lsb_release -cs).usn.oval.xml.bz2
bzip2 -d com.ubuntu.$(lsb_release -cs).usn.oval.xml.bz2

## Run a CIS Level 1 scan against the local system
## --profile selects CIS Level 1 (the recommended starting point)
sudo oscap xccdf eval \
  --profile xccdf_org.ssgproject.content_profile_cis_level1_server \
  --results openscap-results.xml \
  --report openscap-report.html \
  /usr/share/xml/scap/ssg/content/ssg-ubuntu2204-xccdf.xml

## Open the HTML report in a browser
## It shows pass/fail for every CIS control with remediation guidance
```

> 💡 **Tip:** Integrate kube-bench and OpenSCAP into your CI pipeline for image builds. A base image that fails CIS checks should not be promoted to production. Run the scan as the last step of your image build and fail the build on any FAIL result with a severity of HIGH or CRITICAL.

### Integrating benchmark checks into CI

```yaml
## .github/workflows/image-security.yml
## Run CIS benchmark check as part of every image build

name: Image Security Gate

on:
  push:
    branches: [main]

jobs:
  cis-benchmark:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Build image
        run: docker build -t razorpay/payment-service:${{ github.sha }} .

      - name: Run Trivy CIS benchmark check
        run: |
          docker run --rm \
            -v /var/run/docker.sock:/var/run/docker.sock \
            aquasec/trivy:latest image \
            --compliance docker-cis \        ## check against Docker CIS Benchmark
            --exit-code 1 \                  ## fail build if violations found
            razorpay/payment-service:${{ github.sha }}

      - name: Generate SBOM and scan for CVEs
        run: |
          syft razorpay/payment-service:${{ github.sha }} -o cyclonedx-json > sbom.json
          grype sbom:sbom.json --fail-on critical

      - name: Sign image if all checks pass
        run: |
          cosign sign --yes razorpay/payment-service:${{ github.sha }}
```

> 📌 **Remember:** CIS benchmarks have two levels. Level 1 is the recommended baseline for all systems - it significantly improves security with minimal operational impact. Level 2 is for high-security environments - it provides stronger protection but may break some applications. Start with Level 1 and move to Level 2 for your most sensitive services.

---

## Hands-On Lab: Supply Chain to Benchmark in One Pipeline

### What you are building

A complete security gate for a containerised service covering the full supply chain: SBOM generation, vulnerability scanning, image signing, and CIS benchmark verification - all as a single pipeline that blocks deployment if any check fails.

    Code commit
         |
         v
    Build Docker image
         |
         v
    [GATE 1] Gitleaks -- no secrets in code
         |
         v
    [GATE 2] Grype -- no CRITICAL CVEs in SBOM
         |
         v
    [GATE 3] Trivy -- no CIS benchmark violations
         |
         v
    [GATE 4] Cosign -- sign the artifact
         |
         v
    Push to registry (only if all gates pass)

### Step 1 - Install all tools

```bash
## Install Cosign
curl -O https://github.com/sigstore/cosign/releases/latest/download/cosign-linux-amd64
chmod +x cosign-linux-amd64 && sudo mv cosign-linux-amd64 /usr/local/bin/cosign

## Install Syft
curl -sSfL https://raw.githubusercontent.com/anchore/syft/main/install.sh | sh -s -- -b /usr/local/bin

## Install Grype
curl -sSfL https://raw.githubusercontent.com/anchore/grype/main/install.sh | sh -s -- -b /usr/local/bin

## Install Gitleaks
wget https://github.com/gitleaks/gitleaks/releases/latest/download/gitleaks_linux_x64.tar.gz
tar -xzf gitleaks_linux_x64.tar.gz && sudo mv gitleaks /usr/local/bin/

## Install Trivy
wget https://github.com/aquasecurity/trivy/releases/latest/download/trivy_Linux-64bit.tar.gz
tar -xzf trivy_Linux-64bit.tar.gz && sudo mv trivy /usr/local/bin/

## Verify all tools installed
cosign version && syft version && grype version && gitleaks version && trivy version
```

### Step 2 - Create a sample Dockerfile to scan

```bash
## Create a simple Python API service
mkdir supply-chain-lab && cd supply-chain-lab

cat > Dockerfile << 'EOF'
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
RUN useradd -m appuser && chown -R appuser /app
USER appuser
EXPOSE 8080
CMD ["python", "app.py"]
EOF

cat > requirements.txt << 'EOF'
flask==3.0.0
requests==2.31.0
EOF

cat > app.py << 'EOF'
from flask import Flask
app = Flask(__name__)

@app.route('/health')
def health():
    return {"status": "ok"}

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8080)
EOF

## Build the image
docker build -t supply-chain-lab:v1.0.0 .
```

### Step 3 - Run Gate 1: secrets scan

```bash
## Scan the repository for secrets
gitleaks detect --source . --verbose

## Expected output if no secrets found:
## INF leaks found: 0
```

### Step 4 - Run Gate 2: SBOM generation and CVE scan

```bash
## Generate SBOM from the built image
syft supply-chain-lab:v1.0.0 -o cyclonedx-json > sbom.json

## Count components found
jq '.components | length' sbom.json

## Scan SBOM for vulnerabilities
grype sbom:sbom.json -o table

## Fail on CRITICAL vulnerabilities
grype sbom:sbom.json --fail-on critical
echo "Gate 2 passed: no CRITICAL CVEs"
```

### Step 5 - Run Gate 3: CIS benchmark check

```bash
## Check the image against Docker CIS Benchmark
trivy image \
  --compliance docker-cis \
  --format table \
  supply-chain-lab:v1.0.0

## Check for HIGH and CRITICAL misconfigurations
trivy image \
  --severity HIGH,CRITICAL \
  --exit-code 1 \
  supply-chain-lab:v1.0.0

echo "Gate 3 passed: CIS benchmark verified"
```

### Step 6 - Run Gate 4: sign the image

```bash
## Sign the image with keyless signing (requires OIDC context in CI)
## For local testing, use a key pair instead
cosign generate-key-pair

## Sign with the local key
cosign sign --key cosign.key supply-chain-lab:v1.0.0

## Verify the signature
cosign verify --key cosign.pub supply-chain-lab:v1.0.0

echo "Gate 4 passed: image signed"
echo "All security gates passed -- image ready for deployment"
```

### Expected final output

```text
Gate 1 passed: no secrets detected
Gate 2 passed: no CRITICAL CVEs
Gate 3 passed: CIS benchmark verified
Gate 4 passed: image signed
All security gates passed -- image ready for deployment
```

---

## Quick Reference and Common Mistakes

### Tool reference

| Tool | Purpose | Key command |
|:-----|:--------|:------------|
| `cosign sign` | Sign container image | `cosign sign --yes image:tag` |
| `cosign verify` | Verify image signature | `cosign verify --certificate-identity=... image:tag` |
| `syft` | Generate SBOM | `syft image:tag -o cyclonedx-json > sbom.json` |
| `grype` | Scan SBOM for CVEs | `grype sbom:sbom.json --fail-on critical` |
| `gitleaks` | Scan for secrets | `gitleaks detect --source .` |
| `trufflehog` | Scan git history | `trufflehog git file://. --only-verified` |
| `afl-fuzz` | Fuzz binary targets | `afl-fuzz -i corpus -o findings -- ./target @@` |
| `kube-bench` | CIS Kubernetes check | `kubectl apply -f job.yaml && kubectl logs job/kube-bench` |
| `oscap` | CIS Linux check | `oscap xccdf eval --profile cis_level1_server ...` |
| `cilium` | Install and status | `cilium install && cilium status` |
| `hubble observe` | Watch network flows | `hubble observe --namespace prod --follow` |

### Common mistakes and how to fix them

**Scanning the Dockerfile instead of the built image for SBOMs.** Syft can generate SBOMs from a Dockerfile, a directory, or a built image. The Dockerfile shows what you intended to install. The built image shows what actually got installed, including every transitive dependency pulled in by pip or apt. Always run `syft image:tag` against the final built image, not the source files. The difference matters most for Python packages where a single `pip install flask` can pull in 12 transitive dependencies.

**Treating git history cleanup as secret revocation.** When `git filter-repo` rewrites history to remove a committed secret, the secret is gone from the repository. It is not revoked. If the repository was ever public, if it was ever cloned, or if it was indexed by GitHub's search before the cleanup, the secret is already in other hands. Always revoke the secret at the service provider first, then clean history, then investigate whether the secret was used.

**Writing Cilium network policies without observing traffic first.** The most common outcome of writing policies without Hubble observation is blocking legitimate internal traffic - monitoring agents, log shippers, health check probes - that is not documented anywhere. This causes production incidents. Spend at least one business day running `hubble observe` before writing your first enforcement policy. The extra day is much cheaper than an outage.

**Running Atomic Red Team tests without notifying the on-call team.** A shell execution in a production container looks identical whether it is a penetration test or a real breach. If you run Atomic Red Team tests without warning the on-call engineer, they will respond to your simulated alerts as real incidents. This wastes incident response time and, more dangerously, can cause alert fatigue that makes the team ignore future alerts. Always coordinate before running chaos tests.

**Treating virtual patches as permanent fixes.** A WAF rule blocking a zero-day attack vector is a stopgap while you wait for the vendor patch. Teams that apply virtual patches and close the ticket without scheduling the real patch end up running emergency WAF rules from three years ago while fully patched versions of the library have been available for two years. Every virtual patch needs a ticket with a due date tied to patch availability and an owner who will close it.

**Not setting `--fail-on` in Grype CI scans.** Running Grype without `--fail-on critical` generates a report but does not fail the build. The report gets ignored within two weeks because nobody has time to read it. The security value is zero. Always set `--fail-on critical` as a hard gate in CI, and `--fail-on high` for your most sensitive services. The friction forces teams to fix or formally accept CVEs rather than accumulating them silently.

**Skipping kube-bench on worker nodes.** kube-bench has separate check profiles for control plane nodes and worker nodes. Most teams run it against the control plane and consider the job done. Worker nodes have their own CIS benchmark section covering kubelet configuration, file permissions, and system-level hardening. A well-hardened control plane sitting on misconfigured worker nodes is still vulnerable. Always run kube-bench with the `--targets node` flag on worker nodes separately.

