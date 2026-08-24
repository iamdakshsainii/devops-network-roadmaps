roadmap: Platform Engineering Roadmap
description: Go from zero to Platform Engineer - master Linux, containers, Kubernetes, GitOps, Terraform, observability, and IDP design to build self-service infrastructure platforms at scale.
color: #6366F1

# How to Use This Roadmap
group: Start Here
status: Live
This roadmap takes you from zero to a job-ready Platform Engineer. Every step builds on the one before it — skills first, tools second. Choose your entry point below based on where you are right now.

## 🌱 I'm New to DevOps
Start at Foundations and work every step in order. Each step builds directly on the one before it. Budget 12–18 months of consistent study and hands-on practice. Focus on understanding the why behind each tool before memorising commands. You will be job-ready at the Platform Engineer level by the end.

## 🚀 I Know DevOps Basics (Docker, Git, Linux)
Skip the Beginner tier steps you already know. Start at Container Orchestration and work through the Intermediate and Advanced tiers. Platform Engineers need depth in Kubernetes, Terraform, and observability that most DevOps engineers have not built yet. Budget 6–9 months from this entry point.

## ☁️ I'm a DevOps Engineer, Want to Move to Platform Engineering
Skim the Beginner and Intermediate tiers as a refresher. Focus on the Advanced tier — Secrets and Security, Platform Engineering Foundations, and Internal Developer Platforms are the skills that actually distinguish a Platform Engineer from a DevOps Engineer. Budget 3–4 months of focused study.

## 🎯 I'm Preparing for Platform Engineer Interviews
Jump directly to the System Design and Interview Prep capstone. Use the earlier tiers as reference when you need to review a concept. Practice explaining real trade-offs — interviewers test judgment, not tool trivia.

# Foundations
group: Beginner
status: Live
Every Platform Engineer starts here. Linux, Git, and networking are not tools you learn once — they are the daily environment you live in. SSHing into nodes, reading systemd logs, debugging DNS failures, reviewing pull requests — this is what your morning looks like before you touch a single DevOps tool.

# Containerisation
group: Beginner
status: Live
Containers are the unit of deployment for everything a Platform Engineer manages. Before Kubernetes, before cloud, before CI/CD — understand containers deeply. Every abstraction you learn after this step is built on top of what you learn here.

# Application Fundamentals
group: Beginner
status: Live
Most DevOps roadmaps skip this step. Without it, Kubernetes feels abstract, Ingress feels confusing, environment variables feel random, and CI/CD has no context. A Platform Engineer does not build features — but they must understand what developers are deploying in order to build the platform that runs it well.

# Container Orchestration
group: Beginner
status: Live
Kubernetes is the core skill of Platform Engineering. This step is not just about running containers across a cluster — it is about understanding how the control plane works, how networking and storage are abstracted, and how to operate Kubernetes in production. Everything in the Advanced tier builds directly on top of what you learn here.

# Cloud and Infrastructure as Code
group: Intermediate
status: Live
Platform Engineers provision and manage cloud infrastructure daily — not by clicking through consoles but by writing code. This step merges AWS and Terraform together because in practice you learn them simultaneously. You understand an AWS VPC by building one in Terraform. You understand Terraform state by managing real AWS resources.

# CI/CD and Automation
group: Intermediate
status: Live
CI/CD pipelines are the delivery nervous system of every engineering organisation. Platform Engineers design, build, secure, and operate them — not just use them. This step covers building pipelines and hardening them because security cannot be retrofitted after the pipeline is already live.

# GitOps and Continuous Delivery
group: Intermediate
status: Live
GitOps is the defining practice of Platform Engineering — Git as the single source of truth for all infrastructure and application state, with automated reconciliation keeping the cluster continuously in sync. This step comes before Observability because GitOps becomes the deployment model used throughout everything else you build as a Platform Engineer.

# Observability and Monitoring
group: Intermediate
status: Live
Platform Engineers build and operate the observability infrastructure that all engineering teams depend on. When something breaks at 2am, your monitoring stack is what tells the on-call engineer what is wrong, where it is, and why. This step covers all three pillars — metrics, logs, and traces — and the process for using them together to find root cause fast.

# Secrets and Security
group: Advanced
status: Live
Secrets mismanagement is the most common source of production security incidents. Platform security means securing the entire delivery chain — from how credentials are stored and accessed, to how container images are signed, to how running workloads are monitored for threats. Platform Engineers design and operate the security baseline that every team builds on.

# Platform Engineering Foundations
group: Advanced
status: Live
This step separates Platform Engineers from DevOps Engineers. Running workloads on Kubernetes is one skill. Building and operating the platform that hundreds of developers run their workloads on is a completely different skill. Multi-tenancy, policy enforcement, custom controllers, and cluster lifecycle management — this is what Platform Engineering looks like at companies like Razorpay, Hotstar, and PhonePe.

# Internal Developer Platforms
group: Advanced
status: Live
An Internal Developer Platform is what distinguishes a mature Platform Engineering team from a team that just manages infrastructure. IDPs give developers self-service access to environments, databases, pipelines, and tooling — without opening tickets and without needing to know how anything works under the hood. This is the skill that gets Platform Engineers into staff-level roles.

# FinOps and Cost Engineering
group: Advanced
status: Live
Cloud costs at scale require engineering, not spreadsheets. A Kubernetes cluster with no cost governance will silently waste 40–60% of its spend on oversized instances, idle resources, and missing Spot coverage. Platform Engineers are responsible for making infrastructure cost-efficient and giving every engineering team visibility into what their services actually cost.

# SRE and Reliability Engineering
group: Advanced
status: Live
Site Reliability Engineering is the practice of applying software engineering to operations problems. Platform Engineers need SRE fundamentals as the reliability mindset that shapes how platforms are designed, operated, and improved. A platform that is unreliable destroys developer trust faster than any missing feature.

# System Design and Interview Prep
group: Capstone
status: Live
Platform Engineer interviews test Kubernetes depth, infrastructure design, coding in Python or Go, system design, and behavioural questions about past incidents and architecture decisions. This capstone step brings everything together — the design frameworks, the actual interview questions asked at Indian product companies, and the projects that prove you can do the work.
