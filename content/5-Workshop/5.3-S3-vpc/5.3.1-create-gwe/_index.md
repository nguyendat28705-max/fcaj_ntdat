---
title: "Webhook Receiver, S3 Raw & SQS FIFO"
date: 2026-11-15
weight: 1
chapter: false
pre: " <b> 5.3.1. </b> "
---

### 1. Webhook-First Ingestion

Instead of continuously polling external APIs, the platform exposes an HTTPS endpoint (API Gateway on AWS or a local HTTP receiver) to receive real-time callbacks from GHN. Each incoming request goes through 4 steps:
* **Authentication:** Verifies incoming requests using **HMAC signature** or a shared callback token.
* **Raw Backup:** Saves the exact original JSON payload to **S3 Raw** for auditing and replay.
* **Watchlist Registration:** Records new order codes in DynamoDB Watchlist so open orders can be reconciled later if a webhook is dropped.
* **Ordered Queueing:** Sends events into **SQS FIFO** grouped by order code so events for the same order are processed strictly in order while different orders scale in parallel.

---

### 2. Daily Reconciliation

Even with webhooks, network hiccups can occasionally drop a callback. As a safety net, EventBridge triggers the **Reconciler** Lambda at **03:00 ICT** daily to scan open orders in the watchlist:
* Acquires a distributed **Fencing Lease** to prevent concurrent workers from overwriting each other.
* Fetches the latest order detail from the GHN API, compares the business hash against DynamoDB Orders, and pushes any missing events back into **SQS FIFO**.

---

### 3. AWS Console Verification

On AWS, `WebhookQueue.fifo` processes events in per-order sequence while all Dead-Letter Queues (DLQs) remain at `0` failed messages after end-to-end execution:

![Amazon SQS FIFO and DLQs on AWS Console](/images/5-Workshop/aws-console-ingestion.png)

---

### 4. Quick Local Walkthrough

To test this ingestion flow on your machine, run the automated smoke test (or spin up the local webhook receiver):

```bash
# Run an automated smoke test (Fake Webhook -> SQS FIFO -> Processor -> DynamoDB + MinIO Bronze)
python3 scripts/smoke_local_pipeline.py --status delivered --minio

# Or test via a local HTTP receiver + ngrok tunnel
python3 scripts/serve_webhook_local.py
```

Once events are queued in SQS FIFO, let's move to **Section 5.3.2** to see how the Lambda Processor consumes them and prevents out-of-order updates.
