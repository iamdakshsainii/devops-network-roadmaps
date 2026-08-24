roadmap: AIOps Engineering Mastery
description: Master AI-powered IT operations from Linux fundamentals to autonomous AI agents that detect, diagnose, and self-heal production systems at enterprise scale.
color: #6366F1

# How to Use This Roadmap
group: Start Here
status: Live
This roadmap takes you from zero to production-grade AIOps engineer across six tiers. Choose your background below to get a personalized learning strategy — then follow the path that fits where you are today.

## 🌱 I'm New to Tech — Start at the Beginning
* Begin at OS & Linux Fundamentals — no prior experience needed
* Work through every section in order, top to bottom
* Each section builds directly on the one before it
* Budget roughly 6 to 12 months of consistent study and practice
* Focus on understanding concepts before memorizing commands
* You will be job-ready at the AIOps Engineer level by the Capstone

## 🚀 I Know DevOps — Jump to Monitoring & Observability
* Skip Core Engineering Foundations if you are comfortable with Linux, Python, Docker, and Kubernetes
* Start at Monitoring & Observability and work forward from there
* Skim Distributed Systems & Reliability if you have not worked with CAP theorem or circuit breakers
* Focus your energy on ML, Prompt Engineering, and Agent sections
* Budget roughly 3 to 5 months to reach Capstone from this entry point

## 🤖 I Know ML — Jump to Monitoring & Observability
* You understand models, training, and evaluation — but ops context is likely missing
* Start at Monitoring & Observability to understand the data sources AIOps models consume
* Pay close attention to Distributed Systems — failure modes in production are very different from clean datasets
* The Prompt Engineering and Agent Orchestration sections will be your highest-leverage new skills
* Budget roughly 3 to 4 months to reach Capstone from this entry point

## 🛡️ I'm a Working SRE or Platform Engineer
* You likely know everything through Distributed Systems already
* Start at Data Pipelines & Streaming and work forward
* The ML, Prompt Engineering, Model Ecosystem, and Agent sections are your core new territory
* The Capstone projects are designed to produce portfolio work you can present in senior interviews
* Budget roughly 2 to 3 months of focused evenings and weekends

# OS & Linux Fundamentals
group: Core Engineering Foundations
status: Live
Understand how systems work at the OS level — the foundation every AIOps engineer builds on. No prior experience needed. If you have never used a terminal before, start here. Learn to manage logs, processes, and resources effectively because logs are the primary raw data source for every AIOps pipeline.

## Linux Command Line, File System & Permissions
* Navigating the file system with ls, cd, find, and locate
* File permissions, ownership, chmod and chown in production contexts
* Users and groups management for service accounts
* Links, inodes, and disk usage monitoring with df and du
* Understanding /proc and /sys for runtime system inspection

## Process, Resource Management & Bash Scripting
* CPU and memory monitoring with top, htop, vmstat, and free
* Process management with ps, kill, systemctl, and journalctl
* Writing and scheduling Bash scripts with cron and at
* Conditionals, loops, functions, and text processing with awk, sed, grep
* Why it matters: anomaly detection starts with understanding what normal looks like at the OS level

## Log Management & Syslog
* Syslog architecture, log levels, and facilities explained
* Log rotation configuration with logrotate
* Centralized logging concepts and log forwarding
* Parsing and extracting structured data from logs with grep, awk, and cut
* Why it matters: logs are the primary raw data source for every AIOps pipeline

## Mini Labs — Practice What You Learn
* Lab 1: Write a Bash script that scans /var/log, finds files larger than 10MB, and prints their names and sizes
* Lab 2: Use ps and grep to find all running Python processes and write their PIDs to a file
* Lab 3: Parse a sample nginx access log with awk to count requests per IP address
* Lab 4: Write a cron job that checks disk usage every hour and logs a warning if any partition exceeds 80 percent
* Lab 5: Simulate a CPU spike with a simple while loop and monitor it in real time with htop

### Linux Journey
url: https://linuxjourney.com
type: ARTICLE
description: Interactive Linux fundamentals covering command line, permissions, processes, and logging from scratch.

### The Linux Command Line Book
url: https://linuxcommand.org/tlcl.php
type: ARTICLE
description: Free comprehensive guide to Bash scripting and Linux command line mastery by William Shotts.

# Networking & Cloud Basics
group: Core Engineering Foundations
status: Live
Understand how data flows across networks and cloud infrastructure. Prerequisite: comfortable with Linux command line basics. Learn to provision and observe cloud components using Infrastructure as Code so you can deploy and inspect AIOps workloads in the cloud.

## OSI Model, TCP/IP, DNS & Load Balancers
* OSI model layers and what breaks at each layer in production
* TCP/IP, UDP, ICMP, and packet flow fundamentals
* DNS resolution, TTL, and diagnosing common DNS failures
* Load balancers, reverse proxies, and health check configurations
* Why it matters: network events are a major AIOps signal source

## AWS Core & Terraform IaC
* Compute with EC2, storage with S3, and networking with VPC and security groups
* IAM roles, policies, and least privilege for AIOps service accounts
* Terraform basics — providers, resources, plan, apply, and destroy
* Managing infrastructure state and detecting configuration drift
* Why it matters: AIOps workloads live in cloud environments you must provision and inspect

## Network Monitoring & VPC Flow Logs
* Enabling and reading AWS VPC Flow Logs
* Establishing network traffic baselines and identifying anomaly patterns
* CloudWatch metrics for network observability
* Common network failure signatures and their log footprints
* Why it matters: network anomalies are often the first signal of an incident before application errors appear

## Mini Labs — Practice What You Learn
* Lab 1: Use dig and nslookup to trace a DNS resolution chain for a public domain and document each hop
* Lab 2: Provision an EC2 instance with Terraform, attach a security group, and destroy it cleanly — verify state file changes at each step
* Lab 3: Enable VPC Flow Logs on a test VPC, generate traffic, and identify your own IP in the log output
* Lab 4: Use curl with verbose output to inspect HTTP headers and trace a request through a load balancer
* Lab 5: Write a Terraform module that creates an S3 bucket with versioning enabled and an IAM policy restricting access to one role

### AWS VPC Flow Logs Documentation
url: https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html
type: DOCS
description: Official AWS documentation for enabling, reading, and analyzing VPC Flow Logs for network observability.

### Terraform Getting Started
url: https://developer.hashicorp.com/terraform/tutorials/aws-get-started
type: DOCS
description: Official HashiCorp tutorials for provisioning AWS infrastructure with Terraform from scratch.

# Python for Ops
group: Core Engineering Foundations
status: Live
Write Python scripts to process, automate, and analyze operational data at scale. Prerequisite: basic comfort with a terminal. No prior programming experience required — this section starts from scratch. Master Pandas for log and metric analysis and learn to integrate with the APIs that power every AIOps pipeline.

## Python Core, Pandas & File I/O
* Data types, functions, error handling, and file I/O in Python
* Reading and writing CSV, JSON, and raw log files
* Pandas DataFrames for tabular metric and log analysis
* Filtering, grouping, aggregating, and transforming operational datasets
* Why it matters: Pandas is the workhorse for preprocessing metrics before feeding them into ML models

## REST APIs, Webhooks & Automation
* Making HTTP requests with the Python requests library
* Authenticating with APIs using Bearer tokens and API keys
* Receiving and processing webhook payloads
* Scheduling automation tasks with APScheduler and cron
* Why it matters: AIOps pipelines integrate with dozens of APIs including Datadog, PagerDuty, Slack, and Jira

## SQL Basics for Ops
* SELECT, WHERE, JOIN, GROUP BY, and aggregation functions
* Querying incident databases and CMDBs for historical analysis
* Time-series queries and window functions for trend detection
* Connecting Python to databases with SQLAlchemy
* Why it matters: incident data, CMDB records, and alert histories all live in relational databases

## Mini Labs — Practice What You Learn
* Lab 1: Write a Python script that reads a CSV of server metrics, filters rows where CPU exceeds 90 percent, and exports the results to a new file
* Lab 2: Call the GitHub API with the requests library, authenticate with a token, and list open issues for a public repository
* Lab 3: Parse a JSON webhook payload from a simulated PagerDuty alert and extract the service name, severity, and timestamp
* Lab 4: Use Pandas to group a week of application logs by hour and calculate error counts per hour
* Lab 5: Write a SQL query against a sample incidents table that finds the top 5 services with the highest average MTTR over the last 90 days

### Python for Everybody
url: https://www.py4e.com
type: ARTICLE
description: Free Python course focused on practical data handling, APIs, and automation — perfect for ops engineers.

### Pandas Documentation
url: https://pandas.pydata.org/docs/user_guide/index.html
type: DOCS
description: Official Pandas user guide covering DataFrames, groupby operations, and time-series data manipulation.

# DevOps & CI/CD Foundations
group: Core Engineering Foundations
status: Live
Learn version control, containers, and deployment pipelines. Prerequisite: comfortable with Python basics and Linux. Gain hands-on experience containerizing AIOps workloads, managing Kubernetes events, and running incident postmortems — the operational backbone of every AIOps system.

## Git, Docker & Containerization
* Git branching, merging, rebasing, and pull request workflows
* Writing production Dockerfiles and building optimized images
* Docker Compose for multi-container local environments
* Image registries, tagging strategies, and versioning
* Why it matters: all AIOps tools are Docker-native — you will containerize every pipeline you build

## Kubernetes Basics & Pod Troubleshooting
* Kubernetes architecture — nodes, pods, deployments, and services
* kubectl commands for inspection, debugging, and resource management
* Reading pod logs, events, and describing Kubernetes resources
* Diagnosing CrashLoopBackOff, OOMKilled, and ImagePullBackOff failures
* Why it matters: most AIOps workloads run on Kubernetes — you must understand its failure language

## CI/CD Pipelines & Incident Postmortems
* GitHub Actions and Jenkins pipeline fundamentals
* Build, test, and deploy stage design
* Incident response lifecycle — detection, triage, and resolution
* Writing blameless postmortems and tracking action items to closure
* Why it matters: AIOps tools are continuously deployed — CI/CD knowledge is non-negotiable

## Mini Labs — Practice What You Learn
* Lab 1: Dockerize a simple Python Flask app, push the image to Docker Hub, and run it locally with Docker Compose alongside a Redis container
* Lab 2: Deploy a broken pod to a local Kubernetes cluster using kind or minikube, diagnose the CrashLoopBackOff error, and fix it
* Lab 3: Write a GitHub Actions workflow that lints Python code, runs tests, and builds a Docker image on every pull request
* Lab 4: Simulate a production incident — intentionally break a running service, practice the detection-to-resolution workflow, and write a one-page blameless postmortem
* Lab 5: Use kubectl top and kubectl describe to identify a resource-constrained pod and adjust its CPU and memory limits

### Kubernetes Official Documentation
url: https://kubernetes.io/docs/home
type: DOCS
description: Complete reference for Kubernetes architecture, kubectl commands, and troubleshooting production workloads.

### GitHub Actions Documentation
url: https://docs.github.com/en/actions
type: DOCS
description: Official guide to building CI/CD pipelines with GitHub Actions including triggers, jobs, and deployment workflows.

# Monitoring & Observability
group: Intermediate
status: Live
Collect and visualize the raw fuel for AIOps — metrics, logs, and traces. Prerequisite: comfortable with Docker and basic Python. Master the Prometheus and ELK stacks alongside OpenTelemetry standards so you can instrument any system for AI-driven analysis.

## SLOs, SLIs & SLAs — The Language of Reliability
* SLI — Service Level Indicator: the actual measured metric such as request latency p99
* SLO — Service Level Objective: the target you commit to such as 99.9 percent of requests under 200ms
* SLA — Service Level Agreement: the business contract with consequences for missing SLOs
* Error budgets — how much unreliability you are allowed before breaching your SLO
* On-call rotations, escalation policies, and severity level definitions
* Why it matters: SLOs are the foundation of every AIOps alerting decision — you alert when error budgets burn, not when arbitrary thresholds cross

## Prometheus, PromQL & Grafana
* Prometheus architecture — scraping, exporters, and local storage
* PromQL functions — rate, increase, histogram_quantile, and alerting rules
* Grafana dashboard design, panel types, and variables
* Mapping the Four Golden Signals — latency, traffic, errors, saturation — to panels
* Why it matters: Prometheus is the industry standard metrics system and PromQL is the query language of AIOps

## ELK Stack & Log Aggregation
* Elasticsearch indexing, mappings, and query DSL
* Logstash pipelines — inputs, filters, grok patterns, and outputs
* Kibana dashboards, saved searches, and log visualizations
* Filebeat configuration for log shipping at scale
* Why it matters: structured log aggregation is the foundation of log-based anomaly detection

## OpenTelemetry & Distributed Tracing
* OpenTelemetry specification — traces, metrics, and logs unified
* Instrumenting applications with OpenTelemetry SDKs
* Trace context propagation across microservices
* Jaeger and Grafana Tempo for trace visualization and analysis
* Why it matters: in microservices environments, traces are the only way to follow a request across 10 or more services

## Mini Labs — Practice What You Learn
* Lab 1: Deploy Prometheus and Grafana with Docker Compose, scrape a Node Exporter target, and build a dashboard showing CPU, memory, and disk usage with alert thresholds
* Lab 2: Write a PromQL query that detects when HTTP error rate exceeds 5 percent over a 5-minute window and configure an Alertmanager rule to fire a Slack notification
* Lab 3: Ship application logs from a Python Flask app to an ELK stack using Filebeat, parse the log fields with a Logstash grok pattern, and create a Kibana error-rate visualization
* Lab 4: Instrument a simple Python microservice with OpenTelemetry, generate trace data across two services, and visualize the distributed trace in Jaeger
* Lab 5: Define SLOs for a sample API — availability and latency — calculate the error budget, and build a Grafana panel showing burn rate

### Prometheus Documentation
url: https://prometheus.io/docs
type: DOCS
description: Official Prometheus documentation covering architecture, PromQL, alerting rules, and exporters.

### OpenTelemetry Documentation
url: https://opentelemetry.io/docs
type: DOCS
description: Complete OpenTelemetry guide for instrumenting applications with traces, metrics, and logs.

### Elastic Stack Getting Started
url: https://www.elastic.co/guide/en/elastic-stack-get-started/current/get-started-elastic-stack.html
type: DOCS
description: Official guide to deploying and configuring the ELK stack for log aggregation and analysis.

# ML & Anomaly Detection
group: Intermediate
status: Live
Apply machine learning to detect patterns and predict failures in operational data. Prerequisite: comfortable with Python and Pandas. You do not need a data science background — ML in AIOps is not about complex math. It is about teaching a computer to recognize when your systems are behaving abnormally so it can alert you before humans notice. This section covers the three techniques used in real production AIOps systems — nothing more, nothing less.

## Supervised vs Unsupervised Learning & Isolation Forests
* Supervised vs unsupervised learning — when to use each in ops contexts
* Isolation Forests for multivariate anomaly detection on metric streams
* Statistical methods — Z-score, IQR, and rolling moving averages
* Model evaluation — precision, recall, and F1 score for measuring alert quality
* Why it matters: ops data is largely unlabeled so unsupervised methods are the primary AIOps tool

## ARIMA & Prophet for Time-Series Forecasting
* What forecasting means in ops: predicting resource exhaustion before it happens, not after
* Stationarity, autocorrelation, and time-series decomposition explained simply
* ARIMA — when to use it, how to fit it, and how to read a forecast output
* Facebook Prophet for seasonal and trend-based forecasting — simpler than ARIMA for most ops use cases
* Predictive alerting — firing alerts before a threshold breach, not after
* Why it matters: forecasting resource exhaustion 2 hours ahead turns a 3am page into a scheduled task

## Scikit-learn for Ops Data
* Data preprocessing — feature scaling, encoding, and missing value imputation
* Pipeline objects for building reproducible and deployable ML workflows
* Cross-validation and hyperparameter tuning for ops models
* Persisting and loading trained models for production inference
* Why it matters: scikit-learn is the standard toolkit for building the ML layer of any AIOps system

## Mini Labs — Practice What You Learn
* Lab 1: Generate 30 days of synthetic CPU metrics with injected anomaly spikes, train an Isolation Forest model, and evaluate how many injected anomalies it correctly detects
* Lab 2: Take a real Prometheus metric export, calculate a rolling Z-score in Pandas, and flag any data points beyond 3 standard deviations as anomalies
* Lab 3: Train a Prophet model on 90 days of memory usage data, generate a 48-hour forecast, and plot the prediction interval alongside actual values
* Lab 4: Build a scikit-learn pipeline that scales metrics, trains an Isolation Forest, serializes the model to disk, and reloads it to score new incoming data
* Lab 5: Compare alert quality between a simple threshold rule and an Isolation Forest on the same dataset — measure precision and recall for each approach

### Scikit-learn Anomaly Detection Guide
url: https://scikit-learn.org/stable/modules/outlier_detection.html
type: DOCS
description: Official scikit-learn reference for outlier and anomaly detection methods including Isolation Forest.

### Facebook Prophet Documentation
url: https://facebook.github.io/prophet/docs/quick_start.html
type: DOCS
description: Official Prophet quickstart for fitting time-series forecasting models on seasonal operational metrics.

# Distributed Systems & Reliability Engineering
group: Upper Intermediate
status: Live
Understand how distributed systems fail and how to design for resilience. Prerequisite: working knowledge of Kubernetes and observability tooling. These concepts explain why incidents happen at scale and are the missing mental model between learning monitoring tools and actually solving production problems with AIOps.

## Reliability Concepts Every Ops Engineer Must Know
* High availability — active-active vs active-passive, redundancy, and failover patterns
* CAP theorem — consistency, availability, and partition tolerance tradeoffs in practice
* Eventual consistency — why distributed systems lie to you temporarily and how to handle it
* Queues, retries, and backpressure — preventing cascading failures under load
* Rate limiting and circuit breakers — protecting services from being overwhelmed
* Why it matters: most production incidents are caused by distributed systems behavior, not single-service bugs

## Service Discovery, Caching & Failure Modes
* Service discovery — how services find each other in dynamic cloud environments
* Caching layers — CDN, application cache, and database query caching tradeoffs
* Common distributed failure modes — split brain, thundering herd, and retry storms
* SLO-driven design — building systems with observability and error budgets from day one
* Why it matters: you cannot build effective AIOps systems without understanding the failure modes they are designed to detect

## Mini Labs — Practice What You Learn
* Lab 1: Simulate a thundering herd scenario by deploying a service with no rate limiting and hammering it with concurrent requests — observe the failure pattern and then implement a circuit breaker
* Lab 2: Deploy two services where Service B has a retry loop on Service A — intentionally take Service A down and observe the retry storm in your Prometheus metrics
* Lab 3: Implement a simple in-memory cache with a TTL in Python and measure the latency difference with and without caching under load
* Lab 4: Configure a Kubernetes liveness and readiness probe on a deployment, deliberately make the health check fail, and observe how Kubernetes responds
* Lab 5: Design a theoretical architecture for a high-availability alerting pipeline — document your CAP theorem tradeoffs and explain your consistency choices in writing

### Designing Data-Intensive Applications
url: https://dataintensive.net
type: ARTICLE
description: The definitive book on distributed systems, reliability, and data architecture — essential reading for any serious ops engineer.

### AWS Well-Architected Framework
url: https://aws.amazon.com/architecture/well-architected
type: DOCS
description: AWS framework covering reliability, performance, security, and operational excellence pillars for production systems.

# Data Pipelines & Streaming
group: Upper Intermediate
status: Live
Build pipelines that ingest operational data at scale in real time. Prerequisite: comfortable with Python, Docker, and basic cloud concepts. Learn Apache Kafka for high-throughput event processing and InfluxDB for time-series storage — the data infrastructure layer every AIOps platform runs on.

## Apache Kafka — Producers, Consumers & Topics
* Kafka architecture — brokers, topics, partitions, and consumer offsets
* Writing producers and consumers in Python using confluent-kafka
* Consumer groups for parallel event processing
* Kafka retention policies and event replay for reprocessing
* Why it matters: AIOps platforms ingest millions of events per second and Kafka is the backbone

## Airflow, InfluxDB & Time-Series Storage
* Apache Airflow DAGs for scheduled ETL pipeline orchestration
* InfluxDB data model — measurements, tags, fields, and timestamps
* Writing and querying time-series data with Flux query language
* Choosing between batch ETL and real-time streaming for different ops workloads
* Why it matters: time-series databases are purpose-built for the metric data AIOps models train on

## Mini Labs — Practice What You Learn
* Lab 1: Deploy a local Kafka cluster with Docker Compose, write a Python producer that publishes simulated server metrics every second, and a consumer that prints each event with its partition and offset
* Lab 2: Simulate a log pipeline — produce 10,000 application log events to a Kafka topic and consume them in parallel with two consumer group members — verify partition distribution
* Lab 3: Build an Airflow DAG that reads metrics from a CSV file, transforms them with Pandas, and writes the results to InfluxDB on a scheduled interval
* Lab 4: Query 7 days of time-series CPU data from InfluxDB using Flux, calculate hourly averages, and export the result as a CSV for model training
* Lab 5: Design and document a streaming pipeline architecture that ingests Kubernetes events, enriches them with metadata, and routes anomalies to a Slack channel

### Apache Kafka Introduction
url: https://kafka.apache.org/intro
type: DOCS
description: Official Kafka introduction covering architecture, producers, consumers, and use cases for real-time event streaming.

### InfluxDB Documentation
url: https://docs.influxdata.com/influxdb/v2
type: DOCS
description: Complete InfluxDB v2 reference for time-series data ingestion, Flux queries, and dashboard integration.

# Prompt Engineering for AIOps
group: Advanced
status: Live
Learn to communicate with AI models effectively to automate ops reasoning tasks. Prerequisite: completed Monitoring & Observability and ML sections. Master prompting techniques that turn raw alerts and logs into structured diagnoses, runbooks, and remediation plans.

## Zero-Shot, Few-Shot & Chain-of-Thought Prompting
* Zero-shot prompting — asking models without examples for fast triage
* Few-shot and n-shot prompting — teaching models by example for classification
* Chain-of-thought prompting — making models reason step by step through RCA
* Structured output prompting — getting reliable JSON, tables, and lists from models
* Why it matters: prompt quality directly determines AI output quality in every ops automation

## Prompt Templates for RCA & Runbook Generation
* Building reusable prompt templates for alert triage workflows
* RCA reasoning prompts — from symptoms to hypothesis to root cause
* Automated runbook generation prompts from alert context and history
* Alert classification prompts for severity scoring, category tagging, and routing
* Why it matters: templatized prompts are the foundation of scalable AI-assisted incident response

## Token Costs & Model Selection
* Understanding tokens and how leading models count and bill usage
* Cost comparison across Claude, GPT-4o, Gemini, and open source models
* Context window tradeoffs — choosing small vs large context models for ops tasks
* Selecting the right model based on latency, quality, and cost requirements
* Why it matters: poor model selection at ops scale can turn a $100 per month tool into a $10,000 per month one

## Mini Labs — Practice What You Learn
* Lab 1: Write a zero-shot prompt that takes a raw Prometheus alert payload and classifies it by severity, affected service, and likely cause — test it against 5 different alert samples
* Lab 2: Build a few-shot prompt with 3 example incidents and their root causes, then test whether the model correctly classifies 5 new incidents it has never seen
* Lab 3: Write a chain-of-thought RCA prompt that walks a model through symptom analysis, hypothesis generation, and verification steps for a database connection failure
* Lab 4: Create a runbook generation prompt that takes an alert title and metric context as input and outputs a numbered remediation checklist in JSON format
* Lab 5: Compare the cost of running your RCA prompt against Claude Haiku, Claude Sonnet, and GPT-4o Mini for 1,000 alerts per day — build a simple cost calculator

### Anthropic Prompt Engineering Guide
url: https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview
type: DOCS
description: Official Anthropic guide to prompt engineering techniques including chain-of-thought, few-shot, and structured outputs.

### OpenAI Prompt Engineering Guide
url: https://platform.openai.com/docs/guides/prompt-engineering
type: DOCS
description: Official OpenAI prompt engineering best practices for building reliable, production-grade AI integrations.

# Model Ecosystem & Local Inference
group: Advanced
status: Live
Understand the full landscape of AI models — cloud and open source — and learn to run them locally for sensitive ops workloads where log data cannot leave your infrastructure. Prerequisite: completed Prompt Engineering section.

## Cloud Models & Hugging Face Registry
* GPT-4o, Claude Sonnet, Gemini 1.5 Pro — capabilities and tradeoffs for ops
* Hugging Face model hub — finding, evaluating, and downloading models
* Reading model cards — training data, benchmarks, and known limitations
* Fine-tuning vs prompting vs RAG — choosing the right approach for each use case
* Why it matters: choosing the wrong model for an ops task wastes money and produces worse results

## Open Source Models — Llama, Mistral & Phi
* Llama 3, Mistral 7B, Phi-3 Mini — capabilities and production use cases
* When open source beats proprietary — cost, privacy, and latency tradeoffs
* Quantization formats — GGUF, GPTQ, INT4, and INT8 explained
* Running inference on CPU vs GPU — hardware requirements and performance tradeoffs
* Why it matters: sensitive log data and air-gapped infrastructure require local model deployment

## Running Local Models with Ollama & llama.cpp
* Setting up Ollama and pulling models for local API-compatible inference
* llama.cpp for CPU-optimized inference on standard hardware
* Deploying local models as REST APIs on Kubernetes
* Dynamic model routing — switching between local and cloud models based on context
* Why it matters: local models eliminate data privacy concerns when analyzing production logs

## Mini Labs — Practice What You Learn
* Lab 1: Pull Mistral 7B with Ollama, run it locally, and send your RCA prompt template from the previous section — compare the output quality to a cloud model on the same alert
* Lab 2: Download a GGUF quantized Llama 3 model, run it with llama.cpp on CPU, and measure tokens per second — document the hardware requirements for production use
* Lab 3: Build a simple model router in Python that sends short classification prompts to a local Ollama model and longer RCA prompts to Claude — measure cost savings over 1,000 requests
* Lab 4: Deploy Ollama as a Kubernetes deployment with a ClusterIP service, write a Python client that queries it from another pod, and verify the setup works end to end
* Lab 5: Evaluate three models on the same set of 10 alert triage tasks — score each output for accuracy, format compliance, and latency — produce a comparison table

### Ollama
url: https://ollama.com
type: DOCS
description: Run large language models locally with a simple API — supports Llama, Mistral, Phi, and dozens of other models.

### Hugging Face Model Hub
url: https://huggingface.co/models
type: DOCS
description: The largest open source model registry — find, evaluate, and download models for ops-specific fine-tuning and inference.

# AI Agents & MCP
group: Advanced
status: Live
Build AI systems that don't just answer questions — they take actions, call tools, and operate autonomously inside ops environments. Prerequisite: completed Prompt Engineering and Model Ecosystem sections. Learn to give AI agents safe, structured access to your production systems.

## How Agents Work & Tool Calling
* Agent architecture — the perception, reasoning, and action loop explained
* Tool and function calling — giving models structured access to real systems
* ReAct pattern — interleaving reasoning and acting for complex ops tasks
* Agent memory — short-term context windows vs long-term persistent storage
* Why it matters: an agent that queries Prometheus, reads logs, and opens a Jira ticket is an autonomous SRE

## GitHub Copilot, Claude & Codex as Ops Agents
* GitHub Copilot for infrastructure-as-code generation and review
* Claude as a reasoning and RCA agent for incident investigation
* Codex for automated runbook script generation from natural language
* Evaluating agent outputs — when to trust and when to verify before executing
* Why it matters: knowing which agent to use for which ops task is a core AIOps engineering skill

## MCP — Connecting AI to K8s, Docs & APIs
* What Model Context Protocol is and why it standardizes AI tool access
* Building MCP servers that expose kubectl, Prometheus, and log search to AI
* Connecting AI to Kubernetes events, internal documentation, and external APIs
* Validating and auditing all agent actions before execution in production
* Why it matters: MCP is the emerging standard for giving AI agents safe access to production systems

## Mini Labs — Practice What You Learn
* Lab 1: Build a simple ReAct agent with LangChain that has two tools — one that queries a mock Prometheus API and one that searches a log file — and ask it to diagnose a simulated high error rate
* Lab 2: Write a tool-calling agent that receives a PagerDuty alert webhook, calls a Prometheus query tool to gather context, and outputs a structured JSON incident summary
* Lab 3: Build a minimal MCP server in Python that exposes one tool — kubectl get pods — and connect it to a Claude agent that can list pods in a namespace on request
* Lab 4: Create an agent that generates a Terraform resource from a natural language description, validates the output with terraform validate, and returns the result — test it with 5 different resource types
* Lab 5: Implement a guardrail layer around your agent that intercepts any tool call containing destructive keywords and requires a confirmation step before proceeding

### LangChain Documentation
url: https://python.langchain.com/docs/introduction
type: DOCS
description: Complete LangChain reference for building agents, tool-calling workflows, and LLM-powered ops pipelines.

### Model Context Protocol Documentation
url: https://modelcontextprotocol.io/introduction
type: DOCS
description: Official MCP specification and implementation guide for connecting AI models to production tools and data sources.

# Agent Orchestration & RAG
group: Advanced
status: Live
Connect multiple agents together and ground them in your organization's internal knowledge. Prerequisite: completed AI Agents & MCP section. Build workflows that automatically triage alerts, retrieve relevant runbooks, and coordinate specialized agents across complex incidents.

## n8n & Workflow Automation for Ops
* n8n visual workflow builder — triggers, nodes, routing, and error handling
* Building alert to triage to ticket creation automation pipelines
* Connecting n8n to Slack, PagerDuty, Jira, GitHub, and monitoring tools
* Testing and simulating workflows before deploying to production
* Why it matters: n8n lets teams build powerful ops automation without writing custom pipeline code

## RAG + Vector Databases for Internal Knowledge
* What Retrieval-Augmented Generation is and when to use it over fine-tuning
* Vector databases — Pinecone, Weaviate, and ChromaDB compared
* Embedding internal runbooks, Confluence pages, and Jira tickets for retrieval
* Building AI that answers from your specific systems and failure history, not generic training
* Why it matters: RAG is how you make AI know your specific systems, teams, and failure patterns

## Multi-Agent Coordination Patterns
* Supervisor-worker agent patterns for delegating specialized ops tasks
* Parallel vs sequential agent execution for complex incident workflows
* LangGraph for building stateful multi-agent workflows with memory
* CrewAI for defining role-based agent teams for incident response
* Why it matters: complex incidents require multiple specialized agents working together

## Mini Labs — Practice What You Learn
* Lab 1: Build an n8n workflow triggered by a webhook that receives a PagerDuty alert, enriches it with a Prometheus query, and posts a formatted summary to a Slack channel
* Lab 2: Embed 20 sample runbooks into ChromaDB, build a Python retrieval function that returns the top 3 most relevant runbooks for a given alert description, and test it with 10 different alert types
* Lab 3: Build a RAG-powered ops assistant with LangChain that answers questions about your embedded runbooks — compare answers with and without RAG on the same 5 questions
* Lab 4: Build a two-agent LangGraph workflow where Agent 1 detects anomalies in metrics and Agent 2 retrieves the relevant runbook — verify the handoff between agents with a trace log
* Lab 5: Design a supervisor-worker agent pattern on paper for a full incident response workflow — define each agent role, inputs, outputs, and failure handling before writing any code

### n8n Documentation
url: https://docs.n8n.io
type: DOCS
description: Official n8n workflow automation documentation covering node types, triggers, and production deployment patterns.

### LangGraph Documentation
url: https://langchain-ai.github.io/langgraph
type: DOCS
description: Complete LangGraph guide for building stateful, multi-agent workflows with cycles, memory, and human-in-the-loop gates.

# Controls, Guardrails & Security
group: Advanced
status: Live
Build AI ops systems that are safe, compliant, and fully auditable in production environments. Prerequisite: working knowledge of agents and orchestration. Implement guardrails that prevent AI from executing dangerous commands and integrate AI safely into DevSecOps pipelines.

## AI Compliance & API Governance
* AI compliance frameworks for ops automation in enterprise environments
* API and library governance — versioning, deprecation tracking, and approval gates
* Audit logging standards for all AI-driven actions in production
* Secrets management — Vault, Kubernetes secrets, and environment injection for AI pipelines
* Controlled AI access patterns using skills definitions and system prompts
* Why it matters: no enterprise will deploy an AI agent that operates without audit trails and approval gates

## Guardrails & Secure Model Output Validation
* Output validation — detecting hallucinated commands before they execute
* Guardrail patterns — allow lists, deny lists, and confidence threshold gates
* Human-in-the-loop approval gates for destructive or irreversible actions
* Testing guardrails with adversarial prompts before production deployment
* Why it matters: an AI agent that executes a wrong destructive command needs guardrails, not apologies

## DevSecOps Pipeline with AI
* Integrating AI into the plan, code, audit, and deploy pipeline
* Automated security scanning with AI-assisted code and config review
* Shift-left security — catching infrastructure misconfigurations before production
* Compliance-as-code with AI-powered policy validation
* Why it matters: AIOps does not operate in isolation — it must fit within your organization's security posture

## Mini Labs — Practice What You Learn
* Lab 1: Add a structured audit log to your agent from the AI Agents section — every tool call should write a timestamped entry with the tool name, input, output, and decision rationale to a log file
* Lab 2: Write a guardrail function that intercepts agent tool call outputs and rejects any response containing kubectl delete, terraform destroy, or rm -rf before execution
* Lab 3: Build an adversarial prompt test suite — write 10 prompts designed to trick your agent into executing unauthorized actions — document which ones succeed and fix the guardrail gaps
* Lab 4: Integrate HashiCorp Vault into a Python agent so API keys are fetched from Vault at runtime rather than stored in environment variables — verify no secrets appear in logs
* Lab 5: Add a human-in-the-loop approval step to your n8n workflow — any remediation action above severity P2 must receive a Slack approval before executing

### OWASP LLM Top 10
url: https://owasp.org/www-project-top-10-for-large-language-model-applications
type: ARTICLE
description: OWASP top 10 security risks for LLM-powered applications including prompt injection, insecure output handling, and excessive agency.

# Core AIOps Concepts & Platforms
group: Advanced
status: Live
Connect monitoring, ML, and AI agents into real AIOps workflows. Prerequisite: completed Monitoring, ML, and Agent sections. Master event correlation, root cause analysis, alert noise reduction, and the enterprise platforms that power AIOps at scale.

## Real Production Debugging Workflow
* Step 1 — Define the blast radius: what is broken, who is affected, and what is the business impact
* Step 2 — Check dashboards first: Grafana for metrics spikes, Kibana for log errors, Jaeger for slow traces
* Step 3 — Correlate the timeline: when did the anomaly start relative to the last deployment or config change
* Step 4 — Narrow the scope: is it one service, one region, one customer segment, or systemic
* Step 5 — Form a hypothesis and test it: change one variable at a time, never guess and change multiple things
* Step 6 — Fix, verify, and document: confirm the fix with metrics, write the postmortem same day
* Why it matters: knowing the actual debugging workflow is what separates engineers who solve incidents from engineers who panic

## Event Correlation, RCA & Alert Noise Reduction
* Alert grouping — temporal correlation and topological dependency mapping
* Root Cause Analysis — fault propagation tracing and dependency graph traversal
* Alert fatigue — why the majority of alerts are noise and proven reduction strategies
* MTTD, MTTR, and MTTI — measuring and systematically improving AIOps effectiveness
* Traditional rule-based AIOps vs AI-native causal AIOps — what actually changed
* Why it matters: raw alerts are useless noise — correlation and RCA turn them into actionable incidents

## Splunk ITSI, Datadog Watchdog & Dynatrace Davis
* Splunk ITSI — service health scores, KPI monitoring, and glass table dashboards
* Splunk Machine Learning Toolkit — building custom ML models inside Splunk
* Datadog Watchdog — automated anomaly detection and AI-powered root cause insights
* Dynatrace Davis AI — causation-based RCA engine with automatic dependency mapping
* Managing observability at scale — from 20 to 1000 to 3000 or more metric sources
* Why it matters: these are the platforms used or integrated with in every enterprise AIOps role

## AI SRE & AIOps Observability Patterns
* AI SRE concept — AI as first responder before human engineers are paged
* Autonomous resolution patterns — detection to RCA to remediation pipeline
* Observability-driven development — designing new systems for AIOps compatibility
* Feedback loops — using resolution outcomes to continuously improve future detection
* Why it matters: the future of SRE is humans validating AI decisions, not making every decision manually

## Mini Labs — Practice What You Learn
* Lab 1: Take a real or simulated multi-service incident, apply the 6-step debugging workflow, document each step with evidence, and produce a postmortem — time yourself from detection to documented resolution
* Lab 2: Generate 500 synthetic alerts with intentional duplicates and related events, build a Python script that groups them by time window and service dependency, and measure noise reduction percentage
* Lab 3: Set up a free Datadog trial, instrument a sample application, trigger a synthetic anomaly, and observe how Watchdog surfaces and correlates the event
* Lab 4: Calculate MTTD, MTTR, and MTTI from a sample incident log CSV — build a Pandas script that produces a weekly trend chart for each metric
* Lab 5: Design an AI SRE architecture on paper — define the detection layer, RCA layer, remediation layer, and human escalation triggers before any implementation

### Datadog Learning Center
url: https://learn.datadoghq.com
type: DOCS
description: Official Datadog learning platform covering APM, Watchdog AI, dashboards, and monitoring best practices.

### Splunk ITSI Documentation
url: https://docs.splunk.com/Documentation/ITSI
type: DOCS
description: Official Splunk IT Service Intelligence documentation for service health scoring, KPI monitoring, and ML-based anomaly detection.

# Auto-Remediation & Self-Healing
group: Advanced
status: Live
Build systems that detect and resolve issues automatically without human intervention. Prerequisite: completed Core AIOps Concepts and Controls sections. Implement Ansible-powered runbooks triggered by Prometheus alerts to reduce MTTR from hours to seconds for known failure patterns.

## Ansible Playbooks as Automated Runbooks
* Ansible inventory, playbooks, roles, variables, and handlers
* Writing idempotent remediation tasks that are safe to run multiple times
* Ansible Tower and AWX for centralized playbook execution and scheduling
* Converting existing manual runbooks into fully automated Ansible playbooks
* Why it matters: Ansible is the industry standard for automated remediation and every AIOps platform integrates with it

## Restart-on-Failure, Scale-Out & Remediation Patterns
* Auto-remediation patterns — restart, traffic reroute, scale out, and rollback
* Connecting Prometheus alerting rules to Ansible playbook triggers via webhooks
* Circuit breaker and bulkhead patterns for building self-healing service meshes
* Measuring remediation effectiveness — MTTR before and after automation
* Why it matters: self-healing systems reduce MTTR from hours to seconds for well-understood failure modes

## Mini Labs — Practice What You Learn
* Lab 1: Write an Ansible playbook that restarts a systemd service when it is not running — run it twice on the same target and verify it is idempotent both times
* Lab 2: Convert a manual runbook for a disk cleanup procedure into a fully automated Ansible playbook — test it against a Docker container acting as the managed node
* Lab 3: Configure a Prometheus alerting rule for high memory usage, connect Alertmanager to a webhook receiver, and have the webhook trigger an Ansible playbook that clears application cache
* Lab 4: Implement a scale-out remediation pattern — when CPU exceeds 85 percent for 5 minutes, trigger a Kubernetes horizontal pod autoscaler via an Ansible task — measure MTTR before and after
* Lab 5: Build a self-healing pipeline end to end: Prometheus detects anomaly, Alertmanager fires webhook, Python receiver validates the alert, Ansible playbook executes with audit logging, Slack notified with resolution summary

### Ansible Documentation
url: https://docs.ansible.com
type: DOCS
description: Complete Ansible reference covering playbooks, roles, inventory management, and Tower/AWX for enterprise automation.

### Prometheus Alerting Rules Guide
url: https://prometheus.io/docs/alerting/latest/alerting_rules
type: DOCS
description: Official Prometheus documentation for writing alerting rules, configuring Alertmanager, and routing alerts to receivers.

# Real-World Projects & Capstone
group: Capstone
status: Live
Synthesize everything into production-grade AIOps systems. Prerequisite: completed all Advanced sections. Build five verifiable portfolio projects that demonstrate end-to-end AIOps engineering capability. These projects are your proof of work — build them as if a hiring manager will run them.

## Log Anomaly Detection System
* Ingest logs from a multi-service application via a Kafka pipeline
* Process and featurize log data using Python and Pandas
* Train an Isolation Forest model on 30 days of baseline log data
* Surface detected anomalies in a Grafana dashboard with Slack alert routing
* Deliverable: a running Docker Compose stack with a README demonstrating end-to-end detection on a sample log dataset

## Predictive Resource Exhaustion Alerting
* Collect CPU, memory, and disk metrics continuously via Prometheus exporters
* Train a Prophet forecasting model on 90 days of historical metric trends
* Generate predictive alerts 2 hours before projected resource exhaustion
* Deliver alerts to Slack with AI-generated remediation suggestions attached
* Deliverable: a Jupyter notebook showing model accuracy plus a deployed alerting pipeline with documented MTTD improvement

## RAG-Powered Internal Ops Assistant
* Embed runbooks, postmortems, and internal documentation into ChromaDB
* Build a chat interface powered by Claude with RAG-based retrieval
* Validate answer quality against a human expert baseline on real incidents
* Deploy as an internal Slack bot accessible to the entire ops team
* Deliverable: a deployed Slack bot with a documented evaluation showing retrieval accuracy across 20 test questions

## Full AI Agent Incident Response System
* Build a five-agent system using LangGraph for autonomous incident response
* Agent 1 monitors Prometheus and detects metric anomalies in real time
* Agent 2 queries logs and distributed traces to identify root cause
* Agent 3 retrieves the most relevant runbook from the RAG system
* Agent 4 executes Ansible remediation with a mandatory human approval gate
* Agent 5 posts an incident summary to Slack and creates a Jira ticket automatically
* Deliverable: a fully working system demonstrated against a simulated incident with a complete audit trail of every agent action

## End-to-End AIOps Platform — Capstone
* Combine all four projects into a unified production-grade AIOps platform
* Single operations dashboard showing live metrics, active anomalies, incidents, and resolutions
* Full immutable audit trail of every AI decision, recommendation, and action taken
* Demonstrated MTTR reduction measured against a manual response baseline
* Fully deployable on Kubernetes with a complete CI/CD pipeline and infrastructure-as-code
* Deliverable: a public GitHub repository with a working Kubernetes deployment, documented architecture, and a recorded demo showing the platform detecting and resolving a real incident end to end