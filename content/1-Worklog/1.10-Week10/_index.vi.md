---
title: "Worklog Tuần 10"
date: 2026-12-09
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

> **Tuần 10:** 03/12/2026 – 09/12/2026 | **Trọng tâm:** Tích hợp liên Module, Đồng nhất cấu hình Local/AWS, AWS Lake Formation & Bảo vệ PII (Luật 91/2025/QH15)
> **Công nghệ / Lab chính:** `serve_webhook_local.py` + `ngrok`, `src/shared/lakehouse.py`, Apache Iceberg (Trino), AWS Lake Formation, Athena Masked Views (`orders_masked`), `scan_pii.py`, `redact_order.py`

Tuần này nhóm mình tập trung ghép nối Module 1 (Ingestion) với Module 2 (Serving), Module 3 (Iceberg Lakehouse) và Module 4 (Bảo mật PII). Cả nhóm làm việc online và sync trên GitHub hàng ngày để giữ hợp đồng dữ liệu và cấu hình đồng bộ với nhau.

### Nhật ký từng ngày

#### Thứ Năm, 03/12 — Test GHN Staging Webhook qua `ngrok` & Nối Module 1 -> 2
- Chạy thử nhận callback thực tế từ **GHN Staging Portal** vào `scripts/serve_webhook_local.py` qua static domain `ngrok` (ghi lại hướng dẫn trong `docs/local-webhook-guide.md`) và kiểm tra replay bằng `scripts/verify_webhook_replay.py`.
- Chạy `scripts/init_local_env.py` và `scripts/init_lakehouse_local.py` dựng lại tài nguyên local sạch sẽ, rồi xác nhận message từ Module 1 chạy thông suốt qua Lambda Processor của Member 2 vào DynamoDB và S3/MinIO Bronze bằng `scripts/smoke_local_pipeline.py --status delivered --minio`.

#### Thứ Sáu, 04/12 — Đồng nhất cấu hình Local/AWS (`src/shared/lakehouse.py`) & Chạy Trino E2E
- Refactor `src/shared/lakehouse.py` cùng các script `init_lakehouse_local.py`, `project_bronze_to_staging.py`, `run_lakehouse_local.py` và `sync_dimensions.py` để cả `APP_ENV=local` (Trino/MinIO) và `APP_ENV=aws` (Athena/S3) dùng chung một cấu hình `.env` thống nhất.
- Chạy trọn luồng Bronze -> Staging -> Silver -> Gold cùng Member 2 và Member 3 trên Trino (`project_bronze_to_staging.py` -> `run_lakehouse_local.py --date $(date -u +%F) --gold`) và đối chiếu tính nhất quán từ S3 Raw tới Iceberg Gold.
> *Vướng mắc:* Chạy lần đầu thấy các cột tên shop/tỉnh trong bảng Gold ra toàn `NULL` vì quên chạy `scripts/sync_dimensions.py --target local` để nạp 3 bảng `dim_shops`, `dim_provinces`, `dim_services` trước.

#### Thứ Bảy - Chủ Nhật, 05/12 - 06/12
- Nghỉ cuối tuần, đọc qua tài liệu về Nghị định 13/2023/NĐ-CP và Luật Bảo vệ dữ liệu cá nhân (Luật 91/2025/QH15) để thống nhất chính sách lưu trữ S3 Raw và ranh giới PII với Member 4.

#### Thứ Hai, 07/12 — Tìm hiểu quản trị dữ liệu tập trung với AWS Lake Formation
- Đọc tài liệu **AWS Lake Formation** để tìm hiểu cách phân quyền dữ liệu tập trung trên nền S3 và Glue Data Catalog:
  - Phân quyền theo kiểu SQL (`GRANT SELECT`) tới từng Database, Table, Column-level (ẩn thẳng cột `to_phone`, `to_name`, `to_address`) và Data Cell Filter (lọc theo dòng cho từng chi nhánh/shop).
  - So sánh với việc viết IAM policy theo từng S3 prefix vốn rất khó bảo trì khi có nhiều nhóm phân tích cùng dùng chung Data Lake.

#### Thứ Ba, 08/12 — Kiểm tra PII Masking (`orders_masked`) & Quét rò rỉ log (`scan_pii.py`)
- Phối hợp cùng Member 4 kiểm tra view che mờ động `ghn_analytics.orders_masked` (`sql/05_create_masked_views.sql`): số điện thoại che dạng `090*****89`, tên rút gọn dạng `N***`.
- Chạy `scripts/scan_pii.py` để quét tĩnh toàn bộ Gold SQL, BI SQL (`quicksight/kpi_queries.sql`), fixtures và log của các Lambda Ingestor/Processor.
> *Vướng mắc:* Mình rà soát lại log trong `webhook_handler.py` để đảm bảo chỉ ghi metadata an toàn (`order_code`, `status`, `event_type`), không để lộ nguyên payload webhook chứa `ToPhone` hay `ToName`.

#### Thứ Tư, 09/12 — Tích hợp nhánh bảo mật, Quarantine DQ Gate & Test `redact_order.py`
- Review và tích hợp các nhánh mới từ Member 2, 3, 4 (quarantine DQ gate, gia cố bảo mật và migration `sql/08_add_redaction_columns.sql`) về nhánh chung của nhóm mình.
- Chạy thử `scripts/redact_order.py --apply` xác nhận PII được ghi đè thành `'REDACTED'` đồng bộ trên cả DynamoDB `orders` và `silver.orders`, sau đó chạy `scripts/validate_lakehouse.py` kiểm chứng toàn luồng.
> *Vướng mắc:* Lúc Member 4 vừa merge `08_add_redaction_columns.sql`, cụm Trino local bị lệch schema so với code mới, phải chạy lại `scripts/init_lakehouse_local.py` để migrate bảng Iceberg rồi mới test tiếp được.

### Chốt lại cuối tuần
- [x] Kiểm chứng nhận webhook từ GHN Staging qua `ngrok` và đồng nhất cấu hình `APP_ENV=local` / `APP_ENV=aws` trong `src/shared/lakehouse.py`.
- [x] Hiểu rõ cơ chế phân quyền Table/Column/Row-level của AWS Lake Formation.
- [x] Pass `scan_pii.py`, tích hợp xong các nhánh bảo mật/quarantine và test thành công `redact_order.py` + `validate_lakehouse.py`.

**Tuần tới làm gì:** Gia cố **AWS KMS / Secrets Manager** và các stack CDK (`IngestionStack` / `MonitoringStack`), chạy toàn bộ bộ **Chaos Test (`TC-01` → `TC-06`)**, kiểm tra KPI cho QuickSight và đi tham gia sự kiện AWS hôm Thứ Bảy `12/12`.

**Tài liệu đã xem:**
- [AWS Lake Formation Developer Guide](https://docs.aws.amazon.com/lake-formation/latest/dg/what-is-lake-formation.html)
- Tài liệu nội bộ: `docs/local-webhook-guide.md`, `docs/modules/03-lakehouse-iceberg.md`, `docs/modules/04-security-compliance.md`
