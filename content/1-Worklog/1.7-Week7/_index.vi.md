---
title: "Worklog Tuần 7"
date: 2026-11-18
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

> **Tuần 7:** 12/11/2026 – 18/11/2026 | **Trọng tâm:** Kinesis (Streaming), Spark / Glue ETL / EMR, Redshift Star Schema & Step Functions / Airflow
> **Công nghệ / Lab chính:** Amazon Kinesis Data Streams & Firehose, Apache Spark (PySpark), AWS Glue ETL, Amazon EMR, Amazon Redshift, Star Schema, AWS Step Functions, Amazon MWAA (Airflow)

Tuần này không có lịch lên văn phòng nên mình ở nhà học nốt các mảng kiến thức còn lại của Data Engineering trên AWS (Streaming, Batch phân tán, Data Warehouse và Orchestration). Cuối tuần mình cũng lập bảng so sánh chi phí để chốt lý do chọn kiến trúc serverless cho đồ án sắp làm.

### Nhật ký từng ngày

#### Thứ Năm, 12/11 — Học Amazon Kinesis Data Streams & Kinesis Data Firehose
- Phân biệt rõ hai dịch vụ streaming hay bị nhầm trên AWS:
  - **Kinesis Data Streams (KDS):** chia theo Shard (1 MB/s ghi, 2 MB/s đọc mỗi shard), lưu sự kiện từ 24 giờ đến 365 ngày, hỗ trợ nhiều consumer đọc lại cùng stream theo `PartitionKey`.
  - **Kinesis Data Firehose:** dạng managed delivery, tự gom buffer theo dung lượng/thời gian rồi nén hoặc đổi sang Parquet đổ thẳng xuống S3/Redshift mà không cần tự canh shard.
- So sánh KDS với SQS FIFO: bài toán webhook GHN cần giữ thứ tự theo từng `order_code` với tải khoảng ~30.000 đơn/ngày nên SQS FIFO rẻ và dễ vận hành hơn. KDS sẽ phù hợp hơn nếu sau này lưu lượng lên tới hàng triệu event/phút hoặc cần nhiều ứng dụng đọc song song cùng một stream.

#### Thứ Sáu, 13/11 — Apache Spark, AWS Glue ETL & Amazon EMR
- Ôn lại cách Spark chạy (Driver, Executors, Transformations kiểu lazy vs Actions, narrow vs wide transformation gây shuffle) và viết thử một script PySpark nhỏ đọc JSON mẫu, làm sạch rồi ghi ra Parquet trên container Docker Linux.
- Tìm hiểu **AWS Glue ETL** (serverless Spark tính theo DPU-giờ, **Glue Job Bookmarks** để bỏ qua file S3 đã xử lý) và **Amazon EMR** (tinh chỉnh trực tiếp cấu hình cluster, tận dụng Spot Instance cho Task Nodes khi dữ liệu lên hàng trăm GB).
> *Vướng mắc:* Chạy PySpark thẳng trên Windows dính lỗi `HADOOP_HOME and hadoop.home.dir are unset` do thiếu `winutils.exe`, phải chuyển sang chạy trong container Docker Linux cho gọn. Thêm nữa là lúc đọc JSON bằng Spark, schema inference tự đoán mã đơn thành `Long` làm mất số 0 đầu nên phải khai báo `StructType` tường minh.

#### Thứ Bảy - Chủ Nhật, 14/11 - 15/11
- Nghỉ cuối tuần, xem thêm tài liệu về thiết kế kho dữ liệu Star Schema cho mảng logistics/e-commerce.

#### Thứ Hai, 16/11 — Amazon Redshift & Thiết kế Star Schema
- Đọc kiến trúc MPP của **Amazon Redshift** (Leader Node lập kế hoạch, Compute Nodes chia slice chạy song song), cách chọn **Distribution Key** (`KEY`, `ALL`, `EVEN`) để tránh kéo dữ liệu qua mạng lúc `JOIN`, và **Sort Key** theo ngày để tận dụng Zone Maps.
- Phác thảo mô hình **Star Schema** cho dữ liệu vận đơn GHN gồm các bảng dimension `dim_shops`, `dim_provinces`, `dim_services` nối với bảng Fact/Gold KPIs. Dù đồ án chọn chạy thẳng trên Iceberg + Athena thay vì Redshift Serverless cho đỡ tốn credit, mô hình Star Schema này vẫn dùng y nguyên cho tầng Gold.

#### Thứ Ba, 17/11 — Điều phối Pipeline: AWS Step Functions vs Apache Airflow (MWAA)
- So sánh hai công cụ điều phối phổ biến: **Apache Airflow (Amazon MWAA)** viết DAG bằng Python rất mạnh về backfill nhưng tính phí duy trì theo giờ (~$300+/tháng), trong khi **AWS Step Functions** tính theo số lần chuyển trạng thái và gọi trực tiếp được Athena `startQueryExecution.sync` mà không cần viết code polling.
- Ghi chú bài toán **OCC Conflict** trên Apache Iceberg: nếu lệnh `MERGE INTO` mỗi giờ chạy đè lên lệnh `OPTIMIZE`/`VACUUM` sẽ gây lỗi xung đột commit. Dùng Step Functions xếp chuỗi chạy tuần tự (`CurationStateMachine`) và tách lịch `OPTIMIZE`/`VACUUM` sang 02:00 sáng sẽ giải quyết được vấn đề này.

#### Thứ Tư, 18/11 — Tổng hợp bảng so sánh kiến trúc & đọc trước AWS CDK
- Lập bảng so sánh chi phí giữa phương án dùng Kinesis + Glue Spark + Redshift (~$100+/tháng) với phương án serverless SQS FIFO + Lambda + DynamoDB + Athena Iceberg (~$40/tháng) để chuẩn bị mang lên văn phòng chốt Proposal tuần 8.
- Cài sẵn Node.js LTS và đọc trước tài liệu **AWS CDK (Python)** để tuần sau bắt tay vào viết hạ tầng bằng code.

### Chốt lại cuối tuần
- [x] Nắm rõ vai trò và điểm khác nhau giữa Kinesis, SQS FIFO, Glue ETL, EMR và Athena Iceberg.
- [x] Phác thảo xong mô hình Star Schema (`dim_shops`, `dim_provinces`, `dim_services`) và luồng tuần tự Step Functions tránh OCC conflict.
- [x] Có bảng so sánh chi phí rõ ràng làm cơ sở bảo vệ phương án kiến trúc trước mentor.

**Tuần tới làm gì:** Học **AWS CDK (Python)**, chia 5 stack hạ tầng (`BaseStack`, `IngestionStack`, `ProcessingStack`, `AnalyticsStack`, `MonitoringStack`) và họp nhóm tại văn phòng chốt Proposal + Data Contract cho đồ án GHN.

**Tài liệu đã xem:**
- [Amazon Kinesis Data Streams Developer Guide](https://docs.aws.amazon.com/streams/latest/dev/introduction.html)
- [AWS Glue ETL & Job Bookmarks](https://docs.aws.amazon.com/glue/latest/dg/monitor-continuations.html)
- [Amazon Redshift Distribution & Sort Keys](https://docs.aws.amazon.com/redshift/latest/dg/t_Distributing_data.html)
- [AWS Step Functions with Amazon Athena](https://docs.aws.amazon.com/step-functions/latest/dg/connect-athena.html)
