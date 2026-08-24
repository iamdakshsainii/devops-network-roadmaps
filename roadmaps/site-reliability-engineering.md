roadmap: Site Reliability Engineering Mastery
description: Go from zero to production-ready SRE, then develop the systems thinking, reliability engineering, and incident leadership skills expected at senior level.
color: #0EA5E9

# How to Use This Roadmap
group: Start Here
status: Live
This roadmap takes you from zero to production-ready SRE and then develops the systems thinking, reliability engineering, and incident leadership skills expected at senior level. Every step builds directly on the one before it — choose your entry point below.

## 🌱 I Know Nothing
* Start at Linux and Systems Foundations — no prior experience needed
* Work through every step in order, top to bottom
* Each step builds directly on the one before it
* Budget roughly 14 to 20 months of consistent study and hands-on practice
* Focus on understanding why systems fail, not just how to run tools
* You will be production-ready at the Junior SRE level by the end

## 🚀 I Know Linux
* Skip the Beginner tier if you are comfortable with Linux, networking, and scripting
* Start at Containers and Kubernetes and work forward from there
* Pay close attention to SLOs, distributed systems, and incident management — these are the skills most engineers have not built yet
* Budget roughly 8 to 10 months to complete the roadmap from this entry point

## ☁️ I Know Kubernetes
* Skim the Beginner and Intermediate tiers as a refresher
* Focus on the Advanced and Senior tiers — distributed systems, disaster recovery, toil engineering, and reliability architecture are what distinguish a Senior SRE
* Budget roughly 4 to 6 months of focused study

## 🎯 I'm Preparing for SRE Interviews
* Jump directly to the Capstone section
* Use earlier tiers as reference when reviewing specific concepts
* Practice explaining trade-offs, incident timelines, and system design decisions — SRE interviewers test judgment and operational reasoning, not tool trivia

# Linux and Systems Foundations
group: Beginner
status: Live
Everything in SRE runs on Linux. Before touching any SRE tool, master the OS, file system, process management, and performance analysis — this is the environment you debug at 3am when everything is on fire.

# Networking and Security Fundamentals
group: Beginner
status: Live
Network failures are one of the most common causes of production incidents. SREs must understand how traffic flows, where it breaks, and how to diagnose it fast — from DNS failures to TLS errors to firewall misconfigurations.

# Containers and Kubernetes
group: Beginner
status: Live
Most production workloads SREs operate today run on containers orchestrated by Kubernetes. Master containers deeply first — every Kubernetes abstraction is built directly on top of what you learn here.

# Software Engineering for SREs
group: Beginner
status: Live
SRE is the discipline of applying software engineering to operations problems. Without real programming ability, you are an operator with scripts — not an SRE. This step gives you the software engineering foundation that makes everything else in this roadmap possible.

# Cloud Platforms and Infrastructure as Code
group: Beginner
status: Live
SREs provision and manage cloud infrastructure daily — not by clicking through consoles but by writing code. Learn AWS as the primary platform and Terraform as the IaC tool — you understand an AWS VPC by building one in Terraform.

# Observability and Monitoring
group: Intermediate
status: Live
When something breaks at 3am, observability is the difference between a 5-minute fix and a 5-hour incident. SREs build and operate the full observability stack — metrics, logs, and traces — and use all three together to find root cause fast.

# SLOs Error Budgets and Incident Management
group: Intermediate
status: Live
SLOs are the language SREs speak and incident management is the discipline that protects them. Every on-call decision, reliability investment, and feature trade-off is anchored to error budgets — learn these together, they are inseparable in real SRE work.

# Distributed Systems and Reliability Engineering
group: Advanced
status: Live
Most production incidents are caused by distributed systems behavior, not single-service bugs. This is the mental model gap between engineers who understand monitoring tools and engineers who can actually reason about why complex systems fail at scale.

# Database Technologies and Storage Systems
group: Advanced
status: Live
SREs are responsible for the reliability of everything their services depend on — including databases and storage. Understanding how databases fail, how to tune them, and how to design resilient storage architectures is essential at senior level.

# Chaos Engineering and Capacity Planning
group: Advanced
status: Live
The only way to know your system is reliable is to prove it under controlled failure before production does it uncontrolled. Combine chaos engineering with capacity planning — find the breaking points before your users find them for you.

# Senior SRE Engineering
group: Advanced
status: Live
This step separates mid-level SREs from senior engineers. Running services on Kubernetes is one skill. Designing the reliability architecture that hundreds of developers build on — including disaster recovery, multi-region operations, and organizational SRE practices — is a completely different skill.

# SRE Interview Preparation
group: Capstone
status: Live
SRE interviews test Linux depth, Kubernetes operations, reliability system design, distributed systems reasoning, SLO trade-offs, Python or Go coding, and behavioral questions about real incidents. This capstone brings everything together.
