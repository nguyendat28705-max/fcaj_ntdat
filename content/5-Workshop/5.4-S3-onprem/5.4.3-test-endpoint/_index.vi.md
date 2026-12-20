---
title: "Chaos Testing (TC-01 → TC-06) & Đối soát 3 lớp"
date: 2026-11-15
weight: 3
chapter: false
pre: " <b> 5.4.3. </b> "
---

### 1. Bộ sinh dữ liệu giả lập 10.000 đơn (Chaos Simulator)

Trước khi đưa lên AWS, nhóm mình muốn kiểm chứng xem pipeline có chịu được lưu lượng thực tế và các tình huống lỗi hay không. Bộ sinh dữ liệu đa shop này tạo ra **10.000 đơn hàng (~53.326 sự kiện)** kèm chữ ký HMAC:
* **Tỷ lệ luồng:** ~70% giao thành công, ~15% giao lại, ~10% hoàn hàng, ~5% hủy đơn.
* **Tiêm lỗi thực tế:** **5% đơn lệch đồng hồ (500 đơn)** và **>6% sự kiện đến sai thứ tự (666 đơn)**.

```bash
python3 scripts/simulate_webhook.py generate --output /tmp/10k_orders.jsonl
```

---

### 2. Bộ 6 Kịch bản Chaos Test (TC-01 → TC-06)

Từ dữ liệu giả lập trên, bộ kiểm thử tự động xác minh 6 nguyên tắc quan trọng của pipeline (**Đạt 6/6**):

| Mã TC | Kịch bản kiểm thử | Kết quả kiểm chứng |
|---|---|---|
| **TC-01** | Đối soát số lượng & nội dung | Số lượng khớp hoàn toàn giữa Source, DynamoDB và Iceberg; khớp MD5; **Drift = 0.00%** |
| **TC-02** | Giao lại lần 2 | Cả DynamoDB và Iceberg hội tụ về trạng thái đã giao ở lần giao thứ 2 |
| **TC-03** | Chống sự kiện cũ sai thứ tự | Tin đang giao (11:05) đến sau đã giao (11:00) được bỏ qua an toàn, DLQ không tăng |
| **TC-04** | Chống trùng lặp lịch sử sự kiện | Chạy lặp lệnh MERGE giữ nguyên số dòng duy nhất, 0 bản ghi trùng |
| **TC-05** | Tranh chấp khóa Fencing Lease | Worker A thắng khóa, Worker B bị chặn tới khi hết hạn, Worker A cũ bị từ chối |
| **TC-06** | Gộp tệp nhỏ Iceberg | Nén nhiều file Parquet nhỏ thành 1 file gọn nhẹ, giữ nguyên số dòng |

---

### 3. Chạy Chaos Test & Đối soát 3 lớp

Chạy 2 lệnh sau để thực thi toàn bộ 6 kịch bản Chaos Test và đối soát chéo số lượng lẫn checksum giữa Source, DynamoDB và Iceberg:

```bash
python3 scripts/run_chaos_suite.py --date 2026-12-01 --tc01-count 8
python3 scripts/reconcile_pipeline.py --date 2026-12-01 --json
```

Khi cả 6 kịch bản đều đạt với độ lệch `0.00%`, chúng ta có thể yên tâm về độ chính xác của tầng Gold và sang **Phần 5.4.4** để xem 7 KPI phân tích trên Amazon QuickSight.
