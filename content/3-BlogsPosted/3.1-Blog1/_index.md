---
title: "Webhook Ingestion on AWS – Why You Shouldn't Process Business Logic Directly on Arrival"
date: 2026-12-20
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

* **Author:** Nguyen Tien Dat (HelloWorld Group)
* **Publication Date:** 20/12/2026
* **Community Post:** [AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/posts/2376947346403557/)

![Approved Webhook Ingestion post on AWS Study Group VN](/images/3-BlogsPosted/blog_webhook_post.jpg)

---

Imagine building a system on AWS that automatically receives order status updates or payment notifications: every time a shipping partner (such as GHN or GHTK) or payment gateway has an update, they send an HTTP Webhook to your API to update your database.

At first, the simplest setup is having **Amazon API Gateway** receive the request and invoke **AWS Lambda** directly to validate the payload, run business logic, write to the database, and then return `200 OK`. That works fine when testing a handful of orders. But what happens during a big sale when thousands of webhooks arrive at once? The database slows down, Lambda times out and returns an error, and the partner either keeps retrying or drops the event altogether—causing lost order data.

That is why AWS builders typically separate "receiving" from "processing" using a decoupled flow: **API Gateway -> Ingestion Lambda -> Amazon S3 (Raw) -> Amazon SQS FIFO -> Processor Lambda**.

![Decoupled Webhook Ingestion on AWS Architecture](/images/3-BlogsPosted/blog_webhook_ingestion.jpg)

---

## 1. How This Decoupled Flow Works

Think of it like receiving deliveries at the front door: instead of inspecting and organizing every box while the courier waits outside, you quickly place the raw package in storage (**Amazon S3**), drop a ticket into a queue (**Amazon SQS FIFO**), and immediately reply `200 OK` ("got it!"). A separate Lambda function then picks up messages in batches from the queue and processes them at a steady pace.

**Example:** During a 12/12 flash sale, 10,000 order status updates arrive within a few minutes. The ingestion Lambda takes only tens of milliseconds to save each raw JSON file to S3 and push a message into SQS FIFO. Downstream, the processor Lambda drains the queue safely within its concurrency limits to update DynamoDB or a Data Lake without overloading the pipeline.

---

## 2. Four Main Benefits of Adding S3 and SQS FIFO

* **Fast Responses Without Timeouts:** Most webhook providers only wait 3–5 seconds for an acknowledgment. Because the ingestion step only writes to S3 and SQS, your API responds `200 OK` almost instantly.
* **Raw Data Kept for Replay:** Every original JSON payload stays untouched in S3 Raw. If downstream code has a bug or the database goes down, you can replay events from S3 instead of asking the partner to resend them.
* **Preserved Status Ordering:** Orders move through sequential states (`picking` -> `delivering` -> `delivered`). SQS FIFO keeps events for the same order in strict arrival order.
* **Isolated Poison Messages (DLQ):** If a malformed event repeatedly fails in the processor Lambda, it is routed to a Dead-Letter Queue (DLQ) for inspection without blocking healthy orders.

---

## 3. Important Rule: Save to S3 BEFORE Pushing to SQS

It is safer to always **write to S3 Raw first, then enqueue to SQS**:

* If sending to SQS fails temporarily, the original payload is already safely persisted in S3.
* SQS messages have a **256 KB** size limit. If a partner sends a very large JSON payload, you can store the full body in S3 and pass only the S3 object key inside the SQS message.

---

## 4. Two Common Pitfalls with SQS FIFO

* **Using One Shared `MessageGroupId` for Everything:** SQS FIFO processes messages sequentially within the same `MessageGroupId`. Putting all webhooks into one group forces every order to wait behind the previous one. Instead, use the entity ID (such as `order_code`) as the `MessageGroupId` so events for the *same order* stay ordered while *different orders* process in parallel.
* **Assuming SQS FIFO Eliminates All Duplicates:** SQS FIFO only deduplicates messages within a **5-minute window** using `MessageDeduplicationId`. If a partner retries the same webhook 10 minutes later after a network outage, SQS treats it as a new message.

Because of this, your downstream processor Lambda should still check whether an event ID has already been processed in the database and prevent late out-of-order events from overwriting final states (like `delivered`).

---

## 5. When Should You Use This Architecture?

For small projects with low webhook volume and lightweight logic, `API Gateway -> Lambda -> Database` is completely fine. Adding S3 Raw and SQS FIFO makes sense when:

* You ingest webhooks from external partners (shipping, payments, e-commerce) with unpredictable traffic bursts.
* Records change state frequently and cannot tolerate lost or out-of-order updates.
* You want an immutable raw archive for auditing, replay, or downstream Data Lake analytics.

---

## 6. Quick AWS Configuration Tips

* The DLQ for an **SQS FIFO** queue **must also be an SQS FIFO queue** (AWS does not allow attaching a Standard Queue as a FIFO DLQ).
* Validate the webhook secret token or signature inside the ingestion Lambda to reject spoofed traffic early before writing to S3.
* By default, SQS FIFO supports 300 API calls/sec (up to 3,000 messages/sec with batching of 10). Enable **High Throughput for FIFO queues** if you need higher scale.
* Configure an **S3 Lifecycle** rule (e.g., archive or expire raw payloads after 30–90 days) to keep storage costs low.

---

## 7. Conclusion

With webhooks, the priority is to receive fast so you never lose events, then process reliably so your data stays accurate. Placing Amazon S3 Raw and Amazon SQS FIFO between API Gateway and your processing Lambda makes the pipeline far more resilient and easier to recover when things go wrong.

---

## References (AWS Official Documentation)

* [Amazon SQS FIFO Queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues.html)
* [Using the Amazon SQS MessageGroupId Property](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/using-messagegroupid-property.html)
* [Using the Amazon SQS MessageDeduplicationId Property](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/using-messagededuplicationid-property.html)
* [Amazon SQS Dead-Letter Queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
* [What is Amazon API Gateway?](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html)
* [Using AWS Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
