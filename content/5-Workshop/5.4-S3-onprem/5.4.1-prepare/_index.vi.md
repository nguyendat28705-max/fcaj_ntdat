---
title: "Bronze → Staging → Silver & Gold (Apache Iceberg)"
date: 2026-11-15
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
---

### 1. Luồng xử lý Lakehouse Serverless

Thay vì phải chạy cụm AWS Glue Spark tốn kém và nặng nề, hệ thống thực thi các phép biến đổi **Apache Iceberg** thuần SQL trực tiếp trên **Amazon Athena Engine v3** (và **Trino** ở môi trường local). Dữ liệu đi qua 3 bước rõ ràng:

1. **Bronze → Staging:**
   * Đọc JSON ở tầng Bronze và chuẩn hóa thành 28 cột phẳng trong bảng Staging.
   * Tự động tách các bản ghi lỗi kiểu dữ liệu hoặc sai trạng thái sang bảng Quarantine kèm mã lỗi và đường dẫn file gốc.
2. **Staging → Silver:**
   * Ghi lịch sử sự kiện chống trùng theo mã sự kiện vào bảng Order Events.
   * Dùng SQL MERGE cập nhật trạng thái mới nhất vào bảng Silver Orders theo đúng quy tắc **Máy trạng thái hai cấp** như DynamoDB.
3. **Silver + Dimensions → Gold:**
   * Kết hợp với 3 bảng danh mục (Shop, Tỉnh thành, Gói dịch vụ) để tổng hợp 3 bảng Gold hoàn toàn không chứa PII (Delivery KPIs, Shop Daily KPIs và Route KPIs).

---

### 2. Điều phối AWS Step Functions trên AWS Console

Trên AWS, quy trình `LakehouseCurationStateMachine` điều phối tự động toàn bộ 6 bước từ Staging đến Silver và Gold trên Athena v3 với trạng thái `Succeeded`:

![AWS Step Functions LakehouseCurationStateMachine](/images/5-Workshop/aws-console-stepfunctions.png)

---

### 3. Chạy luồng Lakehouse ở Local

Chạy lần lượt 3 lệnh sau để đẩy dữ liệu từ MinIO Bronze vào Staging, gộp sang Silver & Gold trên Trino và kiểm tra tính nhất quán giữa các tầng:

```bash
# Đẩy dữ liệu Bronze JSON từ MinIO vào Iceberg Staging
python3 scripts/project_bronze_to_staging.py

# Chạy MERGE INTO sang Silver và tổng hợp Gold KPIs trên Trino
python3 scripts/run_lakehouse_local.py --date $(date -u +%F) --gold

# Kiểm tra tính đúng đắn dữ liệu qua các tầng
python3 scripts/validate_lakehouse.py
```

Trước khi đưa các bảng phân tích này lên dashboard BI, hãy xem **Phần 5.4.2** để kiểm tra cách hệ thống mã hóa và che mờ thông tin cá nhân (PII) của khách hàng.
