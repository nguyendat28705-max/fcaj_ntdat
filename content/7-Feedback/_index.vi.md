---
title: "Chia sẻ, đóng góp ý kiến"
date: 2026-11-20
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

Phần này ghi lại cảm nhận cá nhân và một vài góp ý của mình sau 12 tuần tham gia chương trình thực tập First Cloud AI Journey (FCAJ).

### Đánh giá chung

**1. Môi trường học tập & làm việc**  
Môi trường tại **First Cloud AI Journey (FCAJ)** khá cởi mở, thân thiện và gần với công việc thực tế. Các anh chị Mentor và các bạn trong nhóm luôn sẵn sàng hỗ trợ khi mình gặp vướng mắc kỹ thuật, kể cả ngoài giờ. Lịch trình và cách tổ chức cũng rõ ràng nên mình dễ sắp xếp thời gian để vừa học AWS vừa làm dự án nhóm.

**2. Sự hỗ trợ của Mentor & Ban tổ chức**  
Mentor hướng dẫn khá sát, giải thích rõ ràng khi mình gặp chỗ chưa hiểu và luôn khuyến khích đặt câu hỏi. Điều mình thích nhất là thay vì đưa sẵn đáp án, các anh chị thường gợi ý để mình tự cân nhắc các đánh đổi kiến trúc, tự debug lỗi và tự kiểm chứng giải pháp. Đội ngũ Admin cũng hỗ trợ nhanh về tài liệu và thủ tục nên quá trình thực tập khá suôn sẻ.

**3. Sự phù hợp giữa công việc và chuyên ngành**  
Công việc mình làm ở mảng **Kiến trúc AWS Serverless, Data Engineering và Hạ tầng dưới dạng mã (IaC)** rất sát với chuyên ngành của mình. Nhờ đó, mình nối được kiến thức nền tảng ở trường (cơ sở dữ liệu, hệ phân tán, API, Python) với cách thiết kế, triển khai và vận hành một luồng thu thập dữ liệu hướng sự kiện nhiều stack trên AWS.

**4. Cơ hội học hỏi & phát triển kỹ năng**  
Qua 12 tuần học và làm dự án nhóm, mình tiến bộ rõ ở nhiều mảng kỹ thuật như **dịch vụ AWS serverless & dữ liệu**, **AWS CDK với Python**, dựng môi trường local bằng **Docker/LocalStack/Trino**, cơ chế đối soát phân tán với **Fencing Lease**, cũng như quy trình triển khai và dọn dẹp tài nguyên trên AWS. Song song đó, mình cũng rèn thêm được các kỹ năng làm việc nhóm như chốt hợp đồng dữ liệu (data contracts), viết tài liệu kiến trúc và điều phối giữa các vai trò.

**5. Văn hóa & tinh thần đồng đội**  
Mọi người trong nhóm HelloWorld luôn tôn trọng lẫn nhau, làm việc nghiêm túc nhưng giữ không khí thoải mái. Trong những giai đoạn chạy nước rút hoàn thiện dự án, các thành viên phụ trách đủ 5 phân hệ (thu thập dữ liệu, phục vụ thời gian thực, lakehouse, bảo mật và kiểm thử/BI) trao đổi thẳng thắn và hỗ trợ nhau rất nhiệt tình để gỡ vướng tích hợp kịp tiến độ chung.

**6. Chính sách & hỗ trợ từ chương trình**  
Chương trình sắp xếp thời gian linh hoạt theo lịch học ở trường, đồng thời có lộ trình theo từng tuần, nhiều buổi chia sẻ thực tế và sự đồng hành sát sao của các anh chị Mentor.

---

### Một số câu hỏi khác

* **Điều bạn hài lòng nhất trong thời gian thực tập?**  
  Điều mình hài lòng nhất là được trực tiếp đảm nhận vai trò **Member 1 (Tech Lead & Webhook Ingestion)** trong dự án **GHN Logistics Analytics Platform**. Mình vừa được tham gia định hình kiến trúc chung, chốt hợp đồng dữ liệu liên phân hệ và dựng môi trường local dùng chung (**Docker/LocalStack/MinIO/Trino**), vừa tự tay xây dựng luồng **Webhook-first** (**API Gateway**, **Lambda**, **S3 Raw**, **SQS FIFO**) cùng tác vụ đối soát **03:00 AM (Reconciliation Job)** dùng **Fencing Lease** trên DynamoDB. Trải nghiệm tự đóng gói, triển khai rồi dọn dẹp trọn bộ 5 stack **AWS CDK (Python)** trên AWS cùng với sự đồng hành của Mentor và các bạn trong nhóm là điều khiến mình nhớ nhất.

* **Điều bạn nghĩ công ty cần cải thiện cho các thực tập sinh sau?**  
  Mình nghĩ chương trình có thể tổ chức thêm một vài buổi giao lưu hoặc chia sẻ chéo giữa các nhóm thực tập sinh để mọi người dễ kết nối và học thêm góc nhìn từ các đề tài khác nhau.

* **Nếu giới thiệu cho bạn bè, bạn có khuyên họ thực tập ở đây không? Vì sao?**  
  Chắc chắn là có. Với sinh viên muốn làm quen với Cloud và Data Engineering một cách thực tế, FCAJ có lộ trình rõ ràng, bài tập sát thực tế và có Mentor đồng hành để mình rèn dần tư duy làm kỹ thuật thay vì chỉ đọc lý thuyết.

---

### Đề xuất & mong muốn

* **Đề xuất cải thiện trải nghiệm chương trình:**  
  Bổ sung thêm một số buổi chia sẻ thực hành về **kiểm soát chi phí AWS (FinOps)**, **kinh nghiệm triển khai và xử lý lỗi AWS CDK nhiều stack** (hạn mức tài khoản/quotas, phân quyền IAM tối thiểu và dọn dẹp tài nguyên `RETAIN`), cùng quy trình phát triển đồng bộ từ local lên cloud để các khóa sau áp dụng ngay vào dự án nhóm.

* **Mong muốn tiếp tục đồng hành cùng cộng đồng:**  
  Mình mong muốn tiếp tục gắn bó với cộng đồng **First Cloud AI Journey (FCAJ)**, tiếp tục trau dồi chuyên môn AWS Cloud & Data Engineering và sẵn sàng chia sẻ lại kinh nghiệm cho các bạn khóa sau khi có cơ hội.

* **Góp ý khác:**  
  Xin gửi lời cảm ơn chân thành đến ban tổ chức FCAJ, các anh chị Mentor, Admin và các bạn trong nhóm HelloWorld đã luôn nhiệt tình hỗ trợ mình suốt 12 tuần vừa qua.
