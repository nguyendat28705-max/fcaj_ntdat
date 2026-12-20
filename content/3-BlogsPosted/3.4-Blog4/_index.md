---
title: "AWS Glue Bookmarks - Incremental Data Processing with Zero Extra Cost"
date: 2026-11-03
weight: 4
chapter: false
pre: " <b> 3.4. </b> "
---


* **Author:** Nguyen Dinh Tan Loc (HelloWorld Group)
* **Publication Date:** 03/11/2026
* **Community Forum:** [AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2325017111596581/)

![AWS Glue Bookmarks](/images/3-BlogsPosted/blog3.png)

---

## 1. The Challenge of Scheduled Batch ETL

In S3-based Data Lakes, new files keep arriving every hour or every day from streams or batch uploads.

When you schedule a nightly Glue ETL job on top of that bucket, a very common question comes up:
* **How do you make the job read only the new files instead of reprocessing the entire historical dataset?**
* Without some way to remember what was already read, the job defaults to a full scan every single run.

### What Happens Without Incremental Extraction:
1. **Unnecessary DPU Costs:** As historical data piles up over months, job runtimes keep growing—and so does your DPU bill.
2. **Duplicate Records:** Re-reading old files can insert duplicate rows into downstream targets that don't have an `UPSERT` or `MERGE` step.
3. **Extra Tracking Code:** Teams often end up building manual workarounds (storing timestamps in DynamoDB or filtering by date prefixes in code), adding more moving parts to maintain.

AWS Glue handles this out of the box at no extra cost with **Job Bookmarks**.

---

## 2. How AWS Glue Job Bookmarks Work

**AWS Glue Job Bookmarks** is a built-in feature that remembers what data has already been processed across consecutive ETL runs.

### How It Tracks State:
* **Amazon S3 Sources:** With Bookmarks enabled, Glue records object metadata from the previous run (last modified timestamps, version IDs, and partition paths). On the next run, it automatically skips already-read objects and sends only newly added files to the Apache Spark cluster.
* **Relational JDBC Sources:** Bookmarks track monotonically increasing primary keys or update timestamp columns (`updated_at`) to know where the last run stopped.

---

## 3. The Three Configuration States

When setting up a Glue Job, you can choose one of three Bookmark modes depending on what you need:

1. **Enable (Recommended for Production):**
   * Saves and updates the checkpoint automatically after each successful run.
   * Ensures strictly incremental processing and prevents duplicate reads.
2. **Disable:**
   * Ignores previous checkpoints and runs a full scan of the source.
   * Useful for one-off full reloads or reorganizing a Data Lake.
3. **Pause:**
   * Freezes the checkpoint at the last successful run.
   * Repeated runs keep reading only files added after that frozen point—very handy during testing and debugging without changing production checkpoints.

---

## 4. Operational and Cost Benefits

* **Much Shorter Runtimes:** Instead of spending hours re-reading hundreds of gigabytes of old data, the job finishes in minutes by focusing on today's new files.
* **Noticeable DPU Savings:** Because Glue charges by runtime, cutting job duration can reduce ETL compute costs by 70% to 90%.
* **No Extra Fee:** Job Bookmarks are built right into AWS Glue and cost **nothing extra** to enable or maintain.

---

## 5. Practical Things to Keep in Mind

To avoid surprises in production, keep these three habits in mind:
1. **Stick to Immutable Files:** Job Bookmarks look for newly added files. If an existing file is overwritten in place with the same name and size within a short window, Glue may miss the update. Writing new files with unique or timestamped names keeps tracking reliable.
2. **Backfilling and Rewinding:** If your transform logic changes and you need to reprocess historical data, you can reset the bookmark from the AWS Console or AWS CLI:
   ```bash
   aws glue reset-job-bookmark --job-name my-daily-etl-job
   ```
3. **Supported Formats:** Job Bookmarks work best with standard S3 formats like JSON, CSV, Apache Parquet, Apache ORC, and Avro.

---

## 6. Conclusion

AWS Glue Job Bookmarks are a small switch to turn on, yet they save a lot of time and DPU budget once your Data Lake starts growing. Understanding how the three states work—and pairing them with immutable files—makes incremental ETL much simpler to run day to day.
