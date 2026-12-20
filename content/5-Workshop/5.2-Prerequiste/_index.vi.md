---
title: "Chuẩn bị & Thiết lập môi trường Local"
date: 2026-11-15
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

### 1. Công cụ cần chuẩn bị

Trước khi triển khai lên AWS, bạn có thể chạy thử và kiểm tra toàn bộ pipeline ngay trên máy cá nhân với **chi phí $0**. Hãy đảm bảo máy đã cài sẵn:
* **Python 3.11+** (hỗ trợ tạo môi trường ảo)
* **Docker & Docker Compose** (để chạy LocalStack, MinIO, Iceberg REST Catalog và Trino)
* **AWS CLI v2** và **AWS CDK CLI** *(chỉ cần dùng ở Phần 5.5 khi triển khai thật lên tài khoản AWS)*

---

### 2. Hệ thống Docker Local

Để nhóm có thể phát triển và test nhanh mà không phải chờ deploy lên cloud, cấu hình Docker Compose sẽ bật 4 dịch vụ mô phỏng sát kiến trúc serverless trên AWS:
* **LocalStack (cổng 4566):** Giả lập S3 Raw, DynamoDB và SQS FIFO + DLQ.
* **MinIO (cổng 9000 / giao diện 9001):** Lưu trữ dữ liệu Apache Iceberg và Bronze JSON.
* **Iceberg REST Catalog (cổng 8181):** Quản lý metadata của các bảng Apache Iceberg local.
* **Trino (cổng 8080):** Thực thi các câu lệnh SQL MERGE, nén file và truy vấn KPI giống Amazon Athena Engine v3.

---

### 3. Các bước khởi tạo môi trường

Tại thư mục gốc của mã nguồn vừa clone, chạy lần lượt 3 bước sau để dựng môi trường và kiểm tra sức khỏe hệ thống:

1. **Tạo môi trường ảo Python và cài thư viện:**
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements-dev.txt
```

2. **Bật Docker và khởi tạo bucket, hàng đợi, bảng và dữ liệu danh mục local:**
```bash
cp .env.example .env
docker compose up -d

python3 scripts/init_local_env.py
python3 scripts/init_lakehouse_local.py
python3 scripts/sync_dimensions.py --target local
python3 scripts/validate_local_env.py
```

3. **Chạy bộ kiểm tra mã nguồn và Unit Test (không cần Docker/AWS)** để chắc chắn code không có lỗi trước khi đẩy dữ liệu thử nghiệm:
```bash
ruff check src cdk tests scripts
pytest -m "not integration and not e2e"
python3 run_tests.py
```

Khi `validate_local_env.py` và các bài unit test đều pass, môi trường local đã sẵn sàng. Bây giờ chúng ta sẽ sang **Phần 5.3** để bắt đầu gửi sự kiện webhook và kiểm tra tầng xử lý thời gian thực.
