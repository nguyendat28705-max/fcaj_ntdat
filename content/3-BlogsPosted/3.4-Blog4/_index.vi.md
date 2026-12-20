---
title: "Amazon SQS - Tại sao không nên để Amazon S3 gọi AWS Lambda trực tiếp trong mọi trường hợp?"
date: 2026-12-16
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

* **Người thực hiện:** Nguyễn Vũ Minh (Nhóm HelloWorld)
* **Ngày đăng bài:** 16/12/2026
* **Diễn đàn công bố:** [Cộng đồng AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj)

![Bài viết Amazon SQS trên AWS Study Group VN](/images/3-BlogsPosted/blog_sqs_post.png)

![Amazon SQS giữa S3 và Lambda](/images/3-BlogsPosted/blog_sqs.jpg)

---

## 1. Amazon SQS đóng vai trò gì?

Hãy tưởng tượng bạn đang xây dựng một Data Pipeline trên AWS: mỗi khi có file CSV hoặc Parquet mới được tải lên **Amazon S3**, hệ thống cần tự động kích hoạt **AWS Lambda** để kiểm tra dữ liệu và khởi chạy quá trình ETL. Nếu kết nối trực tiếp S3 với Lambda, hệ thống dễ bị quá tải khi hàng ngàn file được đẩy lên cùng lúc và khó khôi phục các sự kiện lỗi.

**Amazon SQS (Simple Queue Service)** là dịch vụ hàng đợi tin nhắn do AWS quản lý hoàn toàn, đóng vai trò như một phòng chờ công việc. Khi Data Lake nhận 5.000 file trong vài phút, S3 gửi thông báo vào SQS, còn Lambda lấy từng lô nhỏ (batch) ra xử lý theo đúng sức chịu tải của mình.

---

## 2. 4 lợi ích lớn khi đặt SQS giữa S3 và Lambda

* **Decoupling (Tách biệt thành phần):** S3 chỉ việc báo có file mới, SQS giữ thông báo, còn Lambda xử lý khi sẵn sàng. Hai bên không còn phụ thuộc cứng vào nhau.
* **Buffering (Điều tiết tải):** Khi lượng file tăng đột biến, SQS giữ lại các thông báo đang chờ để Lambda xử lý từ từ theo mức concurrency cho phép, tránh sập luồng.
* **Retry (Tự động thử lại):** Nếu Lambda xử lý lỗi, thông báo không bị mất đi mà sẽ quay lại hàng đợi để thử lại sau khi hết thời gian chờ.
* **Dead-Letter Queue (Cách ly bản tin lỗi):** Nếu một file lỗi liên tục sau nhiều lần thử lại, nó được đẩy sang hàng đợi lỗi riêng (DLQ) để Data Engineer kiểm tra nguyên nhân và xử lý lại sau.

---

## 3. Cơ chế quan trọng: Visibility Timeout

Khi Lambda lấy một message từ SQS ra xử lý, message đó sẽ tạm thời ẩn đi khỏi các worker khác trong khoảng thời gian gọi là **Visibility Timeout**:
* Nếu Lambda xử lý xong, message bị xóa khỏi queue.
* Nếu Lambda lỗi, hết thời gian Visibility Timeout thì message hiện lại để được xử lý tiếp.

**Mẹo thực chiến:** Theo khuyến nghị của AWS, bạn nên đặt **Visibility Timeout tối thiểu gấp 6 lần thời gian timeout của Lambda** (ví dụ Lambda timeout 30s thì Visibility Timeout ít nhất 180s) để tránh tình trạng message hiện lại trong khi lần chạy trước còn chưa kết thúc hoặc đang chờ retry.

---

## 4. Cạm bẫy Data Engineer hay gặp: Duplicate Messages

**SQS Standard Queue** hoạt động theo cơ chế **At-least-once delivery**, nghĩa là đôi khi cùng một message có thể được giao nhiều hơn 1 lần (ví dụ Lambda đã ghi dữ liệu xuống Data Lake nhưng bị lỗi ngay trước lúc xóa message khỏi queue). Để tránh dữ liệu bị nhân đôi, Data Pipeline cần có:
* **Idempotent Processing:** Thiết kế bước ghi để chạy lại nhiều lần vẫn ra đúng một kết quả (như MERGE hoặc Upsert).
* **Deduplication:** Kiểm tra và nhận diện sự kiện đã xử lý rồi.
* **Monitoring & DLQ:** Theo dõi số lượng message tồn đọng và cảnh báo khi có message rơi vào DLQ.

---

## 5. Khi nào nên dùng và lưu ý cấu hình trên AWS

Nếu lượng file ít và đều đặn, S3 gọi thẳng Lambda vẫn rất gọn. Bạn nên đưa SQS vào kiến trúc khi hệ thống có những đợt upload hàng loạt, cần kiểm soát tốc độ chạy của Lambda, hoặc cần cơ chế Retry + DLQ rõ ràng.

Lưu ý rằng **Amazon S3 Event Notifications** gửi trực tiếp được tới SQS Standard Queue, nhưng **không hỗ trợ gửi trực tiếp tới SQS FIFO Queue**. Nếu bắt buộc cần đảm bảo thứ tự nghiêm ngặt bằng SQS FIFO, hãy cho sự kiện đi qua **Amazon EventBridge** để định tuyến vào SQS FIFO.

---

## 6. Tài liệu tham khảo (AWS Official Documentation)

* [Get Started with Amazon S3 Event-Driven Design Patterns](https://aws.amazon.com/blogs/architecture/get-started-with-amazon-s3-event-driven-design-patterns/)
* [What is Amazon SQS?](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
* [Using AWS Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
* [Amazon SQS Visibility Timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)
* [Amazon SQS Dead-Letter Queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
* [Amazon S3 Event Notifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html)
