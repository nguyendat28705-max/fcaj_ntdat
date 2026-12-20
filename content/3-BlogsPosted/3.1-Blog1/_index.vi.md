---
title: "AWS Glue - ETL Dành Cho Người Mới Bắt Đầu"
date: 2026-10-20
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---


* **Người thực hiện:** Nguyễn Đình Tấn Lộc (Nhóm HelloWorld)
* **Ngày đăng bài:** 20/10/2026
* **Diễn đàn công bố:** [Cộng đồng AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2310454073052885/)

![AWS Glue - ETL Dành Cho Người Mới Bắt Đầu](/images/3-BlogsPosted/blog1.png)

---

## 1. Khái niệm ETL và Thách thức trong Kỹ thuật Dữ liệu

Khi làm việc với dữ liệu trong thực tế, thông tin thường nằm rải rác ở nhiều nguồn khác nhau như cơ sở dữ liệu quan hệ, log máy chủ hay tệp tin từ đối tác. Để biến lượng dữ liệu thô này thành dữ liệu dùng được cho báo cáo và phân tích, quy trình quen thuộc nhất là **ETL (Extract - Transform - Load)**:

* **Extract (Trích xuất):** Đọc và thu nạp dữ liệu từ các nguồn ban đầu.
* **Transform (Chuyển đổi):** Làm sạch, lọc bản ghi lỗi, ép kiểu dữ liệu, chuẩn hóa định dạng và tổng hợp tính toán.
* **Load (Nạp dữ liệu):** Lưu trữ dữ liệu đã chuẩn hóa vào vùng dữ liệu đích (Data Lake hoặc Data Warehouse) để phục vụ báo cáo phân tích.

Khi khối lượng dữ liệu tăng từ vài Megabyte lên hàng trăm Gigabyte hoặc Terabyte, việc tự dựng và vận hành cụm Apache Spark (trên máy chủ vật lý hay EC2) tốn rất nhiều công sức cấu hình và bảo trì. Để giảm bớt gánh nặng hạ tầng này, AWS cung cấp dịch vụ **AWS Glue**.

---

## 2. AWS Glue là gì?

**AWS Glue** là dịch vụ tích hợp dữ liệu không máy chủ (Serverless Data Integration Service) do AWS quản lý hoàn toàn. Với AWS Glue, bạn không cần bận tâm tới việc khởi tạo máy chủ, cài hệ điều hành hay cấu hình cụm Spark mà có thể tập trung trực tiếp vào logic xử lý dữ liệu.

### Các thành phần chính của AWS Glue:

1. **AWS Glue Data Catalog:** Kho lưu trữ siêu dữ liệu (Metadata) tập trung, tương thích với Apache Hive Metastore. Data Catalog lưu trữ định nghĩa bảng, lược đồ (Schema) và vị trí vật lý của các tệp tin trên Amazon S3.
2. **AWS Glue Crawlers:** Các trình quét tự động duyệt qua thư mục trên Amazon S3 để suy luận kiểu dữ liệu, nhận diện phân vùng (Partitions) và tạo hoặc cập nhật bảng trong Data Catalog.
3. **AWS Glue ETL Jobs:** Môi trường thực thi các tác vụ chuyển đổi dữ liệu viết bằng **Python** hoặc **PySpark**. Tài nguyên tính toán được đo bằng đơn vị **DPU (Data Processing Unit)** và có thể co giãn theo khối lượng dữ liệu.
4. **Glue Studio:** Giao diện trực quan cho phép thiết kế luồng ETL bằng thao tác kéo thả (No-code/Low-code), đồng thời vẫn cho phép chỉnh sửa trực tiếp mã nguồn Spark khi cần.

---

## 3. Quy trình Xây dựng một Job ETL Cơ bản trên AWS Glue

Khi ghép các thành phần trên lại, một luồng xử lý dữ liệu cơ bản trên AWS Glue thường đi qua 3 bước sau:

### Bước 1: Chuẩn bị dữ liệu thô trên Amazon S3
Tải dữ liệu thô (Raw Data) lên một S3 Bucket chỉ định, thường ở các định dạng quen thuộc như CSV hoặc JSON.

### Bước 2: Chạy Glue Crawler để tạo Metadata
Tạo một Crawler trỏ vào đường dẫn thư mục dữ liệu thô trên S3. Khi Crawler chạy xong:
* Schema của dữ liệu (tên cột, kiểu dữ liệu String, Integer, Double...) sẽ được ghi nhận vào Data Catalog.
* Bạn có thể truy vấn thử ngay bảng dữ liệu đó bằng câu lệnh SQL trên Amazon Athena.

### Bước 3: Viết và cấu hình Glue ETL Job
Tiếp theo, thiết lập tác vụ ETL trong AWS Glue Studio:
* **Nguồn (Data Source):** Đọc từ bảng Data Catalog vừa tạo ở Bước 2.
* **Chuyển đổi (Transform):** Dùng các hàm của Glue DynamicFrame hoặc Spark DataFrame để:
  * Loại bỏ các cột không cần thiết (`DropFields`).
  * Xử lý giá trị bị khuyết hoặc ép kiểu dữ liệu (`ApplyMapping`).
  * Lọc bỏ các dòng dữ liệu không hợp lệ.
* **Đích (Data Target):** Ghi dữ liệu đã làm sạch sang một S3 Bucket khác (Curated / Cleaned Zone) theo định dạng dạng cột **Apache Parquet** nén Snappy để các hệ thống phía sau truy vấn nhanh và ít tốn chi phí quét dữ liệu hơn.

---

## 4. Ưu điểm nổi bật của AWS Glue

* **Không cần quản trị máy chủ (Serverless):** AWS tự cấp phát tài nguyên, dựng cụm và giải phóng ngay sau khi job chạy xong.
* **Tính phí theo mức dùng thực tế:** Chỉ trả tiền cho số lượng DPU và thời gian thực thi (tính theo giây).
* **Tích hợp sẵn với hệ sinh thái AWS:** Kết nối tự nhiên với Amazon S3, Amazon Athena, Amazon Redshift và AWS Lake Formation.

---

## 5. Kết luận

AWS Glue giúp người làm dữ liệu bỏ qua phần lớn khâu dựng và quản trị cụm Spark để tập trung vào việc làm sạch, biến đổi dữ liệu. Nếu bạn mới bắt đầu học Data Engineering trên AWS, làm quen với Glue Data Catalog, Crawler và một vài job PySpark cơ bản là điểm khởi đầu rất thực tế để tự tay dựng pipeline trên S3.
