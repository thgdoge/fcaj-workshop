---
title : "Configure IAM Roles & SSM Parameter Store"
date : 2026-11-27
weight : 4
chapter : false
pre : " <b> 5.3.4. </b> "
---

Apply the **principle of least privilege** by granting each AWS Lambda function only the permissions required for its specific responsibility, and store external threat intelligence API keys securely outside your public source code.

#### 1. Store External Threat Intelligence API Keys (SSM Parameter Store)

1. Open **AWS Systems Manager** → **Parameter Store** → **Create parameter**.
2. Create encrypted **`SecureString`** parameters for each external provider (verify the exact parameter paths expected by `backend/common/api_keys.py` in your repository):
   * **VirusTotal API Key** (`VT_API_KEY`)
   * **Google Safe Browsing API Key** (`GSB_API_KEY`)
   * **abuse.ch Auth Key** (`ABUSECH_AUTH_KEY` for URLhaus / MalwareBazaar)

> **Security Warning:** Never hardcode API credentials in source repositories, frontend JavaScript files, or deployment screenshots.

#### 2. Create Least-Privilege IAM Execution Roles

In the **AWS IAM** console (**Roles** → **Create role** → **AWS service** → **Lambda**), attach `AWSLambdaBasicExecutionRole` (for CloudWatch Logs) along with scoped inline policies for each function:

| Lambda Function | Required Resource Permissions |
| :--- | :--- |
| **`IngestLambda`** | **DynamoDB:** `GetItem`, `PutItem` on `PhishingScanJobs` and `PhishingScanCache`<br>**SQS:** `SendMessage`, `GetQueueUrl` on `phishing-fast-queue` and `phishing-file-queue`<br>**S3:** `PutObject` on Raw Uploads Bucket (for signing Presigned URLs) |
| **`StatusLambda`** | **DynamoDB:** `GetItem` on `PhishingScanJobs` |
| **`FastDetectWorker`** | **SQS:** `ReceiveMessage`, `DeleteMessage`, `GetQueueAttributes` on `phishing-fast-queue`<br>**DynamoDB:** `GetItem`, `PutItem`, `UpdateItem` on `PhishingScanJobs` and `PhishingScanCache`<br>**S3:** `PutObject` on Audit Logs Bucket<br>**SSM:** `GetParameter` / `GetParameters` (if loading keys from Parameter Store) |
| **`FileDetectWorker`** | **SQS:** `ReceiveMessage`, `DeleteMessage`, `GetQueueAttributes` on `phishing-file-queue`<br>**S3:** `GetObject`, `HeadObject` on Raw Uploads Bucket; `PutObject` on Audit Logs Bucket<br>**DynamoDB:** `GetItem`, `PutItem`, `UpdateItem` on `PhishingScanJobs` and `PhishingScanCache`<br>**SSM:** `GetParameter` / `GetParameters` (if loading keys from Parameter Store) |

#### Example Scoped Policy Snippet (Worker SQS + DynamoDB + S3)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "dynamodb:UpdateItem"
      ],
      "Resource": [
        "arn:aws:dynamodb:ap-southeast-1:<ACCOUNT_ID>:table/PhishingScanJobs",
        "arn:aws:dynamodb:ap-southeast-1:<ACCOUNT_ID>:table/PhishingScanCache"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:ap-southeast-1:<ACCOUNT_ID>:phishing-file-queue"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:HeadObject"],
      "Resource": "arn:aws:s3:::<RAW_BUCKET>/*"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:PutObject"],
      "Resource": "arn:aws:s3:::<REPORTS_BUCKET>/*"
    }
  ]
}