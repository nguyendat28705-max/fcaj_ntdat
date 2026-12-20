---
title: "Week 10 Worklog"
date: 2026-12-09
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

> **Week 10:** Dec 03, 2026 – Dec 09, 2026 | **Focus:** Cross-Module Integration, Unifying Local/AWS Env Config, AWS Lake Formation & PII Protection (Law 91/2025/QH15)
> **Main Tech / Labs:** `serve_webhook_local.py` + `ngrok`, `src/shared/lakehouse.py`, Apache Iceberg (Trino), AWS Lake Formation, Athena Masked Views (`orders_masked`), `scan_pii.py`, `redact_order.py`

This week was all about integrating Module 1 (Ingestion) with Module 2 (Serving), Module 3 (Iceberg Lakehouse), and Module 4 (PII Security), syncing daily online and on GitHub to keep contracts and environments aligned across all five teammates.

### Daily Log

#### Thu, Dec 03 — Live GHN Staging Webhook Tunnel (`ngrok`) & Module 1 -> 2 Handoff
- Tested live webhook callbacks from **GHN Staging Portal** into `scripts/serve_webhook_local.py` over a static `ngrok` domain (documented in `docs/local-webhook-guide.md`) and verified replay with `scripts/verify_webhook_replay.py`.
- Reset the local stack with `scripts/init_local_env.py` and `scripts/init_lakehouse_local.py`, then verified messages published by Module 1 made it all the way through Member 2's Processor Lambda into DynamoDB and S3/MinIO Bronze via `scripts/smoke_local_pipeline.py --status delivered --minio`.

#### Fri, Dec 04 — Unifying Local & AWS Env Config (`src/shared/lakehouse.py`) & Trino E2E
- Refactored `src/shared/lakehouse.py` along with `init_lakehouse_local.py`, `project_bronze_to_staging.py`, `run_lakehouse_local.py`, and `sync_dimensions.py` so both `APP_ENV=local` (Trino/MinIO) and `APP_ENV=aws` (Athena/S3) share one unified environment configuration.
- Ran the full Bronze -> Staging -> Silver -> Gold flow with Member 2 and Member 3 on Trino (`project_bronze_to_staging.py` -> `run_lakehouse_local.py --date $(date -u +%F) --gold`) and cross-checked end-to-end consistency from S3 Raw to Iceberg Gold.
> *Snag:* First Gold query returned `NULL` for shop/province names because `scripts/sync_dimensions.py --target local` had not been run beforehand to load `dim_shops`, `dim_provinces`, and `dim_services`.

#### Sat - Sun, Dec 05 - Dec 06
- Weekend break, plus reading up on Decree 13/2023/ND-CP and Law 91/2025/QH15 to align S3 Raw retention and PII boundaries with Member 4.

#### Mon, Dec 07 — Centralized Data Governance with AWS Lake Formation
- Studied **AWS Lake Formation** over S3 and Glue Data Catalog:
  - SQL-like `GRANT SELECT` permissions at Database, Table, Column-level (hiding `to_phone`, `to_name`, `to_address`), and Data Cell Filters for row-level scoping.
  - Compared it with raw S3 prefix IAM policies, which get messy quickly when multiple analytics teams share one Data Lake.

#### Tue, Dec 08 — Verifying PII Masking (`orders_masked`) & Static PII Scan (`scan_pii.py`)
- Checked `ghn_analytics.orders_masked` (`sql/05_create_masked_views.sql`) with Member 4: phone numbers masked as `090*****89`, names trimmed to `N***`.
- Ran `scripts/scan_pii.py` across Gold SQL, BI queries (`quicksight/kpi_queries.sql`), fixtures, and Ingestor/Processor Lambda logs.
> *Snag:* Audited `webhook_handler.py` logging to make sure we only log safe metadata (`order_code`, `status`, `event_type`) and never dump raw webhook payloads containing `ToPhone` or `ToName`.

#### Wed, Dec 09 — Integrating Security Hardening, Quarantine Gate & Redaction (`redact_order.py`)
- Merged and integrated updates from Member 2, 3, and 4 (quarantine DQ gate, security hardening, and `sql/08_add_redaction_columns.sql`) into the team branch.
- Verified `scripts/redact_order.py --apply` overwrites PII with `'REDACTED'` consistently across DynamoDB `orders` and Iceberg `silver.orders`, and ran `scripts/validate_lakehouse.py` end-to-end.
> *Snag:* Local Trino tables hit a schema mismatch right after `08_add_redaction_columns.sql` landed; re-running `scripts/init_lakehouse_local.py` updated the local Iceberg schema.

### End-of-Week Wrap-Up
- [x] Verified live GHN Staging webhook integration via `ngrok` and unified `APP_ENV=local` / `APP_ENV=aws` lakehouse configuration in `src/shared/lakehouse.py`.
- [x] Studied AWS Lake Formation Table/Column/Row-level access controls.
- [x] Passed `scan_pii.py`, integrated security hardening & quarantine branches, and tested `redact_order.py` + `validate_lakehouse.py`.

**Next week:** Harden **AWS KMS / Secrets Manager** and CDK stacks (`IngestionStack` / `MonitoringStack`), run the full **Chaos Test suite (`TC-01` → `TC-06`)**, verify QuickSight KPIs, and attend the AWS community event on Sat `Dec 12`.

**References:**
- [AWS Lake Formation Developer Guide](https://docs.aws.amazon.com/lake-formation/latest/dg/what-is-lake-formation.html)
- Project docs: `docs/local-webhook-guide.md`, `docs/modules/03-lakehouse-iceberg.md`, `docs/modules/04-security-compliance.md`
