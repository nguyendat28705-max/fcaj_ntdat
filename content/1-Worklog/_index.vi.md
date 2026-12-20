---
title: "Nhật ký công việc"
date: 2026-10-09
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

Đây là nhật ký chi tiết theo từng ngày trong suốt 12 tuần thực tập của mình tại chương trình **Workforce Bootcamp - First Cloud AI Journey (FCAJ)** (từ `01/10/2026` đến `23/12/2026`), đi theo hướng **Data Engineering trên AWS**.

7 tuần đầu mình tập trung học và chạy lab các dịch vụ AWS nền tảng cho ngành dữ liệu, kết hợp lên văn phòng AWS ở Bitexco trao đổi với mentor. 5 tuần còn lại, mình cùng nhóm HelloWorld triển khai đồ án **GHN Logistics Analytics Platform**, xen kẽ 2 sự kiện cộng đồng AWS vào cuối kỳ. Trong nhóm, mình đảm nhận vai trò **Member 1 — Tech Lead**, phụ trách kiến trúc chung, thống nhất cấu trúc dữ liệu giữa các module, triển khai AWS CDK và code chính cho **Module 1: Ingestion, Local Harness, Webhook & Reconciliation**.

### Mục lục 12 tuần

| Tuần | Thời gian | Trọng tâm chính | Lịch văn phòng / Event |
| :---: | :---: | :--- | :--- |
| [Tuần 1](1.1-week1/) | 01/10 - 07/10 | Làm quen FCAJ, tạo tài khoản AWS, AWS Budgets, Support & bắt đầu IAM | Lên VP: 06/10 |
| [Tuần 2](1.2-week2/) | 08/10 - 14/10 | IAM Role/Policy, AWS CLI v2, LocalStack/MinIO, VPC cơ bản & EC2/EBS | Tự học |
| [Tuần 3](1.3-week3/) | 15/10 - 21/10 | Custom VPC Multi-AZ, NAT Gateway, VPC Endpoints & Amazon S3 Data Lake | Lên VP: 16/10, 21/10 |
| [Tuần 4](1.4-week4/) | 22/10 - 28/10 | Amazon DynamoDB key design, Conditional Writes & so sánh với RDS | Lên VP: 23/10 |
| [Tuần 5](1.5-week5/) | 29/10 - 04/11 | Event-driven với API Gateway, Lambda (`arm64`), SQS FIFO/DLQ & EventBridge | Lên VP: 30/10 |
| [Tuần 6](1.6-week6/) | 05/11 - 11/11 | Glue Data Catalog, Athena v3, Apache Iceberg (`MERGE INTO`) & Trino local | Lên VP: 10/11, 11/11 |
| [Tuần 7](1.7-week7/) | 12/11 - 18/11 | Kinesis, Spark/Glue ETL/EMR, Redshift Star Schema & Step Functions/Airflow | Tự học |
| [Tuần 8](1.8-week8/) | 19/11 - 25/11 | AWS CDK (Python), chia 5 stack hạ tầng, Docker local harness & chốt Proposal GHN | Lên VP: 20/11 |
| [Tuần 9](1.9-week9/) | 26/11 - 02/12 | Code Module 1 (`webhook_handler.py`, `reconciler.py`, `watchlist.py`, `ghn_client.py`) & test | Lên VP: 27/11, 02/12 |
| [Tuần 10](1.10-week10/) | 03/12 - 09/12 | Tích hợp liên module, đồng nhất cấu hình local/AWS, Lake Formation & bảo vệ PII | Làm việc nhóm |
| [Tuần 11](1.11-week11/) | 10/12 - 16/12 | KMS CMK, Secrets Manager, gia cố CDK, Chaos Test (`TC-01` → `TC-06`) & FinOps | Event: 12/12 |
| [Tuần 12](1.12-week12/) | 17/12 - 23/12 | Deploy 5 stack CDK `ap-southeast-1`, kiểm chứng E2E & dọn tài nguyên, chốt báo cáo Hugo | Event: 19/12 |
