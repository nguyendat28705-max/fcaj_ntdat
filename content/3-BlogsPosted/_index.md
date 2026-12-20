---
title: "Blogs Posted"
date: 2026-12-20
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

This section gathers the technical articles our team published on the **[AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj)** community during the First Cloud AI Journey internship.

The posts focus on practical Cloud Data Engineering topics we ran into while learning and building on AWS—from designing resilient Webhook ingestion pipelines with API Gateway, S3 Raw, and SQS FIFO to choosing and tuning serverless ETL jobs with AWS Glue and AWS Lambda:

---

### [Blog 1: Webhook Ingestion on AWS – Why You Shouldn't Process Business Logic Directly on Arrival](3.1-Blog1/)
* **Author:** Nguyen Tien Dat (HelloWorld Group)
* **Publication Date:** 20/12/2026
* **Community Post:** [AWS Study Group Article](https://www.facebook.com/groups/awsstudygroupfcj/posts/2376947346403557/)
* **Abstract:** Explains why decoupling webhook ingestion from downstream processing using **API Gateway -> Ingestion Lambda -> Amazon S3 (Raw) -> Amazon SQS FIFO -> Processor Lambda** prevents partner timeouts, preserves raw payloads for replay, maintains per-order sequencing with `MessageGroupId`, and isolates poison messages via DLQ.

---

### [Blog 2: AWS Glue - ETL for Beginners](3.2-Blog2/)
* **Author:** Nguyen Dinh Tan Loc (HelloWorld Group)
* **Publication Date:** 20/10/2026
* **Community Post:** [AWS Study Group Article](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2310454073052885/)
* **Abstract:** A beginner-friendly introduction to AWS Glue and its role in S3-based Data Lakes, with step-by-step guidance on writing serverless PySpark ETL jobs to clean and transform raw datasets.

---

### [Blog 3: AWS Glue vs AWS Lambda - Which One Fits Your ETL Workload?](3.3-Blog3/)
* **Author:** Nguyen Dinh Tan Loc (HelloWorld Group)
* **Publication Date:** 28/10/2026
* **Community Post:** [AWS Study Group Article](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2319155848849374/)
* **Abstract:** Side-by-side comparison of AWS Glue and AWS Lambda, laying out a simple decision framework based on execution timeouts, payload size, distributed compute needs, and billing models.

---

### [Blog 4: AWS Glue Bookmarks - Incremental Data Processing with Zero Extra Cost](3.4-Blog4/)
* **Author:** Nguyen Dinh Tan Loc (HelloWorld Group)
* **Publication Date:** 03/11/2026
* **Community Post:** [AWS Study Group Article](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2325017111596581/)
* **Abstract:** How AWS Glue Job Bookmarks track processed files for automatic incremental loading, cutting DPU runtime costs and preventing duplicate records.
