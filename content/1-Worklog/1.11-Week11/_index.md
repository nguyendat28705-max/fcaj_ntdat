---
title: "Week 11 Worklog"
date: 2026-12-16
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

> **Week 11:** Dec 10, 2026 – Dec 16, 2026 | **Focus:** AWS KMS, Secrets Manager, CDK Hardening, Chaos Tests (`TC-01` → `TC-06`), FinOps & AWS Event (`Dec 12`)
> **Main Tech / Labs:** AWS KMS (CMK), Secrets Manager, CloudWatch Alarms, SNS, AWS Budgets, `IngestionStack` & `MonitoringStack` CDK, `run_chaos_suite.py`, `reconcile_pipeline.py`, `replay_dlq.py`, `verify_bi_kpis.py`

This week our team brought all 5 modules together for security, resilience, and cost checks ahead of next week's AWS deployment. On Saturday `Dec 12`, I also checked in to the first of two end-of-term AWS community events.

### Daily Log

#### Thu, Dec 10 — Auditing AWS KMS & Secrets Manager across `BaseStack` & `IngestionStack`
- Reviewed `BaseStack` and `cdk/stacks/ingestion_stack.py` after wiring **AWS KMS Customer Managed Keys (CMK)** (annual rotation enabled) across S3 buckets and auditing encryption on DynamoDB and SQS FIFO.
- Checked Ingestor/Webhook/Reconciler Lambda IAM permissions and **AWS Secrets Manager** references (`GhnApiSecretArn`, `WebhookSecretArn`) so zero tokens or keys live in Git.
> *Snag:* Testing KMS on SQS FIFO revealed the Ingestor Lambda role was missing `kms:GenerateDataKey` when publishing to the encrypted queue; added explicit `key.grant_encrypt_decrypt(...)` grants in CDK.

#### Fri, Dec 11 — Hardening CDK Concurrency, `MonitoringStack` (CloudWatch, SNS) & FinOps
- Updated `cdk/cdk_constructs/lambda_function.py` to make `reserved_concurrent_executions` opt-in for low-quota AWS accounts and fixed a `mypy` return-type cast in `cdk/stacks/analytics_stack.py`.
- Reviewed `MonitoringStack`: set CloudWatch Logs retention to 14 days, configured **CloudWatch Alarms** on Webhook 5xx / Lambda errors and DLQ depth (`WebhookDLQ`, `IngestDLQ`, `ProcessingDLQ` > 0 sends an **SNS** email alert).
- Verified FinOps settings: **AWS Budgets** alert at 80% of our ~$40/month target, DynamoDB On-Demand, `arm64` Lambdas, 30-day S3 Raw lifecycle, and Athena `bytes_scanned_cutoff_per_query = 10 GB`.

#### Sat, Dec 12 `[AWS Event]` — Attending AWS Community Event (Event 1)
- Checked in to the AWS community event for students and FCAJ interns.
- Listened to practitioners talk about real-world Cloud/Data architectures, cost discipline, and common pitfalls when moving from local prototypes to production AWS accounts.
- Chatted with other intern teams about how they structured their Hugo reports and final demos.

#### Sun, Dec 13
- Rested and organized notes from Saturday's event for section `4-EventParticipated`.

#### Mon, Dec 14 — Coordinating All 6 Chaos Tests (`TC-01` → `TC-06`)
- Worked with Member 5 and the team running `scripts/run_chaos_suite.py` on the local Docker stack (LocalStack + MinIO + Trino) across all 5 modules:
  - `TC-01`: SQS FIFO per-order ordering from Module 1 Webhook Receiver through downstream processing.
  - `TC-02`: failed delivery attempt 1 followed by redelivery attempt 2 -> `delivered`.
  - `TC-03`: terminal `delivered` order blocks clock-skewed late `delivering` event.
  - `TC-04`: replaying Bronze files keeps `silver.order_events` idempotent.
  - `TC-05`: exploding historical `log` arrays into individual event rows.
  - `TC-06`: verifying `MERGE INTO` compatibility between Trino and Athena v3.
> *Snag:* `TC-03` with `scripts/simulate_webhook.py` uncovered a timezone mismatch between `+07:00` ISO strings and UTC `Z` timestamps; aligned UTC ISO-8601 normalization between Module 1 (`normaliser.py`) and Module 2 (`transformer.py`).

#### Tue, Dec 15 — 3-Layer Reconciliation (`reconcile_pipeline.py`) & `replay_dlq.py`
- Generated a 60-day realistic dataset (~13,600 orders / ~30,000 events) via `scripts/generate_realistic_dataset.py` and ran `scripts/reconcile_pipeline.py` to match counts, final statuses, and MD5 checksums across Source -> DynamoDB -> Iceberg.
- Tested operational recovery from `docs/runbook.md` using `scripts/replay_dlq.py --dry-run` and `--quarantine` for poison-pill isolation.
> *Snag:* Running the 60-day batch with LocalStack + Trino + MinIO together exhausted laptop RAM and killed Trino; adjusted Docker Desktop memory limits and ran it in smaller date chunks.

#### Wed, Dec 16 — Verifying 7 BI KPIs (`verify_bi_kpis.py`) & Pre-Deploy Freeze
- Ran `scripts/verify_bi_kpis.py` against Gold/`orders_masked` for **Amazon QuickSight** (FADR, Return Rate, OTDR, Lead Time, Shop Leaderboard, Route Heatmap, SLA %), confirming 0 PII leaks.
- Ran `python scripts/validate_env.py`, `ruff`, `mypy`, and the full `pytest` suite to freeze the codebase for Week 12 AWS deployment.

### End-of-Week Wrap-Up
- [x] Finalized KMS CMK grants, Secrets Manager, opt-in Lambda concurrency, CloudWatch Alarms / SNS, and AWS Budgets across all 5 CDK stacks.
- [x] Passed 6/6 Chaos Tests (`TC-01` → `TC-06`), 100% 3-layer checksum match via `reconcile_pipeline.py`, and 7 BI KPIs (0 PII) via `verify_bi_kpis.py`.
- [x] Attended the `Dec 12` AWS community event and documented takeaways.

**Next week:** Build `arm64` Lambda bundles, deploy all 5 CDK stacks to AWS `ap-southeast-1`, initialize Athena Iceberg & QuickSight, capture deployment & clean-up evidence, attend the second AWS event (`Dec 19`), and wrap up the Hugo report for final defense.

**References:**
- [AWS KMS Developer Guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)
- [AWS Well-Architected Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html)
- Project docs: `docs/modules/01-ingestion-webhook.md`, `docs/modules/05-chaos-testing-bi.md`, `docs/runbook.md`
