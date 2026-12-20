---
title: "Week 1 Worklog"
date: 2026-10-07
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

> **Week 1:** Oct 01, 2026 – Oct 07, 2026 | **Focus:** FCAJ Onboarding, AWS Account Setup, AWS Budgets, Support & Starting IAM
> **Main Tech / Labs:** Hugo (`hugo-theme-learn`), AWS Account & MFA, AWS Budgets, Cost Explorer, AWS Support, IAM basics

First week in FCAJ was mostly getting my Hugo report site running, finishing the account and billing foundation labs, and going to the AWS office for the first time to discuss our Data Engineering project direction.

### Daily Log

#### Thu, Oct 01 — FCAJ Program Onboarding & Setting Up Hugo
- Read through the **First Cloud AI Journey (FCAJ)** rules and self-paced study track combined with office sessions at Bitexco. Since my major is Data Engineering, I planned to clear AWS Foundation first and then focus on Data & Analytics.
- Installed Hugo, cloned the `hugo-theme-learn` template, updated personal details in `content/_index.md` / `content/_index.vi.md`, and scaffolded the 12 weekly folders.
- Tested `hugo server -D` locally to check both English and Vietnamese menus.
> *Snag:* Mixed up how Hugo separates `_index.md` and `_index.vi.md` at first, so I had to double-check Hugo's multilingual naming docs.

#### Fri, Oct 02 — Creating AWS Account & Enabling Root MFA
- Followed [Create new AWS Account](https://000001.awsfcaj.com/): registered a personal AWS account with an international debit/credit card, verified email/phone, and selected the Basic Support (Free) plan.
- Picked `ap-southeast-1` (Singapore) as my working region and turned on **Multi-Factor Authentication (MFA)** for the Root User right away.
> *Snag:* The $1 bank verification charge took a bit of time to show up before the account finished activating.

#### Sat - Sun, Oct 03 - Oct 04
- Took the weekend off and skimmed AWS Free Tier limits and pricing basics for EC2, S3, and NAT Gateway.

#### Mon, Oct 05 — AWS Support & Preparing Questions for Mentor
- Went through [Request support with AWS Support](https://000009.awsfcaj.com/) to see how Account/Billing and Service Quota tickets work in AWS Support Center.
- Reviewed notes from the Sep 29 Watch Party at Bitexco and jotted down questions about Data Engineering project scope and how to stay inside the internship credit limit.

#### Tue, Oct 06 `[AWS Office]` — First Office Session, AWS Budgets & Project Brainstorming
- Morning session at Bitexco Tower (Floor 26): met the mentor and other FCAJ interns, got walked through the AWS Study Group lab roadmap and final report expectations.
- Completed [Manage usage costs on AWS with AWS Budgets](https://000007.awsfcaj.com/): created a **Monthly Cost Budget** with email alerts at 50%, 80%, and 100%, and checked out **AWS Cost Explorer** and **Cost Anomaly Detection**.
- Afternoon discussion with the mentor and teammates on our Data Engineering capstone idea: leaning toward a logistics data platform for **GHN (Giao Hàng Nhanh)** using a cost-effective serverless stack.
> *Snag:* Because the AWS account was brand new, Cost Explorer needed ~24 hours before showing any charts.

#### Wed, Oct 07 — Starting AWS IAM & Creating an IAM Admin User
- Started [Access Management with AWS IAM](https://000002.awsfcaj.com/): reviewed Users, Groups, Roles, Policies (AWS Managed, Customer Managed, Inline), and the **Least Privilege** principle.
- Created an **IAM Group** and a dedicated **IAM User** with MFA enabled so I can stop touching the Root User for all upcoming labs.
- Updated Week 1 notes in Hugo and pushed to GitHub.

### End-of-Week Wrap-Up
- [x] Got the bilingual Hugo internship report running locally.
- [x] Created AWS account, locked Root with MFA, set up AWS Budgets alerts, and switched to an IAM User.
- [x] Attended the first AWS office session (Oct 06) and narrowed down our team's project direction.

**Next week:** Dive deeper into IAM JSON policies and Roles, install AWS CLI v2, spin up LocalStack/MinIO with Docker for safe local testing, and cover EC2/EBS plus VPC basics.

**References:**
- [Create new AWS Account (000001)](https://000001.awsfcaj.com/)
- [Manage usage costs on AWS with AWS Budgets (000007)](https://000007.awsfcaj.com/)
- [Request support with AWS Support (000009)](https://000009.awsfcaj.com/)
- [Access Management with AWS IAM (000002)](https://000002.awsfcaj.com/)
