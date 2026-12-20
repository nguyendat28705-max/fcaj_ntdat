---
title: "Real-Time Ingestion & Serving Layer"
date: 2026-11-15
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

Now that the local environment is up and verified, this section walks through the first half of the pipeline (**Ingestion** and **Real-Time Serving**). You will see how the system receives GHN delivery webhooks, backs up raw payloads, keeps per-order events strictly ordered with **SQS FIFO**, and serves the latest order states from **Amazon DynamoDB**.

1. [5.3.1 Webhook Receiver, S3 Raw & SQS FIFO](5.3.1-create-gwe/)
2. [5.3.2 Lambda Processor & Two-Level State Machine](5.3.2-test-gwe/)
