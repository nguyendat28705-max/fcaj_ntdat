---
title: "Week 12 Worklog"
date: 2026-12-23
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

> **Week 12:** Dec 17, 2026 – Dec 23, 2026 | **Focus:** AWS Staging Deploy (`ap-southeast-1`), QuickSight IAM & Verification, Cleanup Evidence, AWS Event (`Dec 19`) & Hugo Report Wrap-Up
> **Main Tech / Labs:** `build_lambdas.py --arch arm64`, `cdk deploy --all`, AWS Secrets Manager, Step Functions `CurationStateMachine`, Amazon Athena v3, Amazon QuickSight IAM, `docs/cleanup.md`, Hugo

Final week of the 3-month internship. As Tech Lead, I led the deployment of all 5 CDK stacks for **GHN Logistics Analytics Platform** to real AWS in `ap-southeast-1`, verified the end-to-end pipeline through QuickSight, and ran the post-project AWS clean-up. Over the weekend I attended our second December community event on `Dec 19`, then wrapped up the Hugo internship report for final defense.

### Daily Log

#### Thu, Dec 17 — Building `arm64` Lambdas & Deploying All 5 CDK Stacks to `ap-southeast-1`
- Checked account identity and Lambda limits (`aws sts get-caller-identity`, `aws lambda get-account-settings`), ran `python scripts/validate_env.py`, and packaged both Lambda bundles with `python scripts/build_lambdas.py --arch arm64`.
- Added a least-privilege **QuickSight Gold IAM role** in CDK and tuned Lambda concurrency settings, then ran `cdk.cmd synth --all --quiet`, `cdk.cmd diff`, and `cdk.cmd deploy --all -c "alert_email=<email>"` across all 5 stacks (`base`, `ingestion`, `processing`, `analytics`, `monitoring`) and confirmed the SNS alert email subscription.
- Populated `GhnApiSecretArn` and `WebhookSecretArn` in AWS Secrets Manager.
> *Snag:* First `cdk deploy --all` failed because `ap-southeast-1` was not bootstrapped yet; ran `cdk bootstrap aws://<ACCOUNT>/ap-southeast-1` before re-running deploy.

#### Fri, Dec 18 — Initializing AWS Athena Iceberg, E2E Test & Clean-Up Evidence
- Initialized Iceberg tables and masked views on AWS using `python scripts/init_lakehouse_local.py --env aws --bucket <DataBucketName>`, then loaded dimension tables via `python scripts/sync_dimensions.py --target athena`.
- Ran a full manual E2E check before enabling automated schedules: sent webhooks via API Gateway (and `ngrok` tunnel test with GHN Staging Portal) -> verified S3 `raw/` & SQS FIFO -> confirmed sub-15ms lookup in DynamoDB `orders` -> triggered Step Functions `CurationStateMachineArn` -> verified `quicksight/kpi_queries.sql` against `orders_masked` and Gold tables in **Amazon QuickSight**.
- After capturing all AWS Console evidence, verified the full teardown procedure (`cdk destroy --all` plus `RETAIN` S3/KMS/LogGroup cleanup commands), fixed edge cases in `docs/cleanup.md`, and embedded CloudFormation, Billing, and AWS Credits clean-up screenshots.
> *Snag:* `init_lakehouse_local.py --env aws` threw a `location mismatch` error because an old test Iceberg table in Glue Data Catalog still pointed to a previous bucket; dropped the stale table and re-initialized from scratch.

#### Sat, Dec 19 `[AWS Event]` — Attending AWS Community Event (Event 2)
- Checked in to the second December AWS community event.
- Listened to sessions on Cloud & AI trends and early-career engineering advice, and caught up with other FCAJ interns and AWS User Group members before wrapping up the term.

#### Sun, Dec 20
- Organized event notes and double-checked `5-Workshop` and `docs/cleanup.md` to confirm zero idle resources remain running on AWS.

#### Mon, Dec 21 — Finalizing Module 1 Docs & Updating Hugo Report Sections
- Polished `docs/modules/01-ingestion-webhook.md`, `docs/local-webhook-guide.md`, and `docs/runbook.md` in the `aws-workshop` repo.
- Finished updating all sections of the Hugo internship report: **1-Worklog** (all 12 weeks in VI/EN), **3-BlogsPosted**, **4-EventParticipated**, **5-Workshop**, **6-Self-evaluation**, and **7-Feedback**.

#### Tue, Dec 22 — Checking Hugo Builds & Team Demo Rehearsal
- Tested both Vietnamese and English views via `hugo server -D` and `hugo --cleanDestinationDir`, ensured `buildFuture = true` in `config.toml` renders late-December entries, and fixed minor markdown/link issues.
- Rehearsed the end-to-end team demo with all 5 members and aligned speaking order for the defense.

#### Wed, Dec 23 — Final Defense Slides & 12-Week Wrap-Up
- Finalized presentation slides covering the **GHN Logistics Analytics Platform** architecture, focusing my Tech Lead & Module 1 part on the Dual-Path Serverless design, Webhook-first Ingestion + SQS FIFO + 03:00 AM Reconciliation with Fencing Lease, and 5-stack AWS CDK deployment & clean-up.
- Checked AWS Billing / Cost Explorer to confirm spend stayed comfortably within our internship credit budget and locked the final report for mentor defense.

### End-of-Week Wrap-Up
- [x] Deployed all 5 CDK stacks for **GHN Logistics Analytics Platform** to AWS `ap-southeast-1`, verified the E2E flow into QuickSight, and documented full AWS resource clean-up evidence.
- [x] Attended the second December AWS community event (`Dec 19`).
- [x] Completed the bilingual Hugo internship report, verified the Hugo build, and finalized demo slides for the FCAJ defense.

**References:**
- [AWS CDK Deployment & Bootstrapping](https://docs.aws.amazon.com/cdk/v2/guide/bootstrapping.html)
- [Amazon QuickSight with Amazon Athena](https://docs.aws.amazon.com/quicksight/latest/user/create-a-data-set-athena.html)
- Project docs: `README.md`, `docs/cleanup.md`, `docs/modules/01-ingestion-webhook.md`
