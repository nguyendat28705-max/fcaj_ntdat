---
title: "Worklog Tuần 4"
date: 2026-10-28
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

> **Tuần 4:** 22/10/2026 – 28/10/2026 | **Trọng tâm:** Amazon DynamoDB Key Design, Conditional Writes & So sánh với Amazon RDS
> **Công nghệ / Lab chính:** Amazon DynamoDB (PK/SK, On-Demand, GSI, TTL, ConditionExpression), `boto3` + `Decimal`, Amazon RDS (PostgreSQL, Multi-AZ, Read Replica)

Tuần này mình tập trung vào mảng cơ sở dữ liệu cho tầng phục vụ vận hành (Operational Serving). Trọng tâm lớn nhất là **Amazon DynamoDB** vì phần mình định nhận trong đồ án nhóm sẽ xử lý ghi trạng thái đơn hàng thời gian thực và chống ghi đè bản ghi cũ ngay trên DynamoDB.

### Nhật ký từng ngày

#### Thứ Năm, 22/10 — Cơ chế Partition Key / Sort Key & Access Patterns trên DynamoDB
- Đọc tài liệu **Amazon DynamoDB** về cách phân tán dữ liệu theo hash của Partition Key (`pk`), khái niệm **Hot Partition**, và lý do thiết kế NoSQL phải liệt kê truy vấn trước rồi mới chốt khóa.
- Thử thiết kế sơ bộ bảng `Orders` cho dữ liệu vận đơn: chọn `pk = ORDER#<order_code>` để phân tán đều theo mã đơn (không bị dồn vào một vài partition như khi chọn `status` làm khóa), kèm `sk = YYYY-MM-DD` theo ngày tạo đơn.
- Tìm hiểu sự khác nhau giữa **On-Demand** (trả theo từng request đọc/ghi, không tốn tiền khi rảnh) và **Provisioned** (đặt trước RCU/WCU, hợp tải ổn định lớn).

#### Thứ Sáu, 23/10 `[Văn phòng AWS]` — Thực hành DynamoDB & hỏi mentor về bài toán Out-of-Order
- Lên văn phòng AWS ở Bitexco thực hành tạo bảng DynamoDB, thêm Global Secondary Index (GSI) và bật Time-to-Live (TTL) cho các bảng tạm như danh sách theo dõi đơn mở (`watchlist`).
- Trao đổi với mentor về trường hợp webhook từ đơn vị vận chuyển bị rớt mạng rồi đến muộn: ví dụ đơn đã `delivered` lúc 11:00 nhưng 11:05 mới nhận lại gói tin `delivering` cũ. Mentor gợi ý dùng **DynamoDB Conditional Writes (`ConditionExpression`)** để kiểm tra điều kiện trực tiếp (atomic) ngay lúc ghi, khỏi phải `GetItem` rồi mới `PutItem` gây race condition.

#### Thứ Bảy - Chủ Nhật, 24/10 - 25/10
- Nghỉ cuối tuần, ngồi đọc thêm tài liệu cú pháp `ConditionExpression` và mã lỗi `ConditionalCheckFailedException` của DynamoDB.

#### Thứ Hai, 26/10 — Viết script `boto3` test `ConditionExpression` trên LocalStack
- Viết thử một script Python dùng `boto3` nối vào LocalStack (`http://localhost:4566`) để test các thao tác `put_item`, `get_item`, `query` và `ConditionExpression`.
- Thử mô phỏng kịch bản: ghi đơn với `status = delivered`, `is_terminal = true`, sau đó gửi lại một `put_item` cũ có điều kiện `attribute_not_exists(pk) OR is_terminal = :false`. Kiểm tra thấy DynamoDB chặn ngay và trả về `ConditionalCheckFailedException`, mình bắt lỗi này coi như bản ghi trùng (idempotent no-op).
> *Vướng mắc:* Lúc đẩy dict Python chứa số thực `float` (ví dụ `shipping_fee: 32500.5`) vào DynamoDB thì `boto3` văng lỗi `TypeError: Float types are not supported. Use Decimal types instead`. Mình phải viết thêm một hàm đệ quy đổi toàn bộ `float` sang `Decimal` trước khi ghi.

#### Thứ Ba, 27/10 — Học Amazon RDS (PostgreSQL) & so sánh chọn DB
- Làm bài lab cơ bản về **Amazon RDS** (tạo PostgreSQL `db.t3.micro` Free Tier, xem cấu hình Subnet Group, Multi-AZ failover, Automated Backup và Read Replica), sau đó xóa DB ngay để khỏi quên tắt.
- So sánh trực tiếp RDS với DynamoDB cho đồ án GHN: RDS mạnh về `JOIN` nhiều bảng và giao dịch phức tạp, nhưng phải trả tiền chạy instance 24/7; còn tầng phục vụ CSKH chỉ cần tra cứu điểm lẻ theo `order_code` dưới 15ms nên DynamoDB On-Demand vừa nhanh hơn vừa rẻ hơn (~$2.5/tháng).

#### Thứ Tư, 28/10 — Thử nghiệm `Query` vs `Scan` & tổng hợp ghi chú Tuần 4
- Test lại hiệu năng giữa `GetItem` / `Query` (truy xuất thẳng theo `pk`) với `Scan` (quét toàn bộ bảng) trên LocalStack và ghi chú lại quy tắc cấm dùng `Scan` trong code production.
- Cập nhật nhật ký Tuần 4 lên Hugo và đọc trước tài liệu về AWS Lambda và SQS FIFO cho tuần sau.

### Chốt lại cuối tuần
- [x] Nắm được cách thiết kế khóa `pk`/`sk`, On-Demand capacity, GSI và TTL trên Amazon DynamoDB.
- [x] Viết được script `boto3` test thành công `ConditionExpression` và hàm chuyển đổi `Decimal` trên LocalStack.
- [x] Chạy thử lab Amazon RDS (PostgreSQL) và chốt rõ lý do chọn DynamoDB cho tầng Real-time Serving của đồ án.

**Tuần tới làm gì:** Học luồng xử lý sự kiện serverless gồm **API Gateway, AWS Lambda (`arm64`), Amazon SQS FIFO + DLQ và EventBridge**.

**Tài liệu đã xem:**
- [Amazon DynamoDB Core Components & Key Design](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html)
- [DynamoDB Condition Expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)
- [Amazon RDS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)
