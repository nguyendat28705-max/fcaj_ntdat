---
title: "Worklog Tuần 12"
date: 2026-12-23
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

> **Tuần 12:** 17/12/2026 – 23/12/2026 | **Trọng tâm:** Deploy AWS Staging (`ap-southeast-1`), QuickSight IAM & Kiểm thử, Minh chứng Dọn dẹp, Sự kiện AWS (`19/12`) & Hoàn thiện báo cáo Hugo
> **Công nghệ / Lab chính:** `build_lambdas.py --arch arm64`, `cdk deploy --all`, AWS Secrets Manager, Step Functions `CurationStateMachine`, Amazon Athena v3, Amazon QuickSight IAM, `docs/cleanup.md`, Hugo

Tuần cuối cùng của kỳ thực tập 3 tháng. Trong vai trò Tech Lead, mình trực tiếp phụ trách triển khai toàn bộ 5 stack CDK của **GHN Logistics Analytics Platform** lên môi trường AWS thật ở `ap-southeast-1`, kiểm thử luồng End-to-End tới QuickSight rồi dọn dẹp tài nguyên sau khi ghi nhận minh chứng. Cuối tuần mình đi tham gia buổi sự kiện cộng đồng AWS thứ hai hôm `19/12`, sau đó chốt toàn bộ báo cáo thực tập Hugo để chuẩn bị bảo vệ.

### Nhật ký từng ngày

#### Thứ Năm, 17/12 — Đóng gói Lambda `arm64` & Deploy 5 Stack CDK lên AWS `ap-southeast-1`
- Kiểm tra thông tin tài khoản và giới hạn dịch vụ (`aws sts get-caller-identity`, `aws lambda get-account-settings`), chạy `python scripts/validate_env.py` rồi đóng gói 2 gói Lambda bằng `python scripts/build_lambdas.py --arch arm64`.
- Bổ sung **IAM role với quyền tối thiểu cho QuickSight Gold** trong CDK và tinh chỉnh giới hạn concurrency của Lambda, sau đó chạy `cdk.cmd synth --all --quiet`, `cdk.cmd diff` và `cdk.cmd deploy --all -c "alert_email=<email>"` để dựng đủ 5 stack (`base`, `ingestion`, `processing`, `analytics`, `monitoring`) rồi xác nhận SNS subscription trong email.
- Nạp token thật vào Secrets Manager theo output `GhnApiSecretArn` và `WebhookSecretArn`.
> *Vướng mắc:* Lần đầu chạy `cdk deploy --all` bị báo thiếu tài nguyên bootstrap ở `ap-southeast-1`, phải chạy `cdk bootstrap aws://<ACCOUNT>/ap-southeast-1` trước rồi mới deploy lại được.

#### Thứ Sáu, 18/12 — Khởi tạo Iceberg trên AWS Athena, Chạy E2E & Minh chứng Dọn dẹp tài nguyên
- Khởi tạo bảng Iceberg và view che mờ trên AWS bằng `python scripts/init_lakehouse_local.py --env aws --bucket <DataBucketName>`, rồi đồng bộ 3 bảng dimension bằng `python scripts/sync_dimensions.py --target athena`.
- Chạy test thủ công toàn luồng trước khi bật lịch tự động: bắn webhook vào API Gateway (kết hợp test tunnel `ngrok` với GHN Staging Portal) -> kiểm tra S3 `raw/` & SQS FIFO -> tra cứu đơn lẻ trên DynamoDB `orders` (< 15ms) -> kích hoạt tay Step Functions `CurationStateMachineArn` -> kiểm tra bộ truy vấn `quicksight/kpi_queries.sql` nối với `orders_masked` và Gold trên **Amazon QuickSight**.
- Sau khi chụp đủ minh chứng trên AWS Console, mình chạy thử quy trình dọn dẹp tài nguyên (`cdk destroy --all` cùng các lệnh xóa S3/KMS/LogGroup có chính sách `RETAIN`), cập nhật lại lệnh chuẩn trong `docs/cleanup.md` và đính kèm ảnh chụp CloudFormation, Billing và AWS Credits.
> *Vướng mắc:* Lúc chạy `init_lakehouse_local.py --env aws`, một bảng Iceberg cũ từ đợt test trước vẫn trỏ vào bucket cũ khiến script báo lỗi `location mismatch`. Phải xóa sạch bảng cũ trên Glue Data Catalog rồi chạy khởi tạo lại từ đầu.

#### Thứ Bảy, 19/12 `[Sự kiện AWS]` — Tham gia sự kiện cộng đồng AWS (Buổi Event 2)
- Đi check-in tham gia buổi sự kiện cộng đồng AWS thứ hai trong tháng 12.
- Nghe thêm các chủ đề chia sẻ về xu hướng Cloud & AI, định hướng nghề nghiệp cho sinh viên sắp ra trường và giao lưu cùng cộng đồng AWS User Group / các bạn FCAJ trước khi kết thúc đợt thực tập.

#### Chủ Nhật, 20/12
- Tổng hợp ghi chú sự kiện, rà soát lại phần `5-Workshop` và `docs/cleanup.md` để chắc chắn không còn tài nguyên dư thừa nào chạy trên AWS.

#### Thứ Hai, 21/12 — Hoàn thiện tài liệu Module 1 & Cập nhật toàn bộ mục trên Hugo
- Rà soát lần cuối tài liệu walkthrough `docs/modules/01-ingestion-webhook.md`, `docs/local-webhook-guide.md` và `docs/runbook.md` trong repo `aws-workshop`.
- Cập nhật đầy đủ các mục còn lại trên website báo cáo thực tập Hugo: **1-Worklog** (đủ 12 tuần song ngữ VI/EN), **3-BlogsPosted**, **4-EventParticipated**, **5-Workshop**, **6-Self-evaluation** và **7-Feedback**.

#### Thứ Ba, 22/12 — Kiểm tra build Hugo & Diễn tập demo nhóm
- Chạy `hugo server -D` và `hugo --cleanDestinationDir` kiểm tra hiển thị toàn bộ trang tiếng Việt và tiếng Anh, đảm bảo `buildFuture = true` trong `config.toml` hiển thị đủ các mốc cuối tháng 12 và sửa các lỗi link/markdown nhỏ.
- Cả nhóm họp chạy thử kịch bản demo end-to-end đủ 5 thành viên và chốt thứ tự trình bày cho buổi bảo vệ.

#### Thứ Tư, 23/12 — Chốt slide bảo vệ & Tổng kết 12 tuần thực tập FCAJ
- Hoàn thiện slide thuyết trình tóm tắt kiến trúc **GHN Logistics Analytics Platform**. Phần mình trình bày trong vai trò Tech Lead & Module 1 tập trung vào kiến trúc Dual-Path Serverless, luồng Webhook-first Ingestion + SQS FIFO + Reconciliation 03:00 AM với Fencing Lease, cùng quá trình deploy 5 stack CDK và dọn dẹp tài nguyên trên AWS.
- Kiểm tra lại bảng AWS Billing / Cost Explorer xác nhận chi phí đang nằm gọn trong ngân sách credit thực tập, rồi chốt bản báo cáo cuối cùng để sẵn sàng bảo vệ trước mentor.

### Chốt lại cuối tuần
- [x] Deploy thành công đủ 5 stack CDK của **GHN Logistics Analytics Platform** lên AWS `ap-southeast-1`, chạy thông suốt luồng E2E tới QuickSight và lưu đủ minh chứng dọn dẹp tài nguyên AWS.
- [x] Tham gia buổi sự kiện cộng đồng AWS thứ hai (`19/12`).
- [x] Hoàn thiện toàn bộ báo cáo thực tập Hugo (song ngữ VI/EN), kiểm tra build xanh và chốt slide/kịch bản demo bảo vệ FCAJ.

**Tài liệu đã xem:**
- [AWS CDK Deployment & Bootstrapping](https://docs.aws.amazon.com/cdk/v2/guide/bootstrapping.html)
- [Amazon QuickSight with Amazon Athena](https://docs.aws.amazon.com/quicksight/latest/user/create-a-data-set-athena.html)
- Tài liệu nội bộ: `README.md`, `docs/cleanup.md`, `docs/modules/01-ingestion-webhook.md`
