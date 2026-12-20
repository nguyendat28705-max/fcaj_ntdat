---
title: "Amazon SQS - Why You Shouldn't Let Amazon S3 Invoke AWS Lambda Directly in Every Case"
date: 2026-12-16
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

* **Author:** Nguyen Vu Minh (HelloWorld Group)
* **Publication Date:** 16/12/2026
* **Community Forum:** [AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj)

![Amazon SQS Post on AWS Study Group VN](/images/3-BlogsPosted/blog_sqs_post.png)

![Amazon SQS Between S3 and Lambda](/images/3-BlogsPosted/blog_sqs.jpg)

---

## 1. What Role Does Amazon SQS Play?

Imagine building a Data Pipeline on AWS where every new CSV or Parquet file uploaded to **Amazon S3** automatically triggers **AWS Lambda** to validate data and start ETL. Calling Lambda directly from S3 works fine at small scale—until thousands of files arrive at once, overwhelming Lambda concurrency and making failed events hard to recover.

**Amazon SQS (Simple Queue Service)** is a fully managed message queue that acts as a work buffer between S3 and Lambda. When 5,000 files arrive within minutes, S3 sends notifications to SQS, and Lambda pulls small batches at a safe, steady pace.

---

## 2. Four Key Benefits of Placing SQS Between S3 and Lambda

* **Decoupling:** S3 simply emits events, SQS holds them, and Lambda processes when ready—neither side depends tightly on the other.
* **Buffering:** During sudden upload spikes, SQS absorbs the burst so Lambda processes batches smoothly within concurrency limits.
* **Retry:** If Lambda fails, the message returns to the queue after Visibility Timeout instead of being lost.
* **Dead-Letter Queue (DLQ):** Messages that fail repeatedly move to a separate DLQ so Data Engineers can inspect and replay them safely.

---

## 3. Visibility Timeout Best Practice

When Lambda pulls a message from SQS, it becomes temporarily hidden from other workers for a **Visibility Timeout** window:
* On success, Lambda deletes the message from the queue.
* On failure, the message reappears once Visibility Timeout expires.

**Practical Tip:** AWS recommends setting **Visibility Timeout to at least 6x the Lambda function timeout** (for example, 180 seconds for a 30-second Lambda) so a message never reappears while an attempt or retry is still in flight.

---

## 4. Avoiding Duplicate Messages

**SQS Standard Queue** provides **at-least-once delivery**, meaning a message can occasionally be delivered more than once (for example, if Lambda writes to the Data Lake but fails before deleting the message). To prevent duplicate data, build:
* **Idempotent Processing:** Ensure repeated writes produce the exact same result (such as MERGE or Upsert).
* **Deduplication:** Detect already-processed events.
* **Monitoring & DLQ:** Track queue backlog and alert when messages enter the DLQ.

---

## 5. When to Use S3 -> SQS -> Lambda & Architecture Note

For small, steady workloads, direct **S3 -> Lambda** is simple and effective. Use **S3 -> SQS -> Lambda** when handling burst uploads, controlling processing rate, or requiring reliable retries and DLQ isolation.

Note that **Amazon S3 Event Notifications** can send directly to an SQS Standard Queue, but **cannot target an SQS FIFO Queue directly**—route through **Amazon EventBridge** if strict FIFO ordering is required.

---

## 6. References (AWS Official Documentation)

* [Get Started with Amazon S3 Event-Driven Design Patterns](https://aws.amazon.com/blogs/architecture/get-started-with-amazon-s3-event-driven-design-patterns/)
* [What is Amazon SQS?](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
* [Using AWS Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
* [Amazon SQS Visibility Timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)
* [Amazon SQS Dead-Letter Queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
* [Amazon S3 Event Notifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html)
