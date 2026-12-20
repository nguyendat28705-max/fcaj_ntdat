---
title: "Week 8 Worklog"
date: 2026-11-25
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

> **Week 8:** Nov 19, 2026 – Nov 25, 2026 | **Focus:** AWS CDK (Python), 5-Stack Infra Layout, Docker Local Harness & Finalizing the GHN Proposal
> **Main Tech / Labs:** AWS CDK (Python), CloudFormation, `cdk synth` / `cdk diff`, Docker Compose (LocalStack, MinIO, Iceberg REST, Trino), GHN API/Webhook Contract, 5-Stack Architecture (`Base`, `Ingestion`, `Processing`, `Analytics`, `Monitoring`)

This week moved from study into our actual team project (**Team HelloWorld**). Stepping into the **Tech Lead (Member 1)** role, I set up the **AWS CDK (Python)** 5-stack layout and Docker local harness, then met at the AWS office on Fri Nov 20 to lock down our proposal with the mentor. I spent the rest of the week finalizing data contracts and `IngestionStack` so all five members can code in parallel.

### Daily Log

#### Thu, Nov 19 — Designing the 5-Stack AWS CDK Layout & Docker Local Harness
- Installed `aws-cdk` CLI and `aws-cdk-lib` for Python, organizing `cdk/app.py` into 5 separate stacks and removing the legacy Streaming stack (Kinesis/Firehose) so the codebase matches our serverless Athena/Iceberg target architecture:
  - `BaseStack`: shared S3 data bucket (`raw/`, `bronze/`, `silver/`, `gold/`), Athena results bucket, KMS CMK, Watchlist table, base IAM, and optional `with_vpc`.
  - `IngestionStack`: API Gateway, `WebhookReceiver` / `Reconciler` / `MasterData` Lambdas, Secrets Manager, EventBridge rules, `WebhookQueue.fifo` + DLQs, and `ReconciliationState` table.
  - `ProcessingStack`: Processor Lambda, DynamoDB `orders` table, `ProcessingDLQ`.
  - `AnalyticsStack`: Glue Data Catalog, Athena Workgroup, Step Functions `CurationStateMachine`.
  - `MonitoringStack`: CloudWatch Dashboard, Alarms, SNS, AWS Budget.
- Configured `docker-compose.yml` (LocalStack, MinIO, Iceberg REST, Trino) with healthchecks and updated `scripts/init_local_env.py` + `docker/trino/etc/catalog/iceberg.properties` so everyone can spin up a full local environment with one command.
> *Snag:* PowerShell script execution policy blocked plain `cdk synth`, so I switched to calling `cdk.cmd synth --all --quiet` directly.

#### Fri, Nov 20 `[AWS Office]` — Finalizing GHN Logistics Analytics Proposal
- Met all 5 teammates at Bitexco and walked the mentor through our proposal:
  1. **Webhook-first + 03:00 AM daily reconciliation:** avoids polling 60,000-90,000 open orders every 5 minutes and hitting GHN API HTTP 429 limits.
  2. **Dual-path:** DynamoDB for < 15ms operational lookups; S3 Bronze -> Apache Iceberg Silver/Gold for Athena v3 BI analytics.
  3. **Budget:** ~$40/month (including 1 QuickSight Author), comfortably within our $200 AWS credit.
- Split 5 independent domains: **me as Member 1 (Tech Lead & Module 1: Ingestion, Local Harness, Webhook & Reconciliation)**, Member 2 (Real-time Serving, Lambda Processor & Two-Level State Machine), Member 3 (Iceberg Lakehouse), Member 4 (Security & PII under Law 91/2025/QH15), Member 5 (Chaos Testing, Simulator & QuickSight BI).

#### Sat - Sun, Nov 21 - Nov 22
- Weekend break, plus reviewing GHN Open API (`v2/shipping-order/detail`) and Webhook callback docs (`create`, `switch_status`, `update_weight`) to map PascalCase fields, auth headers, and missing `CreatedDate` edge cases.

#### Mon, Nov 23 — Locking Cross-Module Data Contracts (`docs/data-contracts.md`)
- Worked with the team to lock down the data contracts across Module 1 -> Module 2 -> Module 3 in `docs/data-contracts.md`:
  - **Module 1 input:** GHN HTTP `POST /webhook/ghn` callbacks and `v2/shipping-order/detail` responses for reconciliation/enrichment.
  - **Module 1 output:** immutable JSON backups in S3 `raw/webhook/YYYY-MM-DD/<order_code>_*.json`, open-order tracking in DynamoDB Watchlist (`pk = #WATCH`, `sk = <order_code>`), and normalized snake_case records pushed to **SQS FIFO** (`MessageGroupId = order_code`, `MessageDeduplicationId = sha256(...)`).
  - Verified downstream handoff requirements with Member 2 (DynamoDB `orders`) and Member 3 (Bronze -> Iceberg Silver/Gold).
> *Snag:* GHN webhook callbacks arrive in PascalCase (`OrderCode`, `Status`, `Time`) and often omit `CreatedDate`; we agreed that Module 1 normalizes keys to `snake_case` and enriches `created_at` from GHN Order Detail when missing so downstream modules receive a single consistent contract.

#### Tue, Nov 24 — Scaffolding `IngestionStack` & Lambda Packaging
- Updated `cdk/stacks/ingestion_stack.py` defining API Gateway, `WebhookReceiver` / `Reconciler` / `MasterData` `arm64` Lambdas, `WebhookQueue.fifo` + `WebhookDLQ`, `IngestDLQ`, `ReconciliationState` DynamoDB table, Secrets Manager secrets, and EventBridge schedules (disabled by default until manual cloud verification).
- Updated `scripts/build_lambdas.py` and `cdk/app.py` so Lambda packages (`build/lambda-ingestor`, `build/lambda-processor`) build smoothly before `cdk synth`.

#### Wed, Nov 25 — Verifying 5-Stack `cdk synth` & Updating Hugo Proposal
- Ran `cdk.cmd synth --all --quiet` and verified all 5 CloudFormation templates generated under `cdk.out/` with no circular dependencies.
- Updated section `2-Proposal` and Week 8 worklog in Hugo ahead of Module 1 implementation next week.

### End-of-Week Wrap-Up
- [x] Built the 5-stack AWS CDK (Python) layout, Docker Compose local harness, and verified `cdk.cmd synth --all`.
- [x] Finalized the **GHN Logistics Analytics Platform** proposal at the Nov 20 office session and took ownership of **Member 1 (Tech Lead & Module 1)**.
- [x] Locked down cross-module data contracts (`docs/data-contracts.md`) and `IngestionStack` for parallel team development.

**Next week:** Implement **Module 1** (`src/lambda/ingestor/webhook_handler.py`, `reconciler.py`, `watchlist.py`, `ghn_client.py`, `normaliser.py`, `validator.py`), add unit & integration tests, and demo the local webhook-to-SQS flow on LocalStack.

**References:**
- [AWS CDK v2 Developer Guide (Python)](https://docs.aws.amazon.com/cdk/v2/guide/work-with-cdk-python.html)
- [GHN API & Webhook Documentation](https://api.ghn.vn/home/docs/detail)
- Project docs: `docs/PROPOSAL.md`, `docs/data-contracts.md`, `docs/adr/004-webhook-first-over-polling.md`
