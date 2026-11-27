---
title : "Configure Amazon S3"
date : 2026-11-27
weight : 2
chapter : false
pre : " <b> 5.3.2. </b> "
---

Create two separate Amazon S3 buckets in **`ap-southeast-1`**: one for user-uploaded files awaiting static analysis (`RAW_BUCKET`) and one for JSON audit logs and analysis artifacts (`REPORTS_BUCKET`).

#### 1. Create the S3 Buckets

1. Open the **Amazon S3** console and click **Create bucket**.
2. Create the **Raw Uploads Bucket** (e.g., `phishing-raw-uploads-<unique-suffix>`):
   * **AWS Region:** `ap-southeast-1`
   * **Block Public Access:** Keep **Block all public access** enabled.
   * **Default encryption:** Enable Server-Side Encryption (**SSE-S3**).
3. Repeat the steps to create the **Audit Logs / Reports Bucket** (e.g., `phishing-audit-logs-<unique-suffix>`) with **Block all public access** and **SSE-S3** enabled.

#### 2. Configure CORS on the Raw Uploads Bucket

Because the Trust Check web frontend uploads files directly to Amazon S3 using temporary **Presigned URLs (`HTTP PUT`)**, you must allow cross-origin requests from your frontend origin:

1. Open your **Raw Uploads Bucket** → **Permissions** → scroll to **Cross-origin resource sharing (CORS)** → click **Edit**.
2. Paste the following JSON policy (replace the origin with your deployed frontend domain or `http://localhost:8000` for local testing):

```json
[
  {
    "AllowedHeaders": ["*"],
    "AllowedMethods": ["PUT", "GET", "HEAD"],
    "AllowedOrigins": [
      "http://localhost:8000",
      "[https://your-frontend-domain.com](https://your-frontend-domain.com)"
    ],
    "ExposeHeaders": ["ETag"],
    "MaxAgeSeconds": 3000
  }
]