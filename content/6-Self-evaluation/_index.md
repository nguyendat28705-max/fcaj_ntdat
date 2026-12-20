---
title: "Self-Assessment"
date: 2026-12-20
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

During my 12-week internship in the **Workforce Bootcamp - First Cloud AI Journey (FCAJ)** program at **Amazon Web Services Vietnam** (**01/10/2026** to **01/01/2027**), I got hands-on experience with **AWS Serverless & Data Engineering** services and took on technical coordination for a full team project for the first time.

On the 5-member **GHN Logistics Analytics Platform** team, I worked as **Member 1 (Tech Lead & Webhook Ingestion)**. For the shared development setup, I built the local **Docker Compose** harness (**LocalStack**, **MinIO**, **Iceberg REST Catalog**, and **Trino**) along with resource init scripts and a local webhook test server so each teammate could develop and test independently before deploying to AWS.

For the ingestion module, I implemented the **Webhook-first** pipeline using **API Gateway**, **Webhook Receiver Lambda** (supporting **HMAC-SHA256** and shared-token verification), **S3 Raw** backup, **DynamoDB Watchlist**, and **SQS FIFO**. I also built the daily **03:00 AM Reconciliation Job** with a DynamoDB **Fencing Lease** and `business_hash` short-circuiting so missed events could be recovered without duplicate writes.

As Tech Lead, I maintained the **AWS CDK (Python)** infrastructure—including `IngestionStack` and cross-stack updates to unify local/AWS configs, remove unused legacy streaming components, adjust Lambda concurrency for low-quota accounts, and tighten IAM least-privilege roles. Once the modules came together, I packaged and deployed all 5 stacks to **AWS** (`cdk deploy --all`, Secrets Manager setup, and end-to-end cloud verification) and cleaned up the AWS resources after the project wrapped up.

Looking back, beyond technical skills, the internship taught me a lot about weighing architectural trade-offs, coordinating across independent modules, keeping code quality consistent, and working around real AWS deployment constraints.

Here is my self-assessment across each criterion for the internship:

| No. | Criteria | Description | Good | Fair | Average |
| --- | :--- | :--- | :---: | :---: | :---: |
| 1 | **Professional knowledge & skills** | Applied AWS serverless services (API Gateway, Lambda, SQS FIFO, DynamoDB, S3, EventBridge, Secrets Manager), AWS CDK (Python), Docker/LocalStack, and AWS deployment workflows in a real project | - | X | - |
| 2 | **Ability to learn** | Picked up AWS CDK patterns, serverless data lakehouse concepts, distributed locking (Fencing Lease), and basic cloud operations quickly | X | - | - |
| 3 | **Proactiveness** | Took the initiative to build the local Docker harness, unify local/AWS configs, fix CDK quota/type issues, and write deployment and cleanup docs | X | - | - |
| 4 | **Sense of responsibility** | Followed through on the ingestion module, shared infrastructure, AWS deployment, and post-project resource cleanup | X | - | - |
| 5 | **Discipline** | Kept up with team timelines, Git/PR workflows, linting/type-checking (`ruff`, `mypy`), and security rules (no hardcoded secrets) | X | - | - |
| 6 | **Progressive mindset** | Acted on feedback from mentors and teammates to improve CDK stacks, IAM least-privilege permissions, and operational docs | X | - | - |
| 7 | **Communication** | Shared architecture updates, cross-module data contracts, and debugging steps clearly with teammates and mentors | X | - | - |
| 8 | **Teamwork** | Coordinated integration across 5 independent modules (Ingestion, Serving, Lakehouse, Security, QA/BI) and helped teammates troubleshoot local and AWS issues | - | X | - |
| 9 | **Professional conduct** | Maintained respect, honesty, accountability, and a cooperative attitude throughout the internship | X | - | - |
| 10 | **Problem-solving skills** | Debugged local/AWS environment mismatches, distributed reconciliation race conditions (Fencing Lease), Lambda concurrency limits, and CDK stack dependencies | X | - | - |
| 11 | **Contribution to project/team** | Delivered the local Docker harness, Webhook Ingestion & Reconciliation pipeline, `IngestionStack` and cross-stack CDK setup, full 5-stack AWS deployment, and cleanup verification | X | - | - |
| 12 | **Overall** | Overall self-assessment across the internship | X | - | - |

---

### Areas for Improvement

* **Production operations & FinOps:** I still need more hands-on practice with CloudWatch monitoring, auditing least-privilege IAM policies, planning around service quotas, and keeping costs under control on larger workloads.
* **Cross-module coordination during releases:** When several teammates work in parallel and merge toward an AWS deployment, I want to sync progress earlier, balance code reviews better, and use clearer handoff checklists.
* **Technical communication & presentation:** I want to get better at explaining architectural trade-offs, system designs, and incident steps concisely and confidently in both Vietnamese and English.
