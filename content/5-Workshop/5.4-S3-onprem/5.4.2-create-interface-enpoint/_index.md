---
title: "Data Security, PII Masking & Compliance"
date: 2026-11-15
weight: 2
chapter: false
pre: " <b> 5.4.2. </b> "
---

### 1. Privacy-by-Design & Personal Data Protection

Because delivery orders contain customer names and phone numbers, Personal Identifiable Information (PII) is kept strictly out of analytical dashboards from the ground up:
* **Encryption at Rest:** A dedicated **AWS KMS Customer Managed Key** encrypts S3 Raw/Curated buckets and DynamoDB tables.
* **Masked BI View:** All BI queries read only from Gold KPI tables (0 PII) or the masked Orders view, where customer names display as `N***` and phone numbers display as `090*****89`.

---

### 2. Amazon Athena v3 & PII Masking Verification

Querying the Apache Iceberg tables and `orders_masked` view in Amazon Athena v3 scans only `2.12 KB` across 3,901 multi-shop orders, preserving `delivery_attempt` 1 & 2 while masking PII (`K***`, `098*****55`):

![Amazon Athena v3 Iceberg and Masked View](/images/5-Workshop/aws-console-athena-iceberg.png)

---

### 3. Automated PII Scanning & Right-to-be-Forgotten

To make sure PII never slips into SQL queries or logs by accident, we added two security utilities you can run locally or in CI:
* **Static PII Scanner:** Automatically scans Gold SQL, BI SQL, test fixtures, and Lambda logs to verify **0 PII leaks**.
* **Order Redaction:** Executes data redaction / Right-to-be-Forgotten across both **DynamoDB** and **Apache Iceberg** in a single workflow.

```bash
# Scan codebase & SQL for accidental PII exposure
python3 scripts/scan_pii.py

# Preview or apply redaction for a specific order
python3 scripts/redact_order.py --order-code <ORDER_CODE>
```

With the Lakehouse pipeline and PII protections verified, let's move to **Section 5.4.3** to stress-test the system under out-of-order events, clock skew, and concurrency using our Chaos Test suite.
