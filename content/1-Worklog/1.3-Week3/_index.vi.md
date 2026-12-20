---
title: "Worklog Tuần 3"
date: 2026-10-21
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

> **Tuần 3:** 15/10/2026 – 21/10/2026 | **Trọng tâm:** Custom VPC Multi-AZ, NAT Gateway, VPC Endpoints & Amazon S3 Data Lake
> **Công nghệ / Lab chính:** Amazon VPC, Public/Private Subnets, IGW, NAT Gateway, VPC Gateway Endpoints, Security Group vs NACL, Amazon S3, Parquet/Snappy, S3 Lifecycle Rules

Tuần này mình có 2 buổi lên văn phòng AWS (Thứ Sáu 16/10 và Thứ Tư 21/10). Nửa đầu tuần làm xong phần mạng VPC để hiểu cách cô lập hạ tầng dữ liệu, nửa sau tuần chuyển sang **Amazon S3** — kho lưu trữ chính của mọi kiến trúc Data Lake trên AWS.

### Nhật ký từng ngày

#### Thứ Năm, 15/10 — Thiết kế Custom VPC Multi-AZ & Route Table
- Bắt đầu bài lab [Amazon VPC](https://000003.awsfcaj.com/): tự tạo VPC riêng với dải `10.0.0.0/16` ở `ap-southeast-1`, chia làm 4 subnet `/24` rải đều 2 AZ (2 Public Subnet và 2 Private Subnet).
- Tạo **Internet Gateway (IGW)** gắn vào VPC, tạo Route Table riêng cho Public Subnet có route `0.0.0.0/0 -> IGW`, và tách riêng Private Route Table.
- So sánh lại Security Group (stateful, chỉ có rule Allow, gắn cấp instance/ENI) với NACL (stateless, xét rule theo số thứ tự, gắn cấp subnet).
> *Vướng mắc:* Tạo xong Private Subnet nhưng quên gắn vào Private Route Table, nó tự ăn theo Main Route Table có IGW nên thành ra vẫn ra internet trực tiếp được. May kiểm tra lại mục Subnet Associations mới phát hiện.

#### Thứ Sáu, 16/10 `[Văn phòng AWS]` — NAT Gateway, VPC Endpoints & hỏi mentor về chi phí mạng
- Lên văn phòng Bitexco làm tiếp phần **NAT Gateway** đặt ở Public Subnet để máy trong Private Subnet có thể gọi ra ngoài kéo package/gọi API mà vẫn không bị truy cập từ internet vào.
- Hỏi mentor về bài toán chi phí mạng khi làm đồ án sinh viên: mentor lưu ý NAT Gateway tính tiền theo giờ (~$32/tháng) cộng phí data transfer. Với S3 và DynamoDB thì nên dùng **Gateway VPC Endpoint** (miễn phí hoàn toàn, traffic đi nội bộ AWS). Còn với đồ án chạy serverless (Lambda/SQS/S3/DynamoDB), nếu không bắt buộc thì có thể để VPC thành tùy chọn bật/tắt (`with_vpc`) cho đỡ tốn credit.
- Dọn sạch NAT Gateway và Elastic IP ngay trước khi rời văn phòng để tránh bị trừ tiền qua cuối tuần.

#### Thứ Bảy - Chủ Nhật, 17/10 - 18/10
- Nghỉ cuối tuần, xem thêm mấy bài viết về kiến trúc **Medallion (Raw / Bronze / Silver / Gold)** trên Amazon S3.

#### Thứ Hai, 19/10 — Học Amazon S3 & tổ chức thư mục Data Lake
- Làm bài lab về **Amazon S3**: tạo bucket đặt tên chuẩn, bật **Block Public Access**, tìm hiểu các Storage Class (`Standard`, `Intelligent-Tiering`, `Standard-IA`, `Glacier Instant Retrieval`) và cách viết **Lifecycle Rules**.
- Lên bản nháp cách chia tầng lưu trữ trên S3 cho bài toán dữ liệu vận đơn sau này: `raw/` giữ nguyên JSON gốc 30 ngày để phòng trường hợp cần replay, `bronze/` lưu dữ liệu chuẩn hóa trung gian, còn `silver/` và `gold/` lưu định dạng cột **Apache Parquet** nén **Snappy**.
- Viết thử Bucket Policy chặn toàn bộ kết nối HTTP thường bằng điều kiện `aws:SecureTransport = false`.

#### Thứ Ba, 20/10 — Thử nghiệm Parquet vs JSON & vấn đề Small Files trên S3
- Viết script Python nhỏ dùng `pandas` / `pyarrow` xuất thử khoảng 50.000 dòng dữ liệu đơn hàng giả lập ra 2 định dạng: JSON dòng (JSONL) và Parquet nén Snappy, rồi upload lên MinIO/S3 so dung lượng.
- File Parquet nhẹ hơn khoảng 5-6 lần so với JSON gốc và sau này query chỉ cần đọc đúng cột cần lấy thay vì đọc hết cả file.
- Đọc thêm về **Small Files Problem** trên Data Lake: nếu mỗi webhook đẩy thẳng thành 1 file 2KB lên S3 thì vài ngày sẽ sinh ra hàng chục ngàn file nhỏ, làm Athena/Spark tốn thời gian list object rất lâu, nên tầng phân tích phải có bước gom file (compaction).

#### Thứ Tư, 21/10 `[Văn phòng AWS]` — Rà soát lab S3/VPC & bàn kiến trúc lưu trữ với nhóm
- Lên văn phòng Bitexco ngồi cùng mấy bạn trong nhóm để thống nhất phần lưu trữ cho đề tài **GHN Logistics Analytics Platform**.
- Thảo luận việc tách **Raw S3** làm lớp đệm an toàn trước khi đẩy sang SQS FIFO, để lỡ Lambda xử lý phía sau có lỗi schema thì vẫn còn payload gốc để chạy lại.
- Chốt tuần sau chuyển sang học sâu **Amazon DynamoDB** và so sánh với **Amazon RDS** để chọn đúng DB cho luồng tra cứu đơn hàng thời gian thực.

### Chốt lại cuối tuần
- [x] Dựng thành công Custom VPC Multi-AZ (Public/Private Subnets, IGW, NAT Gateway, Gateway Endpoint S3) và dọn sạch sau lab.
- [x] Nắm được cách tổ chức S3 Data Lake (Medallion), Bucket Policy ép HTTPS và cấu hình Lifecycle Rules.
- [x] Tự benchmark được chênh lệch dung lượng giữa JSONL và Parquet (Snappy) bằng Python trên MinIO/S3.

**Tuần tới làm gì:** Tập trung vào **Amazon DynamoDB** (thiết kế Partition Key/Sort Key, On-Demand, Conditional Writes để chống ghi đè sai thứ tự) và so sánh với **Amazon RDS**.

**Tài liệu đã xem:**
- [Amazon VPC Lab (000003)](https://000003.awsfcaj.com/)
- [VPC Gateway Endpoints for S3 & DynamoDB](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)
- [Amazon S3 Storage Classes & Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
