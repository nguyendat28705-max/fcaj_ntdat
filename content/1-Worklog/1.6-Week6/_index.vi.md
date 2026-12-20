---
title: "Worklog Tuần 6"
date: 2026-11-11
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

> **Tuần 6:** 05/11/2026 – 11/11/2026 | **Trọng tâm:** Glue Data Catalog, Amazon Athena v3, Apache Iceberg (`MERGE INTO`) & Dựng cụm Trino local
> **Công nghệ / Lab chính:** AWS Glue Data Catalog, Glue Crawler, Amazon Athena v3, Apache Iceberg (`MERGE INTO`, `OPTIMIZE`, `VACUUM`), Docker Compose (Trino + Iceberg REST + MinIO)

Tuần này mình chuyển sang lớp phân tích dữ liệu Lakehouse trên S3 và có 2 buổi liên tiếp lên văn phòng AWS (Thứ Ba 10/11 và Thứ Tư 11/11). Mục tiêu chính là nắm chắc **Athena v3 + Apache Iceberg** và dựng được môi trường Trino local giống Athena v3 nhất có thể để sau này cả nhóm viết và test SQL ngay trên máy cá nhân.

### Nhật ký từng ngày

#### Thứ Năm, 05/11 — AWS Glue Data Catalog & Amazon Athena v3
- Thực hành tạo database và bảng trên **AWS Glue Data Catalog**, chạy thử **Glue Crawler** quét file Parquet trên S3 để hiểu cách tự động rút trích schema và partition.
- Chạy truy vấn SQL trên **Amazon Athena v3** (dùng nhân Trino), xem kỹ phần tính phí ($5/TB dữ liệu quét) và cách tiết kiệm: luôn lưu Parquet, không viết `SELECT *`, lọc đúng cột partition, và bật giới hạn `bytes_scanned_cutoff_per_query` trên Athena Workgroup.

#### Thứ Sáu, 06/11 — Tìm hiểu Apache Iceberg trên S3
- Đọc kiến trúc bảng **Apache Iceberg**: tầng `metadata.json` -> manifest list -> manifest file -> data file Parquet. Nhờ cấu trúc snapshot bất biến này mà Iceberg chạy được ACID `MERGE INTO`, `UPDATE`, `DELETE` ngay trên S3 — hợp đúng với bài toán đơn hàng vận chuyển đổi trạng thái 5-7 lần.
- Tìm hiểu **Hidden Partitioning** (vd `day(created_at)`) và 2 lệnh bảo trì bắt buộc phải có khi vận hành Iceberg: `OPTIMIZE` (gom các file Parquet nhỏ) và `VACUUM` / `expire_snapshots` (dọn snapshot cũ cho đỡ tốn dung lượng S3).

#### Thứ Bảy - Chủ Nhật, 07/11 - 08/11
- Nghỉ cuối tuần, xem trước Docker image cho `tabulario/iceberg-rest` và `trinodb/trino` để thứ Hai dựng cụm local.

#### Thứ Hai, 09/11 — Dựng cụm Lakehouse local (Trino + Iceberg REST + MinIO)
- Viết file Docker Compose ghép **MinIO** (`:9000`), **Iceberg REST Catalog** (`:8181`) và **Trino** (`:8080`) chung một mạng Docker.
- Tạo thử bảng `iceberg.silver.orders` và `iceberg.silver.order_events` qua Trino CLI, nạp vài dòng đơn hàng giả lập kiểm tra xem file Parquet và metadata JSON có xuất hiện đúng trong bucket MinIO không.
> *Vướng mắc:* Container Trino lúc mới bật báo không kết nối được MinIO do trong file cấu hình catalog mình gõ nhầm `http://localhost:9000` thay vì tên service nội bộ của Docker Compose là `http://minio:9000`.

#### Thứ Ba, 10/11 `[Văn phòng AWS]` — Thực hành viết `MERGE INTO` Iceberg & xử lý trùng bản ghi
- Lên văn phòng Bitexco ngồi test các câu lệnh `MERGE INTO` nâng cao trên cả Trino local lẫn Athena v3 thật để so sánh độ tương thích cú pháp.
- Viết thử câu `MERGE INTO` cập nhật bảng `silver.orders` từ bảng staging, áp dụng quy tắc ưu tiên trạng thái bằng hàm cửa sổ `ROW_NUMBER() OVER (PARTITION BY order_code ORDER BY ...)` để chọn đúng 1 bản ghi thắng cuộc cho mỗi đơn hàng.
> *Vướng mắc:* Lần đầu chạy `MERGE INTO` bị văng lỗi `MERGE target table rows matched multiple source rows` vì trong lô dữ liệu staging có 2 dòng cùng `order_code`. Bọc thêm CTE lọc `WHERE rn = 1` trước khi merge mới chạy êm.

#### Thứ Tư, 11/11 `[Văn phòng AWS]` — Kiểm tra bảo trì `OPTIMIZE`/`VACUUM` & chốt hướng Lakehouse với nhóm
- Tiếp tục lên văn phòng làm việc cùng nhóm, thử chạy `OPTIMIZE` và `VACUUM` trên bảng Iceberg và ghi chú lại mấy điểm khác biệt nhỏ về table property giữa Trino local với Athena v3 (để sau này viết 2 file DDL `01_create_iceberg_tables.sql` cho AWS và `06_create_local_lakehouse.sql` cho local).
- Bàn với nhóm mình phương án dùng **Athena v3 Serverless** thay cho Glue Spark chạy nền để giảm chi phí tầng phân tích xuống dưới $2/tháng.

### Chốt lại cuối tuần
- [x] Làm quen và thực hành được Glue Data Catalog, Athena v3 Workgroup và các cách giảm dung lượng quét.
- [x] Dựng chạy ổn định cụm Docker local: MinIO + Iceberg REST + Trino.
- [x] Viết và test thành công câu lệnh `MERGE INTO` Iceberg có khử trùng bằng `ROW_NUMBER()`, tương thích giữa Trino và Athena v3.

**Tuần tới làm gì:** Mở rộng sang các dịch vụ Data Engineering khác trên AWS gồm **Kinesis (Streaming), Apache Spark / AWS Glue ETL / EMR, Amazon Redshift (Star Schema) và điều phối pipeline bằng Step Functions / Airflow**.

**Tài liệu đã xem:**
- [Amazon Athena Iceberg Tables Guide](https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg.html)
- [AWS Glue Data Catalog Documentation](https://docs.aws.amazon.com/glue/latest/dg/catalog-and-crawler.html)
- [Apache Iceberg Spec & Maintenance](https://iceberg.apache.org/docs/latest/)
