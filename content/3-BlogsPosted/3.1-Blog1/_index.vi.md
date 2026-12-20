---
title: "Nhận Webhook Trên AWS – Tại Sao Không Nên Xử Lý Thẳng Ngay Lúc Nhận Request?"
date: 2026-12-20
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

* **Người thực hiện:** Nguyễn Tiến Đạt (Nhóm HelloWorld)
* **Ngày đăng bài:** 20/12/2026
* **Diễn đàn công bố:** [Cộng đồng AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/posts/2376947346403557/)

![Bài viết Nhận Webhook trên AWS đã được duyệt trên AWS Study Group VN](/images/3-BlogsPosted/blog_webhook_post.jpg)

---

Hãy tưởng tượng bạn đang làm một hệ thống nhận cập nhật trạng thái đơn hàng hoặc thanh toán tự động trên AWS: mỗi khi bên vận chuyển (như GHN, GHTK...) hay cổng thanh toán có thay đổi mới, họ sẽ gửi một Webhook về API của bạn để cập nhật vào Database.

Ban đầu, cách làm đơn giản nhất là cho **Amazon API Gateway** nhận request rồi gọi thẳng **AWS Lambda** để kiểm tra dữ liệu, lưu vào Database, xong xuôi mới trả về `200 OK`. Cách này lúc test vài đơn thì chạy rất mượt. Nhưng chuyện gì sẽ xảy ra vào mấy ngày sale lớn khi có hàng ngàn Webhook gửi về cùng lúc? Database bị chậm, Lambda chạy lâu quá bị timeout rồi trả lỗi về cho đối tác. Bên đối tác thấy lỗi sẽ gửi đi gửi lại liên tục, thậm chí sau vài lần không được là họ bỏ luôn sự kiện đó — thế là hệ thống mình bị mất dữ liệu đơn hàng.

Đó là lý do khi làm hệ thống trên AWS, người ta thường tách riêng bước "nhận" và bước "xử lý" ra bằng combo: **API Gateway -> Lambda nhận -> Amazon S3 -> Amazon SQS FIFO -> Lambda xử lý**.

![Sơ đồ kiến trúc Decoupled Webhook Ingestion on AWS](/images/3-BlogsPosted/blog_webhook_ingestion.jpg)

---

## 1. Cách hoạt động đơn giản của luồng này

Hiểu nôm na, thay vì vừa nhận hàng vừa kiểm kê luôn tại cửa cho tắc đường, bạn cứ nhận gói tin về, cất nhanh bản gốc vào kho (**Amazon S3**), ghi một phiếu chờ vào hàng đợi (**Amazon SQS FIFO**) rồi báo ngay cho đối tác `200 OK` ("tôi nhận được rồi"). Còn việc xử lý nặng phía sau cứ để một Lambda khác từ từ lấy từng lô ra làm.

**Ví dụ:** Đợt sale 12/12 có 10.000 thông báo trạng thái đơn đổ về trong vài phút. Lambda đầu vào chỉ mất vài chục mili-giây để lưu file JSON gốc lên S3 và đẩy tin nhắn vào SQS FIFO. Phía sau, Lambda xử lý sẽ lấy từ từ theo đúng sức chịu tải của mình để cập nhật vào DynamoDB hay Data Lake, không lo bị sập luồng.

---

## 2. 4 lợi ích rõ nhất khi tách luồng bằng S3 và SQS FIFO

* **Phản hồi nhanh, không lo timeout:** Đa số các bên gửi Webhook chỉ đợi phản hồi tầm 3–5 giây. Do bước đầu chỉ lưu S3 rồi đẩy vào SQS nên API trả về `200 OK` cực nhanh, không bị đối tác báo lỗi.
* **Giữ lại dữ liệu gốc để chạy lại khi cần:** Toàn bộ dữ liệu JSON đối tác gửi sang đều nằm nguyên trên S3. Lỡ code xử lý phía sau có bug hay Database gặp sự cố, bạn vẫn lấy lại file trên S3 để chạy lại được, không phải đi xin đối tác gửi lại.
* **Đảm bảo đúng thứ tự trạng thái:** Một đơn hàng thường đi qua nhiều bước như `đang lấy hàng` -> `đang giao` -> `đã giao`. Dùng SQS FIFO giúp các sự kiện của cùng một đơn hàng đi đúng thứ tự, không bị nhảy cóc hay đè ngược.
* **Tách riêng các tin bị lỗi (DLQ):** Nếu có gói tin nào bị lỗi định dạng khiến Lambda xử lý mãi không được, nó sẽ tự đẩy sang hàng đợi lỗi riêng (Dead-Letter Queue) để mình vào kiểm tra sau, không làm kẹt các đơn hàng bình thường khác.

---

## 3. Lưu ý quan trọng: Nên lưu vào S3 TRƯỚC khi đẩy vào SQS

Nhiều bạn hay tiện tay đẩy vào SQS trước rồi mới lưu S3 sau, nhưng cách an toàn hơn là **lưu S3 trước, đẩy SQS sau**:

* Nếu bước đẩy vào SQS lỡ bị lỗi tạm thời thì ít nhất dữ liệu gốc đã nằm yên trên S3 rồi, không sợ mất dấu.
* Ngoài ra, SQS chỉ cho phép mỗi message nặng tối đa **256 KB**. Nếu đối tác gửi file JSON quá nặng, bạn cứ lưu hết lên S3 rồi chỉ gửi mỗi đường dẫn file S3 vào trong SQS là gọn.

---

## 4. Hai lỗi rất hay gặp khi dùng SQS FIFO

* **Đặt chung một `MessageGroupId` cho tất cả:** SQS FIFO sẽ xếp hàng xử lý tuần tự cho các message có cùng `MessageGroupId`. Nếu bạn đặt chung một nhóm cho mọi Webhook thì cả hệ thống phải chờ nhau chạy từng đơn một, rất chậm. Cách đúng là lấy chính mã đơn hàng (`order_code`) làm `MessageGroupId` — như vậy các bước của *cùng 1 đơn* vẫn đúng thứ tự, còn *các đơn khác nhau* vẫn chạy song song bình thường.
* **Nghĩ rằng dùng SQS FIFO là sẽ không bao giờ bị trùng dữ liệu:** Thực tế SQS FIFO chỉ tự lọc trùng trong vòng **5 phút** dựa trên `MessageDeduplicationId`. Nếu đối tác bị rớt mạng và gửi lại đúng Webhook đó sau 10 phút thì SQS vẫn coi là tin mới.

Vì vậy ở Lambda xử lý phía sau, bạn vẫn nên kiểm tra lại trong Database xem mã sự kiện này đã xử lý chưa (tránh ghi đè 2 lần), và không cho trạng thái cũ đến muộn ghi đè lên trạng thái đã giao xong.

---

## 5. Khi nào nên làm theo cách này?

Nếu đồ án hay hệ thống của bạn nhỏ, lượng Webhook ít và xử lý nhẹ nhàng thì API Gateway gọi thẳng Lambda vẫn rất ổn, không cần vẽ thêm nhiều bước cho phức tạp. Bạn chỉ nên thêm S3 và SQS FIFO khi:

* Nhận Webhook từ bên thứ ba (giao hàng, thanh toán...) và có lúc lượng request tăng đột biến.
* Dữ liệu đơn hàng thay đổi trạng thái liên tục, cần đúng thứ tự và tuyệt đối không được để mất.
* Cần lưu lại toàn bộ dữ liệu gốc để sau này làm phân tích dữ liệu (Data Lake) hoặc đối soát.

---

## 6. Vài điểm nhỏ cần nhớ lúc cấu hình trên AWS

* Nếu hàng đợi chính là **SQS FIFO** thì hàng đợi lỗi **DLQ bắt buộc cũng phải là SQS FIFO** (AWS không cho gắn Standard Queue làm DLQ của FIFO).
* Nên kiểm tra secret token hoặc chữ ký của Webhook ngay ở Lambda đầu vào để chặn sớm các request rác/giả mạo trước khi lưu xuống S3.
* Mặc định SQS FIFO chịu được 300 lượt gọi API/giây (tối đa 3.000 message/giây nếu gom batch 10). Nếu hệ thống lớn hơn thì nhớ bật thêm chế độ High Throughput cho FIFO queue.
* Nhớ cài **S3 Lifecycle** (ví dụ tự xóa hoặc chuyển sang lưu trữ rẻ hơn sau 30–90 ngày) để khỏi tốn tiền lưu dữ liệu cũ quá lâu.

---

## 7. Kết luận

Khi làm việc với Webhook, điều quan trọng nhất là nhận nhanh để không mất dữ liệu, rồi xử lý chắc để không sai dữ liệu. Kết hợp thêm S3 và SQS FIFO vào giữa API Gateway và Lambda giúp hệ thống chịu tải tốt hơn hẳn, dễ sửa lỗi hơn và đỡ lo mất đơn mỗi khi có sự cố.

---

## Tài liệu tham khảo (AWS Official Documentation)

* [Amazon SQS FIFO Queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues.html)
* [Using the Amazon SQS MessageGroupId Property](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/using-messagegroupid-property.html)
* [Using the Amazon SQS MessageDeduplicationId Property](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/using-messagededuplicationid-property.html)
* [Amazon SQS Dead-Letter Queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
* [What is Amazon API Gateway?](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html)
* [Using AWS Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
