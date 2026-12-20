---
title: "AWS CDK Deployment & Operations Runbook"
date: 2026-11-15
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

### 1. Deploying the 5 CDK Stacks

Once everything works locally, you can deploy the exact same architecture to your AWS account in 3 steps using AWS CDK:

1. **Validate environment and package Lambda functions (ARM64):**
```bash
python3 scripts/validate_env.py
python3 scripts/build_lambdas.py --arch arm64
```

2. **Synthesize and deploy all 5 stacks (Base, Ingestion, Processing, Analytics, Monitoring):**
```bash
cd cdk
cdk synth --all --quiet -c "alert_email=<email>"
cdk deploy --all -c "alert_email=<email>"
cd ..
```

3. **Store secrets in AWS Secrets Manager (never in Git) and initialize Athena Iceberg tables:**
```bash
aws secretsmanager put-secret-value \
  --secret-id ghn-analytics-dev-ingestion-ghn-api \
  --secret-string '{"token":"<GHN_API_TOKEN>"}'

python3 scripts/init_lakehouse_local.py --env aws --bucket <DataBucketName>
python3 scripts/sync_dimensions.py --target athena
```

![AWS CloudFormation 5 CDK Stacks CREATE_COMPLETE](/images/5-Workshop/aws-console-cloudformation.png)

---

### 2. Automation & Monitoring

After deployment, scheduled workflows and monitoring run automatically in the background so you don't have to trigger curation or check logs manually:

* **AWS Step Functions:**
  * **Curation State Machine:** Runs hourly at minute :15 (skipping 02:00 ICT) to process Staging → Silver → Gold.
  * **Maintenance State Machine:** Runs daily at 02:00 ICT to clean Staging (>7 days), Quarantine (>30 days), and compact Silver & Gold Iceberg tables.
* **Amazon CloudWatch:** Tracks 12 Alarms (`OK`) and the `GHN-Pipeline-Ops` Dashboard (`6.68K` webhook invocations, `6.66K` processor runs, `0` errors) wired to SNS email alerts and an AWS Monthly Budget.

![Amazon CloudWatch Alarms OK](/images/5-Workshop/aws-console-cloudwatch-alarms.png)

![Amazon CloudWatch Dashboard GHN-Pipeline-Ops](/images/5-Workshop/aws-console-cloudwatch-dashboard.png)

---

### 3. DLQ Replay & Backfill Operations

If an alarm ever fires because of failed messages or missing historical orders, use these runbook commands to safely inspect, replay, or backfill data:

```bash
# Inspect DLQ safely with PII masked (--dry-run), then replay or quarantine poison pills
python3 scripts/replay_dlq.py <DLQ_URL> --dry-run
python3 scripts/replay_dlq.py <DLQ_URL> --target-queue-url <WEBHOOK_FIFO_URL> --limit 100
python3 scripts/replay_dlq.py <DLQ_URL> --quarantine --bucket <RAW_BUCKET>

# Backfill specific orders over the last 7 days
python3 scripts/backfill.py --days 7 --codes ORDER1,ORDER2
```

When you are done testing or presenting the demo on AWS, head over to **Section 5.6** to remove all cloud and local resources cleanly and avoid ongoing charges.
