---
title: "Các events đã tham gia"
date: 2026-12-19
weight: 4
chapter: false
pre: " <b> 4. </b> "
---

Trong những tuần cuối của kỳ thực tập **First Cloud AI Journey (FCAJ)**, mình đã tham dự trực tiếp 2 buổi workshop tại văn phòng AWS Việt Nam. Cả hai chủ đề đều gắn khá sát với những việc mình đang làm ở vai trò Tech Lead trong dự án GHN Logistics Analytics Platform. Buổi đầu đi sâu vào CloudOps, kiểm chứng độ chịu lỗi và High Availability; buổi thứ hai bàn về cách tổ chức quy trình phát triển phần mềm với AI Coding Agents và Software Factory.

---

### [Event 1: Workshop CloudOps — From Secure Code to Safe Release (Build, Break, Heal & High Availability)](4.1-event1/)

&emsp;**Thời gian:** Thứ Bảy, 12/12/2026

&emsp;**Địa điểm:** Văn phòng AWS Vietnam, Tòa nhà Bitexco Financial Tower, Quận 1, TP. Hồ Chí Minh

&emsp;**Vai trò:** Người tham dự (Attendee)

&emsp;**Nội dung trọng tâm:**
* Kiến trúc CloudOps khép kín **Build – Break – Heal** (`Backstage -> GitHub Actions -> Terraform -> Fargate`, chủ động tạo lỗi có kiểm soát bằng **AWS FIS**, và vòng lặp **Self-Healing** 4 bước qua CloudWatch, EventBridge, Step Functions, Lambda, SSM Automation).
* Mô hình **Multi-Account** cho hệ thống ngân hàng định tuyến kiểm tra lưu lượng qua **Transit Gateway + Gateway Load Balancer (GWLB)**, cùng mini-game **"Sập hay Sống?"** phân tích **RTO/RPO/SLO/Error Budget**, **lỗi xám (gray failure)** và bẫy `/health` gọi trực tiếp xuống DB.

---

### [Event 2: From Coding Agents towards the Software Factory](4.2-event2/)

&emsp;**Thời gian:** Thứ Bảy, 19/12/2026

&emsp;**Địa điểm:** Văn phòng AWS Vietnam, Tòa nhà Bitexco Financial Tower, Quận 1, TP. Hồ Chí Minh

&emsp;**Vai trò:** Người tham dự (Attendee)

&emsp;**Nội dung trọng tâm:**
* **Loop Engineering, Context Engineering & Outer Harness** (`CLAUDE.md`, `Skills`, `MCP Integrations`, `Hooks` và lớp Governance doanh nghiệp), kết hợp thảo luận nhóm về 3 đánh đổi: *Generation vs. Verification*, *Power vs. Safety (Sandbox)* và *Productivity vs. Learning*.
* Kiến trúc **Software Factory** (so sánh mô hình StrongDM với **5 cổng phê duyệt G1–G5** của DurrowJones), xây dựng **Knowledge Hub** trên Git, thực hành viết **ADR**, mô hình **C4** và rèn luyện **Engineering Judgement** khi kiểm định kết quả từ AI.
