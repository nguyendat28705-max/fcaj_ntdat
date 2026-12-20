---
title: "Workshop CloudOps: Build, Break, Heal & High Availability"
date: 2026-12-12
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

### 1. Thông tin chung

* **Sự kiện:** Workshop • CloudOps — *From Secure Code to Safe Release* (First Cloud AI Journey)
* **Thời gian:** Thứ Bảy, 12/12/2026
* **Địa điểm:** Văn phòng AWS Vietnam, Tòa nhà Bitexco Financial Tower, Quận 1, TP. Hồ Chí Minh
* **Diễn giả:** Phúc Khang (Cloud Mastery FPT), Đỗ Hoàng Hiếu và các Mentor FCAJ
* **Vai trò:** Người tham dự (Attendee)

---

### 2. Ghi chép chuyên môn từ các phiên chia sẻ

#### Phần 1 — Build, Break, Heal: Vượt qua CloudOps truyền thống trên AWS (*Phúc Khang*)
Thay vì vận hành theo kiểu thụ động chờ sự cố rồi mới "chữa cháy" thủ công, diễn giả trình bày bức tranh tổng thể **One Architecture** gắn kết 3 giai đoạn khép kín trên một lớp hàng rào kiểm soát (Guardrails):

| Giai đoạn | Chuỗi công cụ / Dịch vụ AWS | Mục tiêu chính |
| :--- | :--- | :--- |
| **01. Build** | `Backstage` → `GitHub Actions` → `Terraform` → `ECR` → `ALB` → `ECS Fargate` | Chuẩn hóa quy trình tự phục vụ (**golden paths**) giúp lập trình viên triển khai an toàn, nhất quán. |
| **02. Break** | `Steady state` → `Hypothesis` → Thử nghiệm có kiểm soát với **AWS FIS** | **Độ chịu lỗi không phải để giả định mà phải được kiểm chứng** — ví dụ dùng **AWS Fault Injection Service** chủ động dừng 1 ECS task sau ALB để quan sát cơ chế tạo task thay thế. |
| **03. Heal** | **Detect** (`CloudWatch Alarm`) → **Decide** (`EventBridge` + `Step Functions`) → **Act** (`Lambda` + `SSM Automation`) → **Verify** (`Health checks` + `SLO`) | Khép kín vòng lặp tự phục hồi khi tỷ lệ lỗi tăng (ví dụ dịch vụ Payment) và xác nhận lại theo SLO. |
| **Guardrails** | **Least Privilege**, **Human Approval**, **Audit Trail** | Giữ tự động hóa trong tầm kiểm soát, đúng quyền hạn và có dấu vết kiểm toán. |

Ba thông điệp đọng lại rõ nhất từ phần này: **1. Standardize** (*chuẩn hóa golden path*), **2. Prove** (*chủ động phá thử một cách an toàn*), và **3. Automate** (*quan sát trước, tự phục hồi sau*).

---

#### Phần 2 — Tách tài khoản Multi-Account & Kiểm tra lưu lượng tập trung
So sánh trực quan giữa một tài khoản lab cá nhân và hạ tầng thực tế của ngân hàng, phần chia sẻ lý giải vì sao doanh nghiệp cấp tài khoản AWS riêng cho từng mảng nghiệp vụ (`Mobile App`, `Payments`, `Fraud`, `Lending`, `Data`) nhằm cô lập phạm vi ảnh hưởng khi có sự cố.

Để kiểm soát bảo mật mà không phải dựng tường lửa lặp lại ở từng tài khoản, toàn bộ lưu lượng được gom qua **AWS Transit Gateway** về một **Inspection VPC** tập trung, đi qua **GWLB Endpoint** tới **Gateway Load Balancer (GWLB)** để phân tán tải đều sang cụm tường lửa (`firewall 1`, `firewall 2`, `firewall 3`).

---

#### Phần 3 — Mini-game "Sập hay Sống?": High Availability nâng cao (*Đỗ Hoàng Hiếu*)
Phần mini-game đặt tình huống rất thú vị: *Liệu hệ thống có trụ được khi mất hẳn một Availability Zone?* Diễn giả chỉ rõ rằng ngay cả khi đã lắp đủ 6 mảnh ghép HA quen thuộc — **VPC 2 AZ**, **ALB**, **Auto Scaling**, **RDS Multi-AZ**, **Parameter Store** và **Route 53 DNS failover** — hệ thống vẫn phải đối mặt với 3 cấp độ sự cố từ dễ đến khó:

1. **Tắt 1 instance:** Health check phát hiện ngay.
2. **Mất cả 1 AZ:** Nhiều thành phần cùng hỏng đồng thời.
3. **Lỗi xám (Gray failure):** Dịch vụ đã trục trặc nhưng *vẫn vượt qua health check*.

Trước khi chọn kiến trúc, cần chốt rõ **"Toán của HA"** — trong đó **MTTR** là đòn bẩy tiết kiệm chi phí nhất:

| Chỉ số | Ý nghĩa | Quy đổi thực tế |
| :--- | :--- | :--- |
| **RTO** | Thời gian khôi phục tối đa cho phép | Ngưỡng downtime tối đa khi xảy ra sự cố |
| **RPO** | Lượng dữ liệu mất tối đa (tính theo thời gian) | Độ trễ sao lưu / đồng bộ dữ liệu |
| **SLO** | Mục tiêu nội bộ về độ sẵn sàng | Ví dụ: `99.9%` |
| **Error Budget** | `1 - SLO` (ngân sách downtime cho phép) | `99.9% ≈ 43,2 phút / 30 ngày` |

Một bẫy kỹ thuật cực kỳ thực tế là **thiết kế `/health` gọi trực tiếp xuống Database**:
> `/health` truy vấn DB → DB chậm 20 phút → `/health` báo lỗi đồng loạt trên mọi EC2 → Auto Scaling Group thay dần cả fleet máy chủ đang khỏe → **khi DB hồi lại, ứng dụng vẫn chưa chạy lại được**.

---

### 3. Hình ảnh tham dự

![Hình ảnh tham dự Workshop CloudOps](/images/4-EventParticipated/4.1-Event1/event1_checkin.jpg)

---

### 4. Liên hệ vào dự án GHN của nhóm

* Khi phụ trách hạ tầng 5 stack **AWS CDK** cho dự án, mạch *Build–Break–Heal* giúp mình thấy rõ hơn giá trị của những việc nhóm mình đang làm: giữ IAM theo quyền tối thiểu, gắn sẵn cảnh báo CloudWatch/SNS và tự chạy bộ kịch bản Chaos Test (`TC-01` → `TC-06`) để kiểm chứng thay vì chỉ tin vào sơ đồ thiết kế.
* Riêng bẫy `/health` gọi thẳng xuống DB là bài học mình ghi nhớ rất kỹ để áp dụng về sau: cần tách việc kiểm tra tình trạng sống của dịch vụ khỏi độ trễ tạm thời của tầng lưu trữ phía sau, tránh kéo theo sập dây chuyền không đáng có.
