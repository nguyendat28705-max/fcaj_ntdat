---
title: "Resource Cleanup"
date: 2026-11-15
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

After finishing testing or demo sessions, follow the steps below to remove all AWS and local Docker resources cleanly so you don't run into unexpected charges.

> **Important:** Storage and security resources in CDK (S3 Buckets, DynamoDB Tables, KMS CMKs, SQS DLQs, and Secrets Manager) use a **Retain** policy to protect production data. Running `cdk destroy --all` only removes compute resources — remember to complete **Step 2** below for full cleanup.

---

### Part A — AWS Resource Cleanup

#### 1. Destroy All 5 AWS CDK Stacks

Start by tearing down the 5 CloudFormation stacks deployed in Section 5.5:

```bash
export AWS_DEFAULT_REGION="ap-southeast-1"
export PROJECT="ghn-analytics"
export ENV_NAME="dev"

cd cdk
cdk destroy --all --force -c alert_email="<your-email>"
cd ..
```

*(On Windows PowerShell, use `cdk.cmd` instead of `cdk`.)*

![AWS CloudFormation Cleanup DELETE_COMPLETE](/images/5-Workshop/aws-console-cleanup-cfn.png)

#### 2. Remove Retained Resources

Next, manually clean up the stateful resources that CDK kept due to the `Retain` policy:

* **S3 Buckets (raw, curated, athena-results):** Empty objects, clear object versions/delete markers if Versioning is enabled, and remove the buckets:
```bash
aws s3 ls | grep "${PROJECT}-${ENV_NAME}"
aws s3 rm s3://<BUCKET_NAME> --recursive
aws s3 rb s3://<BUCKET_NAME> --force
```
*(If a bucket has Versioning enabled, delete object versions and delete markers via `aws s3api list-object-versions` + `delete-objects` before `aws s3 rb`.)*

* **DynamoDB Tables & SQS DLQs:**
```bash
aws dynamodb list-tables --query "TableNames[?contains(@, '${PROJECT}-${ENV_NAME}')]" --output text
aws dynamodb delete-table --table-name <TABLE_NAME>

aws sqs list-queues --queue-name-prefix "${PROJECT}-${ENV_NAME}" --output text
aws sqs delete-queue --queue-url <QUEUE_URL>
```

* **Secrets Manager & KMS CMK (prevents monthly fees):**
```bash
aws secretsmanager list-secrets --query "SecretList[?contains(Name, '${PROJECT}-${ENV_NAME}')].Name" --output text
aws secretsmanager delete-secret --secret-id <SECRET_NAME> --force-delete-without-recovery

aws kms list-aliases --query "Aliases[?contains(AliasName, '${PROJECT}')].[AliasName,TargetKeyId]" --output table
aws kms schedule-key-deletion --key-id <KEY_ID> --pending-window-in-days 7
```

* **Glue Database & Lambda CloudWatch Log Groups:**
```bash
aws glue delete-database --name ghn_analytics 2>/dev/null || true

for lg in $(aws logs describe-log-groups \
  --log-group-name-prefix "/aws/lambda/${PROJECT}-${ENV_NAME}" \
  --query "logGroups[].logGroupName" --output text); do
  aws logs delete-log-group --log-group-name "$lg"
done
```

#### 3. Cancel Amazon QuickSight (If Enabled for Demo)

Amazon QuickSight (~$24/Author/month) is managed outside CDK. Open **QuickSight Console → Manage QuickSight → Account settings → Manage**, turn off account termination protection, and cancel the Author subscription or delete the demo account.

#### 4. Verify AWS Billing

After 24 hours, check **AWS Billing & Cost Management → Cost Explorer** to confirm zero ongoing charges.

![AWS Billing Verification after Cleanup](/images/5-Workshop/aws-console-cleanup-billing.png)

![AWS Credits Remaining Verification](/images/5-Workshop/aws-console-cleanup-credits.jpg)

---

### Part B — Local Docker Cleanup

Stop all 4 local containers (LocalStack, MinIO, Iceberg REST, Trino), remove volumes, and clear temporary build/test caches:

```bash
docker compose down -v
rm -rf build/ cdk.out/ cdk/cdk.out/ .pytest_cache/ coverage.xml
```
