---
title: "Chaos Testing (TC-01 → TC-06) & 3-Layer Reconciliation"
date: 2026-11-15
weight: 3
chapter: false
pre: " <b> 5.4.3. </b> "
---

### 1. 10,000-Order Chaos Simulator

Before deploying to AWS, we wanted to be sure the pipeline holds up under realistic logistics traffic and failures. We built a multi-shop webhook simulator that generates **10,000 orders (~53,326 events)** with HMAC signatures:
* **Traffic Mix:** ~70% happy path, ~15% retry delivery, ~10% return, ~5% cancel.
* **Fault Injection:** **5% clock-skew orders (500)** and **>6% out-of-order events (666)**.

```bash
python3 scripts/simulate_webhook.py generate --output /tmp/10k_orders.jsonl
```

---

### 2. Automated Chaos Test Suite (TC-01 → TC-06)

Using this simulated traffic, our automated chaos suite verifies 6 key system invariants (**6/6 PASSED**):

| Test Case | Scenario | Verified Result |
|---|---|---|
| **TC-01** | Content & Count Reconciliation | Exact count match across Source, DynamoDB, and Iceberg; matching MD5 checksum; **Drift = 0.00%** |
| **TC-02** | 2nd Delivery Attempt | Both DynamoDB and Iceberg converge to delivered at attempt 2 |
| **TC-03** | Out-of-Order Stale Rejection | Late delivering event (11:05) after delivered (11:00) is safely ignored, DLQ stays 0 |
| **TC-04** | Idempotent Event Log | Re-running Iceberg MERGE preserves exact unique event count with 0 duplicates |
| **TC-05** | Fencing Lease Contention | Worker A acquires lock, Worker B is blocked until expiry, stale Worker A is rejected |
| **TC-06** | Iceberg Small-File Compaction | Compacts fragmented Parquet files cleanly without losing rows |

---

### 3. Running Chaos Tests & 3-Layer Reconciliation

Run the two commands below to execute all 6 chaos test cases and cross-check counts & checksums across Source, DynamoDB, and Iceberg:

```bash
python3 scripts/run_chaos_suite.py --date 2026-12-01 --tc01-count 8
python3 scripts/reconcile_pipeline.py --date 2026-12-01 --json
```

Once all 6 tests pass with `0.00%` drift, we can trust the Gold metrics and move on to **Section 5.4.4** to inspect the 7 BI KPIs in Amazon QuickSight.
