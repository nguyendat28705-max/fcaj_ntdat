---
title: "Dọn dẹp tài nguyên"
date: 2026-11-15
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

Sau khi hoàn thành kiểm thử hoặc kết thúc buổi demo, hãy làm theo các bước dưới đây để thu hồi sạch toàn bộ tài nguyên trên AWS và Docker Local, tránh phát sinh chi phí ngoài ý muốn.

> **Lưu ý quan trọng:** Các tài nguyên lưu trữ và bảo mật quan trọng trong CDK (S3 Buckets, DynamoDB Tables, KMS CMKs, SQS DLQs và Secrets Manager) được cấu hình giữ lại (**Retain**) để bảo vệ dữ liệu. Do đó, lệnh hủy CDK chỉ xóa phần tính toán — bạn cần làm thêm **Bước 2** để dọn sạch phần còn lại.

---

### Phần A — Dọn dẹp tài nguyên trên AWS

#### 1. Hủy toàn bộ 5 Stack AWS CDK

Trước tiên, gỡ toàn bộ 5 stack CloudFormation đã triển khai ở Phần 5.5:

```bash
export AWS_DEFAULT_REGION="ap-southeast-1"
export PROJECT="ghn-analytics"
export ENV_NAME="dev"

cd cdk
cdk destroy --all --force -c alert_email="<your-email>"
cd ..
```

*(Nếu dùng PowerShell trên Windows, thay `cdk` bằng `cdk.cmd`.)*

![AWS CloudFormation Cleanup DELETE_COMPLETE](/images/5-Workshop/aws-console-cleanup-cfn.png)

#### 2. Xóa các tài nguyên được giữ lại (Retain)

Tiếp theo, xóa thủ công các tài nguyên lưu trữ và bảo mật được CDK giữ lại theo chính sách `Retain`:

* **S3 Buckets (raw, curated, athena-results):** Làm rỗng dữ liệu và xóa bucket:
```bash
aws s3 ls | grep "${PROJECT}-${ENV_NAME}"
aws s3 rm s3://<BUCKET_NAME> --recursive
aws s3 rb s3://<BUCKET_NAME> --force
```
*(Nếu bucket có bật Versioning, cần xóa thêm Object Versions và Delete Markers bằng `aws s3api list-object-versions` + `delete-objects` trước khi xóa bucket.)*

* **Bảng DynamoDB & Hàng đợi SQS DLQ:**
```bash
aws dynamodb list-tables --query "TableNames[?contains(@, '${PROJECT}-${ENV_NAME}')]" --output text
aws dynamodb delete-table --table-name <TABLE_NAME>

aws sqs list-queues --queue-name-prefix "${PROJECT}-${ENV_NAME}" --output text
aws sqs delete-queue --queue-url <QUEUE_URL>
```

* **Secrets Manager & Khóa AWS KMS CMK (tránh phí duy trì hằng tháng):**
```bash
aws secretsmanager list-secrets --query "SecretList[?contains(Name, '${PROJECT}-${ENV_NAME}')].Name" --output text
aws secretsmanager delete-secret --secret-id <SECRET_NAME> --force-delete-without-recovery

aws kms list-aliases --query "Aliases[?contains(AliasName, '${PROJECT}')].[AliasName,TargetKeyId]" --output table
aws kms schedule-key-deletion --key-id <KEY_ID> --pending-window-in-days 7
```

* **Glue Database & CloudWatch Log Groups của Lambda:**
```bash
aws glue delete-database --name ghn_analytics 2>/dev/null || true

for lg in $(aws logs describe-log-groups \
  --log-group-name-prefix "/aws/lambda/${PROJECT}-${ENV_NAME}" \
  --query "logGroups[].logGroupName" --output text); do
  aws logs delete-log-group --log-group-name "$lg"
done
```

#### 3. Hủy Amazon QuickSight (Nếu đã kích hoạt để demo)

Amazon QuickSight (~$24/Author/tháng) nằm ngoài CDK stack. Mở **QuickSight Console → Manage QuickSight → Account settings → Manage**, tắt bảo vệ xóa tài khoản và hủy gói Author hoặc xóa tài khoản demo.

#### 4. Kiểm tra lại AWS Billing

Sau 24 giờ, mở **AWS Billing & Cost Management → Cost Explorer** để xác nhận không còn chi phí phát sinh.

![Kiểm tra AWS Billing sau khi dọn dẹp](/images/5-Workshop/aws-console-cleanup-billing.png)

![Kiểm tra AWS Credits còn lại](/images/5-Workshop/aws-console-cleanup-credits.jpg)

---

### Phần B — Dọn dẹp môi trường Docker Local

Dừng toàn bộ 4 container (LocalStack, MinIO, Iceberg REST, Trino), xóa volume dữ liệu tạm và dọn thư mục build/cache:

```bash
docker compose down -v
rm -rf build/ cdk.out/ cdk/cdk.out/ .pytest_cache/ coverage.xml
```
