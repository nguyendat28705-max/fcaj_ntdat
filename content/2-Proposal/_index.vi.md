---
title: "Bản đề xuất"
date: 2026-10-15
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

## Dự Án: Nền Tảng Dữ Liệu Logistics Cho GHN (GHN Logistics Analytics Platform)

* **Đơn vị thực hiện:** Nhóm HelloWorld
* **Thành viên phụ trách (Member 1 - Tech Lead):** Nguyễn Tiến Đạt (Kiến trúc tổng thể, Local Harness, Webhook Ingestion & Triển khai AWS CDK)
* **Vai trò hệ thống:** Nền tảng dữ liệu phía doanh nghiệp / đối tác tích hợp (Merchant Data Platform), kết nối trực tiếp với dịch vụ vận chuyển Giao Hàng Nhanh (GHN)
* **Mã nguồn & Video Demo:** [GitHub aws-workshop](https://github.com/nguyendinhtanloc-Org/aws-workshop) | [Video Demo End-to-End trên AWS](https://drive.google.com/file/d/1dhVB-bGcnkiNKpHfWtj2x_kJcyd5wAnU/view?usp=sharing)
* **Trạng thái:** Kiến trúc đã chốt, hoàn thiện bộ kiểm thử và đã triển khai nghiệm thu trên AWS Cloud

---

## 1. Tóm tắt tổng quan

Hệ thống được thiết kế để thu thập trọn vẹn vòng đời dữ liệu vận đơn từ Giao Hàng Nhanh (GHN) và tách thành hai đường dẫn dữ liệu riêng biệt nhằm phục vụ đồng thời cả nhu cầu vận hành lẫn phân tích:

| Tiêu chí | Đường phục vụ vận hành | Đường phục vụ phân tích |
|---|---|---|
| **Nguồn dữ liệu chính** | Webhook (GHN đẩy sự kiện theo thời gian thực) | Webhook + Job đối soát bù giờ hằng ngày lúc 03:00 |
| **Công nghệ lưu trữ** | Amazon DynamoDB (tra cứu đơn lẻ dưới 15ms) | Apache Iceberg trên Amazon S3 (Silver & Gold Tables) |
| **Engine xử lý** | AWS Lambda (Event-driven Processor) | Amazon Athena v3 Serverless (`MERGE INTO` ACID) |
| **Độ trễ dữ liệu** | Dưới 5 giây (Near real-time) | Tối đa 60 phút (Micro-batch) |
| **Đối tượng sử dụng** | Đội ngũ Chăm sóc khách hàng (CSKH), Vận hành kho | Ban điều hành, Đội ngũ Kỹ sư phân tích dữ liệu (BI) |

Để đáp ứng hai luồng này với chi phí hợp lý, nhóm mình đưa ra ba quyết định kiến trúc chính:

1. **Webhook-first kết hợp Polling đối soát định kỳ:** Tiếp nhận sự kiện qua Webhook là luồng chính. Việc quét toàn bộ (polling) đơn mở mỗi 5 phút sẽ sinh ra 17 đến 26 triệu lượt gọi API/ngày (tương đương 200 - 300 cuộc gọi/giây) và rất dễ bị GHN chặn giới hạn tần suất (HTTP 429 rate-limit). Do đó, cơ chế Polling chỉ chạy 1 lần/ngày vào lúc 03:00 sáng để bù các gói tin Webhook bị thất lạc do sự cố mạng.
2. **Apache Iceberg trên Amazon S3 kết hợp Athena v3:** Vòng đời mỗi đơn hàng thay đổi trạng thái từ 5 đến 7 lần, đòi hỏi khả năng cập nhật bản ghi từng dòng (Row-level Upsert). Dùng tính năng `MERGE INTO` của Athena v3 Serverless giúp giữ chi phí xử lý dưới $2/tháng, thay vì phải duy trì cụm Glue Spark chạy nền tốn khoảng $30 - $60/tháng.
3. **Máy trạng thái chống ghi đè sai thứ tự (Out-of-Order Handling):** Khi đơn hàng đã sang trạng thái kết thúc (`delivered`, `returned`, `cancelled`), hệ thống sẽ khóa bản ghi này và từ chối mọi sự kiện cũ gửi đến muộn để tránh ghi đè sai lệch dữ liệu.

Tổng chi phí hạ tầng ước tính khoảng **~$40/tháng**, phù hợp với hạn mức $200 AWS Credit được cấp cho kỳ thực tập 3 tháng.

---

## 2. Bối cảnh và vấn đề cần giải quyết

Trong bài toán thương mại điện tử, GHN là một trong những đơn vị vận chuyển chính của doanh nghiệp. Dữ liệu vận đơn vừa là chứng từ hợp đồng dịch vụ giao nhận, vừa là căn cứ hạch toán thuế, đồng thời chứa thông tin định danh cá nhân (PII) cần được bảo vệ chặt chẽ.

Trong quá trình tìm hiểu nghiệp vụ và tài liệu API, nhóm mình rút ra ba đặc điểm kỹ thuật ảnh hưởng trực tiếp đến thiết kế hệ thống:

* **Quy mô xử lý lớn:** Hệ thống tiếp nhận trung bình 30.000 đơn hàng mới mỗi ngày; duy trì liên tục từ 60.000 đến 90.000 đơn hàng đang mở (chưa giao xong) tại mọi thời điểm.
* **Trạng thái thay đổi liên tục (Mutable State):** Mỗi đơn hàng chuyển đổi trạng thái trung bình 5 đến 7 lần (`ready_to_pick` -> `picking` -> `storing` -> `delivering` -> `delivered`). Do đó, dữ liệu có trạng thái thay đổi liên tục (mutable), không thể chỉ xử lý theo kiểu ghi thêm thuần túy (append-only).
* **Giao diện API hạn chế truy vấn danh sách:** Hệ thống GHN không hỗ trợ API liệt kê danh sách đơn hàng đang mở (`list-orders`); phía tích hợp bắt buộc phải có mã đơn hàng cụ thể (`order_code`) mới có thể truy vấn chi tiết. Vì vậy, danh sách mã đơn đang hoạt động phải được quản lý như một **trạng thái nội bộ của pipeline** thay vì cấu hình tĩnh.

---

## 3. Mục tiêu và phạm vi dự án

Từ những đặc điểm trên, nhóm mình xác định rõ các mục tiêu kỹ thuật cần đạt và giới hạn phạm vi triển khai của dự án.

### Mục tiêu kỹ thuật
* Thu thập 100% sự kiện trạng thái vận đơn, đảm bảo không mất dữ liệu kể cả khi kết nối mạng giữa GHN và AWS bị gián đoạn tạm thời.
* Hỗ trợ tra cứu trạng thái từng đơn hàng với độ trễ phản hồi dưới 15 ms cho cổng thông tin vận hành và đội ngũ CSKH.
* Cung cấp báo cáo chỉ số hiệu suất giao vận (KPIs) với tần suất làm mới dữ liệu không quá 60 phút.
* Đảm bảo bảo vệ dữ liệu cá nhân: người dùng tầng BI không được nhìn thấy dữ liệu PII thô của khách hàng.

### Ngoài phạm vi dự án
* Không quản lý danh mục sản phẩm, kho hàng vật lý, và đối soát công nợ tiền mặt trực tiếp.
* Không thay thế hệ thống Quản lý Đơn hàng (OMS) lõi của doanh nghiệp.

---

## 4. Kiến trúc giải pháp đề xuất

Để đáp ứng các mục tiêu trên, nhóm mình thiết kế kiến trúc tách đôi giữa luồng phục vụ thời gian thực và luồng phân tích Lakehouse như hình dưới đây:

![Sơ đồ kiến trúc tổng thể GHN Logistics Analytics Platform](/images/2-Proposal/aws-architecture.png)

Luồng dữ liệu đi qua 3 bước rõ ràng:
1. **Thu thập (Ingestion):** GHN đẩy webhook thời gian thực qua API Gateway vào Webhook Receiver để lưu bản gốc lên S3 Raw, ghi nhận đơn mở vào Watchlist và đưa sự kiện vào hàng đợi SQS FIFO (kèm job đối soát 03:00 sáng hằng ngày để bù các webhook bị rớt).
2. **Phục vụ tức thì (Real-Time Serving):** Processor Lambda đọc từng sự kiện từ SQS FIFO, kiểm tra thứ tự trạng thái hợp lệ để cập nhật DynamoDB Orders (tra cứu dưới 15ms) và tách bản ghi lỗi sang SQS DLQ.
3. **Phân tích Lakehouse & BI:** Dữ liệu được lưu vào S3 Bronze rồi tổng hợp qua Amazon Athena v3 thành các bảng Apache Iceberg Silver và Gold, phục vụ báo cáo không chứa PII trên Amazon QuickSight.

### 4.1. Phân tầng dữ liệu và Nguồn sự thật (Single Source of Truth)

| Tầng | Vị trí lưu trữ vật lý | Đóng vai trò Nguồn sự thật cho | Thời gian lưu trữ (TTL) |
|---|---|---|---|
| **Raw Layer** | S3 `s3://ghn-lakehouse-raw/` | Bản sao nguyên vẹn của mọi payload JSON từ GHN | 30 ngày (Lifecycle) |
| **Bronze Layer** | S3 `s3://ghn-lakehouse-bronze/` | Dữ liệu trung gian chuẩn hóa định dạng Parquet | 90 ngày |
| **Silver Orders** | Apache Iceberg `silver.orders` | Trạng thái hiện hành mới nhất của từng đơn hàng | Lưu trữ vĩnh viễn |
| **Silver Events** | Apache Iceberg `silver.order_events` | Toàn bộ chuỗi lịch sử chuyển đổi trạng thái đơn | Lưu trữ vĩnh viễn |
| **Gold Layer** | Apache Iceberg `gold.delivery_kpis` | Bảng tổng hợp các chỉ số KPI theo ngày và tuyến | Lưu trữ vĩnh viễn |
| **Serving Layer** | Amazon DynamoDB `Orders` table | Tra cứu từng đơn hàng cho CSKH và chống trùng lặp Webhook | Vĩnh viễn (hoặc theo vòng đời vận đơn) |
| **Dead-Letter Queue** | Amazon SQS DLQ | Ghi vết các bản tin lỗi để phân tích và replay | 14 ngày |

### 4.2. Vì sao cần tầng Raw trên S3
Webhook Receiver luôn lưu bản gốc payload lên Amazon S3 Raw **trước** khi đẩy tin nhắn vào SQS FIFO. Nhờ vậy, nếu các thành phần phía sau gặp quá tải, lỗi cấu hình schema hoặc Lambda bị lỗi, dữ liệu gốc vẫn còn nguyên trên S3 để chạy lại (replay) mà không bị mất sự kiện nào.

---

## 5. Thiết kế chi tiết các thành phần kỹ thuật

Đi sâu vào tầng xử lý, hai bài toán khó nhất mà nhóm mình cần giải quyết là xử lý sự kiện đến sai thứ tự và đảm bảo không sinh bản ghi trùng khi có retry.

### 5.1. Máy trạng thái phân cấp xử lý sự kiện đến muộn (Out-of-Order State Machine)

Hệ thống phân loại toàn bộ trạng thái đơn hàng của GHN thành 4 cấp độ thứ bậc logic:

* **Cấp 1 - Giai đoạn Lấy hàng:** `ready_to_pick` -> `picking` -> `picked`
* **Cấp 2 - Giai đoạn Vận chuyển kho:** `storing` -> `sorting` -> `transporting`
* **Cấp 3 - Vòng lặp Giao hàng & Thử lại:** `delivering` -> `delivery_fail` -> (chờ giao lại) -> `delivering`
* **Cấp 4 - Trạng thái Kết thúc (Terminal States):** `delivered`, `returned`, `cancelled`, `lost`, `damage`, `scrap`, `exception`

Quy tắc ưu tiên so sánh bản ghi khi có tranh chấp dữ liệu:

```
is_terminal > delivery_attempt > phase_rank > updated_at
```

1. **Trạng thái kết thúc là bất biến:** Khi đơn hàng đã đạt trạng thái kết thúc (ví dụ: `delivered`), hệ thống kích hoạt cờ `is_terminal = true`. Mọi gói tin đến muộn thuộc giai đoạn giao hàng trước đó đều bị từ chối cập nhật.
2. **Bộ đếm lượt giao hàng (Delivery Attempt Counter):** `delivery_attempt = 1 + số lần xuất hiện delivery_fail trước đó`. Lượt giao thứ hai (`attempt = 2`) luôn có quyền ưu tiên ghi đè lên lượt giao thứ nhất (`attempt = 1`).
3. **Thứ tự nội bộ lượt giao (Phase Rank):** Trong cùng một lượt giao, trạng thái `delivering` (rank 40) không được phép ghi đè lên `delivery_fail` (rank 50) kể cả khi có sai lệch đồng hồ hệ thống.

Cơ chế này được nhóm mình triển khai đồng bộ trên cả **Amazon DynamoDB** (bằng `ConditionExpression`) và **Apache Iceberg** (thông qua câu lệnh SQL `MERGE INTO` kết hợp hàm cửa sổ `ROW_NUMBER()`).

### 5.2. Đảm bảo tính lũy đẳng (Idempotency) chống xử lý trùng lặp

* **Từ Webhook vào SQS FIFO:** Sinh khóa `MessageDeduplicationId = sha256(order_code || status || updated_at || weight || cod)` giúp SQS tự động loại bỏ các bản tin trùng lặp trong cửa sổ 5 phút.
* **Từ Lambda Processor vào DynamoDB:** Sử dụng khóa phân vùng `pk = ORDER#{order_code}` kết hợp biểu thức điều kiện ghi `attribute_not_exists(pk)` để tránh ghi đè vô nghĩa khi nhận bản tin lặp.
* **Từ Bronze vào Silver Iceberg:** Tạo khóa sự kiện duy nhất `event_id = sha256(order_code || status || updated_at)` và chỉ chèn khi `WHEN NOT MATCHED`, đảm bảo không bị nhân bản dòng khi chạy lại job.

---

## 6. Định nghĩa bộ chỉ số hiệu suất giao vận (Logistics KPIs)

Từ dữ liệu đã được làm sạch ở tầng Silver, hệ thống tự động tổng hợp 4 chỉ số đo lường hiệu quả giao vận chính ở tầng Gold:

1. **First-Attempt Delivery Rate (FADR - Tỷ lệ giao thành công lần đầu):**  
   Đo lường tỷ lệ giao hàng thành công ngay trong lần phát đầu tiên của shipper:
   `FADR = (Số đơn delivered với attempt = 1) / (Tổng số đơn hoàn tất lượt giao 1)`
2. **Return Rate (Tỷ lệ hoàn hàng):**  
   Xác định tỷ lệ hàng bị trả về kho theo từng nhóm đơn (cohort 7 - 10 ngày):
   `Return Rate = (Số đơn returned) / (Tổng số đơn đã kết thúc)`
3. **On-Time Delivery Rate (OTDR - Tỷ lệ giao hàng đúng hẹn):**  
   Đo lường mức độ đáp ứng cam kết SLA thời gian giao:
   `OTDR = (Số đơn delivered có delivered_at <= sla_committed_at) / (Tổng số đơn delivered)`
4. **Pick-to-Delivery Lead Time (Thời gian giao hàng toàn trình):**  
   Thời gian trung bình tính từ lúc lấy hàng thành công tại kho người gửi đến khi giao tận tay người nhận:
   `Lead Time = AVG(delivered_at - picked_at)`

---

## 7. Bảo mật và bảo vệ dữ liệu cá nhân

Vì dữ liệu vận đơn chứa thông tin liên hệ của người nhận, nhóm mình áp dụng ba lớp bảo vệ cho dữ liệu cá nhân (PII):

* **Mã hóa dữ liệu lưu trữ (Encryption at Rest):** Toàn bộ dữ liệu trên S3, DynamoDB và SQS đều được mã hóa bằng khóa quản lý bởi khách hàng (AWS KMS Customer Managed Keys - CMK) với cơ chế tự động xoay khóa định kỳ hằng năm.
* **Che mờ dữ liệu cho tầng BI (Dynamic Data Masking):** Tạo View truy vấn bảo mật `ghn_analytics.orders_masked` trên Athena để ẩn các trường dữ liệu nhạy cảm:
  * Số điện thoại khách hàng (`to_phone`): che mờ chỉ giữ 3 số đầu và 2 số cuối (ví dụ: `090*****89`).
  * Tên khách hàng (`to_name`): thu gọn thành ký tự đầu (ví dụ: `N***`).
* **Thực thi Quyền được lãng quên (Right to be Forgotten):** Khi nhận được yêu cầu xóa hợp lệ từ chủ thể dữ liệu, hệ thống cập nhật giá trị các trường PII thành `'REDACTED'` trên cả DynamoDB và bảng `silver.orders`. Tầng S3 Raw tự động dọn dẹp sau 30 ngày theo vòng đời lưu trữ.

---

## 8. Kế hoạch kiểm thử (Testing & QA)

Để đảm bảo các quy tắc xử lý trạng thái và bảo mật hoạt động đúng trước khi đưa lên AWS, nhóm mình xây dựng bộ kiểm thử tự động gồm **69 kịch bản kiểm thử (test cases)** chạy hoàn toàn offline (`python run_tests.py`), bao phủ 100% các nhánh logic nghiệp vụ chính.

Ngoài ra, hệ thống được kiểm chứng độ chịu lỗi qua 6 kịch bản Chaos Test trên môi trường mô phỏng LocalStack và Docker Trino Iceberg:
* **TC-01:** Bảo toàn thứ tự tuần tự của chuỗi sự kiện Webhook trên SQS FIFO.
* **TC-02:** Xử lý chính xác kịch bản giao lại lần 2 (`delivering(1)` -> `delivery_fail` -> `delivering(2)` -> `delivered`).
* **TC-03:** Chống ghi đè bởi sự kiện đến muộn (`delivered` ghi nhận lúc 11:00 không bị gói tin `delivering(1)` gửi đến lúc 11:05 ghi đè).
* **TC-04:** Tính lũy đẳng (Idempotency) của bảng nhật ký `order_events` khi replay cùng một tệp dữ liệu.
* **TC-05:** Tự động bung tách mảng `log` lịch sử thành từng dòng sự kiện riêng biệt.
* **TC-06:** Kiểm chứng sự tương thích của cú pháp `MERGE INTO` giữa môi trường kiểm thử Trino và môi trường AWS Athena v3.

---

## 9. Dự toán chi phí (Cost & FinOps Estimation)

Ước tính chi phí vận hành hằng tháng trên AWS cho quy mô 30.000 đơn/ngày:

| Dịch vụ AWS | Cấu hình & Tải tính toán dự kiến | Chi phí ước tính / tháng |
|---|---|---|
| **Amazon API Gateway + AWS Lambda** | Receiver (~100.000 req/tháng) + Processor + Reconciliation | ~$1.20 |
| **Amazon SQS FIFO** | Hàng đợi đệm giữ đúng thứ tự sự kiện theo từng đơn | ~$0.40 |
| **Amazon S3** | 10 GB Raw (kèm lifecycle) + 20 GB Silver/Gold Iceberg | ~$1.20 |
| **Amazon DynamoDB** | Chế độ On-demand (~1 triệu lượt ghi + 2 triệu lượt đọc) | ~$2.50 |
| **Amazon Athena v3 Serverless** | `MERGE INTO` chạy 24 lần/ngày x ~50 MB quét + phân tích BI | ~$1.50 |
| **Amazon QuickSight** | 1 Author License + Reader sessions phân tích | ~$29.00 |
| **AWS KMS, CloudWatch, Secrets Manager** | Quản lý khóa KMS, Log retention 14 ngày, Budget alerts | ~$4.50 |
| **Tổng cộng** | **Hệ thống Lakehouse hoàn chỉnh, End-to-End, có Dashboard BI** | **~$40.30 / tháng** |

Mức chi phí này nằm gọn trong hạn mức **$200 AWS Credit** được cấp cho 3 tháng thử nghiệm của chương trình thực tập.

---

## 10. Quản trị rủi ro và giải pháp giảm thiểu

Bên cạnh bài toán chi phí, nhóm mình cũng liệt kê trước các rủi ro kỹ thuật có thể gặp khi vận hành thực tế cùng phương án xử lý tương ứng:

| Rủi ro kỹ thuật | Mức độ | Hậu quả tiềm ẩn | Giải pháp khắc phục đề xuất |
|---|---|---|---|
| Gián đoạn kết nối Webhook giữa GHN và AWS | Trung bình | Sự kiện cập nhật không tới, đơn bị đứng trạng thái | Job đối soát chạy 03:00 hằng ngày tự động rà soát và bù đắp sự kiện; mảng `log` bảo toàn đầy đủ các bước trung gian |
| Xung đột ghi đồng thời trên Iceberg (OCC Conflict) | Thấp | Xung đột commit giữa tác vụ nén tệp và tác vụ merge | Sử dụng AWS Step Functions điều phối tuần tự; tách tác vụ `OPTIMIZE` / `VACUUM` sang khung giờ 02:00 sáng |
| GHN bổ sung mã trạng thái nghiệp vụ mới | Trung bình | Hệ thống không nhận diện được trạng thái | Áp dụng chính sách `unknown_state`: tự động gán nhãn an toàn và đưa vào bảng cảnh báo ngoại lệ, không làm gián đoạn pipeline |
| Phát sinh chi phí đột biến do truy vấn quét dữ liệu lớn | Thấp | Vượt định mức ngân sách tài trợ | Cấu hình AWS Budget Alert cảnh báo ở ngưỡng 80%; thiết lập tham số `bytes_scanned_cutoff_per_query = 10 GB` trên Athena |

---

## 11. Kế hoạch triển khai chi tiết (4 tuần)

* **Tuần 1 - Môi trường mô phỏng cục bộ & Luồng phục vụ nhanh:**  
  Dựng Docker Compose (Trino, Iceberg REST, MinIO, LocalStack). Kiểm thử máy trạng thái phân cấp trong bộ điều phối `OrderWriter`. Thiết lập API Gateway Webhook Receiver kết nối SQS FIFO.
* **Tuần 2 - Tầng Lakehouse Iceberg & Athena Serverless:**  
  Khai báo cấu trúc bảng Iceberg `orders` và `order_events` trên AWS Glue Data Catalog bằng AWS CDK. Tối ưu câu lệnh `MERGE INTO` đảm bảo tính lũy đẳng (Idempotency).
* **Tuần 3 - Quản trị an toàn dữ liệu & Kiểm thử Chaos:**  
  Thiết lập mã hóa AWS KMS CMK, tạo Masking View che mờ dữ liệu PII và hoàn thiện quy trình Redaction. Chạy kiểm chứng toàn bộ 6 kịch bản Chaos Test (TC-01 đến TC-06).
* **Tuần 4 - Đóng gói Staging trên AWS & Xây dựng Dashboard BI:**  
  Triển khai toàn bộ hạ tầng bằng AWS CDK lên môi trường AWS Cloud. Kết nối Amazon QuickSight và trực quan hóa 7 chỉ số KPI vận hành giao nhận. Hoàn thiện tài liệu vận hành và chuyển giao runbook.

---

## 12. Đối chiếu với AWS Well-Architected Framework

Cuối cùng, nhóm mình rà soát lại toàn bộ thiết kế theo 5 trụ cột của **AWS Well-Architected Framework**:

* **Operational Excellence (Vận hành xuất sắc):** 100% hạ tầng khai báo bằng mã nguồn (AWS CDK Python với 5 stack độc lập), tích hợp CI/CD lint/typecheck/test, CloudWatch Alarms, SNS và sổ tay xử lý sự cố (Runbook).
* **Security (Bảo mật):** Không lưu thông tin nhạy cảm trong mã nguồn (dùng AWS Secrets Manager), mã hóa dữ liệu bằng **KMS CMK** có xoay khóa tự động, phân quyền tối thiểu (IAM Least Privilege), che mờ PII qua SQL Masking View và hỗ trợ xóa dữ liệu cá nhân theo yêu cầu.
* **Reliability (Độ tin cậy):** Sử dụng SQS FIFO để giữ thứ tự sự kiện theo từng mã đơn, SQS DLQ cách ly bản ghi lỗi để replay, job đối soát lúc 03:00 sáng chống mất webhook và Máy trạng thái hai cấp chống ghi đè sai thứ tự.
* **Performance Efficiency (Hiệu quả hiệu năng):** Tách riêng đường phục vụ thời gian thực (DynamoDB < 15ms) và đường phân tích Lakehouse (Athena v3 + Apache Iceberg Partition Pruning quét < 50 MB mỗi truy vấn).
* **Cost Optimization (Tối ưu chi phí):** Thay thế Spark/Glue chạy nền bằng Athena v3 Serverless `MERGE INTO` (tiết kiệm > 90% chi phí compute), dùng Lambda ARM64, S3 Lifecycle (chuyển Glacier sau 30 ngày) và không dựng NAT Gateway.
