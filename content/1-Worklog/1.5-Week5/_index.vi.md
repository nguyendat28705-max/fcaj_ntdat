---
title: "Worklog Tuần 5"
date: 2026-11-04
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

> **Tuần 5:** 29/10/2026 – 04/11/2026 | **Trọng tâm:** Event-driven Ingestion với API Gateway, Lambda (`arm64`), SQS FIFO/DLQ & EventBridge
> **Công nghệ / Lab chính:** Amazon API Gateway, AWS Lambda (Python / ARM64), Amazon SQS FIFO, Dead-Letter Queue (DLQ), Amazon EventBridge, CloudWatch Logs

Tuần này mình học cụm dịch vụ serverless dùng để nhận và đệm luồng sự kiện thời gian thực. Thứ Sáu 30/10 mình có buổi lên văn phòng AWS để thực hành nối API Gateway -> Lambda -> SQS FIFO -> Consumer Lambda và kiểm tra mấy bẫy cấu hình dễ sai.

### Nhật ký từng ngày

#### Thứ Năm, 29/10 — AWS Lambda (Python / `arm64`) & tối ưu Cold Start
- Học bài lab cơ bản về **AWS Lambda**: cách hoạt động của execution environment, hiện tượng cold start, và lý do nên chọn runtime kiến trúc **`arm64` (Graviton2)** vừa rẻ hơn ~20% vừa chạy Python ổn định.
- Thử viết một hàm Lambda Python nhỏ: tách phần khởi tạo `boto3.client(...)` ra ngoài hàm `lambda_handler` để tái sử dụng kết nối ở các lần warm invocation, và thử chỉnh RAM từ 128MB lên 512MB xem tốc độ chạy khác nhau ra sao (vì CPU của Lambda tăng tỷ lệ thuận theo RAM).

#### Thứ Sáu, 30/10 `[Văn phòng AWS]` — Dựng luồng API Gateway -> Lambda -> SQS FIFO & DLQ
- Lên văn phòng Bitexco thực hành nối một HTTP POST endpoint trên **API Gateway** trỏ vào Webhook Receiver Lambda, rồi đẩy message sang **Amazon SQS FIFO**.
- Cấu hình cụ thể 2 tham số quan trọng của SQS FIFO:
  - `MessageGroupId = order_code` để các sự kiện của cùng 1 đơn hàng đi đúng thứ tự, trong khi các đơn khác nhau vẫn được xử lý song song.
  - `MessageDeduplicationId = sha256(...)` để SQS tự chặn gói tin trùng trong cửa sổ 5 phút.
- Gắn thêm **Dead-Letter Queue (DLQ)** (`maxReceiveCount = 3`) để cách ly các bản tin lỗi JSON hoặc poison-pill thay vì để Lambda retry vô tận.
> *Vướng mắc:* Tạo SQS FIFO lần đầu bị báo lỗi tên queue vì quên bắt buộc phải kết thúc bằng `.fifo`, và DLQ nối vào FIFO queue cũng phải là FIFO queue luôn. Thêm nữa là quên đặt Visibility Timeout lớn hơn 6 lần timeout của Lambda consumer nên bị cảnh báo khi gắn Event Source Mapping.

#### Thứ Bảy - Chủ Nhật, 31/10 - 01/11
- Nghỉ cuối tuần, đọc thêm tài liệu về `ReportBatchItemFailures` khi dùng SQS làm trigger cho Lambda.

#### Thứ Hai, 02/11 — Xử lý lỗi Batch trên SQS Consumer & chạy thử ở LocalStack
- Dựng lại đúng mô hình `SQS FIFO -> Consumer Lambda -> DLQ` trên LocalStack để test kịch bản 1 message hỏng nằm chung batch với mấy message bình thường.
- Ghi nhận rõ hai hướng xử lý: hoặc bật `ReportBatchItemFailures` trả về danh sách `batchItemFailures`, hoặc với bài toán cần giữ thứ tự nghiêm ngặt theo từng sự kiện đơn hàng thì đặt `batch_size=1` cho gọn và an toàn.

#### Thứ Ba, 03/11 — Amazon EventBridge Cron & CloudWatch Logs cơ bản
- Học **Amazon EventBridge** (Rules & Schedules) để chạy các job định kỳ, chuẩn bị cho luồng đối soát đơn hàng lúc 03:00 sáng (Reconciliation Lambda) bù cho trường hợp webhook bị mất gói.
- Chú ý cách quy đổi cron expression từ giờ Việt Nam (GMT+7) sang giờ UTC (`03:00 GMT+7` tương ứng `20:00 UTC` ngày hôm trước).
- Kiểm tra cách đọc log Lambda trên **CloudWatch Logs** và tập thói quen log dạng JSON có cấu trúc (structured logging) thay vì `print()` bừa bãi.

#### Thứ Tư, 04/11 — Đóng gói thử Lambda Python & cập nhật Worklog
- Thử đóng gói thư viện Python (`pip install -t`) thành thư mục build gọn gàng để chuẩn bị cho cách đóng gói Lambda trong dự án nhóm sau này.
- Cập nhật xong nhật ký Tuần 5 và xem trước tài liệu về AWS Glue Data Catalog và Apache Iceberg.

### Chốt lại cuối tuần
- [x] Hiểu và chạy thử thành công luồng `API Gateway -> Lambda -> SQS FIFO -> Consumer Lambda -> DLQ`.
- [x] Nắm rõ vai trò `MessageGroupId`, `MessageDeduplicationId`, `Visibility Timeout` và `batch_size=1`.
- [x] Biết cấu hình EventBridge cron theo UTC và đọc log trên CloudWatch Logs.

**Tuần tới làm gì:** Chuyển sang lớp phân tích dữ liệu trên S3: **AWS Glue Data Catalog, Amazon Athena v3, Apache Iceberg (`MERGE INTO`)** và dựng cụm **Trino + Iceberg REST + MinIO** bằng Docker Compose ở local.

**Tài liệu đã xem:**
- [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [Amazon SQS FIFO Queues & Deduplication](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues.html)
- [Amazon EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html)
