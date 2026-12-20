---
title: "Tổng quan Workshop & Kiến trúc"
date: 2026-11-15
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

### 1. Kiến trúc hệ thống

Trước khi đi vào cài đặt, hãy cùng xem qua cách dữ liệu đi qua hệ thống **GHN Logistics Analytics Platform**. Nhóm mình thiết kế nền tảng theo mô hình **Webhook-first, SQS FIFO và Serverless Apache Iceberg** chạy trên Amazon Athena Engine v3 (và Trino khi chạy ở máy cá nhân). Dữ liệu đi qua 4 chặng rõ ràng để đảm bảo **không bị rơi mất bản ghi thầm lặng**:

![Sơ đồ kiến trúc GHN Logistics Analytics Platform](/images/5-Workshop/aws-architecture.png)

* **Mã nguồn dự án:** [GitHub aws-workshop](https://github.com/nguyendinhtanloc-Org/aws-workshop)
* **Video Demo End-to-End trên AWS:** [Xem Video Demo (Google Drive)](https://drive.google.com/file/d/1dhVB-bGcnkiNKpHfWtj2x_kJcyd5wAnU/view?usp=sharing)

1. **Nhận Webhook & Lưu bản gốc:** GHN gửi sự kiện vận đơn qua API Gateway tới Webhook Handler để sao lưu nguyên bản lên S3 Raw, ghi nhận đơn mở vào DynamoDB Watchlist và đẩy vào hàng đợi SQS FIFO.
2. **Xử lý thời gian thực:** Lambda Processor đọc từ SQS FIFO, cập nhật trạng thái vào DynamoDB Orders theo Máy trạng thái hai cấp, đẩy bản ghi lỗi sang SQS DLQ và lưu bản sao vào tầng Bronze.
3. **Tổng hợp Lakehouse:** Tầng Staging chuẩn hóa dữ liệu và gộp vào các bảng Apache Iceberg Silver và Gold qua Athena v3 / Trino.
4. **Báo cáo BI:** **Amazon QuickSight** đọc dữ liệu từ các bảng Gold (0 PII) và View che mờ để hiển thị 7 chỉ số KPI vận hành.

---

### 2. Phân tầng lưu trữ & Nguồn sự thật

Mỗi chặng xử lý ở trên tương ứng với một tầng lưu trữ và chính sách vòng đời riêng, giúp việc sao lưu bản gốc, tra cứu thời gian thực và truy vấn phân tích không ảnh hưởng lẫn nhau:

| Tầng | Lưu trữ | Vai trò | Vòng đời |
|---|---|---|---|
| **Raw** | S3 Raw Bucket | Sao lưu nguyên vẹn payload Webhook, đối soát và dữ liệu cách ly từ DLQ | 30 ngày nóng → Glacier → xóa sau 365 ngày |
| **Bronze** | S3 / MinIO Warehouse + Iceberg Events | Chỉ mục sự kiện bất biến kèm đường dẫn file gốc và mã băm SHA-256 | 90 ngày |
| **Quarantine** | Bảng Iceberg Quarantine | Cách ly bản ghi lỗi kiểu dữ liệu, ngoài ngưỡng hoặc sai trạng thái | 30 ngày (tự dọn lúc 02:00 ICT) |
| **Staging** | Bảng Iceberg Normalized Orders | Bản ghi phẳng 28 cột đã chuẩn hóa làm đầu vào cho bước gộp SQL | 7 ngày (tự dọn lúc 02:00 ICT) |
| **Silver** | Bảng Iceberg Order Events & Orders (+ View che PII) | Lịch sử chuyển trạng thái và trạng thái hiện tại của từng đơn | Không giới hạn (nén file hằng ngày) |
| **Dimensions** | Các bảng danh mục (Shop, Tỉnh thành, Gói dịch vụ) | Danh mục đa shop, tỉnh/vùng Bắc–Trung–Nam và ngưỡng SLA | Đồng bộ chống trùng |
| **Gold** | Các bảng KPI tổng hợp (Giao hàng, Shop, Tuyến) | Chỉ số KPI & tỷ lệ đạt SLA theo ngày, shop, tuyến (0 PII) | Không giới hạn (nén file hằng ngày) |
| **Serving** | Bảng Amazon DynamoDB Orders | Tra cứu nhanh 1 đơn hàng dưới 15ms theo mã đơn | Không giới hạn |

---

### 3. Phụ thuộc giữa 5 Stack AWS CDK

Để triển khai toàn bộ kiến trúc này gọn gàng trên AWS, nhóm mình đóng gói hạ tầng bằng AWS CDK (Python) thành 5 stack. Vì dùng hoàn toàn dịch vụ serverless nên mặc định không cần dựng VPC hay NAT Gateway, giữ chi phí ước tính khoảng **~$40/tháng**:

```text
BaseStack (S3 Raw/Curated/AthenaResults, KMS CMK, DynamoDB Orders & Watchlist)
├── IngestionStack   (API Gateway, WebhookReceiver, SQS FIFO + DLQ, Reconciler, MasterData, Secrets)
├── ProcessingStack  (Processor Lambda, Processing DLQ, SQS Event Source Mapping)
├── AnalyticsStack   (Glue Data Catalog, Athena v3 Workgroup)
└── MonitoringStack  (CloudWatch Dashboard, 8 Alarms, SNS Alerts, Monthly Budget)
```

---

### 4. Phân công 5 Module trong nhóm

Trong quá trình thực hiện, nhóm 5 thành viên chia dự án thành 5 module, tương ứng trực tiếp với các phần thực hành trong workshop này:

| Module | Phụ trách | Phạm vi công việc |
|---|---|---|
| **1. Ingestion, Webhook & Đối soát** | Member 1 | API Gateway/Local Receiver, S3 Raw, Watchlist, Reconciler dùng Fencing Lease |
| **2. Real-Time Serving & State Machine** | Member 2 | SQS FIFO Consumer, Lambda Processor, Máy trạng thái hai cấp trên DynamoDB |
| **3. Data Lakehouse & Apache Iceberg** | Member 3 | Bronze → Staging → Silver → Gold bằng SQL MERGE, Step Functions tự động hóa |
| **4. Bảo mật dữ liệu & Tuân thủ** | Member 4 | KMS CMK, View che mờ PII, quét rò rỉ PII tự động, xóa dữ liệu cá nhân |
| **5. QA, Chaos Testing & BI Analytics** | Member 5 | Bộ giả lập 10k đơn, 6 kịch bản Chaos Test (TC-01 → TC-06), Đối soát 3 lớp, 7 KPI QuickSight |

Sau khi nắm được bức tranh tổng thể, hãy chuyển sang **Phần 5.2** để thiết lập môi trường Docker ở máy cá nhân và chạy kiểm tra với chi phí $0 trước khi triển khai lên AWS.
