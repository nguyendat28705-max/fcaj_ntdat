---
title: "Bảo mật dữ liệu, Che mờ PII & Tuân thủ"
date: 2026-11-15
weight: 2
chapter: false
pre: " <b> 5.4.2. </b> "
---

### 1. Bảo vệ dữ liệu cá nhân

Vì dữ liệu vận đơn chứa tên và số điện thoại người nhận, nhóm mình tách biệt hoàn toàn thông tin cá nhân (PII) khỏi lớp báo cáo phân tích ngay từ khâu thiết kế:
* **Mã hóa khi lưu trữ:** Sử dụng khóa **AWS KMS CMK** riêng để mã hóa S3 Raw/Curated và các bảng DynamoDB.
* **View che mờ PII:** Toàn bộ biểu đồ BI chỉ được đọc từ bảng Gold (0 PII) hoặc View đã che mờ thông tin, trong đó tên hiển thị dạng `N***` và số điện thoại hiển thị dạng `090*****89`.

---

### 2. Minh chứng truy vấn Athena v3 & View che mờ PII

Khi kiểm tra trên Amazon Athena v3, truy vấn chỉ quét `2.12 KB` dữ liệu trên 3.901 đơn hàng đa shop, giữ đầy đủ lịch sử `delivery_attempt` 1 và 2 đồng thời che mờ hoàn toàn PII (`K***`, `098*****55`):

![Amazon Athena v3 Iceberg và View orders_masked](/images/5-Workshop/aws-console-athena-iceberg.png)

---

### 3. Quét rò rỉ PII & Thực thi quyền được xóa

Để tránh việc lỡ tay đưa cột PII vào truy vấn SQL hoặc log, hệ thống đi kèm 2 tiện ích bảo mật có thể chạy trực tiếp ở local hoặc trong CI:
* **Quét rò rỉ PII:** Tự động kiểm tra toàn bộ truy vấn SQL Gold, SQL BI, dữ liệu mẫu và log Lambda để xác nhận **0 rò rỉ PII**.
* **Xóa dữ liệu cá nhân:** Thực thi xóa/ẩn thông tin cá nhân của một đơn hàng đồng bộ trên cả **DynamoDB** và **Apache Iceberg**.

```bash
# Quét chống rò rỉ PII trong SQL và dữ liệu mẫu
python3 scripts/scan_pii.py

# Xem trước hoặc thực thi xóa dữ liệu cá nhân theo mã đơn
python3 scripts/redact_order.py --order-code <ORDER_CODE>
```

Khi luồng Lakehouse và các lớp bảo vệ PII đã thông suốt, hãy sang **Phần 5.4.3** để kiểm thử chịu lỗi (Chaos Testing) với dữ liệu sai thứ tự, lệch đồng hồ và tranh chấp khóa.
