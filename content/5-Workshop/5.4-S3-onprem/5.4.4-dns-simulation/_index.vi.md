---
title: "Phân tích BI & 7 KPI trọng tâm (Amazon QuickSight)"
date: 2026-11-15
weight: 4
chapter: false
pre: " <b> 5.4.4. </b> "
---

### 1. Bộ 7 KPI nghiệp vụ không chứa PII

Ở chặng cuối của hệ thống, toàn bộ biểu đồ **Amazon QuickSight** kết nối qua **Amazon Athena Engine v3** (hoặc Trino ở local) và chỉ truy vấn từ các bảng Gold (Delivery KPIs, Shop Daily KPIs, Route KPIs) cùng View che mờ thông tin cá nhân:

| Mã KPI | Chỉ số theo dõi | Bảng nguồn |
|---|---|---|
| **KPI-1** | Sản lượng đơn theo ngày & Tỷ lệ giao thành công lần đầu (**FADR %**) | Delivery KPIs (Gold) |
| **KPI-2** | Tỷ lệ hoàn hàng theo nhóm đơn hoàn tất chu kỳ (%) & Số đơn thất bại | Delivery KPIs (Gold) |
| **KPI-3** | Thời gian giao trung bình từ lúc lấy đến khi giao (Giờ) | Delivery KPIs (Gold) |
| **KPI-4** | Doanh thu phí vận chuyển & tiền thu hộ COD theo tỉnh/thành | View che mờ Orders (Silver) |
| **KPI-5** | Bảng xếp hạng Shop (Sản lượng, FADR, Tỷ lệ hoàn, SLA %, COD) | Shop Daily KPIs (Gold) |
| **KPI-6** | Bản đồ nhiệt hiệu năng tuyến giao (Tỉnh/Vùng gửi → Tỉnh/Vùng nhận) | Route KPIs (Gold) |
| **KPI-7** | Tỷ lệ đạt SLA & Thời gian giao theo gói dịch vụ (Nội vùng vs Liên vùng) | Route KPIs (Gold) |

---

### 2. Dashboard Amazon QuickSight: GHN Logistics Operations & SLA Analytics

Dưới đây là Dashboard **Amazon QuickSight** thực tế tổng hợp **3.901 đơn hàng** trong năm 2026 với **0 rò rỉ PII**:

* **5 thẻ chỉ số tổng quan (KPI Cards):**
  * **Total Orders:** 3.901 đơn
  * **FADR (%):** 62,94%
  * **Return Rate (%):** 12,98%
  * **Avg Lead Time:** 28,37 giờ
  * **Avg SLA Compliance (%):** 75,52%
* **6 biểu đồ trên Dashboard:**
  1. **Daily Volume & First-Attempt Delivery Rate (%):** Biểu đồ cột kết hợp đường theo dõi sản lượng và tỷ lệ giao lần đầu so với mục tiêu 90%.
  2. **Route Performance Heatmap:** Ma trận nhiệt thời gian giao trung bình giữa tỉnh gửi và tỉnh nhận (22,34h – 35,89h).
  3. **SLA Compliance (%) & Lead Time by Service Type:** So sánh tỷ lệ đạt SLA và thời gian giao giữa Nội miền (0) và Liên miền (1) theo từng gói dịch vụ.
  4. **Mature Cohort Return Rate (%):** Xu hướng tỷ lệ hoàn hàng theo tháng so với ngưỡng mục tiêu 10%.
  5. **Average Pick-to-Delivery Lead Time (Hours):** Biểu đồ đường theo dõi thời gian giao trung bình từ tháng 01/2026 đến 12/2026.
  6. **Merchant Shop Leaderboard:** Bảng xếp hạng 8 shop theo sản lượng đơn, tỷ lệ hoàn, tỷ lệ đạt SLA, tổng COD và phí vận chuyển.

![Amazon QuickSight Dashboard GHN Logistics Operations & SLA Analytics](/images/5-Workshop/aws-console-quicksight.png)

[Xem / Tải xuống Dashboard QuickSight (PDF)](/images/5-Workshop/quicksight-dashboard.pdf)

<iframe src="../../../../images/5-Workshop/quicksight-dashboard.pdf" width="100%" height="750px" style="border: 1px solid #ddd; border-radius: 6px;"></iframe>

---

### 3. Kiểm chứng KPI & Xuất Dashboard HTML

Nếu bạn chỉ chạy ở máy cá nhân mà chưa bật QuickSight, bạn vẫn có thể kiểm tra đủ 7 truy vấn KPI trên Trino và xuất ra file dashboard HTML độc lập bằng lệnh sau:

```bash
python3 scripts/verify_bi_kpis.py \
  --export-dir /tmp/member5_bi_export \
  --export-html /tmp/member5_bi_dashboard.html
```

Khi toàn bộ các chặng ở local đã chạy trơn tru — từ thu thập, Lakehouse, bảo mật PII, Chaos Test đến BI — hãy chuyển sang **Phần 5.5** để triển khai 5 stack thật lên AWS bằng CDK.
