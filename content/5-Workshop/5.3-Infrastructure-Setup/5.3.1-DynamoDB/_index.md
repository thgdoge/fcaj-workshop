---
title : "Configure Amazon DynamoDB"
date : 2026-11-27
weight : 1
chapter : false
pre : " <b> 5.3.1. </b> "
---

Create two Amazon DynamoDB tables in **`ap-southeast-1`** to manage scanning job lifecycles and cache previously analyzed targets.

#### 1. Create the `PhishingScanJobs` Table

1. Open the **Amazon DynamoDB** console and select **Tables** → **Create table**.
2. Configure the table parameters:
   * **Table name:** `PhishingScanJobs`
   * **Partition key:** `job_id` (Type: **String**)
   * **Capacity mode:** Choose **On-demand** for variable/low workloads (recommended to minimize idle costs) or **Provisioned** if following the baseline capacity estimation model.
3. Click **Create table**.

This table stores each job identifier, processing state (`PENDING`, `COMPLETED`, `FAILED`), Trust Score, classification, detected indicators, and metadata.

#### 2. Create the `PhishingScanCache` Table & Enable TTL

1. Select **Create table** again and configure:
   * **Table name:** `PhishingScanCache`
   * **Partition key:** `target_hash` (Type: **String**)
   * **Capacity mode:** **On-demand** (recommended).
2. Click **Create table**.
3. Once the table status becomes **Active**, open `PhishingScanCache` → **Additional settings** → **Time to Live (TTL)** → click **Turn on**.
4. Enter **`expires_at`** as the TTL attribute name and confirm.

> **Note:** DynamoDB TTL deletion runs asynchronously in the background and does not delete expired items instantaneously. The backend code independently checks the `expires_at` timestamp before reusing any cached record (24-hour cache window).

*(Optional: Capture a screenshot of both active DynamoDB tables in the AWS Console and save it as `static/images/3-deployment/dynamodb-tables.png`.)*