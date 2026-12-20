---
title: "BI Analytics & 7 Core KPIs (Amazon QuickSight)"
date: 2026-11-15
weight: 4
chapter: false
pre: " <b> 5.4.4. </b> "
---

### 1. Seven Zero-PII Business KPIs

In the final layer of the pipeline, **Amazon QuickSight** connects to **Amazon Athena Engine v3** (or local Trino) and queries strictly from the Gold tables (Delivery KPIs, Shop Daily KPIs, Route KPIs) and the masked Orders view:

| KPI | Metric | Source Table |
|---|---|---|
| **KPI-1** | Daily Order Volume & First-Attempt Delivery Rate (**FADR %**) | Delivery KPIs (Gold) |
| **KPI-2** | Mature Cohort Return Rate (%) & Failed Orders | Delivery KPIs (Gold) |
| **KPI-3** | Average Pick-to-Delivery Lead Time (Hours) | Delivery KPIs (Gold) |
| **KPI-4** | Shipping Fee & COD Revenue by Destination Province | Masked Orders View (Silver) |
| **KPI-5** | Merchant Shop Leaderboard (Volume, FADR, Return, SLA Compliance %, COD) | Shop Daily KPIs (Gold) |
| **KPI-6** | Route Performance Heatmap (Origin → Destination Province & Region) | Route KPIs (Gold) |
| **KPI-7** | SLA Compliance & Lead Time by Shipping Service Type (Intra vs Inter-Region) | Route KPIs (Gold) |

---

### 2. Amazon QuickSight Dashboard: GHN Logistics Operations & SLA Analytics

Here is the live **Amazon QuickSight** dashboard summarizing **3,901 orders** across 2026 with **0 PII exposure**:

* **Top KPI Summary Cards:**
  * **Total Orders:** 3,901
  * **First-Attempt Delivery Rate (FADR):** 62.94%
  * **Return Rate:** 12.98%
  * **Average Lead Time:** 28.37h
  * **Average SLA Compliance:** 75.52%
* **Dashboard Visuals:**
  1. **Daily Volume & First-Attempt Delivery Rate (%):** Monthly combo bar + line chart tracked against a 90% target.
  2. **Route Performance Heatmap:** Origin-to-Destination province matrix showing average lead time (22.34h – 35.89h).
  3. **SLA Compliance (%) & Lead Time by Service Type:** Compares Intra-region (0) vs Inter-region (1) across Heavy/Bulk, Express, and E-Commerce Standard.
  4. **Mature Cohort Return Rate (%):** Monthly return-rate trend tracked against a 10% target.
  5. **Average Pick-to-Delivery Lead Time (Hours):** Monthly trend line from Jan 2026 to Dec 2026.
  6. **Merchant Shop Leaderboard:** Top 8 shops ranked by order volume, return rate, SLA compliance, COD amount, and shipping fee.

![Amazon QuickSight Dashboard GHN Logistics Operations & SLA Analytics](/images/5-Workshop/aws-console-quicksight.png)

[Download / View Full QuickSight Dashboard (PDF)](/images/5-Workshop/quicksight-dashboard.pdf)

<iframe src="../../../images/5-Workshop/quicksight-dashboard.pdf" width="100%" height="750px" style="border: 1px solid #ddd; border-radius: 6px;"></iframe>

---

### 3. Verifying KPIs & Exporting Local HTML Dashboard

If you are running locally without QuickSight, you can still verify all 7 KPI queries against Trino and export a standalone HTML dashboard:

```bash
python3 scripts/verify_bi_kpis.py \
  --export-dir /tmp/member5_bi_export \
  --export-html /tmp/member5_bi_dashboard.html
```

Now that we have verified every stage locally — from ingestion and Iceberg curation to PII masking, chaos testing, and BI — let's move to **Section 5.5** to deploy the 5 stacks to AWS with CDK.
