---
title: "Worklog Tuần 11"
date: 2026-12-16
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

> **Tuần 11:** 10/12/2026 – 16/12/2026 | **Trọng tâm:** AWS KMS, Secrets Manager, Gia cố CDK, Chaos Test (`TC-01` → `TC-06`), FinOps & Sự kiện AWS (`12/12`)
> **Công nghệ / Lab chính:** AWS KMS (CMK), Secrets Manager, CloudWatch Alarms, SNS, AWS Budgets, `IngestionStack` & `MonitoringStack` CDK, `run_chaos_suite.py`, `reconcile_pipeline.py`, `replay_dlq.py`, `verify_bi_kpis.py`

Tuần này nhóm mình ghép đủ 5 module lại để kiểm thử kỹ về bảo mật, khả năng chịu lỗi và chi phí trước khi đẩy lên AWS thật ở Tuần 12. Cuối tuần hôm Thứ Bảy `12/12`, mình cũng đi check-in tham gia buổi sự kiện cộng đồng AWS đầu tiên trong 2 buổi event cuối kỳ.

### Nhật ký từng ngày

#### Thứ Năm, 10/12 — Rà soát mã hóa AWS KMS & Secrets Manager trong `BaseStack` & `IngestionStack`
- Kiểm tra lại `BaseStack` và `cdk/stacks/ingestion_stack.py` sau khi gắn khóa **AWS KMS Customer Managed Key (CMK)** (có bật annual key rotation) cho các bucket S3 và rà soát cấu hình mã hóa trên DynamoDB, SQS FIFO.
- Kiểm tra quyền IAM của các Lambda Ingestor/Webhook/Reconciler và tham chiếu **AWS Secrets Manager** (`GhnApiSecretArn`, `WebhookSecretArn`) để chắc chắn không có token nào bị hardcode trong Git.
> *Vướng mắc:* Lúc test cấu hình KMS cho SQS FIFO trong CDK phát hiện role của Lambda Ingestor thiếu `kms:GenerateDataKey` khi gửi message vào queue đã mã hóa; phải bổ sung `key.grant_encrypt_decrypt(...)` rõ ràng trong stack.

#### Thứ Sáu, 11/12 — Gia cố Lambda Concurrency trong CDK, `MonitoringStack` (CloudWatch, SNS) & FinOps
- Cập nhật `cdk/cdk_constructs/lambda_function.py` cho phép cấu hình `reserved_concurrent_executions` theo chế độ opt-in để tránh lỗi vượt hạn mức trên tài khoản AWS quota thấp, đồng thời sửa lỗi kiểu dữ liệu `mypy` trong `cdk/stacks/analytics_stack.py`.
- Rà soát `MonitoringStack`: đặt CloudWatch Logs retention 14 ngày cho gọn chi phí, gắn **CloudWatch Alarms** cho lỗi Webhook 5xx / lỗi Lambda và số message trong các DLQ (`WebhookDLQ`, `IngestDLQ`, `ProcessingDLQ` > 0 là bắn mail cảnh báo ngay qua **SNS**).
- Kiểm tra lại các thiết lập tối ưu chi phí (FinOps): **AWS Budgets** báo ở ngưỡng 80% mức dự kiến (~$40/tháng), DynamoDB On-Demand, Lambda `arm64`, S3 Raw Lifecycle 30 ngày, Athena Workgroup đặt `bytes_scanned_cutoff_per_query = 10 GB`.

#### Thứ Bảy, 12/12 `[Sự kiện AWS]` — Tham gia sự kiện cộng đồng AWS (Buổi Event 1)
- Đi check-in tham gia sự kiện cộng đồng AWS dành cho sinh viên và thực tập sinh FCAJ.
- Nghe các anh chị chia sẻ về kinh nghiệm thiết kế hệ thống Cloud/Data thực tế ở doanh nghiệp, cách tối ưu chi phí vận hành và mấy lỗi hay gặp khi đưa hệ thống từ local lên production trên AWS.
- Tranh thủ trao đổi networking với các nhóm thực tập sinh khác xem cách họ tổ chức báo cáo Hugo và trình bày demo cuối kỳ.

#### Chủ Nhật, 13/12
- Nghỉ ngơi và tổng hợp lại các ghi chú từ buổi event hôm Thứ Bảy để bổ sung vào mục `4-EventParticipated`.

#### Thứ Hai, 14/12 — Phối hợp chạy bộ 6 kịch bản Chaos Test (`TC-01` → `TC-06`)
- Phối hợp cùng Member 5 và cả nhóm chạy `scripts/run_chaos_suite.py` trên cụm Docker local (LocalStack + MinIO + Trino) để kiểm thử đủ 6 kịch bản trên cả 5 module:
  - `TC-01`: giữ đúng thứ tự sự kiện trên SQS FIFO từ Webhook Receiver (Module 1) xuống tầng xử lý.
  - `TC-02`: giao thất bại lần 1 rồi giao lại lần 2 -> `delivered`.
  - `TC-03`: đơn đã `delivered` chặn được gói tin `delivering` cũ gửi lệch đồng hồ.
  - `TC-04`: chạy lại file Bronze không làm phình số dòng `silver.order_events`.
  - `TC-05`: bung đúng mảng `log` lịch sử thành từng dòng sự kiện.
  - `TC-06`: xác nhận cú pháp `MERGE INTO` khớp giữa Trino và Athena v3.
> *Vướng mắc:* Ở `TC-03` khi bắn sự kiện giả bằng `scripts/simulate_webhook.py` phát hiện lệch múi giờ giữa chuỗi ISO `+07:00` và chuỗi `Z` (UTC); đã đồng bộ chuẩn hóa UTC ISO-8601 giữa Module 1 (`normaliser.py`) và Module 2 (`transformer.py`).

#### Thứ Ba, 15/12 — Đối soát 3 lớp (`reconcile_pipeline.py`) & test `replay_dlq.py`
- Chạy `scripts/generate_realistic_dataset.py` sinh bộ dữ liệu 60 ngày (~13.600 đơn / ~30.000 events) để kiểm thử tải, rồi chạy `scripts/reconcile_pipeline.py` so sánh số lượng bản ghi, trạng thái cuối và MD5 checksum giữa 3 tầng Source -> DynamoDB -> Iceberg.
- Test quy trình xử lý sự cố trong `docs/runbook.md`: chạy `scripts/replay_dlq.py --dry-run` và chế độ `--quarantine` để cách ly bản ghi poison-pill sang S3.
> *Vướng mắc:* Lúc sinh bộ dữ liệu 60 ngày chạy song song LocalStack + Trino + MinIO, RAM máy cá nhân bị đầy nên container Trino tự tắt ngang; phải chỉnh giới hạn memory trong Docker Desktop rồi chạy lại theo từng lô ngày.

#### Thứ Tư, 16/12 — Kiểm chứng 7 KPI BI (`verify_bi_kpis.py`) & chốt bản trước khi deploy AWS
- Chạy `scripts/verify_bi_kpis.py` kiểm chứng toàn bộ 7 chỉ số BI trên Gold/`orders_masked` cho **Amazon QuickSight** (FADR, Return Rate, OTDR, Lead Time, Shop Leaderboard, Route Heatmap, SLA %), xác nhận 0 PII lọt ra ngoài và xuất thử báo cáo HTML/CSV.
- Chạy lại `python scripts/validate_env.py`, `ruff`, `mypy` và `pytest` toàn repo lần cuối, sẵn sàng cho Tuần 12 deploy lên AWS thật.

### Chốt lại cuối tuần
- [x] Hoàn tất phân quyền KMS CMK, Secrets Manager, opt-in Lambda concurrency, CloudWatch Alarms / SNS và AWS Budgets cho 5 stack CDK.
- [x] Pass 6/6 kịch bản Chaos Test (`TC-01` → `TC-06`), đối soát khớp 3 lớp bằng `reconcile_pipeline.py` và xác nhận 7 KPI BI (0 PII) qua `verify_bi_kpis.py`.
- [x] Tham gia sự kiện cộng đồng AWS ngày `12/12` và cập nhật ghi chú sự kiện.

**Tuần tới làm gì:** Đóng gói Lambda `arm64`, deploy toàn bộ 5 stack CDK lên AWS `ap-southeast-1`, khởi tạo Iceberg/Athena, kiểm tra dashboard QuickSight, ghi nhận minh chứng dọn dẹp tài nguyên, đi sự kiện AWS thứ hai (`19/12`) và hoàn thiện báo cáo Hugo chuẩn bị bảo vệ.

**Tài liệu đã xem:**
- [AWS KMS Developer Guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)
- [AWS Well-Architected Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html)
- Tài liệu nội bộ: `docs/modules/01-ingestion-webhook.md`, `docs/modules/05-chaos-testing-bi.md`, `docs/runbook.md`
