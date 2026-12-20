---
title: "Workshop"
date: 2026-11-15
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## GHN Logistics Analytics Platform (Serverless Lakehouse on AWS)

#### Overview

In this workshop, our team walks through how to build and run the **GHN Logistics Analytics Platform** — a real-time order ingestion, serving, and analytical Lakehouse on AWS. The system uses a **Webhook-first + SQS FIFO + DynamoDB + Serverless Apache Iceberg (Athena Engine v3 / Trino)** architecture so that order events are processed reliably at low cost.

To keep the pipeline easy to maintain and debug, each storage layer has one clear responsibility:
* **S3 Raw:** Immutable backup of incoming webhook payloads, master data, reconciliation snapshots, and DLQ quarantine records.
* **Amazon DynamoDB:** Sub-15ms single-order lookup, open-order reconciliation watchlist, and distributed fencing leases.
* **Amazon SQS FIFO + DLQ:** Per-order event ordering, 5-minute deduplication, and zero silent drops via Dead-Letter Queues.
* **Apache Iceberg Medallion (Bronze → Staging → Silver → Gold):** Standardized analytical tables enforcing a **Two-Level State Machine**, PII masking views, and 7 BI KPIs for **Amazon QuickSight**.

#### Contents

The guide follows the exact order we used to build and verify the platform — starting from the architecture and a $0 local Docker setup, moving through ingestion, Lakehouse processing, security, chaos testing, and BI, and finishing with AWS CDK deployment and cleanup:

1. [Workshop Overview & Architecture](5.1-Workshop-overview/)
2. [Prerequisites & Local Environment Setup](5.2-Prerequiste/)
3. [Real-Time Ingestion & Serving Layer](5.3-S3-vpc/)
   * [5.3.1 Webhook Receiver, S3 Raw & SQS FIFO](5.3-S3-vpc/5.3.1-create-gwe/)
   * [5.3.2 Lambda Processor & Two-Level State Machine](5.3-S3-vpc/5.3.2-test-gwe/)
4. [Iceberg Lakehouse, Security, Chaos Testing & BI](5.4-S3-onprem/)
   * [5.4.1 Bronze → Staging → Silver & Gold (Apache Iceberg)](5.4-S3-onprem/5.4.1-prepare/)
   * [5.4.2 Data Security, PII Masking & Compliance](5.4-S3-onprem/5.4.2-create-interface-enpoint/)
   * [5.4.3 Chaos Testing (TC-01 → TC-06) & 3-Layer Reconciliation](5.4-S3-onprem/5.4.3-test-endpoint/)
   * [5.4.4 BI Analytics & 7 Core KPIs (Amazon QuickSight)](5.4-S3-onprem/5.4.4-dns-simulation/)
5. [AWS CDK Deployment & Operations Runbook](5.5-Policy/)
6. [Verification & Resource Cleanup](5.6-Cleanup/)
