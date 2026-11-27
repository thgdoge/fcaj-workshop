---
title : "Configure Amazon SQS"
date : 2026-11-27
weight : 3
chapter : false
pre : " <b> 5.3.3. </b> "
---

Create three **Standard** Amazon SQS queues in **`ap-southeast-1`** to isolate lightweight URL/email scans from heavier file inspections and capture repeatedly failing messages.

#### 1. Create the Dead-Letter Queue (`phishing-dlq`) First

1. Open the **Amazon SQS** console and click **Create queue**.
2. Select **Type:** `Standard`.
3. Set **Name:** `phishing-dlq`.
4. Keep the default configuration and click **Create queue**. Copy its **ARN** for the redrive policies below.

#### 2. Create the Fast Queue (`phishing-fast-queue`)

1. Click **Create queue** and select **Type:** `Standard`.
2. Set **Name:** `phishing-fast-queue`.
3. Set **Visibility timeout:** **`60` seconds** (must exceed the `45`-second timeout of `FastDetectWorker`; adjust higher if your retry policy requires longer processing windows).
4. Expand **Dead-letter queue**, select **Enabled**, choose the ARN of **`phishing-dlq`**, and set **Maximum receives** (e.g., `3`).
5. Click **Create queue**.

#### 3. Create the File Queue (`phishing-file-queue`)

1. Click **Create queue** and select **Type:** `Standard`.
2. Set **Name:** `phishing-file-queue`.
3. Set **Visibility timeout:** **`300` seconds** (accommodates the `90`-second timeout of `FileDetectWorker` and S3 file inspection overhead).
4. Expand **Dead-letter queue**, select **Enabled**, choose the ARN of **`phishing-dlq`**, and set **Maximum receives** (e.g., `3`).
5. Click **Create queue**.

> **Reliability Note:** Standard SQS queues provide *at-least-once* delivery. The backend workers are designed to process jobs idempotently (skipping jobs already marked `COMPLETED` in DynamoDB) so duplicate deliveries do not corrupt scan results.