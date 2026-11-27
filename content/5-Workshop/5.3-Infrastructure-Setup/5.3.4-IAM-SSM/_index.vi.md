---
title : "Cấu hình IAM Roles & SSM Parameter Store"
date : 2026-11-27
weight : 4
chapter : false
pre : " <b> 5.3.4. </b> "
---

Áp dụng **nguyên tắc quyền tối thiểu (Least Privilege)** bằng cách chỉ cấp cho mỗi hàm AWS Lambda đúng những quyền cần thiết cho nhiệm vụ của nó, đồng thời lưu các khóa API bảo mật bên ngoài mã nguồn công khai.

#### 1. Lưu khóa API Threat Intelligence trong SSM Parameter Store

1. Mở **AWS Systems Manager** → **Parameter Store** → **Create parameter**.
2. Tạo các tham số mã hóa kiểu **`SecureString`** cho từng nguồn dữ liệu bên ngoài (kiểm tra khớp tên tham số trong `backend/common/api_keys.py`):
   * **VirusTotal API Key** (`VT_API_KEY`)
   * **Google Safe Browsing API Key** (`GSB_API_KEY`)
   * **abuse.ch Auth Key** (`ABUSECH_AUTH_KEY` cho URLhaus / MalwareBazaar)

> **Cảnh báo bảo mật:** Tuyệt đối không gắn trực tiếp API key vào kho mã nguồn công khai, tệp JavaScript phía frontend hoặc để lộ trong ảnh chụp màn hình.

#### 2. Tạo IAM Execution Role theo quyền tối thiểu

Trong **AWS IAM** (**Roles** → **Create role** → **AWS service** → **Lambda**), gắn policy `AWSLambdaBasicExecutionRole` (để ghi CloudWatch Logs) kèm các Inline Policy giới hạn theo từng hàm:

| Hàm Lambda | Quyền truy cập tài nguyên cần thiết |
| :--- | :--- |
| **`IngestLambda`** | **DynamoDB:** `GetItem`, `PutItem` trên `PhishingScanJobs` và `PhishingScanCache`<br>**SQS:** `SendMessage`, `GetQueueUrl` trên `phishing-fast-queue` và `phishing-file-queue`<br>**S3:** `PutObject` trên Raw Uploads Bucket (để tạo Presigned URL) |
| **`StatusLambda`** | **DynamoDB:** `GetItem` trên `PhishingScanJobs` |
| **`FastDetectWorker`** | **SQS:** `ReceiveMessage`, `DeleteMessage`, `GetQueueAttributes` trên `phishing-fast-queue`<br>**DynamoDB:** `GetItem`, `PutItem`, `UpdateItem` trên `PhishingScanJobs` và `PhishingScanCache`<br>**S3:** `PutObject` trên Audit Logs Bucket<br>**SSM:** `GetParameter` / `GetParameters` (khi đọc khóa từ Parameter Store) |
| **`FileDetectWorker`** | **SQS:** `ReceiveMessage`, `DeleteMessage`, `GetQueueAttributes` trên `phishing-file-queue`<br>**S3:** `GetObject`, `HeadObject` trên Raw Uploads Bucket; `PutObject` trên Audit Logs Bucket<br>**DynamoDB:** `GetItem`, `PutItem`, `UpdateItem` trên `PhishingScanJobs` và `PhishingScanCache`<br>**SSM:** `GetParameter` / `GetParameters` (khi đọc khóa từ Parameter Store) |

#### Ví dụ Policy thu hẹp quyền cho `FileDetectWorker`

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