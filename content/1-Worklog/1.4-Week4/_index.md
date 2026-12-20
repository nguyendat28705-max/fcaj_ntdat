---
title: "Week 4 Worklog"
date: 2026-10-28
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

> **Week 4:** Oct 22, 2026 – Oct 28, 2026 | **Focus:** Amazon DynamoDB Key Design, Conditional Writes & Amazon RDS Comparison
> **Main Tech / Labs:** Amazon DynamoDB (PK/SK, On-Demand, GSI, TTL, ConditionExpression), `boto3` + `Decimal`, Amazon RDS (PostgreSQL, Multi-AZ, Read Replica)

This week focused on databases for the operational serving layer. Most of my time went into **Amazon DynamoDB**, since the module I plan to take in our team project handles real-time order updates and out-of-order protection directly on DynamoDB.

### Daily Log

#### Thu, Oct 22 — DynamoDB Partition/Sort Keys & Access Patterns
- Studied **Amazon DynamoDB** partitioning, **Hot Partitions**, and why NoSQL requires listing access patterns before picking keys.
- Drafted a table layout for shipping orders: `pk = ORDER#<order_code>` for high cardinality and even distribution, paired with `sk = YYYY-MM-DD` based on order creation date.
- Compared **On-Demand** billing (pay per request, $0 when idle) against **Provisioned** capacity (RCU/WCU pre-allocation for steady high traffic).

#### Fri, Oct 23 `[AWS Office]` — DynamoDB Labs & Out-of-Order Strategy with Mentor
- At the Bitexco office, practiced creating DynamoDB tables, Global Secondary Indexes (GSI), and Time-to-Live (TTL) for temporary tracking tables like an open-order `watchlist`.
- Discussed delayed webhooks with the mentor (e.g., an order is already `delivered` at 11:00, then a stale `delivering` event arrives at 11:05). The mentor pointed me toward atomic **Conditional Writes (`ConditionExpression`)** rather than doing a separate `GetItem` then `PutItem` that could race under concurrency.

#### Sat - Sun, Oct 24 - Oct 25
- Weekend break, plus reading up on DynamoDB `ConditionExpression` syntax and `ConditionalCheckFailedException` handling.

#### Mon, Oct 26 — Testing `ConditionExpression` via `boto3` on LocalStack
- Wrote a Python `boto3` script targeting LocalStack (`http://localhost:4566`) to test `put_item`, `get_item`, `query`, and conditional updates.
- Simulated writing a `delivered` order (`is_terminal = true`), then firing an older update with `attribute_not_exists(pk) OR is_terminal = :false`. Confirmed DynamoDB rejected the stale write with `ConditionalCheckFailedException`, which I caught and treated as an idempotent no-op.
> *Snag:* Passing a Python `float` (like `shipping_fee: 32500.5`) to `boto3` DynamoDB threw `TypeError: Float types are not supported. Use Decimal types instead`. Wrote a small recursive helper to cast floats to `Decimal`.

#### Tue, Oct 27 — Amazon RDS (PostgreSQL) Lab & Database Trade-Offs
- Ran a quick **Amazon RDS** lab (`db.t3.micro` PostgreSQL Free Tier) checking DB Subnet Groups, Multi-AZ failover, automated backups, and Read Replicas, then deleted the instance right away.
- Compared RDS vs. DynamoDB for our GHN project: RDS is great for multi-table joins and OLTP transactions but bills 24/7 per instance hour, whereas sub-15ms single-order lookups by `order_code` are simpler and cheaper (~$2.5/month) on DynamoDB On-Demand.

#### Wed, Oct 28 — `Query` vs. `Scan` & Weekly Notes
- Verified `GetItem`/`Query` vs. full-table `Scan` behavior on LocalStack and noted a hard rule against `Scan` in production paths.
- Updated Week 4 notes in Hugo and pre-read AWS Lambda and SQS FIFO documentation for next week.

### End-of-Week Wrap-Up
- [x] Understood DynamoDB `pk`/`sk` design, On-Demand mode, GSIs, and TTL.
- [x] Tested `ConditionExpression` and `Decimal` conversion with `boto3` on LocalStack.
- [x] Completed the RDS PostgreSQL lab and documented why DynamoDB fits our real-time serving layer.

**Next week:** Build serverless event-driven ingestion using **API Gateway, AWS Lambda (`arm64`), Amazon SQS FIFO + DLQ, and EventBridge**.

**References:**
- [Amazon DynamoDB Core Components & Key Design](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html)
- [DynamoDB Condition Expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)
- [Amazon RDS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)
