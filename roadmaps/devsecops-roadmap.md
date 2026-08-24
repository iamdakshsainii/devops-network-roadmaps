roadmap: DevSecOps Mastery Path
description: From zero to production-grade DevSecOps engineer — master every security tool, pipeline control, and cloud hardening skill the industry demands in 2026.
color: #f97316

# How to Use This Roadmap
group: Start Here
status: Live
This roadmap is fully self-contained — no prior DevOps or security knowledge required. Choose your entry point below and work forward from there.

## 🌱 Complete Beginner
Start at DevSecOps Foundations and work every step in order. Budget 12 to 18 months of consistent hands-on practice. Every step builds directly on the one before it — skipping foundations will hurt you at Intermediate level.

## 🚀 I Know DevOps
Skip the Beginner steps if you already run production pipelines. Start at Shift Left Security and work forward. Pay close attention to Container Security, Kubernetes Security, and IaC hardening. Budget 4 to 6 months.

## 🛡️ I Know Security
You understand threats and CVEs but lack engineering depth. Start at CI/CD and Secure Pipelines. Focus heavily on Container Security, Kubernetes, and Cloud hardening. Budget 5 to 7 months.

## 💼 Working Engineer Filling Gaps
Jump directly to the domain you are missing. Use the Capstone to consolidate everything into a single portfolio project. Budget 2 to 3 months of targeted learning.

# DevSecOps Foundations
group: Beginner
status: Live
Learn how attackers think, how to model threats before writing code, and why security must be built in from day one — not bolted on after deployment.

## What is DevSecOps
* DevSecOps vs DevOps — what actually changes and what stays the same
* Shift Left vs Shield Right — where security must live in 2026
* The SDLC security model — design, code, build, test, deploy, monitor
* CIA Triad — Confidentiality, Integrity, Availability in production context
* Why checkbox DevSecOps fails and what security-as-code actually means

## Threat Modeling and Secure Architecture
* OWASP Top 10 — the most exploited vulnerabilities in real applications
* STRIDE threat modeling — Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege
* Attack surface mapping — identifying what an attacker can actually reach
* Zero Trust principles — never trust, always verify, assume breach
* OWASP Threat Dragon — hands-on threat modeling for real architectures
* Trust boundaries — mapping where systems change hands and why each boundary is an attack surface
* Security Decision Records — documenting every architectural security choice with explicit rationale

## Authentication Authorization and Cryptography Basics
* Authentication vs Authorization — the difference that causes most security bugs
* OAuth2, OIDC, and JWT — how modern identity works in microservices
* Encryption at rest and in transit — TLS, symmetric, asymmetric explained simply
* Common auth vulnerabilities — broken access control, session fixation, token leakage
* Identity is the new perimeter — most breaches start with a compromised credential

## 💻 Lab: Threat Model a Real Architecture
* Perform a STRIDE threat model on a 3-tier web application using OWASP Threat Dragon
* Document every threat with a severity rating and proposed mitigation
* Map the attack surface — identify every external entry point, internal service boundary, and data store
* Write a Security Decision Record for one architectural choice with explicit tradeoffs documented
* Set up OWASP WebGoat locally and exploit the first three broken access control vulnerabilities

# Engineering Foundations
group: Beginner
status: Live
Build the technical foundation every DevSecOps skill depends on — Linux, networking, scripting, and securing Git repositories before any code reaches a pipeline.

## Linux and OS Security
* File system, permissions, ownership, chmod, and chown in production contexts
* Process management with ps, kill, systemctl, and journalctl
* SSH hardening — key-based auth, disabling root login, and port configuration
* Log management — syslog, journald, logrotate, and parsing logs with grep and awk
* CIS Benchmark hardening — the industry standard for secure Linux configuration

## Networking for Security Engineers
* TCP/IP, UDP, DNS, TLS, HTTP/S, and how packets actually travel
* Firewalls, security groups, NACLs, and how traffic is blocked and allowed
* VPCs, subnets, and private vs public network segmentation in AWS
* Network monitoring — VPC Flow Logs, packet capture with tcpdump, and traffic baselines
* Common network attack patterns — MITM, DNS poisoning, and port scanning signatures

## Bash and Python for Security Automation
* Bash scripting for log parsing, file scanning, and system inspection tasks
* Python for building custom security scanners, API integrations, and automation
* Writing scripts that interface with security APIs — Snyk, SonarQube, Vault, and cloud APIs
* Text processing with awk, sed, grep, and Python regex for log analysis
* Scheduling automation with cron and building reliable retry and error handling

## Git and Version Control Security
* Branch protection rules — requiring reviews, blocking direct pushes to main
* CODEOWNERS — enforcing who must review changes to sensitive files
* RBAC in GitHub and GitLab — controlling who can read, write, and admin repositories
* Pre-commit hooks — intercepting secrets before they are committed
* Gitleaks and TruffleHog — scanning repositories and commit history for leaked credentials
* Dependabot — automated dependency update PRs with security advisories

## 💻 Lab: Harden a Linux Server and Secure a Git Repo
* Harden a fresh Ubuntu server against the CIS Benchmark Level 1 checklist and verify with a Lynis audit scan
* Write a Bash script that scans /var/log for ERROR entries, counts per file, and posts a Slack notification
* Enable VPC Flow Logs on a test AWS VPC and identify any unexpected outbound connections
* Set up Gitleaks as a pre-commit hook — commit a fake AWS access key and verify the hook blocks it
* Configure Dependabot on a Python project with a known CVE — verify it raises a fix PR automatically

# CI/CD and Secure Pipeline Design
group: Beginner
status: Live
The pipeline is where every security check runs. Learn to build CI/CD pipelines and then harden them so no credential, secret, or unsigned artifact ever reaches production.

## Jenkins GitHub Actions and GitLab CI/CD
* Jenkins setup, plugins, webhooks, shared libraries, and multi-branch pipelines
* GitHub Actions workflows — triggers, jobs, matrix builds, and reusable workflows
* GitLab CI/CD — pipelines, runners, environments, and GitOps integration
* Build stages — code checkout, dependency installation, test, build, and deploy
* Pipeline as code — versioning and reviewing pipeline definitions like application code

## Secure Pipeline Design and Hardening
* Secrets injection — never hardcoding credentials, always pulling from Vault or secrets manager
* OIDC federation — eliminating static credentials from CI runners with short-lived tokens
* Least privilege runners — scoping pipeline permissions to only what each stage needs
* Audit logging — capturing every pipeline execution with who triggered it and what ran
* Supply chain security — pinning action versions, verifying checksums, signing artifacts

## Build Tools and Artifact Management
* Maven and npm as build tools — dependency resolution, packaging, and publishing
* Nexus as a private artifact repository and Docker registry
* Artifact promotion gates — only promoting artifacts that pass all security scans
* SBOM generation — embedding Software Bill of Materials in every release artifact
* Artifact signing with Cosign — proving artifacts have not been tampered with post-build

## 💻 Lab: Build a Hardened CI/CD Pipeline
* Build a full Jenkins pipeline — checkout, test, build Docker image, scan with Trivy, push to Nexus only if the scan passes
* Configure OIDC federation between GitHub Actions and AWS — deploy infrastructure without any static credentials
* Pull secrets from HashiCorp Vault at runtime using the Vault GitHub Actions plugin — verify no secrets appear in logs
* Set up Nexus as a private Docker registry and restrict pulls to authenticated internal services only

# Shift Left Security
group: Intermediate
status: Live
Stop vulnerabilities at the source — scan your own code for bugs, check every library for known CVEs, detect leaked secrets before they commit, and manage credentials so they never sit exposed.

## SAST with SonarQube
* SonarQube architecture — server, scanners, quality profiles, and quality gates
* Configuring quality gates that fail builds on high severity security hotspots
* Understanding rule sets — SQL injection, XSS, insecure deserialization, and hardcoded secrets
* SonarLint in VS Code — catching issues locally before they reach the pipeline
* Branch analysis and pull request decoration — showing developers exactly what they broke

## SCA with Snyk and OWASP Dependency Check
* Software Composition Analysis — scanning third-party libraries for known CVEs
* Snyk — vulnerability detection, fix PRs, and license compliance in one tool
* OWASP Dependency Check — open-source CVE scanning for Maven, npm, and Python projects
* CVSS scoring — understanding severity ratings to prioritise what to fix first
* Dependency governance — blocking new dependencies with CRITICAL vulnerabilities from merging

## Secrets Management with HashiCorp Vault
* Vault architecture — secrets engines, auth methods, policies, and audit devices
* Dynamic secrets — generating unique database credentials per application instance with automatic expiry
* Vault Kubernetes auth — pods authenticating to Vault with their service account tokens
* Secret rotation — automatic rotation of API keys, certificates, and database passwords
* Why static secrets in environment variables are an incident waiting to happen

## 💻 Lab: Shift Left Security Pipeline
* Deploy SonarQube locally, scan a deliberately vulnerable Python app, configure a quality gate that blocks on CRITICAL findings
* Run Snyk against a Node.js project with known vulnerable dependencies — generate a fix PR and document each fix
* Configure HashiCorp Vault with the database secrets engine for PostgreSQL — generate a dynamic credential and verify it expires after TTL
* Integrate Vault into a Kubernetes deployment using the Vault Agent sidecar — mount dynamic credentials as a file with no static secrets in the manifest

# Dynamic Testing and Supply Chain Security
group: Intermediate
status: Live
Attack your own running application before attackers do, generate a full inventory of everything inside your software, and cryptographically prove your artifacts have not been tampered with.

## DAST with OWASP ZAP
* DAST vs SAST — why dynamic testing catches what static analysis misses
* OWASP ZAP baseline scan — fast automated scan safe to run in CI/CD pipelines
* ZAP full scan — comprehensive crawl and attack mode for staging environments
* API scanning with ZAP — testing REST and GraphQL endpoints for injection and auth flaws
* Triage workflow — severity rating findings and distinguishing true positives from false positives

## SBOM Generation and Vulnerability Scanning
* What a Software Bill of Materials is and why the industry now requires one
* Syft — generating SBOMs in SPDX and CycloneDX formats from container images and filesystems
* Grype — scanning SBOMs and container images for CVEs from multiple vulnerability databases
* SBOM attestation — embedding SBOM evidence into container image manifests
* Continuous SBOM scanning — detecting new CVEs in existing artifacts without rebuilding

## Supply Chain Security and Artifact Signing
* Supply chain attacks — what SolarWinds and XZ Utils taught the industry about trust
* Sigstore and Cosign — signing container images and verifying signatures at deploy time
* Keyless signing with Cosign — OIDC-based signing without managing long-lived keys
* Verifying signatures in Kubernetes using Kyverno or OPA admission policies
* SLSA framework — software supply chain levels and what each level requires

## 💻 Lab: DAST and Supply Chain Gates
* Run OWASP ZAP baseline scan against OWASP Juice Shop inside a GitHub Actions pipeline — fail the build if any HIGH findings are present
* Generate an SBOM for a Docker image using Syft, scan it with Grype, identify top CRITICAL vulnerabilities and fix versions
* Sign a Docker image with Cosign using keyless OIDC signing in GitHub Actions — verify the signature and write a Kyverno policy blocking unsigned images
* Set up a complete artifact promotion gate — Trivy scan must pass, SBOM must be attached, Cosign signature must verify — all three before pushing to production registry

# Container and Kubernetes Security
group: Intermediate
status: Live
Harden the containers your code runs in and the Kubernetes clusters that orchestrate them — covering image scanning, access controls, network isolation, policy enforcement, and real-time threat detection.

## Docker Security
* Docker architecture — daemon, client, images, containers, and the attack surface of each
* Dockerfile best practices — non-root users, minimal base images, no secrets in layers
* Multi-stage builds and distroless images — separating build from runtime to shrink attack surface
* Trivy — scanning images, filesystems, and Kubernetes manifests for CVEs and misconfigurations
* Hadolint — linting Dockerfiles against best practices and security rules
* Read-only root filesystems and seccomp profiles — restricting runtime capabilities

## Kubernetes Security
* Kubernetes RBAC — Roles, ClusterRoles, RoleBindings, and service account least privilege
* Network Policies — default deny all, then explicitly allow what is needed
* Pod Security Standards — restricted, baseline, and privileged modes enforced at namespace level
* External Secrets Operator — syncing secrets from AWS Secrets Manager and Vault into Kubernetes
* Kyverno policies — enforcing security rules at admission time without writing Go code
* OPA Gatekeeper — Rego-based policy enforcement for complex multi-condition rules

## Runtime Security with Falco
* Falco architecture — eBPF-based system call monitoring in Kubernetes workloads
* Writing Falco rules — detecting shell spawns, privilege escalations, and unexpected network calls
* Alert routing — sending Falco findings to Slack, PagerDuty, and SIEM systems
* Distinguishing real attacks from false positives — tuning rules for your workload patterns
* Kubernetes audit logs — recording every API server call for incident investigation

## 💻 Lab: Secure Containers and Cluster
* Take a deliberately insecure Dockerfile, fix every Hadolint warning, rebuild as distroless, verify it runs as non-root with read-only filesystem
* Deploy a Kubernetes cluster with default-deny Network Policies and RBAC bindings — verify namespace isolation and create targeted allow rules
* Write a Kyverno policy blocking pods running as root, requiring resource limits and required labels — test against compliant and non-compliant specs
* Install Falco, exec into a running pod, observe Falco detect the shell spawn in real time — tune the rule to reduce false positives

# Cloud and Infrastructure Security
group: Intermediate
status: Live
A single misconfigured S3 bucket or overpermissive IAM role can expose an entire organisation. Learn to scan infrastructure code before it deploys and harden cloud environments across AWS, Azure, and GCP.

## IaC Security with Checkov and tfsec
* Terraform state security — remote state encryption, access controls, and state locking
* Avoiding hardcoded credentials — using IAM roles, instance profiles, and Vault integration
* Checkov — policy-as-code scanning for Terraform, CloudFormation, Kubernetes, and Dockerfiles
* tfsec — Terraform-specific static analysis with built-in AWS, Azure, and GCP security rules
* Integrating IaC scanners into CI/CD — blocking misconfigurations before terraform apply

## AWS Security
* IAM least privilege — scoping roles to the exact actions and resources each service needs
* AWS Organizations and Service Control Policies — account-level guardrails that override IAM
* VPC security — security groups, NACLs, private subnets, VPC endpoints, and flow logs
* CloudTrail, Config, and Security Hub — audit logging, compliance tracking, and finding aggregation
* GuardDuty — AI-powered threat detection for EC2, S3, and Kubernetes workloads
* Secrets Manager and Parameter Store — managing and rotating secrets in AWS-native workflows

## Azure GCP and CSPM
* Azure RBAC, Managed Identities, Defender for Cloud, and Key Vault
* GCP IAM, Workload Identity, and Security Command Center
* CSPM concepts — continuously detecting misconfigurations across your entire cloud estate
* Prowler — open-source CSPM tool with CIS benchmark checks for AWS, Azure, and GCP
* Automated remediation — fixing misconfigurations automatically versus alerting for human review

## 💻 Lab: Harden Cloud and IaC
* Write intentionally misconfigured Terraform, run Checkov against it, fix every finding, verify zero violations before apply
* Integrate tfsec into a GitHub Actions workflow — fail on HIGH severity findings and post results as a PR comment
* Use AWS IAM Access Analyzer to find overpermissive policies — replace AdministratorAccess with a scoped policy
* Run Prowler against an AWS account, generate a CIS Benchmark compliance report, remediate five failing checks with Terraform

# Identity and Access Security
group: Advanced
status: Live
Most breaches start with a stolen credential or an overpermissive role. Learn how attackers exploit identity systems and how to design authentication, workload identity, and access controls that stop them.

## OAuth2 OIDC and JWT Security
* OAuth2 flows — authorization code, client credentials, and device flow with attack vectors for each
* OIDC — how OpenID Connect extends OAuth2 for identity and where it fails without proper validation
* JWT security — algorithm confusion attacks, signature bypass, and why none means none
* Common auth vulnerabilities — broken access control, open redirect, token leakage, and CSRF
* Implementing secure authentication — PKCE, token binding, short-lived tokens, and rotation

## Workload Identity and IAM Privilege Escalation
* SPIFFE and SPIRE — issuing cryptographic identities to workloads without static secrets
* IRSA on EKS — pod-level IAM roles using service account token projection
* IAM privilege escalation paths — how attackers chain iam:PassRole, sts:AssumeRole to reach admin
* AWS IAM Access Analyzer — finding overpermissive policies and unused permissions
* Federation architectures — cross-account and cross-cloud identity federation patterns

## Privileged Access Management
* PAM concepts — why standing privilege is a critical risk in production environments
* Just-in-time access — requesting elevated privileges only when needed with automatic expiry
* Break-glass procedures — emergency access with full audit trail and post-use review
* Identity threat detection — detecting credential stuffing, impossible travel, and lateral movement
* HashiCorp Boundary — just-in-time infrastructure access with session recording

## 💻 Lab: Break and Fix Identity Security
* Build a JWT authentication flow, attack it with algorithm confusion, forge a token, then fix it with proper validation
* Map the IAM privilege escalation path from a low-privilege developer role to AdministratorAccess — document each hop
* Set up IRSA on an EKS cluster — verify the annotated pod can access S3 and a pod without annotation cannot
* Configure HashiCorp Boundary for just-in-time database access — request access, complete a task, verify revocation after TTL

# Runtime Security and Detection Engineering
group: Advanced
status: Live
Know when you are being attacked and manage the backlog of vulnerabilities your scanners produce. Build detection rules that actually fire, track findings through to remediation, and validate your coverage with real attack simulations.

## Security Observability with ELK and Grafana
* Shipping security-relevant logs — audit logs, Falco alerts, and WAF events into ELK
* Building Kibana dashboards for failed authentication, privilege escalation, and network anomalies
* Grafana security panels — visualizing CVE counts, alert trends, and MTTR over time
* SIEM concepts — correlation rules, baseline deviation detection, and alert enrichment
* Security metrics that matter — vulnerability density, mean time to remediate, breach detection time

## Vulnerability Management with DefectDojo
* DefectDojo architecture — products, engagements, findings, and the remediation lifecycle
* Importing findings from Trivy, SonarQube, ZAP, Snyk, and Checkov into one platform
* Deduplication and false positive management — reducing noise without losing signal
* SLA tracking — measuring and enforcing time-to-remediate by severity level
* Reporting and audit evidence — generating reports compliance frameworks actually require

## Detection Engineering
* Detection as code — treating detection rules like software with version control, testing, and CI/CD
* Sigma rules — vendor-neutral detection format that deploys to any SIEM
* Alert quality metrics — precision, recall, mean time to detect, and false positive rate
* Atomic Red Team — open-source attack simulations mapped to MITRE ATT&CK for detection validation
* Purple teaming — attacker and defender working together to validate detection coverage gaps
* Building a detection testing pipeline — automated validation that detections still work after rule changes

## 💻 Lab: Runtime Detection and Vulnerability Pipeline
* Deploy DefectDojo, import scan results from Trivy, SonarQube, and OWASP ZAP, build a unified dashboard showing findings by severity
* Build a Grafana dashboard showing Falco alert rate, top triggered rules, and alert volume heatmap by hour
* Write a Sigma rule for detecting privilege escalation via sudo abuse, convert to Elasticsearch EQL, test against a sample log dataset
* Run three Atomic Red Team techniques against a test system, write a Sigma rule for each, measure detection latency from attack to alert

# Compliance Governance and Incident Response
group: Advanced
status: Live
Understand what SOC 2, ISO 27001, and PCI-DSS actually require from your pipelines and infrastructure, then learn how to respond when an incident happens — from detection through to post-mortem.

## Compliance Frameworks and Control Mapping
* SOC 2 Type II — the five trust service criteria and what evidence auditors actually check
* ISO 27001 Annex A controls — which ones directly map to DevSecOps pipeline work
* PCI-DSS requirements — what they mean for container and cloud workloads
* GDPR technical requirements — data protection by design, breach notification, privacy controls
* Mapping one control implementation to multiple frameworks simultaneously

## Compliance as Code and Evidence Collection
* Controls mapping — translating framework requirements into concrete technical implementations
* Compliance as code with OPA and Checkov — continuously validating that controls are in place
* Cloud Custodian — policy-based governance and automated remediation for cloud compliance
* Audit trail design — building immutable, tamper-evident log pipelines from day one
* Evidence artifacts — scan reports, access logs, policy enforcement records as audit proof

## Incident Response Lifecycle
* IR phases — preparation, detection, containment, eradication, recovery, and lessons learned
* Incident classification — severity levels, escalation paths, and response time SLAs
* Containment playbooks — isolating compromised workloads without causing additional outages
* Digital forensics basics — preserving evidence, memory dumps, and artifact analysis
* Blameless post-mortems — timeline review, contributing factors, and action items to closure

## 💻 Lab: Compliance and Incident Response
* Map CI/CD pipeline security controls to SOC 2 trust service criteria — identify evidence for each control and document gaps
* Write a Cloud Custodian policy detecting unencrypted S3 buckets — tag them automatically for remediation
* Simulate a production incident with a compromised JWT — run the full IR lifecycle and write the post-mortem
* Generate a complete compliance evidence package — SBOM report, Trivy scan, Vault audit log, pipeline execution history, Checkov summary

# Advanced Security Topics
group: Advanced
status: Live
Go deeper on the attack surfaces responsible for most real breaches — web and API vulnerabilities, threat hunting across your infrastructure, security automation at scale, and securing AI-powered applications.

## Web Application and API Security
* OWASP Top 10 — SQL injection, XSS, broken access control, IDOR exploitation and remediation
* OWASP API Security Top 10 — broken object level authorization, mass assignment, rate limiting bypasses
* Manual testing techniques with OWASP Juice Shop and DVWA
* WAF configuration — AWS WAF managed rule groups, tuning rules, and bypass technique awareness
* API security testing with Postman, OWASP ZAP, and custom Python scripts

## Threat Hunting and Security Automation
* MITRE ATT&CK framework — tactics, techniques, and procedures mapped to real attack campaigns
* Threat hunting methodology — hypothesis-driven investigation versus alert-reactive response
* SIEM rule writing and Sigma rules for the top 20 most common cloud-native attack techniques
* Writing custom vulnerability scanners, automated triage scripts, and IR playbooks in Python
* Compliance evidence automation — generating audit reports from pipeline and cloud API data

## LLM and AI Application Security
* OWASP Top 10 for LLMs — prompt injection, insecure output handling, training data poisoning
* Applying STRIDE to RAG systems and AI agents — trust boundaries in AI architectures
* Data leakage vectors — model memorization, context window extraction, embedding inversion
* Security controls for AI systems — input validation, output sanitization, rate limiting, approval gates
* Threat modeling AI-powered applications using the same methodology as traditional systems

## 💻 Lab: Advanced Security in Practice
* Complete OWASP Juice Shop SQL injection and XSS challenges — document exploit, vulnerable code path, and correct fix
* Run OWASP ZAP API scan against a sample REST API, map each finding to its OWASP API Top 10 category
* Map a simulated attack to MITRE ATT&CK techniques — write a Sigma rule for each and test against sample logs
* Build a RAG application, attempt prompt injection to reveal another user's context, then implement input validation to block it

# Capstone and Interview Preparation
group: Capstone
status: Live
Build one complete secure pipeline that demonstrates every skill from this roadmap, then prepare for the interview with real questions and answers at every level.

## Capstone — Production Grade Secure Pipeline
* Build a complete secure CI/CD pipeline integrating SAST, SCA, secret scanning, DAST, SBOM, container scanning, IaC security, and policy enforcement
* Automated security gates at every pipeline stage — nothing promotes without passing all controls
* Full audit trail of every security decision made during the build — evidence artifacts for every gate
* Deployed on Kubernetes with infrastructure as code — reproducible, version-controlled, and documented
* Deliverable: a public GitHub repository with a working Kubernetes deployment and a recorded demo

## DevSecOps Interview Preparation
* Real interview questions for DevSecOps roles at Indian product companies and global security teams
* Covers every domain in this roadmap with scenario-based answers at junior, mid, and senior level
* What interviewers actually test — not definitions, but can you design, debug, and defend decisions
* How to present your capstone project as portfolio evidence that closes the offer
* Salary ranges, company tiers, and what separates the ₹20L candidate from the ₹50L candidate