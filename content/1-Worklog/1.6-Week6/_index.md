---
title: "Week 6 Worklog"
date: 2026-11-11
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

> **Week 6:** Nov 05, 2026 – Nov 11, 2026 | **Focus:** Glue Data Catalog, Amazon Athena v3, Apache Iceberg (`MERGE INTO`) & Local Trino Stack
> **Main Tech / Labs:** AWS Glue Data Catalog, Glue Crawler, Amazon Athena v3, Apache Iceberg (`MERGE INTO`, `OPTIMIZE`, `VACUUM`), Docker Compose (Trino + Iceberg REST + MinIO)

This week moved into the S3 Lakehouse analytics layer, with two back-to-back AWS office days (Tue Nov 10 and Wed Nov 11). The main goal was getting comfortable with **Athena v3 + Apache Iceberg** and spinning up a local Trino stack that closely mirrors Athena v3 so the team can test SQL offline.

### Daily Log

#### Thu, Nov 05 — AWS Glue Data Catalog & Amazon Athena v3
- Practiced creating databases/tables in **AWS Glue Data Catalog** and running a **Glue Crawler** over S3 Parquet files to see schema and partition discovery in action.
- Queried S3 data via **Amazon Athena v3** (Trino engine), reviewing the $5/TB scan pricing and guardrails: Parquet format, avoiding `SELECT *`, partition predicates, and setting `bytes_scanned_cutoff_per_query` on the Athena Workgroup.

#### Fri, Nov 06 — Apache Iceberg Internals on S3
- Read through the **Apache Iceberg** metadata tree (`metadata.json` -> manifest list -> manifest files -> Parquet files) to see how ACID `MERGE INTO`, `UPDATE`, and `DELETE` work on immutable S3 objects — exactly what mutable shipping orders need.
- Reviewed **Hidden Partitioning** (`day(created_at)`) and routine maintenance commands: `OPTIMIZE` (small-file compaction) and `VACUUM` / `expire_snapshots`.

#### Sat - Sun, Nov 07 - Nov 08
- Weekend break, plus checking Docker images for `tabulario/iceberg-rest` and `trinodb/trino`.

#### Mon, Nov 09 — Spinning Up Local Lakehouse (Trino + Iceberg REST + MinIO)
- Built a Docker Compose setup combining **MinIO** (`:9000`), **Iceberg REST Catalog** (`:8181`), and **Trino** (`:8080`).
- Created test `iceberg.silver.orders` and `iceberg.silver.order_events` tables via Trino CLI and verified Parquet files and metadata JSON appeared properly inside MinIO.
> *Snag:* Trino initially failed to reach MinIO because I put `http://localhost:9000` in the catalog config instead of the internal Docker service URL `http://minio:9000`.

#### Tue, Nov 10 `[AWS Office]` — Writing Iceberg `MERGE INTO` & Deduplicating Staging Batches
- At the Bitexco office, tested `MERGE INTO` queries on both local Trino and AWS Athena v3 to check SQL portability.
- Implemented a windowed deduplication step with `ROW_NUMBER() OVER (PARTITION BY order_code ORDER BY ...)` so only one winning state row per order enters the `MERGE`.
> *Snag:* First `MERGE INTO` threw `MERGE target table rows matched multiple source rows` when staging had two events for the same `order_code`. Wrapping the source in a CTE filtering `WHERE rn = 1` resolved it.

#### Wed, Nov 11 `[AWS Office]` — Testing `OPTIMIZE`/`VACUUM` & Aligning Lakehouse Stack
- Back at the office with teammates, tested `OPTIMIZE` and `VACUUM` and noted minor DDL property differences between local Trino and Athena v3 (so we can keep separate local vs. AWS DDL scripts cleanly).
- Agreed on using **Athena v3 Serverless** instead of continuously running Glue Spark jobs to keep analytical compute under $2/month.

### End-of-Week Wrap-Up
- [x] Practiced Glue Data Catalog, Athena v3 Workgroup scan limits, and Parquet querying.
- [x] Spun up a working local Lakehouse stack (MinIO + Iceberg REST + Trino) via Docker Compose.
- [x] Verified deduplicated Iceberg `MERGE INTO` queries across both Trino and Athena v3.

**Next week:** Cover broader AWS Data Engineering services — **Kinesis (Streaming), Spark / AWS Glue ETL / EMR, Amazon Redshift (Star Schema), and orchestration with Step Functions / Airflow**.

**References:**
- [Amazon Athena Iceberg Tables Guide](https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg.html)
- [AWS Glue Data Catalog Documentation](https://docs.aws.amazon.com/glue/latest/dg/catalog-and-crawler.html)
- [Apache Iceberg Spec & Maintenance](https://iceberg.apache.org/docs/latest/)
