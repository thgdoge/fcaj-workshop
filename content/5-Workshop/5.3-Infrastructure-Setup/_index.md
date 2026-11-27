---
title : "AWS Infrastructure Setup"
date : 2026-11-27
weight : 3
chapter : false
pre : " <b> 5.3. </b> "
---

In this section, you will provision the foundational AWS resources in the **Asia Pacific (Singapore) Region (`ap-southeast-1`)** required before deploying the backend Lambda functions and web frontend.

![AWS Infrastructure Resources Configured for the Phishing Detection Engine](/images/3-deployment/infra-overview.png)

#### Infrastructure Components Summary

| AWS Service | Component / Resource | Primary Role |
| :--- | :--- | :--- |
| **Amazon DynamoDB** | `PhishingScanJobs`, `PhishingScanCache` | Persistent job state, completed scan results, and 24-hour result caching. |
| **Amazon S3** | Raw Uploads Bucket & Audit Logs Bucket | Secure storage for user-uploaded files (via Presigned URLs) and JSON audit logs. |
| **Amazon SQS** | `phishing-fast-queue`, `phishing-file-queue`, `phishing-dlq` | Asynchronous decoupling between request ingestion and detection workers, plus Dead-Letter Queue handling. |
| **AWS IAM & SSM** | Execution Roles & Parameter Store | Least-privilege service-to-service access and secure storage for external threat intelligence API keys. |

#### Setup Steps

1. [Configure Amazon DynamoDB](5.3.1-dynamodb/)
2. [Configure Amazon S3](5.3.2-s3/)
3. [Configure Amazon SQS](5.3.3-sqs/)
4. [Configure AWS IAM Roles & SSM Parameter Store](5.3.4-iam-ssm/)