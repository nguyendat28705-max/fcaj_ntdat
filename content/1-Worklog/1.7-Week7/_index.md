---
title: "Week 7 Worklog"
date: 2026-11-18
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

> **Week 7:** Nov 12, 2026 – Nov 18, 2026 | **Focus:** Kinesis (Streaming), Spark / Glue ETL / EMR, Redshift Star Schema & Step Functions / Airflow
> **Main Tech / Labs:** Amazon Kinesis Data Streams & Firehose, Apache Spark (PySpark), AWS Glue ETL, Amazon EMR, Amazon Redshift, Star Schema, AWS Step Functions, Amazon MWAA (Airflow)

No office sessions this week, so I stayed home to wrap up the remaining core AWS Data Engineering topics (streaming, distributed batch, data warehousing, and orchestration) and put together cost comparisons ahead of our project proposal.

### Daily Log

#### Thu, Nov 12 — Amazon Kinesis Data Streams & Data Firehose
- Clarified the two AWS streaming services:
  - **Kinesis Data Streams (KDS):** shard-based (1 MB/s write, 2 MB/s read per shard), 24h-365d retention, supports multiple independent consumers reading by `PartitionKey`.
  - **Kinesis Data Firehose:** managed delivery stream that buffers by size/time and writes compressed Parquet directly to S3 or Redshift without shard management.
- Compared KDS against SQS FIFO: at ~30,000 orders/day needing strict per-`order_code` ordering, SQS FIFO is cheaper and simpler, while KDS makes more sense if volume scales into millions of events/minute or requires fan-out consumers.

#### Fri, Nov 13 — Apache Spark, AWS Glue ETL & Amazon EMR
- Reviewed Spark execution basics (Driver, Executors, lazy Transformations vs. Actions, narrow vs. shuffle-heavy wide transformations) and tested a small PySpark JSON-to-Parquet script inside a Linux Docker container.
- Studied **AWS Glue ETL** (serverless Spark billed by DPU-hour, **Glue Job Bookmarks** to avoid reprocessing S3 objects) and **Amazon EMR** (cluster-level tuning and Spot Task Nodes for multi-hundred-GB jobs).
> *Snag:* Running PySpark directly on Windows threw `HADOOP_HOME and hadoop.home.dir are unset` (`winutils.exe` missing), so I switched to Docker Linux. Also caught schema inference guessing numeric order codes as `Long` (dropping leading zeros) and fixed it with explicit `StructType`.

#### Sat - Sun, Nov 14 - Nov 15
- Rested over the weekend and read up on Star Schema modeling for logistics KPIs.

#### Mon, Nov 16 — Amazon Redshift & Star Schema Design
- Reviewed **Amazon Redshift** MPP architecture (Leader vs. Compute Nodes), **Distribution Keys** (`KEY`, `ALL`, `EVEN`) to minimize cross-node join shuffles, and date **Sort Keys** for Zone Map pruning.
- Sketched our GHN **Star Schema** (`dim_shops`, `dim_provinces`, `dim_services` joined with order facts/KPIs). Even though our workshop runs on Iceberg + Athena instead of Redshift Serverless to save credits, the exact same Star Schema carries straight into our Gold layer.

#### Tue, Nov 17 — Pipeline Orchestration: AWS Step Functions vs. Apache Airflow (MWAA)
- Compared **Apache Airflow (Amazon MWAA)** (Python DAGs, great backfill support, but ~$300+/month idle cost) against **AWS Step Functions** (pay per state transition, native Athena `startQueryExecution.sync` without custom polling code).
- Noted the Apache Iceberg **OCC Conflict** issue: overlapping hourly `MERGE INTO` and `OPTIMIZE`/`VACUUM` jobs on the same table causes commit conflicts. Sequencing curation in Step Functions (`CurationStateMachine`) and moving maintenance to 02:00 AM avoids collisions.

#### Wed, Nov 18 — Cost Comparison & Pre-Reading AWS CDK
- Put together a cost comparison table contrasting Kinesis + Glue Spark + Redshift (~$100+/month) against our serverless stack SQS FIFO + Lambda + DynamoDB + Athena Iceberg (~$40/month) for Friday's proposal review.
- Installed Node.js LTS and pre-read **AWS CDK (Python)** docs to prepare for Infrastructure as Code next week.

### End-of-Week Wrap-Up
- [x] Understood trade-offs across Kinesis, SQS FIFO, Glue ETL, EMR, and Athena Iceberg.
- [x] Drafted the Star Schema (`dim_shops`, `dim_provinces`, `dim_services`) and sequential Step Functions flow to avoid Iceberg OCC conflicts.
- [x] Prepared the architecture cost comparison for our upcoming proposal review.

**Next week:** Learn **AWS CDK (Python)**, split infrastructure into 5 stacks (`BaseStack`, `IngestionStack`, `ProcessingStack`, `AnalyticsStack`, `MonitoringStack`), and finalize the GHN proposal and data contracts with the team at the office.

**References:**
- [Amazon Kinesis Data Streams Developer Guide](https://docs.aws.amazon.com/streams/latest/dev/introduction.html)
- [AWS Glue ETL & Job Bookmarks](https://docs.aws.amazon.com/glue/latest/dg/monitor-continuations.html)
- [Amazon Redshift Distribution & Sort Keys](https://docs.aws.amazon.com/redshift/latest/dg/t_Distributing_data.html)
- [AWS Step Functions with Amazon Athena](https://docs.aws.amazon.com/step-functions/latest/dg/connect-athena.html)
