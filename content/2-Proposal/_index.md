---
title: "Proposal"
date: 2026-10-15
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

## Project: Logistics Data Platform for GHN (GHN Logistics Analytics Platform)

* **Project Team:** HelloWorld Group
* **Member 1 (Tech Lead):** Nguyen Tien Dat (Architecture, Local Harness, Webhook Ingestion & AWS CDK Deployment)
* **System Role:** Enterprise Merchant Data Platform integrating directly with Giao Hang Nhanh (GHN) carrier logistics services
* **Source & Demo:** [GitHub aws-workshop](https://github.com/nguyendinhtanloc-Org/aws-workshop) | [End-to-End AWS Demo Video](https://drive.google.com/file/d/1dhVB-bGcnkiNKpHfWtj2x_kJcyd5wAnU/view?usp=sharing)
* **Status:** Architecture finalized, automated test suite passing, deployed and verified on AWS Cloud

---

## 1. Executive Summary

Our team designed the GHN Logistics Analytics Platform to ingest end-to-end delivery lifecycle events from Giao Hang Nhanh (GHN) and split them into two separate data paths for operational and analytical workloads:

| Criteria | Operational Serving Path | Analytical Lakehouse Path |
|---|---|---|
| **Primary Ingestion Source** | Webhooks (real-time event streaming from GHN) | Webhooks + Daily reconciliation batch at 03:00 |
| **Storage Technology** | Amazon DynamoDB (sub-15ms single-order lookups) | Apache Iceberg on Amazon S3 (Silver & Gold Tables) |
| **Compute Engine** | AWS Lambda (Event-driven Processor) | Amazon Athena v3 Serverless (`MERGE INTO` ACID) |
| **Data Freshness** | Less than 5 seconds (Near real-time) | Up to 60 minutes (Micro-batch) |
| **Target Consumers** | Customer Support (CS), Warehouse Operations | Executive Management, BI & Data Analytics Teams |

To balance latency, reliability, and cost, we made three main architectural decisions:

1. **Webhook-First with Daily Reconciliation Polling:** Webhook reception serves as the primary real-time pipeline. Polling all active open orders every 5 minutes would generate 17 to 26 million API calls daily (~200 to 300 requests/sec), which would quickly hit HTTP 429 rate limits from GHN. Polling runs only once daily at 03:00 to catch up any dropped webhook packets.
2. **Serverless Apache Iceberg on S3 via Athena v3:** Each delivery order undergoes 5 to 7 status transitions throughout its lifecycle, requiring row-level upserts. Running Athena v3 serverless `MERGE INTO` handles this for under $2/month, avoiding the ongoing cost of persistent Glue Spark clusters ($30 - $60/month).
3. **Out-of-Order State Machine:** Once an order reaches a terminal status (`delivered`, `returned`, `cancelled`), it is locked against older out-of-order updates so stale events cannot overwrite newer state.

Estimated infrastructure cost is **~$40/month**, which fits within the $200 AWS Credit allocated for our 3-month internship.

---

## 2. Problem Statement and Business Context

In e-commerce fulfillment, GHN is one of the primary shipping carriers for merchants. Waybill and delivery records serve as both contract proof and tax accounting documents, and they contain customer Personally Identifiable Information (PII) that must be protected.

From the business requirements and GHN API constraints, three technical characteristics shape our design:

* **Production Scale:** The platform ingests an average of 30,000 new orders daily, maintaining 60,000 to 90,000 active open orders across the fulfillment network at any given moment.
* **Frequently Changing State (Mutable Data):** Each order transitions through 5 to 7 operational states (`ready_to_pick` -> `picking` -> `storing` -> `delivering` -> `delivered`). Because records change repeatedly, the dataset is mutable rather than strictly append-only.
* **Restricted Upstream Query Interfaces:** GHN does not provide a list-orders endpoint; tracking details require an exact `order_code`. As a result, active order codes must be maintained as internal pipeline state rather than static configuration.

---

## 3. Project Goals and Scope

Based on these constraints, we defined the technical goals and scope boundaries for the project.

### Technical Goals
* Capture 100% of order lifecycle events without data loss, even during temporary network issues between GHN and AWS.
* Deliver sub-15ms single-order point lookups for customer support and operational tracking portals.
* Provide operational KPI reports refreshed within 60 minutes of upstream occurrence.
* Protect customer privacy: BI users should never see raw customer Personally Identifiable Information (PII).

### Out of Scope
* Physical inventory warehousing, product catalog management, and direct cash-on-delivery (COD) reconciliation.
* Replacing core enterprise Order Management Systems (OMS).

---

## 4. Proposed Solution Architecture

To meet these goals, we separated the architecture into a real-time serving path and a Lakehouse analytics path:

![Overall Architecture Diagram of GHN Logistics Analytics Platform](/images/2-Proposal/aws-architecture.png)

The data flows through three clear stages:
1. **Ingestion:** GHN sends real-time webhooks through API Gateway to the Webhook Receiver, which backs up raw JSON to Amazon S3 Raw, registers open orders in Watchlist, and pushes events into SQS FIFO (with a daily 03:00 reconciliation check for any missed webhooks).
2. **Real-Time Serving:** The Processor Lambda reads from SQS FIFO, validates order transitions using the Two-Level State Machine, updates DynamoDB Orders for sub-15ms lookups, and sends any invalid records to SQS DLQ.
3. **Lakehouse & BI Analytics:** Events are archived to S3 Bronze and transformed via Amazon Athena v3 into Apache Iceberg Silver and Gold tables, powering zero-PII KPI dashboards in Amazon QuickSight.

### 4.1. Data Layering and Single Source of Truth

| Layer | Physical Location | Single Source of Truth For | Retention (TTL) |
|---|---|---|---|
| **Raw Layer** | S3 `s3://ghn-lakehouse-raw/` | Unmodified copy of raw JSON payloads | 30 days (Lifecycle rule) |
| **Bronze Layer** | S3 `s3://ghn-lakehouse-bronze/` | Cleaned intermediate Parquet files | 90 days |
| **Silver Orders** | Apache Iceberg `silver.orders` | Latest validated operational status per order | Indefinite |
| **Silver Events** | Apache Iceberg `silver.order_events` | Append-only historical audit log | Indefinite |
| **Gold Layer** | Apache Iceberg `gold.delivery_kpis` | Aggregated daily and route-level KPI metrics | Indefinite |
| **Serving Layer** | Amazon DynamoDB `Orders` table | Sub-15ms operational lookups & deduplication | Indefinite (or order lifespan) |
| **Dead-Letter Queue** | Amazon SQS DLQ | Failed message captures for analysis and replay | 14 days |

### 4.2. Why the Raw S3 Layer Matters
The Webhook Receiver writes raw payloads to Amazon S3 Raw **before** sending messages to SQS FIFO. If downstream consumers hit throttling, schema validation errors, or Lambda failures, the original payloads remain intact on S3 so we can replay them without losing events.

---

## 5. Detailed Component Engineering

Inside the processing layer, the two main engineering challenges are handling out-of-order events and keeping every stage idempotent during retries.

### 5.1. Hierarchical State Machine & Out-of-Order Mitigation

All GHN order statuses are organized into 4 hierarchical phases:

* **Phase 1 - Pick Stage:** `ready_to_pick` -> `picking` -> `picked`
* **Phase 2 - Warehouse Transit Stage:** `storing` -> `sorting` -> `transporting`
* **Phase 3 - Delivery & Retry Loop:** `delivering` -> `delivery_fail` -> (reschedule) -> `delivering`
* **Phase 4 - Terminal States:** `delivered`, `returned`, `cancelled`, `lost`, `damage`, `scrap`, `exception`

Conflict resolution precedence evaluation:

```
is_terminal > delivery_attempt > phase_rank > updated_at
```

1. **Terminal State Immutability:** Once an order reaches a terminal state (such as `delivered`), `is_terminal` is set to `true`. Any late events from earlier phases are rejected.
2. **Delivery Attempt Accounting:** `delivery_attempt = 1 + count(delivery_fail events prior to timestamp)`. A second delivery attempt (`attempt = 2`) legitimately supersedes records from the initial attempt (`attempt = 1`).
3. **Phase Rank Ordering:** Within the same delivery attempt, `delivering` (rank 40) cannot overwrite `delivery_fail` (rank 50), regardless of client clock skew.

We enforce this same state machine logic across both **Amazon DynamoDB** (via `ConditionExpression` in Python/boto3) and **Apache Iceberg** (via `ROW_NUMBER()` window functions and SQL `MERGE INTO`).

### 5.2. Multi-Stage Idempotency Guarantees

* **Webhook to SQS FIFO:** Generated deduplication tokens `MessageDeduplicationId = sha256(order_code || status || updated_at || weight || cod)` deduplicate identical messages automatically within a 5-minute sliding window.
* **Processor to DynamoDB:** Partition key `pk = ORDER#{order_code}` coupled with conditional expressions prevents duplicate record creation upon identical retried events.
* **Bronze to Silver Iceberg:** Unique event tokens `event_id = sha256(order_code || status || updated_at)` inserted with `WHEN NOT MATCHED` prevent duplicate rows when batch jobs are re-run.

---

## 6. Business KPI Definitions

From the cleaned Silver tables, the platform computes 4 main logistics KPIs in the Gold layer:

1. **First-Attempt Delivery Rate (FADR):**  
   Measures courier delivery success on the very first dispatch attempt:  
   `FADR = (Count of delivered orders with attempt = 1) / (Total orders completing attempt 1)`
2. **Return Rate:**  
   Measures return frequency across order cohorts (7 to 10-day maturation window):  
   `Return Rate = (Count of returned orders) / (Total completed cohort orders)`
3. **On-Time Delivery Rate (OTDR):**  
   Evaluates SLA compliance against promised delivery dates:  
   `OTDR = (Count of delivered orders with delivered_at <= sla_committed_at) / (Total delivered orders)`
4. **Pick-to-Delivery Lead Time:**  
   Average fulfillment transit duration from merchant warehouse pickup to customer receipt:  
   `Lead Time = AVG(delivered_at - picked_at)`

---

## 7. Security, Privacy, and Regulatory Compliance

Because waybill payloads include recipient contact details, we apply three safeguards for customer PII:

* **Encryption at Rest:** All data stored across S3, DynamoDB, and SQS is protected with AWS KMS Customer Managed Keys (CMK) with automatic annual key rotation.
* **Dynamic Data Masking for BI:** Secure database views (`ghn_analytics.orders_masked`) redact customer personal information for analytical querying:
  * Customer Phone (`to_phone`): masked to show only prefix and suffix (`090*****89`).
  * Customer Name (`to_name`): truncated to initial character (`N***`).
* **Right to be Forgotten Execution:** Valid subject deletion requests trigger automated updates setting PII fields to `'REDACTED'` across both DynamoDB serving tables and `silver.orders` Iceberg datasets. S3 Raw files automatically expire after 30 days via lifecycle rules.

---

## 8. Quality Assurance & Chaos Testing Matrix

To verify state transitions and privacy rules before cloud deployment, the project includes an offline automated test suite of **69 test cases** (`python run_tests.py`), covering 100% of core business logic branches.

We also validate fault tolerance using 6 Chaos Test scenarios on LocalStack and Docker Trino Iceberg:
* **TC-01:** Per-order event ordering preservation through SQS FIFO message grouping.
* **TC-02:** Multi-attempt delivery retry sequencing (`delivering(1)` -> `delivery_fail` -> `delivering(2)` -> `delivered`).
* **TC-03:** Out-of-order stale event rejection (`delivered` at 11:00 is not overwritten when a late `delivering(1)` arrives at 11:05).
* **TC-04:** Idempotent event logging on identical replay batches without duplicate row growth.
* **TC-05:** Automated historical `log` array unnesting into discrete audit event rows.
* **TC-06:** SQL syntax parity and ACID transaction execution across Trino and AWS Athena v3.

---

## 9. Budget and FinOps Estimation

Monthly AWS infrastructure cost projection for a workload scale of 30,000 orders/day:

| AWS Service | Configuration & Projected Workload | Estimated Cost / Month |
|---|---|---|
| **Amazon API Gateway + AWS Lambda** | Receiver (~100,000 requests/month) + Processor + Reconciliation | ~$1.20 |
| **Amazon SQS FIFO** | Buffered queue enforcing strict per-order sequence | ~$0.40 |
| **Amazon S3** | 10 GB Raw (lifecycle-managed) + 20 GB Silver/Gold Iceberg | ~$1.20 |
| **Amazon DynamoDB** | On-demand pricing (~1M writes + 2M reads/month) | ~$2.50 |
| **Amazon Athena v3 Serverless** | `MERGE INTO` executed 24x daily x ~50 MB scanned + BI queries | ~$1.50 |
| **Amazon QuickSight** | 1 Author License + analytical Reader sessions | ~$29.00 |
| **AWS KMS, CloudWatch, Secrets Manager** | KMS key management, 14-day log retention, Budget alerts | ~$4.50 |
| **Total** | **Complete End-to-End Lakehouse Platform with BI Dashboards** | **~$40.30 / month** |

This monthly cost fits comfortably within the **$200 AWS Credit** provided for the 3-month internship.

---

## 10. Risk Assessment and Mitigation Strategies

Beyond cost, we also identified key operational risks and planned mitigations for each:

| Technical Risk | Severity | Potential Impact | Mitigation Strategy |
|---|---|---|---|
| Carrier-to-cloud webhook connection failure | Medium | Event delivery stalls; order tracking temporarily halts | Daily 03:00 reconciliation job automatically scans open orders and catches up missing events; `log` array restores complete audit history |
| Iceberg concurrent commit conflicts (OCC) | Low | Merge job fails due to concurrent data optimization | AWS Step Functions coordinates sequential execution; `OPTIMIZE` and `VACUUM` tasks scheduled at 02:00, separate from hourly merges |
| Upstream carrier introduces unmapped status codes | Medium | Pipeline encounters unrecognized state codes | `unknown_state` policy safely flags unmapped statuses and routes to exception monitoring table without breaking pipeline flow |
| Runaway scan costs from ad-hoc queries | Low | Unexpected billing spikes exceeding credit grant | AWS Budget Alerts trigger notifications at 80% threshold; Athena query controls enforce `bytes_scanned_cutoff_per_query = 10 GB` |

---

## 11. Implementation Roadmap (4 Weeks)

* **Week 1 - Local Emulation Harness & Operational Fast-Path:**  
  Deploy Docker Compose harness (Trino, Iceberg REST, MinIO, LocalStack). Implement hierarchical state machine in `OrderWriter`. Configure API Gateway Webhook Receiver attached to SQS FIFO.
* **Week 2 - Iceberg Lakehouse & Athena Serverless Integration:**  
  Declare `orders` and `order_events` Iceberg table definitions in AWS Glue Data Catalog via AWS CDK. Test idempotent `MERGE INTO` operations.
* **Week 3 - Data Governance & Chaos Verification:**  
  Provision AWS KMS CMK encryption, establish dynamic PII masking views, and validate Right to be Forgotten redaction workflows. Complete all 6 Chaos Test scenarios (TC-01 through TC-06).
* **Week 4 - Staging Cloud Deployment & BI Visualizations:**  
  Synthesize and deploy AWS CDK stacks to the AWS Staging environment. Connect Amazon QuickSight and build operational dashboards tracking 7 logistics KPIs. Finalize technical documentation and operational runbooks.

---

## 12. AWS Well-Architected Framework Alignment

Finally, we reviewed our architecture against the five pillars of the **AWS Well-Architected Framework**:

* **Operational Excellence:** 100% Infrastructure as Code using AWS CDK (Python) across 5 independent stacks, CI/CD lint/typecheck/test gates, CloudWatch Alarms, SNS notifications, and an operational runbook.
* **Security:** Zero hardcoded credentials (AWS Secrets Manager), at-rest encryption with **KMS CMK** key rotation, IAM Least Privilege, SQL PII Masking Views, and Right-to-be-Forgotten redaction.
* **Reliability:** SQS FIFO preserves per-order sequencing, SQS DLQs isolate malformed records for replay, the 03:00 AM reconciliation job recovers dropped webhooks, and the Two-Level State Machine prevents out-of-order overwrites.
* **Performance Efficiency:** Dual-path design separates OLTP point lookups (DynamoDB < 15ms) from OLAP analytics (Athena v3 + Apache Iceberg partition pruning scanning < 50 MB per query).
* **Cost Optimization:** Replaces persistent Spark/Glue clusters with Athena v3 Serverless `MERGE INTO` (>90% compute savings), uses ARM64 Lambda functions, S3 Lifecycle rules (Standard to Glacier after 30 days), and avoids NAT Gateways.
