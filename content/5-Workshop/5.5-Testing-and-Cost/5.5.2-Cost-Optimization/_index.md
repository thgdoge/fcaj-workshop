---
title : "Cost Estimation & Optimization"
date : 2026-11-27
weight : 2
chapter : false
pre : " <b> 5.5.2. </b> "
---

#### 1. Assumed Monthly Workload

This preliminary cost model evaluates a small-scale deployment in the **Asia Pacific (Singapore) Region (`ap-southeast-1`)** handling **10,000 scans per month** (~333 scans/day):

| Parameter | Estimated Monthly Usage |
| :--- | :--- |
| **AWS Region** | Asia Pacific (Singapore) – `ap-southeast-1` |
| **Total Scanning Requests** | 10,000 scans/month (8,000 URL/Email + 2,000 File) |
| **API Gateway Requests** | 50,000 HTTP API requests/month (submissions + status polling) |
| **AWS Lambda Invocations** | 60,000 invocations/month (~25,250 GB-seconds, ARM64) |
| **Amazon SQS Requests** | 50,000 requests/month (send, receive, delete) |
| **Amazon S3 Average Storage** | 2 GB |
| **Amazon CloudWatch Logs** | 1 GB log ingestion/month |

---

#### 2. Preliminary Monthly Cost Breakdown

The table below reflects baseline consumption pricing (with two DynamoDB tables configured in Provisioned mode at 5 RCU / 5 WCU each), **excluding AWS Free Tier allowances, promotional credits, and taxes**:

| AWS Service | Estimated Monthly Cost (USD) | Share |
| :--- | :--- | :--- |
| **Amazon DynamoDB** | $6.42 | 83.6% |
| **Amazon CloudWatch** | $0.73 | 9.5% |
| **AWS Lambda** | $0.35 | 4.6% |
| **Amazon S3** | $0.11 | 1.4% |
| **Amazon API Gateway** | $0.05 | 0.7% |
| **Amazon SQS** | $0.02 | 0.2% |
| **Total Estimated Cost** | **$7.68** | **100%** |

> **Free Tier & Credits Note:** Eligible AWS Free Tier allowances and educational/training credits can significantly reduce actual billed amounts for small workloads, though billing should always be verified separately in **AWS Cost Explorer** and **AWS Pricing Calculator**.

*(Optional: Add your AWS Pricing Calculator and Cost Explorer screenshots in `static/images/5-cost/pricing-calculator.png` and `static/images/5-cost/cost-explorer.png`.)*

---

#### 3. Cost Optimization Strategies

1. **DynamoDB On-Demand Mode:** Since Provisioned DynamoDB accounts for **83.6%** of the baseline estimate, switching to **On-Demand capacity** for low or spiky workloads avoids paying for idle RCU/WCU.
2. **Result Caching with TTL:** Reusing eligible results from `PhishingScanCache` (24-hour TTL) cuts redundant Lambda runs, SQS operations, and rate-limited external API queries.
3. **Serverless & Workload-Right-Sized Lambda:** Separating `FastDetectWorker` (512 MB / 45s) from `FileDetectWorker` (1024 MB / 90s) and adopting **ARM64** improves price-performance without idle server costs.
4. **Amazon S3 Lifecycle Policies:** Automatically expire temporary raw uploads after **1–7 days** to prevent storage bloat while keeping audit artifacts managed separately.
5. **Efficient HTTP API & Polling Interval:** Using HTTP API instead of REST API and keeping a sensible frontend status polling interval (e.g., 2 seconds) minimizes unnecessary API Gateway and `StatusLambda` invocations.
6. **Budget Monitoring:** Configure **AWS Budgets** alerts and review **AWS Cost Explorer** periodically to catch unexpected usage spikes early.