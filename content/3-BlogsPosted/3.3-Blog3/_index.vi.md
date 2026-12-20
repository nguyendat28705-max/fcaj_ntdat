---
title: "AWS Glue vs AWS Lambda - Chọn Cái Nào Cho Công Việc ETL Của Bạn?"
date: 2026-10-28
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---


* **Người thực hiện:** Nguyễn Đình Tấn Lộc (Nhóm HelloWorld)
* **Ngày đăng bài:** 28/10/2026
* **Diễn đàn công bố:** [Cộng đồng AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2319155848849374/)

![AWS Glue vs AWS Lambda](/images/3-BlogsPosted/blog2.png)

---

## 1. Đặt Vấn Đề

Khi xây dựng các pipeline dữ liệu không máy chủ (Serverless Data Pipelines) trên AWS, hai cái tên hay được cân nhắc nhất cho bước chuyển đổi dữ liệu là **AWS Lambda** và **AWS Glue**.

Cả hai đều có chung ưu điểm của mô hình Serverless: không cần quản trị máy chủ, tự co giãn và chỉ trả tiền khi chạy. Tuy nhiên, nếu chọn nhầm công cụ cho khối lượng dữ liệu thực tế, hệ thống rất dễ chạm giới hạn kỹ thuật (như timeout hoặc tràn RAM) hoặc bị đội chi phí không đáng có.

Bài viết này so sánh trực tiếp AWS Glue và AWS Lambda theo từng tiêu chí kỹ thuật, kèm một bộ câu hỏi nhanh để bạn dễ chọn dịch vụ phù hợp.

---

## 2. So Sánh Chi Tiết Các Tiêu Chí Kỹ Thuật

| Tiêu chí kỹ thuật | AWS Lambda | AWS Glue (ETL Job) |
| :--- | :--- | :--- |
| **Mô hình tính toán** | Đơn luồng / Container thực thi vi mô | Tính toán phân tán đa nút dựa trên Apache Spark |
| **Thời gian chạy tối đa (Timeout)** | **15 phút** (Cố định, không thể tăng thêm) | Lên tới **48 giờ** hoặc không giới hạn |
| **Dung lượng bộ nhớ (RAM)** | 128 MB đến 10 GB | Tự động phân bổ theo DPU (1 DPU = 16 GB RAM + 4 vCPUs) |
| **Bộ nhớ tạm thời (Scratch Disk)** | 512 MB đến 10 GB (`/tmp`) | Không giới hạn nhờ liên kết ổ đĩa mạng phân tán |
| **Độ trễ khởi động (Cold Start)** | Rất thấp (vài trăm mili-giây) | Mất từ 10 giây đến vài phút để khởi động cụm Spark |
| **Kích thước dữ liệu phù hợp** | Dưới 100 MB / tệp (Micro-batch, Single record) | Từ vài Gigabyte đến hàng trăm Terabyte (Big Data) |
| **Mô hình tính phí** | Số lượng invocations + thời gian chạy (mili-giây) | Số lượng DPU tiêu thụ theo thời gian chạy (tính theo giây) |

---

## 3. Khi Nào Nên Dùng Dịch Vụ Nào?

Nhìn vào bảng giới hạn phía trên, có thể thấy mỗi dịch vụ sinh ra cho một nhóm bài toán khá tách bạch:

### Khi nào nên chọn AWS Lambda?
AWS Lambda rất phù hợp với các luồng **hướng sự kiện (Event-driven)** cần phản hồi nhanh:
* **Xử lý tệp nhỏ, đơn lẻ:** Khi một tệp CSV hoặc JSON vài Megabyte vừa được tải lên S3 (`s3:ObjectCreated:*`), Lambda có thể chạy ngay để kiểm tra hợp lệ (Validation), bóc tách dữ liệu và ghi vào Amazon DynamoDB hoặc Amazon RDS.
* **Xử lý luồng sự kiện gần thời gian thực:** Đóng vai trò consumer đọc các lô bản ghi nhỏ từ Amazon Kinesis Data Streams hoặc Amazon SQS.
* **Cần độ trễ thấp:** Các tác vụ cần hoàn tất trong vài giây mà không thể chờ khởi động cụm Spark.

### Khi nào nên chọn AWS Glue?
AWS Glue là lựa chọn hợp lý hơn hẳn cho các bài toán **xử lý lô dữ liệu lớn (Heavy Batch ETL)**:
* **Dữ liệu vượt quá sức chứa RAM đơn lẻ:** Khi tệp đầu vào lên tới hàng chục Gigabyte, nạp hết vào một hàm Lambda sẽ gây lỗi tràn bộ nhớ (Out-of-Memory). Cụm Spark của Glue sẽ chia nhỏ thành các partition và xử lý song song trên nhiều worker.
* **Phép biến đổi phức tạp:** Cần JOIN nhiều bảng lịch sử lớn, gom nhóm (Aggregation) nặng hoặc chuẩn hóa lại schema trên tập dữ liệu lớn.
* **Chuyển đổi định dạng lưu trữ Data Lake:** Chuyển dữ liệu thô sang định dạng dạng cột nén như **Apache Parquet**, **ORC** hoặc làm việc với định dạng bảng mở như **Apache Iceberg**.
* **Thời gian chạy dài:** Các tác vụ xử lý dễ vượt quá giới hạn 15 phút của Lambda.

---

## 4. Ma Trận Quyết Định Kiến Trúc (Architecture Decision Matrix)

Nếu vẫn đang phân vân, bạn có thể rà nhanh theo 4 câu hỏi dưới đây:

1. *Dữ liệu đầu vào là sự kiện đơn lẻ hay tệp nhỏ (< 100 MB) và cần xử lý ngay lập tức?*  
   $\rightarrow$ **Chọn AWS Lambda**.
2. *Dữ liệu có dung lượng từ hàng Gigabyte trở lên hoặc cần JOIN nhiều tập dữ liệu lớn?*  
   $\rightarrow$ **Chọn AWS Glue**.
3. *Tác vụ tính toán có nguy cơ chạy vượt quá 15 phút?*  
   $\rightarrow$ **Chọn AWS Glue**.
4. *Xét về chi phí:*  
   * Với tệp nhỏ chạy rải rác: Lambda tiết kiệm hơn vì tính tiền theo mili-giây.
   * Với dữ liệu lớn cần Spark: Glue hợp lý và gọn hơn vì chạy song song sẵn, không phải tự chia nhỏ tệp để gọi hàng ngàn Lambda cùng lúc.

---

## 5. Mô Hình Kiến Trúc Kết Hợp

Trong các hệ thống thực tế, bạn không nhất thiết phải chọn một bỏ một — hai dịch vụ này thường đi chung với nhau theo từng tầng:
* **Tầng thu nạp (Ingestion):** AWS Lambda làm bước lọc và kiểm tra nhanh ngay khi tệp mới lên S3 Raw.
* **Tầng tổng hợp (Batch Enrichment):** AWS Glue chạy định kỳ (theo lịch EventBridge hoặc Step Functions) để biến đổi dữ liệu từ S3 Raw sang S3 Gold phục vụ phân tích.

---

## 6. Lời Kết

Không có dịch vụ nào thắng tuyệt đối trong mọi trường hợp — quan trọng là chọn đúng công cụ với dung lượng dữ liệu và yêu cầu độ trễ của bài toán. Nắm rõ giới hạn của AWS Lambda và AWS Glue từ đầu sẽ giúp bạn thiết kế pipeline gọn, ổn định và dễ kiểm soát chi phí hơn nhiều.
