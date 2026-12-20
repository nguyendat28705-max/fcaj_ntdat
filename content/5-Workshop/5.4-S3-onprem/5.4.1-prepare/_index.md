---
title: "Bronze → Staging → Silver & Gold (Apache Iceberg)"
date: 2026-11-15
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
---

### 1. Serverless Lakehouse Pipeline

To keep costs low without running heavy AWS Glue Spark clusters, our platform runs SQL-based **Apache Iceberg** transformations directly on **Amazon Athena Engine v3** (and **Trino** locally). Data progresses through three clean stages:

1. **Bronze → Staging:**
   * Reads Bronze JSON payloads and projects valid 28-column records into the Normalized Orders staging table.
   * Isolates invalid types, out-of-range values, or invalid statuses into the Quarantine table with violation codes and raw object references.
2. **Staging → Silver:**
   * Appends deduplicated event history into the Order Events table.
   * Merges current order state into the Silver Orders table using the exact same **Two-Level State Machine** rules as DynamoDB.
3. **Silver + Dimensions → Gold:**
   * Joins with Shop, Province, and Service dimension tables to build 3 zero-PII Gold KPI tables (Delivery KPIs, Shop Daily KPIs, and Route KPIs).

---

### 2. AWS Step Functions Orchestration on AWS Console

On AWS, `LakehouseCurationStateMachine` automates all 6 curation steps from Staging to Silver and Gold on Athena v3, finishing with `Succeeded`:

![AWS Step Functions LakehouseCurationStateMachine](/images/5-Workshop/aws-console-stepfunctions.png)

---

### 3. Running the Lakehouse Locally

Run the three commands below to project your local Bronze files into Staging, merge them into Silver & Gold on Trino, and verify consistency across all layers:

```bash
# Project Bronze JSON from MinIO into Iceberg Staging
python3 scripts/project_bronze_to_staging.py

# Run MERGE INTO Silver & aggregate Gold KPIs on Trino
python3 scripts/run_lakehouse_local.py --date $(date -u +%F) --gold

# Validate data consistency across Staging -> Silver -> Gold
python3 scripts/validate_lakehouse.py
```

Before exposing these analytical tables to BI users, let's check **Section 5.4.2** to see how customer PII is masked and protected across the platform.
