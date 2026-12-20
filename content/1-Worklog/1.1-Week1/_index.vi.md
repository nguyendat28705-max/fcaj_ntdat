---
title: "Worklog Tuần 1"
date: 2026-10-07
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

> **Tuần 1:** 01/10/2026 – 07/10/2026 | **Trọng tâm:** Làm quen FCAJ, tạo tài khoản AWS, AWS Budgets, Support & bắt đầu IAM
> **Công nghệ / Lab chính:** Hugo (`hugo-theme-learn`), AWS Account & MFA, AWS Budgets, Cost Explorer, AWS Support, IAM cơ bản

Tuần đầu mới vào chương trình thực tập FCAJ nên mình chủ yếu dựng khung báo cáo Hugo, làm mấy bài lab nền tảng về tài khoản với kiểm soát chi phí, rồi lên văn phòng AWS buổi đầu tiên để nghe định hướng và bàn ý tưởng đề tài Data Engineering.

### Nhật ký từng ngày

#### Thứ Năm, 01/10 — Làm quen lộ trình FCAJ & dựng site báo cáo Hugo
- Đọc lại quy định chương trình **First Cloud AI Journey (FCAJ)** và lộ trình học tự chủ kết hợp lên văn phòng ở Bitexco. Do học ngành Kỹ thuật dữ liệu nên mình chốt bám theo phần AWS Foundation rồi đi sâu sang Data & Analytics.
- Cài Hugo, clone khung `hugo-theme-learn`, chỉnh lại `config.toml` với thông tin cá nhân ở `content/_index.vi.md` và `content/_index.md`, tạo sẵn cấu trúc 12 thư mục worklog.
- Chạy thử `hugo server -D` ở máy cá nhân kiểm tra menu hai ngôn ngữ.
> *Vướng mắc:* Lúc đầu chưa quen cách Hugo phân biệt file tiếng Anh (`_index.md`) và tiếng Việt (`_index.vi.md`), sửa nhầm qua lại nên phải mở lại docs của Hugo kiểm tra cách đặt tên file.

#### Thứ Sáu, 02/10 — Tạo tài khoản AWS & bật MFA cho Root User
- Làm theo bài lab [Create new AWS Account](https://000001.awsfcaj.com/): đăng ký tài khoản AWS cá nhân bằng thẻ thanh toán quốc tế, điền địa chỉ không dấu, xác nhận email và chọn gói Basic Support (Free).
- Đăng nhập xong là mình chọn region mặc định `ap-southeast-1` (Singapore) cho gần Việt Nam, rồi bật ngay **Multi-Factor Authentication (MFA)** cho tài khoản Root trên app authenticator.
> *Vướng mắc:* Khâu xác thực giao dịch $1 của ngân hàng mất hơi lâu mới hiện mã xác nhận trên app, chờ một lát rồi đăng ký lại mới xong.

#### Thứ Bảy - Chủ Nhật, 03/10 - 04/10
- Nghỉ cuối tuần, đọc lướt trước tài liệu về AWS Free Tier với cách tính phí theo lưu lượng/giờ chạy của mấy dịch vụ hay đụng như EC2, S3, NAT Gateway.

#### Thứ Hai, 05/10 — Tìm hiểu AWS Support & chuẩn bị câu hỏi cho mentor
- Đọc bài [Request support with AWS Support](https://000009.awsfcaj.com/) để nắm cách mở Support Case trên AWS Support Center khi cần tăng Service Quotas hoặc xử lý sự cố billing/account.
- Xem lại ghi chú từ buổi Watch Party ngày 29/09 ở Bitexco và viết sẵn vài câu hỏi về định hướng đề tài Data Engineering (nên làm batch hay kết hợp real-time, dùng dịch vụ nào để không vượt credit thực tập).

#### Thứ Ba, 06/10 `[Văn phòng AWS]` — Lên văn phòng buổi 1, cấu hình AWS Budgets & bàn đề tài
- Buổi sáng lên tầng 26 Bitexco gặp mentor và mấy bạn thực tập sinh cùng đợt, nghe hướng dẫn cách học theo tài liệu AWS Study Group và cách nộp báo cáo cuối kỳ.
- Ngồi làm trực tiếp bài lab [Manage usage costs on AWS with AWS Budgets](https://000007.awsfcaj.com/): tạo **Monthly Cost Budget** có cảnh báo gửi email ở các mốc 50%, 80%, 100%, mở thêm **AWS Cost Explorer** và xem qua **Cost Anomaly Detection**.
- Buổi chiều ngồi bàn với nhóm và mentor về đề tài đồ án Data Engineering. Nhóm mình bắt đầu nhắm hướng làm bài toán dữ liệu giao vận (**GHN Logistics Analytics Platform**), ưu tiên kiến trúc serverless tiết kiệm chi phí.
> *Vướng mắc:* Tài khoản mới tạo chưa có dữ liệu billing cũ nên mở Cost Explorer chưa thấy biểu đồ ngay, phải đợi khoảng 24 tiếng hệ thống mới cập nhật.

#### Thứ Tư, 07/10 — Bắt đầu AWS IAM & tạo IAM Admin User
- Bắt đầu học bài [Access Management with AWS IAM](https://000002.awsfcaj.com/): đọc kỹ sự khác nhau giữa Users, Groups, Roles, Policies (AWS Managed vs Customer Managed vs Inline) và nguyên tắc **Least Privilege**.
- Tạo một **IAM Group** riêng, gắn policy rồi tạo **IAM User** mới (bật MFA luôn) để dùng cho toàn bộ bài lab từ tuần sau, không đụng vào Root User nữa.
- Cập nhật lại nhật ký Tuần 1 vào Hugo và push lên GitHub.

### Chốt lại cuối tuần
- [x] Dựng chạy được trang báo cáo Hugo song ngữ (VI/EN) ở local.
- [x] Tạo tài khoản AWS, bật MFA cho Root, cấu hình AWS Budgets cảnh báo chi phí và tạo xong IAM User riêng.
- [x] Hoàn thành buổi lên văn phòng đầu tiên (06/10) và có hướng sơ bộ cho đồ án nhóm.

**Tuần tới làm gì:** Học sâu hơn về IAM Role/Policy JSON, cài AWS CLI v2, dựng Docker với LocalStack/MinIO để test local đỡ tốn tiền, rồi chuyển sang phần EC2/EBS và nền tảng VPC.

**Tài liệu đã xem:**
- [Create new AWS Account (000001)](https://000001.awsfcaj.com/)
- [Manage usage costs on AWS with AWS Budgets (000007)](https://000007.awsfcaj.com/)
- [Request support with AWS Support (000009)](https://000009.awsfcaj.com/)
- [Access Management with AWS IAM (000002)](https://000002.awsfcaj.com/)
