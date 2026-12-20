---
title: "Week 9 Worklog"
date: 2026-12-02
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

> **Week 9:** Nov 26, 2026 – Dec 02, 2026 | **Focus:** Coding Module 1 (`webhook_handler.py`, `reconciler.py`, `watchlist.py`, `ghn_client.py`), Fencing Lease & Tests
> **Main Tech / Labs:** Python 3.12, `boto3`, HMAC-SHA256 & `X-GHN-Webhook-Token`, SQS FIFO, DynamoDB Fencing Lease, `pytest`, `run_tests.py`, `ruff`, `mypy`, LocalStack

This was the main coding week for **Module 1** (`src/lambda/ingestor/`), with two AWS office days (Fri Nov 27 and Wed Dec 02) to review the distributed Fencing Lease design with our mentor and demo the local webhook-to-SQS ingestion pipeline with the team.

### Daily Log

#### Thu, Nov 26 — Implementing Webhook Receiver, Validation & Normalization
- Built `src/lambda/ingestor/webhook_handler.py`, `validator.py`, and `normaliser.py`:
  - Supported two authentication modes: **HMAC-SHA256** (for simulator/legacy callers) and `shared_token` (`X-GHN-Webhook-Token` header matching GHN Developer Portal).
  - Enforced payload size limit (`413`), malformed JSON rejection (`400`), and unauthorized rejection (`401`).
  - Persisted raw JSON to **S3 Raw** (`raw/webhook/YYYY-MM-DD/<order_code>_*.json`), registered open orders in **DynamoDB Watchlist** (`pk=#WATCH`), and published normalized events to **SQS FIFO** (`MessageGroupId = order_code`, `MessageDeduplicationId = sha256(...)`).

#### Fri, Nov 27 `[AWS Office]` — Building 03:00 AM Reconciler & Fencing Lease
- At the Bitexco office, implemented `src/lambda/ingestor/reconciler.py`, `watchlist.py`, and `ghn_client.py` to scan open orders from DynamoDB Watchlist and fetch current order state from GHN API `v2/shipping-order/detail` to recover any missed webhooks.
- Added a DynamoDB **Fencing Lease** (`#RECON`, `expires_at < :now`, monotonic `fencing_token`) so concurrent reconciler runs cannot race on the same order, plus `business_hash` short-circuiting so unchanged payloads perform zero redundant writes.
- Walked the mentor through the lease acquisition/renewal logic and backoff behavior when GHN API returns transient errors.
> *Snag:* Needed careful conditional expression handling in `reconciler.py` so acquiring a brand-new lease (`attribute_not_exists(pk)`) and taking over an expired lease (`expires_at < :now`) both increment `fencing_token` safely.

#### Sat - Sun, Nov 28 - Nov 29
- Weekend break, plus writing edge-case test ideas for local HTTP webhook reception (`401` invalid token, `400` bad JSON, `413` oversized body, and missing `CreatedDate` enrichment).

#### Mon, Nov 30 — Completing `handler.py`, Shared Trino Client & Module 1 Tests
- Finished `src/lambda/ingestor/handler.py` (master data refresh & order ingestion) and `src/shared/trino_client.py` for shared lakehouse queries.
- Updated and ran the full ingestion unit and integration test suites (`test_webhook_handler.py`, `test_reconciler.py`, `test_ghn_client.py`, `test_validator.py`, `test_handler.py`, `test_config.py`, and `tests/integration/test_local_ghn_receiver.py`) via `pytest` and `python run_tests.py`.
> *Snag:* `mypy` flagged nested webhook payload types and the reconciliation lease return annotation; tightened the type annotations across `webhook_handler.py` and `reconciler.py`.

#### Tue, Dec 01 — Local Webhook Utilities, `ruff` Lint & LocalStack Verification
- Ran `ruff check src cdk tests scripts` and cleaned up import sorting and typing across scripts and ingestor modules.
- Built developer utilities (`scripts/serve_webhook_local.py`, `scripts/demo_webhook.py`, `scripts/inspect_local_data.py`) and verified the full local ingestion flow (`init_local_env.py` -> `validate_local_env.py` -> `demo_webhook.py` -> `inspect_local_data.py`) on LocalStack.

#### Wed, Dec 02 `[AWS Office]` — Module 1 Office Demo & Downstream Integration Alignment
- Final office session at Bitexco: demoed the live `Webhook -> S3 Raw + DynamoDB Watchlist + SQS FIFO` ingestion path with the mentor and teammates, including `401`/`400` error handling.
- Synced with Member 2 (Processor consuming SQS FIFO) and Member 3 (Bronze/Lakehouse projection) ahead of Week 10 end-to-end integration.

### End-of-Week Wrap-Up
- [x] Completed Module 1 (`webhook_handler.py`, `reconciler.py`, `watchlist.py`, `ghn_client.py`, `normaliser.py`, `validator.py`, `handler.py`) with passing unit/integration tests and clean `ruff`/`mypy`.
- [x] Verified Fencing Lease concurrency safety, `business_hash` short-circuiting, and local webhook utilities on LocalStack.
- [x] Aligned ingestion-to-processing handoff with Member 2 and Member 3 at the Dec 02 office session.

**Next week:** Connect Module 1 -> Module 2 -> Module 3 end-to-end (including GHN Staging Portal via `ngrok`), unify local/AWS lakehouse env config, study **AWS Lake Formation**, and work with Member 4 on **PII Masking & Redaction**.

**References:**
- [Amazon SQS FIFO Queues & Deduplication](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues.html)
- Project docs: `docs/modules/01-ingestion-webhook.md`, `src/lambda/ingestor/tests/`
