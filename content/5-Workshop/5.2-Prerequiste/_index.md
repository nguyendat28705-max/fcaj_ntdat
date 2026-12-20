---
title: "Prerequisites & Local Setup"
date: 2026-11-15
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

### 1. Required Tools

Before deploying anything to AWS, you can run and test the entire pipeline locally at **$0 cloud cost**. Make sure your machine has:
* **Python 3.11+** (with virtual environment support)
* **Docker & Docker Compose** (runs LocalStack, MinIO, Iceberg REST Catalog, and Trino)
* **AWS CLI v2** and **AWS CDK CLI** *(only needed later in Section 5.5 when deploying to an AWS account)*

---

### 2. Local Docker Stack

To avoid waiting on cloud deployments while developing, our Docker Compose setup spins up 4 lightweight services that mirror the AWS serverless architecture:
* **LocalStack (port 4566):** Emulates S3 Raw, DynamoDB, and SQS FIFO + DLQ.
* **MinIO (port 9000 / console 9001):** Stores Iceberg data files and Bronze JSON objects.
* **Iceberg REST Catalog (port 8181):** Manages local Apache Iceberg table metadata.
* **Trino (port 8080):** Executes SQL MERGE, table compaction, and BI KPI queries identically to Amazon Athena Engine v3.

---

### 3. Step-by-Step Environment Initialization

Follow the 3 steps below from the root of the cloned repository to bring up the local environment and verify that everything is healthy:

1. **Create and activate the Python virtual environment:**
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements-dev.txt
```

2. **Start containers and initialize local storage & tables** (buckets, queues, DynamoDB tables, Iceberg schemas, and dimension tables):
```bash
cp .env.example .env
docker compose up -d

python3 scripts/init_local_env.py
python3 scripts/init_lakehouse_local.py
python3 scripts/sync_dimensions.py --target local
python3 scripts/validate_local_env.py
```

3. **Run unit tests and linter (no Docker/AWS required)** to verify the codebase before sending test events:
```bash
ruff check src cdk tests scripts
pytest -m "not integration and not e2e"
python3 run_tests.py
```

Once `validate_local_env.py` and the unit tests pass, your local sandbox is ready. Next, we'll walk through **Section 5.3** to ingest webhooks and verify the real-time serving layer.
