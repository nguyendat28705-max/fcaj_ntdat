---
title: "Week 2 Worklog"
date: 2026-10-14
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

> **Week 2:** Oct 08, 2026 – Oct 14, 2026 | **Focus:** IAM Roles/Policies, AWS CLI v2, LocalStack/MinIO & EC2/EBS Basics
> **Main Tech / Labs:** AWS IAM JSON Policy, STS, AWS CLI v2, Docker, LocalStack, MinIO, Amazon EC2, Amazon EBS, SSM Session Manager

No office sessions scheduled this week, so I worked from home covering IAM policies in detail, setting up AWS CLI v2 plus a local LocalStack/MinIO sandbox, and running through EC2 and EBS labs.

### Daily Log

#### Thu, Oct 08 — Writing IAM JSON Policies & IAM Roles vs. Users
- Finished [Access Management with AWS IAM](https://000002.awsfcaj.com/). Practiced writing tighter JSON policies (scoping `s3:GetObject` / `s3:PutObject` to a single bucket instead of `*`).
- Reviewed how **IAM Roles** and **AWS STS (`AssumeRole`)** hand out temporary credentials to services like EC2, Lambda, and Glue, avoiding long-lived static keys in `.env` files.
> *Snag:* Mixed up bucket ARN (`arn:aws:s3:::my-bucket`) and object ARN (`arn:aws:s3:::my-bucket/*`) in an S3 policy, which triggered `AccessDenied` on `PutObject`.

#### Fri, Oct 09 — Installing AWS CLI v2 & Spinning Up LocalStack / MinIO
- Installed **AWS CLI v2** on Windows, set up a named profile (`aws configure --profile fcaj-dev`), and verified it with `aws sts get-caller-identity`.
- Set up Docker Desktop with a quick `docker-compose.yml` running **LocalStack** (port `4566`) and **MinIO** (port `9000` / console `9001`) so I can test `boto3` scripts locally without risking accidental AWS charges.
> *Snag:* PowerShell did not recognize `aws` until I restarted the shell to reload `PATH`, and LocalStack rejected initial commands until I exported dummy `AWS_ACCESS_KEY_ID=test` / `AWS_SECRET_ACCESS_KEY=test` variables.

#### Sat - Sun, Oct 10 - Oct 11
- Rested over the weekend and brushed up on basic Linux commands (`ssh`, `chmod`, `curl`, `jq`) ahead of Monday's EC2 lab.

#### Mon, Oct 12 — Amazon EC2 & Instance Families for Data Workloads
- Completed [Introduction to Amazon EC2](https://000004.awsfcaj.com/): launched a `t3.micro` Ubuntu instance in `ap-southeast-1`, generated a `.pem` key pair, and restricted SSH port 22 to my own IP in the Security Group.
- Reviewed EC2 instance families relevant to Data Engineering: `T/M` for general workloads, `C` for compute-heavy jobs, and `R` (memory-optimized) for Spark or large in-memory caches.
- Read about **AWS Systems Manager (SSM) Session Manager** for shell access without opening port 22 or assigning a public IP.

#### Tue, Oct 13 — Amazon EBS Volumes, Snapshots & Instance Store
- Created a secondary **EBS `gp3` volume**, attached it to the running EC2 instance, formatted and mounted it in Linux, then tested an **EBS Snapshot** (incremental backup stored in S3).
- Noted the differences between `gp3` (general SSD), `st1` (throughput-optimized HDD for sequential logs/big data), and **Instance Store** (ephemeral local disk wiped on stop, suited only for shuffle/scratch data).
- Terminated the test EC2 instance and deleted the extra volume and snapshot right after.
> *Snag:* Almost forgot to check for leftover unattached Elastic IPs after terminating EC2, which would have accrued hourly charges.

#### Wed, Oct 14 — Reviewing Global Infra & Pre-Reading VPC Concepts
- Summarized notes from the first two weeks (Regions, AZs, Edge Locations, Shared Responsibility Model).
- Pre-read CIDR blocks (`/16`, `/24`), Internet Gateway, and NAT Gateway so next week's VPC labs at the office go smoothly.

### End-of-Week Wrap-Up
- [x] Practiced writing least-privilege JSON IAM policies and understood IAM Roles vs. Users.
- [x] Configured AWS CLI v2 and verified LocalStack + MinIO running via Docker.
- [x] Completed EC2 + EBS `gp3` mounting and snapshot labs, and cleaned up all resources.

**Next week:** Build a Multi-AZ Custom VPC (NAT Gateway, VPC Endpoints for S3/DynamoDB) and start Amazon S3 Data Lake architecture.

**References:**
- [Access Management with AWS IAM (000002)](https://000002.awsfcaj.com/)
- [Introduction to Amazon EC2 (000004)](https://000004.awsfcaj.com/)
- [AWS CLI v2 Documentation](https://docs.aws.amazon.com/cli/latest/userguide/)
- [Amazon EBS Volume Types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html)
