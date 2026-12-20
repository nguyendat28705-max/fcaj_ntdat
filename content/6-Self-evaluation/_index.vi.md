---
title: "Tự đánh giá"
date: 2026-12-20
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong 12 tuần thực tập theo chương trình **Workforce Bootcamp - First Cloud AI Journey (FCAJ)** tại **Amazon Web Services Vietnam** (từ **01/10/2026** đến **01/01/2027**), mình có cơ hội làm việc thực tế với các dịch vụ **AWS Serverless & Data Engineering** và lần đầu thử sức ở vai trò điều phối kỹ thuật cho một dự án nhóm hoàn chỉnh.

Trong dự án **GHN Logistics Analytics Platform** của nhóm 5 thành viên, mình đảm nhận vai trò **Member 1 (Tech Lead & Webhook Ingestion)**. Về phần môi trường phát triển, mình dựng bộ **Docker Compose** chạy local (gồm **LocalStack**, **MinIO**, **Iceberg REST Catalog** và **Trino**) kèm script khởi tạo tài nguyên và máy chủ nhận webhook để mọi người trong nhóm có thể code và test độc lập trước khi đưa lên cloud.

Ở phân hệ thu thập dữ liệu, mình triển khai luồng **Webhook-first** với **API Gateway**, **Webhook Receiver Lambda** (hỗ trợ xác thực **HMAC-SHA256** và shared token), sao lưu **S3 Raw**, đăng ký **DynamoDB Watchlist** và đẩy sự kiện vào **SQS FIFO**. Mình cũng viết tác vụ đối soát hằng ngày lúc **03:00 AM (Reconciliation Job)** dùng khóa phân tán **Fencing Lease** trên DynamoDB kết hợp kiểm tra `business_hash` để bù các sự kiện bị sót mà không ghi trùng.

Với vai trò Tech Lead, mình phụ trách duy trì hạ tầng **AWS CDK (Python)**, bao gồm `IngestionStack` và các điều chỉnh liên stack như đồng nhất cấu hình local/AWS, gỡ bỏ phần streaming cũ không còn dùng, chỉnh giới hạn concurrency của Lambda cho phù hợp tài khoản quota thấp và rà lại quyền IAM tối thiểu. Sau khi các phân hệ tích hợp xong, mình trực tiếp đóng gói, triển khai trọn bộ 5 stack lên **AWS** (`cdk deploy --all`, cấu hình Secrets Manager, kiểm thử end-to-end trên cloud) và dọn dẹp tài nguyên sau khi kết thúc dự án.

Nhìn lại sau 12 tuần, ngoài kiến thức kỹ thuật, mình học được nhiều về cách cân nhắc thiết kế hệ thống, phối hợp giữa các phân hệ độc lập, giữ kỷ luật code và xử lý những ràng buộc thực tế khi triển khai lên AWS.

Dưới đây là phần tự đánh giá của mình theo từng tiêu chí trong suốt kỳ thực tập:

| STT | Tiêu chí | Mô tả | Tốt | Khá | Trung bình |
| --- | :--- | :--- | :---: | :---: | :---: |
| 1 | **Kiến thức và kỹ năng chuyên môn** | Áp dụng các dịch vụ AWS serverless (API Gateway, Lambda, SQS FIFO, DynamoDB, S3, EventBridge, Secrets Manager), AWS CDK (Python), Docker/LocalStack và quy trình triển khai lên AWS vào dự án thực tế | - | X | - |
| 2 | **Khả năng học hỏi** | Làm quen nhanh với AWS CDK, kiến trúc serverless data lakehouse, cơ chế khóa phân tán (Fencing Lease) và cách vận hành cơ bản trên cloud | X | - | - |
| 3 | **Chủ động** | Tự đề xuất và dựng môi trường Docker local, đồng nhất cấu hình dùng chung giữa local/AWS, xử lý các vướng mắc về quota/typecheck và viết tài liệu triển khai, dọn dẹp | X | - | - |
| 4 | **Tinh thần trách nhiệm** | Theo sát tiến độ và chất lượng cho phân hệ Ingestion, hạ tầng dùng chung, quá trình deploy lên AWS và dọn dẹp tài nguyên sau dự án | X | - | - |
| 5 | **Kỷ luật** | Tuân thủ lịch trình nhóm, quy trình Git/PR, tiêu chuẩn kiểm tra code (`ruff`, `mypy`) và nguyên tắc bảo mật (không hardcode thông tin bí mật) | X | - | - |
| 6 | **Tính cầu tiến** | Lắng nghe góp ý từ Mentor và các bạn trong nhóm để chỉnh sửa các CDK stack, quyền IAM tối thiểu và tài liệu vận hành | X | - | - |
| 7 | **Giao tiếp** | Trao đổi rõ ràng với nhóm và Mentor về các thay đổi kiến trúc, hợp đồng dữ liệu giữa các phân hệ và cách xử lý khi gặp lỗi | X | - | - |
| 8 | **Hợp tác nhóm** | Phối hợp tích hợp giữa 5 phân hệ độc lập (Ingestion, Serving, Lakehouse, Security, QA/BI) và hỗ trợ các bạn gỡ vướng khi chạy local lẫn trên AWS | - | X | - |
| 9 | **Ứng xử chuyên nghiệp** | Giữ thái độ tôn trọng, trung thực, có trách nhiệm và hợp tác trong suốt kỳ thực tập | X | - | - |
| 10 | **Tư duy giải quyết vấn đề** | Phân tích và xử lý được các vấn đề lệch môi trường local/AWS, tranh chấp tiến trình đối soát (Fencing Lease), giới hạn concurrency của Lambda và phụ thuộc giữa các CDK stack | X | - | - |
| 11 | **Đóng góp vào dự án/tổ chức** | Dựng môi trường Docker local, xây dựng luồng Webhook Ingestion & Reconciliation, duy trì `IngestionStack` và điều phối CDK liên stack, trực tiếp deploy trọn bộ 5 stack lên AWS và kiểm chứng dọn dẹp | X | - | - |
| 12 | **Tổng thể** | Đánh giá chung về toàn bộ quá trình thực tập | X | - | - |

---

### Điểm cần cải thiện

* **Đào sâu thêm về vận hành thực tế và tối ưu chi phí (Production Ops & FinOps):** Mình vẫn cần thực hành nhiều hơn về giám sát trên CloudWatch, rà soát phân quyền IAM tối thiểu, tính toán hạn mức dịch vụ (service quotas) và tối ưu chi phí khi hệ thống chạy ở quy mô lớn hơn.
* **Cải thiện cách phối hợp liên phân hệ khi triển khai:** Khi nhiều thành viên cùng làm song song và ghép code lên AWS, mình cần chủ động đồng bộ tiến độ sớm hơn, chia việc review đều hơn và chuẩn bị checklist bàn giao rõ ràng hơn.
* **Rèn thêm kỹ năng trình bày kỹ thuật:** Mình muốn diễn đạt các đánh đổi về kiến trúc, thiết kế hệ thống và cách xử lý sự cố ngắn gọn, mạch lạc và tự tin hơn bằng cả tiếng Việt lẫn tiếng Anh.
