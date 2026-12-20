---
title: "Triển khai AWS CDK & Sổ tay vận hành"
date: 2026-11-15
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

### 1. Triển khai 5 Stack AWS CDK

Khi mọi bước kiểm thử ở local đã đạt, bạn có thể đưa toàn bộ kiến trúc này lên tài khoản AWS thật qua 3 bước với AWS CDK:

1. **Kiểm tra biến môi trường và đóng gói mã nguồn Lambda (ARM64):**
```bash
python3 scripts/validate_env.py
python3 scripts/build_lambdas.py --arch arm64
```

2. **Biên dịch và triển khai đồng bộ 5 stack (Base, Ingestion, Processing, Analytics, Monitoring):**
```bash
cd cdk
cdk synth --all --quiet -c "alert_email=<email>"
cdk deploy --all -c "alert_email=<email>"
cd ..
```

3. **Nạp token bí mật vào AWS Secrets Manager (không lưu trong Git) và khởi tạo bảng Iceberg trên Athena:**
```bash
aws secretsmanager put-secret-value \
  --secret-id ghn-analytics-dev-ingestion-ghn-api \
  --secret-string '{"token":"<GHN_API_TOKEN>"}'

python3 scripts/init_lakehouse_local.py --env aws --bucket <DataBucketName>
python3 scripts/sync_dimensions.py --target athena
```

![AWS CloudFormation 5 CDK Stacks CREATE_COMPLETE](/images/5-Workshop/aws-console-cloudformation.png)

---

### 2. Tự động hóa & Giám sát hệ thống

Sau khi deploy xong, lịch chạy tổng hợp dữ liệu và giám sát sẽ vận hành tự động mà không cần can thiệp thủ công:

* **AWS Step Functions:**
  * **Curation State Machine:** Chạy mỗi giờ vào phút :15 (né 02:00 ICT) để xử lý Staging → Silver → Gold.
  * **Maintenance State Machine:** Chạy hằng ngày lúc 02:00 ICT để dọn Staging (>7 ngày), Quarantine (>30 ngày) và nén file cho các bảng Silver & Gold.
* **Amazon CloudWatch:** Gồm 12 cảnh báo trạng thái `OK` cùng Dashboard `GHN-Pipeline-Ops` theo dõi thời gian thực (`6.68K` lượt gọi webhook, `6.66K` lượt chạy processor, `0` lỗi) gửi cảnh báo qua SNS kèm giới hạn ngân sách hằng tháng.

![Amazon CloudWatch Alarms OK](/images/5-Workshop/aws-console-cloudwatch-alarms.png)

![Amazon CloudWatch Dashboard GHN-Pipeline-Ops](/images/5-Workshop/aws-console-cloudwatch-dashboard.png)

---

### 3. Xử lý DLQ & Nạp bù dữ liệu (Backfill)

Khi có cảnh báo bản tin lỗi rơi vào DLQ hoặc cần nạp bù lịch sử cho một số đơn hàng, bạn có thể dùng các lệnh vận hành dưới đây:

```bash
# Đọc trước bản tin lỗi trong DLQ (tự che PII), sau đó đẩy lại SQS FIFO hoặc cách ly poison-pill
python3 scripts/replay_dlq.py <DLQ_URL> --dry-run
python3 scripts/replay_dlq.py <DLQ_URL> --target-queue-url <WEBHOOK_FIFO_URL> --limit 100
python3 scripts/replay_dlq.py <DLQ_URL> --quarantine --bucket <RAW_BUCKET>

# Nạp bù lịch sử cho danh sách mã đơn trong 7 ngày gần nhất
python3 scripts/backfill.py --days 7 --codes ORDER1,ORDER2
```

Sau khi hoàn thành kiểm thử hoặc demo trên AWS, đừng quên sang **Phần 5.6** để dọn sạch toàn bộ tài nguyên cloud và Docker local, tránh phát sinh chi phí ngoài ý muốn.
