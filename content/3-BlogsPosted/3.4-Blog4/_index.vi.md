---
title: "AWS Glue Bookmarks - Cách Xử Lý Data Tăng Dần Mà Không Tốn Thêm Chi Phí"
date: 2026-11-03
weight: 4
chapter: false
pre: " <b> 3.4. </b> "
---


* **Người thực hiện:** Nguyễn Đình Tấn Lộc (Nhóm HelloWorld)
* **Ngày đăng bài:** 03/11/2026
* **Diễn đàn công bố:** [Cộng đồng AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2325017111596581/)

![AWS Glue Bookmarks](/images/3-BlogsPosted/blog3.png)

---

## 1. Vấn Đề Thực Tế Trong Các Tác Vụ ETL Định Kỳ

Khi vận hành một Data Lake trên Amazon S3, dữ liệu mới liên tục được đẩy vào theo luồng hoặc theo từng đợt hằng giờ, hằng ngày.

Một câu hỏi rất hay gặp khi lập lịch chạy Glue ETL Job hằng đêm là:
* **Làm sao để Job chỉ đọc những tệp tin mới thêm vào kể từ lần chạy trước?**
* Nếu không có cách ghi nhớ, Job sẽ phải quét lại (Full Scan) toàn bộ dữ liệu cũ trong bucket mỗi lần chạy.

### Chuyện gì xảy ra nếu không xử lý tăng dần (Incremental Loading)?
1. **Tốn chi phí DPU không cần thiết:** Dữ liệu lịch sử càng tích lũy nhiều thì thời gian chạy job càng kéo dài, kéo theo hóa đơn DPU tăng lên từng ngày.
2. **Nguy cơ trùng lặp dữ liệu (Data Duplication):** Nếu tầng lưu trữ phía sau không có cơ chế `UPSERT` hay `MERGE`, việc đọc lại tệp cũ sẽ sinh ra các bản ghi trùng lặp và làm sai lệch báo cáo.
3. **Phải viết thêm code theo dõi thủ công:** Bạn dễ phải tự dựng thêm bảng lưu trạng thái trên DynamoDB hoặc lọc thủ công theo tiền tố ngày tháng (Prefix filtering), tốn thêm công bảo trì.

Để xử lý bài toán này gọn nhẹ và không tốn thêm phí, AWS Glue có sẵn tính năng **Job Bookmarks**.

---

## 2. Cơ Chế Hoạt Động Của AWS Glue Job Bookmarks

**AWS Glue Job Bookmarks** là tính năng tích hợp sẵn giúp ghi nhớ những phần dữ liệu đã được xử lý qua từng lần chạy của ETL job.

### Nguyên lý hoạt động:
* **Với nguồn Amazon S3:** Khi bật Job Bookmarks, Glue lưu lại siêu dữ liệu của các đối tượng đã đọc ở lần chạy trước (như `LastModifiedTime`, phiên bản tệp và đường dẫn phân vùng). Sang lần chạy kế tiếp, Glue tự động bỏ qua tệp cũ và chỉ đưa các tệp mới vào cụm Apache Spark.
* **Với nguồn cơ sở dữ liệu quan hệ (JDBC Source):** Job Bookmarks theo dõi cột khóa chính tăng dần (Primary Key) hoặc cột dấu thời gian cập nhật (`updated_at`) để biết lần trước đã đọc tới đâu.

---

## 3. Ba Trạng Thái Cấu Hình Của Job Bookmarks

Khi cấu hình Glue Job, bạn có thể chọn 1 trong 3 chế độ tùy mục đích sử dụng:

1. **Enable (Kích hoạt - Nên dùng cho môi trường Production):**
   * Tự động lưu và cập nhật mốc trạng thái sau mỗi lần chạy thành công.
   * Đảm bảo chỉ xử lý dữ liệu mới phát sinh và tránh đọc trùng bản ghi.
2. **Disable (Vô hiệu hóa):**
   * Bỏ qua lịch sử trước đó và luôn quét lại toàn bộ nguồn dữ liệu (Full Scan).
   * Hợp lý khi cần chạy lại từ đầu để tổ chức lại Data Lake.
3. **Pause (Tạm dừng mốc kiểm tra):**
   * Giữ nguyên mốc trạng thái của lần chạy thành công gần nhất.
   * Dù chạy lại bao nhiêu lần, Job vẫn chỉ đọc các tệp phát sinh từ mốc đang tạm dừng — rất tiện khi cần test hoặc debug mà không làm lệch mốc production.

---

## 4. Lợi Ích Vận Hành & Chi Phí

* **Rút ngắn thời gian chạy (Job Duration):** Thay vì mất hàng giờ đọc lại hàng trăm Gigabyte dữ liệu cũ, Glue Job chỉ mất vài phút để xử lý các tệp mới trong ngày.
* **Giảm đáng kể chi phí DPU:** Tiền tính toán của Glue đi liền với thời gian chạy. Rút ngắn thời gian job có thể giúp giảm khoảng 70% đến 90% chi phí ETL.
* **Không phát sinh phụ phí:** Job Bookmarks là tính năng có sẵn trong AWS Glue và được cung cấp **hoàn toàn miễn phí**.

---

## 5. Một Vài Lưu Ý Kỹ Thuật Khi Sử Dụng

Dù Job Bookmarks rất tiện lợi, bạn vẫn nên nhớ 3 điểm sau để tránh lỗi ngoài ý muốn:
1. **Ưu tiên dữ liệu bất biến (Immutable Data):** Job Bookmarks theo dõi tệp mới được thêm vào. Nếu một tệp cũ bị ghi đè nội dung nhưng giữ nguyên tên và kích thước trong thời gian ngắn, Bookmark có thể bỏ sót thay đổi. Vì vậy nên luôn ghi tệp mới kèm tên riêng hoặc dấu thời gian.
2. **Chạy bù dữ liệu (Backfilling & Rewind):** Khi logic biến đổi trong code thay đổi và bạn cần chạy lại dữ liệu cho khoảng thời gian trước đó, hãy dùng thao tác **Reset Job Bookmark** trên AWS Console hoặc AWS CLI:
   ```bash
   aws glue reset-job-bookmark --job-name my-daily-etl-job
   ```
3. **Định dạng tệp hỗ trợ:** Job Bookmarks hoạt động ổn định nhất với các định dạng quen thuộc trên S3 như JSON, CSV, Apache Parquet, Apache ORC và Avro.

---

## 6. Lời Kết

AWS Glue Job Bookmarks chỉ là một tùy chọn nhỏ khi cấu hình job, nhưng lại giúp tiết kiệm rất nhiều thời gian chạy và chi phí DPU khi Data Lake lớn dần. Chỉ cần hiểu rõ 3 trạng thái cấu hình và giữ nguyên tắc ghi tệp bất biến, việc xử lý dữ liệu tăng dần trên AWS sẽ nhẹ nhàng hơn rất nhiều.
