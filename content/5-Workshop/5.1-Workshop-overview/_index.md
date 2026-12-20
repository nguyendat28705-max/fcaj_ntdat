---
title: "Workshop Overview & Architecture"
date: 2026-11-15
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

### 1. System Architecture

Before setting up the environment, let's look at how data moves through the **GHN Logistics Analytics Platform**. The system uses a **Webhook-first, SQS FIFO, and Serverless Apache Iceberg** design on Amazon Athena Engine v3 (and Trino locally), structured into 4 clear stages with **zero silent drops**:

![GHN Logistics Analytics Platform Architecture](/images/5-Workshop/aws-architecture.png)

* **Source Repository:** [GitHub aws-workshop](https://github.com/nguyendinhtanloc-Org/aws-workshop)
* **End-to-End AWS Demo Video:** [Watch Demo Video (Google Drive)](https://drive.google.com/file/d/1dhVB-bGcnkiNKpHfWtj2x_kJcyd5wAnU/view?usp=sharing)

1. **Webhook & Backup:** GHN sends delivery events through API Gateway to the Webhook Handler, which saves the raw payload to S3 Raw, tracks open orders in DynamoDB Watchlist, and queues events in SQS FIFO.
2. **Real-Time Processing:** The Lambda Processor consumes SQS FIFO, updates DynamoDB Orders using the Two-Level State Machine, sends invalid records to SQS DLQ, and writes events to Bronze.
3. **Lakehouse Aggregation:** Staging normalizes records and merges them into Apache Iceberg Silver and Gold KPI tables via Athena v3 / Trino.
4. **BI Analytics:** **Amazon QuickSight** reads strictly from zero-PII Gold tables and masked views to display 7 operational KPIs.

---

### 2. Storage Layers & Source of Truth

Each stage above writes to a dedicated storage layer with a clear retention policy, so raw backups, serving lookups, and analytical queries never interfere with one another:

| Layer | Storage | Role | Retention |
|---|---|---|---|
| **Raw** | S3 Raw Bucket | Immutable backup of webhook payloads, reconciliation, and DLQ quarantine | 30d Hot → Glacier → expire 365d |
| **Bronze** | S3 / MinIO Warehouse + Iceberg Events | Immutable event index with raw URI and SHA-256 checksum | 90 days |
| **Quarantine** | Iceberg Quarantine Table | Isolates invalid types, out-of-range values, or invalid statuses | 30 days (auto-cleaned 02:00 ICT) |
| **Staging** | Iceberg Normalized Orders | Flattened 28-column normalized input for SQL MERGE | 7 days (auto-cleaned 02:00 ICT) |
| **Silver** | Iceberg Order Events & Orders (+ Masked View) | Append-only event history and current order state | Unlimited (compacted daily) |
| **Dimensions** | Iceberg Dimension Tables (Shops, Provinces, Services) | Multi-shop, North–Central–South province, and SLA reference data | Idempotent sync |
| **Gold** | Iceberg KPI Tables (Delivery, Shop Daily, Route) | Daily, shop, and route KPIs & SLA compliance (0 PII) | Unlimited (compacted daily) |
| **Serving** | Amazon DynamoDB Orders Table | Sub-15ms single-order lookup by order code | Unlimited |

---

### 3. AWS CDK Stack Dependency Graph

To deploy all of these components cleanly on AWS, we organized the infrastructure into 5 Python AWS CDK stacks. Because the design is pure serverless, it does not provision a VPC or NAT Gateway by default, keeping the estimated cost around **~$40/month**:

```text
BaseStack (S3 Raw/Curated/AthenaResults, KMS CMK, DynamoDB Orders & Watchlist)
├── IngestionStack   (API Gateway, WebhookReceiver, SQS FIFO + DLQ, Reconciler, MasterData, Secrets)
├── ProcessingStack  (Processor Lambda, Processing DLQ, SQS Event Source Mapping)
├── AnalyticsStack   (Glue Data Catalog, Athena v3 Workgroup)
└── MonitoringStack  (CloudWatch Dashboard, 8 Alarms, SNS Alerts, Monthly Budget)
```

---

### 4. Team Module Ownership (5 Members)

During the project, our 5-member team split the platform into 5 modules that map directly to the sections in this workshop:

| Module | Owner | Scope |
|---|---|---|
| **1. Ingestion, Webhook & Reconciliation** | Member 1 | API Gateway/Local Receiver, S3 Raw, Watchlist, Reconciler with Fencing Lease |
| **2. Real-Time Serving & State Machine** | Member 2 | SQS FIFO Consumer, Lambda Processor, DynamoDB Two-Level State Machine |
| **3. Data Lakehouse & Apache Iceberg** | Member 3 | Bronze → Staging → Silver → Gold SQL MERGE, Step Functions Curation & Maintenance |
| **4. Data Security & Compliance** | Member 4 | KMS CMK, PII masking view, static PII scanning, order redaction |
| **5. QA, Chaos Testing & BI Analytics** | Member 5 | 10k Chaos Simulator, 6 Chaos Tests (TC-01 → TC-06), 3-Layer Reconciliation, 7 QuickSight KPIs |

With the overall architecture in mind, let's move on to **Section 5.2** to set up the local Docker environment and run the first checks at $0 cost.
