---
title: "Lambda Processor & Two-Level State Machine"
date: 2026-11-15
weight: 2
chapter: false
pre: " <b> 5.3.2. </b> "
---

### 1. Lambda Processor

Right after events land in **SQS FIFO**, the **Processor** Lambda picks them up, normalizes order statuses, writes idempotently into **DynamoDB Orders**, archives events into **Bronze** (JSON + Iceberg), and routes any validation or write errors to **SQS DLQ**.

---

### 2. Two-Level State Machine

In real logistics feeds, out-of-order webhooks and clock skew can cause older events (e.g., delivering at 11:05) to arrive after newer events (e.g., delivered at 11:00). To handle this consistently, both DynamoDB Conditional Writes and Iceberg MERGE enforce the same priority hierarchy:

```text
is_terminal  >  delivery_attempt  >  phase_rank  >  updated_at
```

1. **Terminal State Immunity:** Once an order reaches a final state (delivered, returned, cancelled, exception, lost, damage, scrap), stale events can never overwrite it.
2. **Multi-Attempt Delivery:** A failed delivery attempt is **not** terminal, so a legitimate second delivery attempt cleanly updates over the first attempt.
3. **Phase Ordering:** Compares stage rank (pending → picked → in transit → delivering → delivery fail → returning → terminal) before checking event timestamps.
4. **Safe No-Op on Stale Events:** Stale or duplicate messages are safely ignored as duplicates without throwing exceptions, keeping DLQ clean.

---

### 3. Amazon DynamoDB Verification

On AWS, the DynamoDB `Orders` table stores the latest serving state per order (for example, `pk=ORDER#LYPB9X`), matching the Athena Silver table 100%:

![Amazon DynamoDB Orders Table on AWS Console](/images/5-Workshop/aws-console-dynamodb.png)

---

### 4. Visual State Machine Demo

Run the demo script below to see the state machine handle a 2nd delivery attempt and reject a stale late event right in your terminal:

```bash
# Demonstrates 2nd-attempt delivery and protection against late/stale events
python3 scripts/demo_state_machine.py
```

Now that order states are served in DynamoDB and archived in Bronze, we can move to **Section 5.4** to build the Apache Iceberg Lakehouse, enforce PII security, run chaos tests, and inspect the BI dashboards.
