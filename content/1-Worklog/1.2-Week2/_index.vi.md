---
title: "Worklog Tuần 2"
date: 2026-10-14
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

> **Tuần 2:** 08/10/2026 – 14/10/2026 | **Trọng tâm:** IAM Roles/Policies, AWS CLI v2, LocalStack/MinIO & EC2/EBS cơ bản
> **Công nghệ / Lab chính:** AWS IAM JSON Policy, STS, AWS CLI v2, Docker, LocalStack, MinIO, Amazon EC2, Amazon EBS, SSM Session Manager

Tuần này không có lịch lên văn phòng nên mình ở nhà tự học và thực hành kỹ phần phân quyền IAM, cài đặt bộ công cụ dòng lệnh AWS CLI v2 kết hợp môi trường giả lập LocalStack/MinIO, rồi chạy thử mấy bài lab cơ bản về EC2 và EBS.

### Nhật ký từng ngày

#### Thứ Năm, 08/10 — Tự viết IAM Policy JSON & phân biệt IAM Role với User
- Tiếp tục hoàn thiện bài [Access Management with AWS IAM](https://000002.awsfcaj.com/). Mình tập tự viết mấy file JSON policy cấp quyền giới hạn theo nguyên tắc Least Privilege (chỉ cho `s3:GetObject`, `s3:PutObject` vào đúng 1 bucket cụ thể thay vì để `*`).
- Tìm hiểu cơ chế **IAM Role** và **AWS STS (AssumeRole)** cấp temporary credentials cho dịch vụ (EC2, Lambda, Glue). Đọc kỹ mới thấy trước giờ hay tạo Access Key cứng bỏ vào file `.env` rất dễ lỡ tay push lên GitHub.
> *Vướng mắc:* Viết policy cấp quyền S3 bị nhầm giữa ARN của bucket (`arn:aws:s3:::ten-bucket`) với ARN của object bên trong (`arn:aws:s3:::ten-bucket/*`), thiếu dấu `/*` nên test `PutObject` bị báo `AccessDenied`.

#### Thứ Sáu, 09/10 — Cài AWS CLI v2 & dựng LocalStack / MinIO trên máy cá nhân
- Cài **AWS CLI v2** trên Windows, cấu hình named profile riêng bằng `aws configure --profile fcaj-dev` và test kết nối bằng `aws sts get-caller-identity`.
- Cài Docker Desktop rồi thử viết một file `docker-compose.yml` đơn giản chạy **LocalStack** (cổng `4566`) và **MinIO** (cổng `9000` / web console `9001`) để sau này test code `boto3` thoải mái ở máy cá nhân mà không sợ quên tắt tài nguyên trên AWS thật.
> *Vướng mắc:* Cài xong AWS CLI trên PowerShell gõ `aws` không nhận vì quên tắt mở lại cửa sổ terminal để nạp lại `PATH`. Lúc gọi LocalStack lần đầu cũng bị báo thiếu credentials vì chưa set `AWS_ACCESS_KEY_ID=test` và `AWS_SECRET_ACCESS_KEY=test`.

#### Thứ Bảy - Chủ Nhật, 10/10 - 11/10
- Nghỉ cuối tuần, tranh thủ xem lại mấy lệnh Linux cơ bản (`ssh`, `chmod`, `curl`, `jq`) để thứ Hai làm lab EC2 cho đỡ bỡ ngỡ.

#### Thứ Hai, 12/10 — Thực hành Amazon EC2 & các dòng Instance cho tác vụ dữ liệu
- Làm bài lab [Introduction to Amazon EC2](https://000004.awsfcaj.com/): khởi tạo một máy ảo Ubuntu `t3.micro` (Free Tier) ở `ap-southeast-1`, tạo key pair `.pem`, chỉnh Inbound Rule của Security Group chỉ mở port 22 cho đúng IP nhà mình.
- Đọc thêm phân loại dòng máy EC2 liên quan tới Data Engineering: `T/M` cho tác vụ chung, `C` (Compute-optimized) cho xử lý tính toán nặng, `R` (Memory-optimized) cho các tác vụ ngốn RAM như Spark hoặc cache lớn.
- Tìm hiểu thêm **AWS Systems Manager (SSM) Session Manager** để vào thẳng shell EC2 qua trình duyệt/CLI mà không cần mở port 22 hay gán Public IP.

#### Thứ Ba, 13/10 — Tìm hiểu Amazon EBS, Snapshots & Instance Store
- Thực hành tạo thêm một ổ **EBS Volume (`gp3`)**, gắn vào máy EC2 đang chạy, format và mount thử trong Linux; sau đó thử chụp **EBS Snapshot** (cơ chế backup gia tăng lưu ngầm trên S3).
- Phân biệt rõ 3 loại lưu trữ hay gặp: `gp3` (SSD đa dụng chỉnh được IOPS/throughput), `st1` (HDD throughput cao hợp lưu log tuần tự/Big Data) và **Instance Store** (ổ tạm gắn vật lý, stop máy là mất sạch, chỉ dùng làm scratch/shuffle disk).
- Terminate máy EC2 và xóa luôn volume/snapshot thử nghiệm ngay sau khi làm xong.
> *Vướng mắc:* Suýt quên kiểm tra mục Elastic IP sau khi tắt EC2 (nếu để dư Elastic IP không gắn máy đang chạy sẽ bị tính phí lẻ mỗi giờ).

#### Thứ Tư, 14/10 — Ôn lại AWS Global Infra & đọc trước lý thuyết VPC
- Đọc lại phần AWS Global Infrastructure (Regions, AZs, Edge Locations) và mô hình Shared Responsibility để hệ thống hóa kiến thức 2 tuần đầu.
- Đọc trước khái niệm CIDR, Subnetting (`/16`, `/24`), Internet Gateway và NAT Gateway để tuần 3 lên văn phòng làm lab mạng VPC cho nhanh.

### Chốt lại cuối tuần
- [x] Hiểu rõ và tự viết được JSON IAM Policy cơ bản, phân biệt IAM User vs IAM Role.
- [x] Cài xong AWS CLI v2, chạy ổn định LocalStack và MinIO qua Docker ở máy cá nhân.
- [x] Thực hành xong lab EC2, gắn/mount ổ EBS `gp3`, chụp snapshot và dọn sạch tài nguyên.

**Tuần tới làm gì:** Tập trung học phần mạng (Custom VPC Multi-AZ, NAT Gateway, VPC Endpoints cho S3/DynamoDB) và bắt đầu vào kho lưu trữ chính của Data Engineering là Amazon S3 Data Lake.

**Tài liệu đã xem:**
- [Access Management with AWS IAM (000002)](https://000002.awsfcaj.com/)
- [Introduction to Amazon EC2 (000004)](https://000004.awsfcaj.com/)
- [AWS CLI v2 Documentation](https://docs.aws.amazon.com/cli/latest/userguide/)
- [Amazon EBS Volume Types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html)
