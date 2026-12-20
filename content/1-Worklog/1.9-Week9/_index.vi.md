---
title: "Worklog Tuần 9"
date: 2026-12-02
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

> **Tuần 9:** 26/11/2026 – 02/12/2026 | **Trọng tâm:** Code Module 1 (`webhook_handler.py`, `reconciler.py`, `watchlist.py`, `ghn_client.py`), Fencing Lease & Kiểm thử
> **Công nghệ / Lab chính:** Python 3.12, `boto3`, HMAC-SHA256 & `X-GHN-Webhook-Token`, SQS FIFO, DynamoDB Fencing Lease, `pytest`, `run_tests.py`, `ruff`, `mypy`, LocalStack

Tuần này là tuần code chính cho **Module 1** (`src/lambda/ingestor/`) và có 2 buổi lên văn phòng AWS (Thứ Sáu 27/11 và Thứ Tư 02/12) để review cơ chế khóa phân tán Fencing Lease với mentor, đồng thời demo luồng nhận webhook vào SQS FIFO trên LocalStack cùng nhóm mình.

### Nhật ký từng ngày

#### Thứ Năm, 26/11 — Cài đặt Webhook Receiver, Validation & Normalization
- Hoàn thiện `src/lambda/ingestor/webhook_handler.py`, `validator.py` và `normaliser.py`:
  - Hỗ trợ 2 chế độ xác thực: **HMAC-SHA256** (dùng cho simulator/legacy) và `shared_token` (header `X-GHN-Webhook-Token` khớp GHN Developer Portal).
  - Kiểm soát giới hạn dung lượng payload (`413`), chặn JSON lỗi (`400`) và sai token (`401`).
  - Lưu bản sao lưu nguyên bản vào **S3 Raw** (`raw/webhook/YYYY-MM-DD/<order_code>_*.json`), đăng ký đơn mở vào **DynamoDB Watchlist** (`pk=#WATCH`) và đẩy sự kiện đã chuẩn hóa vào **SQS FIFO** (`MessageGroupId = order_code`, `MessageDeduplicationId = sha256(...)`).

#### Thứ Sáu, 27/11 `[Văn phòng AWS]` — Cài đặt Reconciler 03:00 AM & Fencing Lease
- Lên văn phòng Bitexco cài đặt `src/lambda/ingestor/reconciler.py`, `watchlist.py` và `ghn_client.py` để quét danh sách đơn mở từ DynamoDB Watchlist rồi gọi GHN API `v2/shipping-order/detail` đối soát, bù các sự kiện bị rớt webhook.
- Tích hợp khóa phân tán **Fencing Lease** trên DynamoDB (`#RECON`, `expires_at < :now`, tăng đơn điệu `fencing_token`) để hai tiến trình Reconciler không xử lý đè lên cùng một đơn, kết hợp kiểm tra `business_hash` để bỏ qua nếu dữ liệu đơn không đổi (tránh ghi thừa).
- Ngồi review biểu thức điều kiện chiếm khóa và cơ chế retry/backoff khi gọi GHN API với mentor.
> *Vướng mắc:* Cần xử lý kỹ điều kiện conditional update trong `reconciler.py` để cả trường hợp tạo lease mới (`attribute_not_exists(pk)`) lẫn chiếm lại lease đã hết hạn (`expires_at < :now`) đều tăng `fencing_token` an toàn.

#### Thứ Bảy - Chủ Nhật, 28/11 - 29/11
- Nghỉ cuối tuần, liệt kê thêm các ca test biên cho HTTP webhook receiver cục bộ (`401` sai token, `400` sai JSON, `413` vượt kích thước và enrich `CreatedDate` khi bị thiếu).

#### Thứ Hai, 30/11 — Hoàn thiện `handler.py`, Trino Client dùng chung & Bộ test Module 1
- Hoàn thiện `src/lambda/ingestor/handler.py` (làm mới Master Data & nạp đơn) và `src/shared/trino_client.py` cho các tác vụ truy vấn Lakehouse dùng chung.
- Cập nhật và chạy toàn bộ bộ unit/integration test của Module 1 (`test_webhook_handler.py`, `test_reconciler.py`, `test_ghn_client.py`, `test_validator.py`, `test_handler.py`, `test_config.py` và `tests/integration/test_local_ghn_receiver.py`) bằng `pytest` và `python run_tests.py`.
> *Vướng mắc:* `mypy` báo lỗi kiểu dữ liệu lồng nhau trong payload webhook và kiểu trả về của lease đối soát; mình đã bổ sung và thu hẹp lại type annotation cho rõ ràng trong `webhook_handler.py` và `reconciler.py`.

#### Thứ Ba, 01/12 — Tiện ích Webhook Local, Dọn lint `ruff` & Kiểm chứng LocalStack
- Chạy `ruff check src cdk tests scripts` dọn sạch định dạng và thứ tự import trong nhóm script và ingestor.
- Hoàn thiện các script hỗ trợ dev local (`scripts/serve_webhook_local.py`, `scripts/demo_webhook.py`, `scripts/inspect_local_data.py`) và chạy kiểm chứng trọn luồng Ingestion trên LocalStack (`init_local_env.py` -> `validate_local_env.py` -> `demo_webhook.py` -> `inspect_local_data.py`).

#### Thứ Tư, 02/12 `[Văn phòng AWS]` — Demo Module 1 tại văn phòng & Chốt tích hợp các module sau
- Lên văn phòng Bitexco (cũng là buổi làm việc trực tiếp cuối cùng của đợt thực tập) để demo luồng `Webhook -> S3 Raw + DynamoDB Watchlist + SQS FIFO` kèm các ca báo lỗi `401`/`400` với mentor và 4 thành viên còn lại.
- Khớp điểm nối với Member 2 (Processor đọc từ SQS FIFO) và Member 3 (Bronze/Lakehouse) để sang Tuần 10 ghép nối end-to-end.

### Chốt lại cuối tuần
- [x] Hoàn thiện mã nguồn Module 1 (`webhook_handler.py`, `reconciler.py`, `watchlist.py`, `ghn_client.py`, `normaliser.py`, `validator.py`, `handler.py`) và pass unit/integration test + `ruff`/`mypy`.
- [x] Kiểm chứng xong khóa phân tán Fencing Lease, `business_hash` và bộ script webhook local trên LocalStack.
- [x] Chốt xong điểm nối Ingestion -> Processing với Member 2 và Member 3 tại buổi lên văn phòng ngày 02/12.

**Tuần tới làm gì:** Ghép nối xuyên suốt Module 1 -> Module 2 -> Module 3 (bao gồm test GHN Staging Portal qua `ngrok`), đồng nhất cấu hình local/AWS, học **AWS Lake Formation** và phối hợp với Member 4 về **PII Masking / Redaction**.

**Tài liệu đã xem:**
- [Amazon SQS FIFO Queues & Deduplication](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues.html)
- Tài liệu nội bộ: `docs/modules/01-ingestion-webhook.md`, `src/lambda/ingestor/tests/`
