---
title: "Tầng Thu thập & Phục vụ Thời gian thực"
date: 2026-11-15
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

Sau khi môi trường local đã sẵn sàng, phần này sẽ đi vào nửa đầu của hệ thống (**Thu thập** và **Phục vụ thời gian thực**). Bạn sẽ thấy cách hệ thống nhận webhook từ GHN, sao lưu bản gốc, giữ đúng thứ tự sự kiện theo từng mã đơn qua **SQS FIFO** và cập nhật trạng thái đơn tức thì trên **Amazon DynamoDB**.

1. [5.3.1 Webhook Receiver, S3 Raw & SQS FIFO](5.3.1-create-gwe/)
2. [5.3.2 Lambda Processor & Máy trạng thái hai cấp](5.3.2-test-gwe/)
