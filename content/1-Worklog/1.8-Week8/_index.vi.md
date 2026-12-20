---
title: "Worklog Tuần 8"
date: 2026-11-25
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

> **Tuần 8:** 19/11/2026 – 25/11/2026 | **Trọng tâm:** AWS CDK (Python), Chia 5 Stack Hạ tầng, Docker Local Harness & Chốt Proposal đồ án GHN Logistics Analytics Platform
> **Công nghệ / Lab chính:** AWS CDK (Python), CloudFormation, `cdk synth` / `cdk diff`, Docker Compose (LocalStack, MinIO, Iceberg REST, Trino), GHN API/Webhook Contract, Kiến trúc 5 Stack (`Base`, `Ingestion`, `Processing`, `Analytics`, `Monitoring`)

Tuần này mình chuyển hẳn sang giai đoạn làm đồ án thực tế cùng **Nhóm HelloWorld**. Đảm nhận vai trò **Tech Lead (Member 1)**, mình dựng khung hạ tầng 5 stack bằng **AWS CDK (Python)** cùng môi trường chạy thử Docker local, rồi lên văn phòng AWS hôm Thứ Sáu 20/11 để chốt Proposal với mentor. Những ngày còn lại, mình tập trung thống nhất Data Contract và dựng `IngestionStack` để cả 5 thành viên có thể code song song.

### Nhật ký từng ngày

#### Thứ Năm, 19/11 — Dựng cấu trúc 5 Stack AWS CDK (Python) & Docker Local Harness
- Cài `aws-cdk` CLI và `aws-cdk-lib` cho Python, tổ chức `cdk/app.py` thành 5 stack tách biệt và gỡ bỏ Streaming stack cũ (Kinesis/Firehose) để bám sát kiến trúc đích serverless Athena/Iceberg:
  - `BaseStack`: S3 data bucket dùng chung (`raw/`, `bronze/`, `silver/`, `gold/`), bucket Athena results, KMS CMK, bảng Watchlist, IAM nền và cờ `with_vpc`.
  - `IngestionStack`: API Gateway, các Lambda `WebhookReceiver` / `Reconciler` / `MasterData`, Secrets Manager, EventBridge rules, `WebhookQueue.fifo` + DLQ và bảng `ReconciliationState`.
  - `ProcessingStack`: Lambda Processor, bảng DynamoDB `orders`, `ProcessingDLQ`.
  - `AnalyticsStack`: Glue Data Catalog, Athena Workgroup, Step Functions `CurationStateMachine`.
  - `MonitoringStack`: CloudWatch Dashboard, Alarms, SNS, AWS Budget.
- Dựng file `docker-compose.yml` (LocalStack, MinIO, Iceberg REST, Trino) có đủ healthcheck, cập nhật `scripts/init_local_env.py` và `docker/trino/etc/catalog/iceberg.properties` để cả nhóm dựng môi trường local chỉ bằng một lệnh.
> *Vướng mắc:* Trên Windows PowerShell chạy `cdk synth` bị lỗi chính sách thực thi script, phải gọi trực tiếp `cdk.cmd synth --all --quiet` mới chạy ổn.

#### Thứ Sáu, 20/11 `[Văn phòng AWS]` — Họp nhóm chốt Proposal GHN Logistics Analytics Platform
- Lên văn phòng Bitexco họp đủ 5 thành viên nhóm HelloWorld và trình bày bản nháp Proposal với mentor:
  1. **Webhook-first + Reconciliation 03:00 sáng:** tránh polling 60.000-90.000 đơn mở mỗi 5 phút gây rate-limit HTTP 429 từ GHN API.
  2. **Dual-path:** DynamoDB phục vụ tra cứu vận hành < 15ms; S3 Bronze -> Apache Iceberg Silver/Gold phục vụ phân tích BI qua Athena v3.
  3. **Dự toán chi phí:** ~$40/tháng (tính cả 1 license QuickSight Author), nằm gọn trong $200 AWS Credit.
- Chia rõ 5 mảng độc lập: **mình nhận Member 1 (Tech Lead & Module 1: Ingestion, Local Harness, Webhook & Reconciliation)**, Member 2 (Real-time Serving, Lambda Processor & Two-Level State Machine), Member 3 (Iceberg Lakehouse), Member 4 (Security & PII theo Luật 91/2025/QH15), Member 5 (Chaos Test, Simulator & QuickSight BI).

#### Thứ Bảy - Chủ Nhật, 21/11 - 22/11
- Nghỉ cuối tuần, đọc kỹ tài liệu GHN Open API (`v2/shipping-order/detail`) và Webhook callback (`create`, `switch_status`, `update_weight`) để nắm rõ các trường PascalCase, cơ chế header xác thực và trường hợp callback thiếu `CreatedDate`.

#### Thứ Hai, 23/11 — Chốt Data Contract liên phân hệ (`docs/data-contracts.md`)
- Ngồi cùng cả nhóm chốt hợp đồng dữ liệu (`docs/data-contracts.md`) giữa Module 1 -> Module 2 -> Module 3:
  - **Đầu vào Module 1:** HTTP `POST /webhook/ghn` từ GHN (hoặc simulator) và API `v2/shipping-order/detail` khi đối soát / enrich dữ liệu.
  - **Đầu ra Module 1:** lưu nguyên bản JSON vào S3 `raw/webhook/YYYY-MM-DD/<order_code>_*.json`, đăng ký đơn mở vào DynamoDB Watchlist (`pk = #WATCH`, `sk = <order_code>`) và đẩy bản ghi đã chuẩn hóa `snake_case` vào **SQS FIFO** (`MessageGroupId = order_code`, `MessageDeduplicationId = sha256(...)`).
  - Khớp lại ranh giới bàn giao với Member 2 (DynamoDB `orders`) và Member 3 (Bronze -> Iceberg Silver/Gold).
> *Vướng mắc:* Payload webhook GHN trả về dạng PascalCase (`OrderCode`, `Status`, `Time`) và hay thiếu `CreatedDate`; nhóm mình thống nhất Module 1 sẽ chuẩn hóa sang `snake_case` và tự gọi enrich `created_at` từ Order Detail khi thiếu để các module phía sau dùng chung một contract thống nhất.

#### Thứ Ba, 24/11 — Dựng khung `IngestionStack` & script đóng gói Lambda
- Cập nhật `cdk/stacks/ingestion_stack.py` khai báo API Gateway, 3 Lambda `arm64` (`WebhookReceiver`, `Reconciler`, `MasterData`), `WebhookQueue.fifo` + `WebhookDLQ`, `IngestDLQ`, bảng `ReconciliationState`, Secrets Manager và các lịch EventBridge (mặc định tắt cho tới khi kiểm thử thủ công xong trên AWS).
- Cập nhật `scripts/build_lambdas.py` và `cdk/app.py` để tự động đóng gói `build/lambda-ingestor` và `build/lambda-processor` gọn gàng trước khi `cdk synth`.

#### Thứ Tư, 25/11 — Chạy thử `cdk synth` toàn bộ 5 stack & hoàn thiện Proposal trên Hugo
- Chạy `cdk.cmd synth --all --quiet` kiểm tra đủ 5 template JSON sinh ra trong `cdk.out/` không báo lỗi phụ thuộc vòng (circular dependency).
- Cập nhật phần `2-Proposal` và Worklog Tuần 8 trên báo cáo Hugo để chuẩn bị sang Tuần 9 tập trung code Module 1.

### Chốt lại cuối tuần
- [x] Dựng xong cấu trúc 5 stack AWS CDK (Python), môi trường Docker Compose local và chạy `cdk.cmd synth --all` thành công.
- [x] Chốt Proposal dự án **GHN Logistics Analytics Platform** tại buổi lên văn phòng ngày 20/11 và nhận vai trò **Member 1 (Tech Lead & Module 1)**.
- [x] Thống nhất Data Contract liên phân hệ (`docs/data-contracts.md`) và dựng khung `IngestionStack` cho cả nhóm code song song.

**Tuần tới làm gì:** Code chi tiết toàn bộ **Module 1** (`src/lambda/ingestor/webhook_handler.py`, `reconciler.py`, `watchlist.py`, `ghn_client.py`, `normaliser.py`, `validator.py`), viết unit/integration test và demo luồng webhook vào SQS FIFO trên LocalStack.

**Tài liệu đã xem:**
- [AWS CDK v2 Developer Guide (Python)](https://docs.aws.amazon.com/cdk/v2/guide/work-with-cdk-python.html)
- [GHN API & Webhook Documentation](https://api.ghn.vn/home/docs/detail)
- Tài liệu nội bộ dự án: `docs/PROPOSAL.md`, `docs/data-contracts.md`, `docs/adr/004-webhook-first-over-polling.md`
