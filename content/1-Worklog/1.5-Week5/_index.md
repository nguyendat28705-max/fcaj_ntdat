---
title: "Week 5 Worklog"
date: 2026-11-04
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

> **Week 5:** Oct 29, 2026 – Nov 04, 2026 | **Focus:** Event-Driven Ingestion with API Gateway, Lambda (`arm64`), SQS FIFO/DLQ & EventBridge
> **Main Tech / Labs:** Amazon API Gateway, AWS Lambda (Python / ARM64), Amazon SQS FIFO, Dead-Letter Queue (DLQ), Amazon EventBridge, CloudWatch Logs

This week focused on the serverless services used to ingest and buffer real-time events. On Fri Oct 30 I went to the AWS office to wire up API Gateway -> Lambda -> SQS FIFO -> Consumer Lambda and catch the usual configuration pitfalls.

### Daily Log

#### Thu, Oct 29 — AWS Lambda (Python / `arm64`) & Cold Start Basics
- Studied **AWS Lambda** execution lifecycle, cold starts, and why **`arm64` (Graviton2)** is a practical default (~20% cheaper with solid Python performance).
- Wrote a small Python Lambda test: moved `boto3.client(...)` setup outside `lambda_handler` to reuse connections across warm invocations, and compared execution speed at 128MB vs. 512MB RAM (since vCPU scales with memory).

#### Fri, Oct 30 `[AWS Office]` — Wiring API Gateway -> Lambda -> SQS FIFO & DLQ
- At the Bitexco office, built an HTTP POST endpoint in **API Gateway** backed by a receiver Lambda pushing into **Amazon SQS FIFO**.
- Configured the two core FIFO fields:
  - `MessageGroupId = order_code` so events for the same order stay strictly ordered while different orders process concurrently.
  - `MessageDeduplicationId = sha256(...)` for 5-minute deduplication.
- Attached a **Dead-Letter Queue (DLQ)** (`maxReceiveCount = 3`) to isolate malformed JSON or poison-pill records instead of retrying forever.
> *Snag:* First SQS FIFO creation failed because the name lacked the mandatory `.fifo` suffix (and its DLQ must also be FIFO). Also missed setting Visibility Timeout to >= 6x the Lambda timeout, which triggered an Event Source Mapping warning.

#### Sat - Sun, Oct 31 - Nov 01
- Weekend break, plus reading up on `ReportBatchItemFailures` for SQS Lambda triggers.

#### Mon, Nov 02 — SQS Consumer Error Handling on LocalStack
- Recreated the `SQS FIFO -> Consumer Lambda -> DLQ` chain on LocalStack to test what happens when one bad message sits in a batch alongside valid ones.
- Noted the two safe options: return `batchItemFailures` with `ReportBatchItemFailures`, or keep `batch_size=1` when strict per-order processing is cleaner and easier to reason about.

#### Tue, Nov 03 — Amazon EventBridge Cron & Structured CloudWatch Logs
- Practiced **Amazon EventBridge** scheduled rules for daily batch jobs (such as a 03:00 AM reconciliation Lambda to catch missed webhooks).
- Double-checked Vietnam time (GMT+7) to UTC conversion (`03:00 GMT+7` = `20:00 UTC` previous day).
- Reviewed **CloudWatch Logs** and switched from plain `print()` calls to structured JSON logging.

#### Wed, Nov 04 — Packaging Python Lambdas & Weekly Notes
- Tested bundling Python dependencies (`pip install -t`) into a clean build folder for Lambda deployment.
- Updated Week 5 notes in Hugo and skimmed Glue Data Catalog and Apache Iceberg docs for next week.

### End-of-Week Wrap-Up
- [x] Built and tested `API Gateway -> Lambda -> SQS FIFO -> Consumer Lambda -> DLQ`.
- [x] Understood `MessageGroupId`, `MessageDeduplicationId`, `Visibility Timeout`, and `batch_size=1`.
- [x] Practiced EventBridge UTC cron expressions and structured CloudWatch logging.

**Next week:** Move into the S3 analytics layer with **AWS Glue Data Catalog, Amazon Athena v3, Apache Iceberg (`MERGE INTO`)**, and a local **Trino + Iceberg REST + MinIO** Docker stack.

**References:**
- [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [Amazon SQS FIFO Queues & Deduplication](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues.html)
- [Amazon EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html)
