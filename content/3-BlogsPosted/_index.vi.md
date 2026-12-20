---
title: "Các bài blogs đã đăng"
date: 2026-12-20
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Trang này tổng hợp các bài viết chia sẻ kiến thức kỹ thuật mà nhóm mình đã đăng trên cộng đồng **[AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj)** trong thời gian tham gia chương trình thực tập First Cloud AI Journey.

Nội dung các bài xoay quanh các bài toán Cloud Data Engineering quen thuộc khi làm việc trên AWS — từ thiết kế luồng nhận Webhook an toàn với API Gateway, S3, SQS FIFO cho tới lựa chọn và tối ưu các luồng ETL serverless với AWS Glue và AWS Lambda:

---

### [Blog 1: Nhận Webhook trên AWS – Tại sao không nên xử lý thẳng ngay lúc nhận request?](3.1-Blog1/)
* **Người thực hiện:** Nguyễn Tiến Đạt (Nhóm HelloWorld)
* **Ngày đăng:** 20/12/2026
* **Liên kết cộng đồng:** [Bài viết trên AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/posts/2376947346403557/)
* **Tóm tắt nội dung:** Giải thích lý do nên tách riêng bước tiếp nhận và bước xử lý Webhook trên AWS bằng mô hình **API Gateway -> Lambda nhận -> Amazon S3 (Raw) -> Amazon SQS FIFO -> Lambda xử lý**, giúp trả về `200 OK` nhanh chống timeout, giữ lại dữ liệu gốc để replay, đảm bảo thứ tự bằng `MessageGroupId` và cách ly tin lỗi qua DLQ.

---

### [Blog 2: AWS Glue - ETL dành cho người mới bắt đầu](3.2-Blog2/)
* **Người thực hiện:** Nguyễn Đình Tấn Lộc (Nhóm HelloWorld)
* **Ngày đăng:** 20/10/2026
* **Liên kết cộng đồng:** [Bài viết trên AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2310454073052885/)
* **Tóm tắt nội dung:** Giới thiệu dễ hiểu về AWS Glue, vai trò của dịch vụ Serverless Data Integration trong kiến trúc Data Lake và hướng dẫn từng bước xây dựng một ETL job cơ bản bằng PySpark để làm sạch, chuyển đổi dữ liệu trên Amazon S3.

---

### [Blog 3: AWS Glue vs AWS Lambda - Chọn cái nào cho công việc ETL của bạn?](3.3-Blog3/)
* **Người thực hiện:** Nguyễn Đình Tấn Lộc (Nhóm HelloWorld)
* **Ngày đăng:** 28/10/2026
* **Liên kết cộng đồng:** [Bài viết trên AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2319155848849374/)
* **Tóm tắt nội dung:** So sánh trực tiếp hai dịch vụ tính toán serverless quen thuộc của AWS dựa trên thời gian chạy (Timeout), dung lượng dữ liệu, khả năng xử lý phân tán và cách tính phí, kèm ma trận chọn công cụ theo từng nhu cầu thực tế.

---

### [Blog 4: AWS Glue Bookmarks - Cách xử lý data tăng dần mà không tốn thêm chi phí](3.4-Blog4/)
* **Người thực hiện:** Nguyễn Đình Tấn Lộc (Nhóm HelloWorld)
* **Ngày đăng:** 03/11/2026
* **Liên kết cộng đồng:** [Bài viết trên AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2325017111596581/)
* **Tóm tắt nội dung:** Giải thích cách hoạt động của Job Bookmarks trong AWS Glue để tự động đọc dữ liệu tăng dần (Incremental Data Loading), giúp rút ngắn thời gian chạy cụm Spark, tiết kiệm chi phí DPU và hạn chế trùng lặp bản ghi.
