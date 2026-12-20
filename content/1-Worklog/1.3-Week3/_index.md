---
title: "Week 3 Worklog"
date: 2026-10-21
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

> **Week 3:** Oct 15, 2026 – Oct 21, 2026 | **Focus:** Multi-AZ Custom VPC, NAT Gateway, VPC Endpoints & Amazon S3 Data Lake
> **Main Tech / Labs:** Amazon VPC, Public/Private Subnets, IGW, NAT Gateway, VPC Gateway Endpoints, Security Group vs NACL, Amazon S3, Parquet/Snappy, S3 Lifecycle Rules

Had two AWS office days this week (Fri Oct 16 and Wed Oct 21). The first half was dedicated to VPC networking so I know how to isolate data workloads, and the second half shifted to **Amazon S3**, the core storage layer of any AWS Data Lake.

### Daily Log

#### Thu, Oct 15 — Building a Multi-AZ Custom VPC & Route Tables
- Started [Amazon VPC](https://000003.awsfcaj.com/): created a custom `10.0.0.0/16` VPC in `ap-southeast-1` split into four `/24` subnets across two AZs (2 Public, 2 Private).
- Attached an **Internet Gateway (IGW)**, set up a Public Route Table (`0.0.0.0/0 -> IGW`), and created a separate Private Route Table.
- Reviewed Security Groups (stateful, allow-only, ENI level) vs. NACLs (stateless, numbered rules, subnet level).
> *Snag:* Forgot to explicitly associate the Private Subnets with the Private Route Table, so they inherited the Main Route Table with the IGW and stayed public until I checked Subnet Associations.

#### Fri, Oct 16 `[AWS Office]` — NAT Gateway, VPC Endpoints & Network Cost Discussion
- At the Bitexco office, tested placing a **NAT Gateway** in a Public Subnet so private instances can pull packages or call external APIs without exposing inbound access.
- Asked the mentor about networking costs on a student credit budget: NAT Gateways charge hourly (~$32/month) plus per-GB processing. For S3 and DynamoDB, **Gateway VPC Endpoints** are free and keep traffic inside AWS. For a purely serverless project, making VPC deployment optional (`with_vpc`) saves a lot of credit.
- Deleted the NAT Gateway and released the Elastic IP before leaving the office so nothing billed over the weekend.

#### Sat - Sun, Oct 17 - Oct 18
- Weekend break, plus some light reading on the **Medallion architecture (Raw / Bronze / Silver / Gold)** on Amazon S3.

#### Mon, Oct 19 — Amazon S3 Fundamentals & Data Lake Layout
- Worked through S3 labs: bucket naming, **Block Public Access**, Storage Classes (`Standard`, `Intelligent-Tiering`, `Standard-IA`, `Glacier`), and **Lifecycle Rules**.
- Sketched out a folder layout for our logistics project: `raw/` retains original JSON payloads for 30 days for replay safety, `bronze/` holds normalized staging events, and `silver/` + `gold/` store columnar **Apache Parquet** with **Snappy** compression.
- Practiced writing a Bucket Policy denying non-HTTPS traffic (`aws:SecureTransport = false`).

#### Tue, Oct 20 — Testing Parquet vs. JSON & the Small Files Problem
- Wrote a quick Python script with `pandas` / `pyarrow` to generate ~50,000 mock order records as JSONL and Snappy-compressed Parquet, then uploaded both to MinIO/S3 to compare sizes.
- Parquet came out ~5-6x smaller than raw JSON and allows column pruning during analytical queries.
- Read up on the **Small Files Problem**: writing one 2KB file per webhook creates tens of thousands of tiny objects and slows down Athena/Spark listing, meaning we will need compaction in the analytics layer.

#### Wed, Oct 21 `[AWS Office]` — Reviewing S3/VPC Labs & Aligning Storage Design
- Met with teammates at Bitexco to align on the storage layout for **GHN Logistics Analytics Platform**.
- Agreed on writing incoming webhooks to **S3 Raw** *before* pushing to SQS FIFO so downstream bugs never lose original payloads.
- Planned next week's focus: deep-diving into **Amazon DynamoDB** and comparing it with **Amazon RDS** for real-time order lookups.

### End-of-Week Wrap-Up
- [x] Built a Multi-AZ Custom VPC (Public/Private Subnets, IGW, NAT Gateway, S3 Gateway Endpoint) and cleaned up afterward.
- [x] Planned the S3 Medallion layout, HTTPS-only Bucket Policy, and Lifecycle Rules.
- [x] Benchmarked JSONL vs. Snappy Parquet file sizes with Python on MinIO/S3.

**Next week:** Study **Amazon DynamoDB** (Partition/Sort Key design, On-Demand mode, Conditional Writes for out-of-order protection) and compare it against **Amazon RDS**.

**References:**
- [Amazon VPC Lab (000003)](https://000003.awsfcaj.com/)
- [VPC Gateway Endpoints for S3 & DynamoDB](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)
- [Amazon S3 Storage Classes & Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
