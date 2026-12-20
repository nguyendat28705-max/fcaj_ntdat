---
title: "CloudOps Workshop: Build, Break, Heal & High Availability"
date: 2026-12-12
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

### 1. Event Details

* **Event:** Workshop • CloudOps — *From Secure Code to Safe Release* (First Cloud AI Journey)
* **Date:** Saturday, 12/12/2026
* **Venue:** AWS Vietnam Office, Bitexco Financial Tower, District 1, Ho Chi Minh City
* **Speakers:** Phúc Khang (Cloud Mastery FPT), Đỗ Hoàng Hiếu, and FCAJ Mentors
* **Role:** Attendee

---

### 2. Technical Notes from the Sessions

#### Part 1 — Build, Break, Heal: Beyond Traditional CloudOps on AWS (*Phúc Khang*)
Instead of treating operations as manual ticket firefighting, the speaker framed modern AWS CloudOps as **One Architecture** connecting three continuous stages under strict guardrails:

| Stage | Toolchain / AWS Services | Core Objective |
| :--- | :--- | :--- |
| **01. Build** | `Backstage` → `GitHub Actions` → `Terraform` → `ECR` → `ALB` → `ECS Fargate` | Standardize self-service **golden paths** so teams ship securely without reinventing pipelines. |
| **02. Break** | `Steady state` → `Hypothesis` → Controlled experiment via **AWS FIS** | Prove resilience rather than assuming it—for example, using **AWS Fault Injection Service** to stop one running ECS task behind an ALB and observing how ECS automatically spins up a replacement. |
| **03. Heal** | **Detect** (`CloudWatch Alarm`) → **Decide** (`EventBridge` + `Step Functions`) → **Act** (`Lambda` + `SSM Automation`) → **Verify** (`Health checks` + `SLO`) | Close the loop automatically when error rates spike (e.g., Payment Service alerts) and confirm recovery against SLOs. |
| **Guardrails** | **Least Privilege**, **Human Approval**, **Audit Trail** | Keep automation safe, accountable, and traceable. |

The takeaway was concise and memorable: **1. Standardize** (*self-service golden paths*), **2. Prove** (*break it on purpose, safely*), and **3. Automate** (*observe, then self-heal*).

---

#### Part 2 — Multi-Account Isolation & Centralized Network Inspection
Contrasting a single student lab account against an enterprise banking environment, the second talk showed why banks allocate a dedicated AWS account to each business domain (`Mobile App`, `Payments`, `Fraud`, `Lending`, `Data`) to contain blast radius.

To inspect east-west and north-south traffic without duplicating firewall appliances in every account, all spoke accounts route through **AWS Transit Gateway** into a shared **Inspection VPC**, where a **GWLB Endpoint** forwards flows to a **Gateway Load Balancer (GWLB)** that horizontally spreads traffic across a fleet of firewalls (`firewall 1`, `firewall 2`, `firewall 3`).

---

#### Part 3 — "Sập hay Sống?" Interactive High Availability Deep Dive (*Đỗ Hoàng Hiếu*)
The closing mini-game challenged the audience to predict whether an architecture survives losing an entire Availability Zone. Even when a workload includes all six textbook HA building blocks—**VPC across 2 AZs**, **ALB**, **Auto Scaling**, **RDS Multi-AZ**, **Parameter Store**, and **Route 53 DNS failover**—it still faces three progressively harder failure modes:

1. **Single-instance failure:** Caught immediately by health checks.
2. **Full Availability Zone outage:** Multiple components fail simultaneously.
3. **Gray failure (*Lỗi xám*):** Degraded behavior that *still passes* basic health checks.

Before picking an architecture, teams need to anchor on the **Math of HA**—and remember that **MTTR** is usually the cheapest lever to optimize:

| Metric | Meaning | Practical Example |
| :--- | :--- | :--- |
| **RTO** | Maximum acceptable recovery time | How long the service can stay down |
| **RPO** | Maximum acceptable data loss (measured in time) | Backup / replication lag window |
| **SLO** | Internal availability target | e.g., `99.9%` availability |
| **Error Budget** | `1 - SLO` allowable downtime window | `99.9% SLO ≈ 43.2 minutes / 30 days` |

A concrete failure chain that stuck with me was the **Health Check Anti-Pattern**:
> `/health` queries the database → DB slows down for 20 minutes → `/health` fails on every healthy EC2 instance → Auto Scaling gradually replaces the entire fleet → **even after the DB recovers, the application is still down**.

---

### 3. Attendance Photo

![CloudOps Workshop Attendance](/images/4-EventParticipated/4.1-Event1/event1_checkin.jpg)

---

### 4. Applying These Lessons to Our GHN Project

* While managing our team's 5-stack **AWS CDK** deployment, the *Build–Break–Heal* flow reminded me why we stick to least-privilege IAM roles, wire up CloudWatch alarms and SNS alerts early, and actually run controlled chaos tests (`TC-01` → `TC-06`) instead of just assuming our pipeline will survive out-of-order or dropped events.
* The `/health`-to-DB anti-pattern is also something I want to carry into future projects: keep service health checks decoupled from downstream storage latency so a temporary database slowdown doesn't trigger cascading compute replacements.
