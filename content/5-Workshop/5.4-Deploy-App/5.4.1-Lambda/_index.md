---
title : "Deploy AWS Lambda Functions"
date : 2026-11-27
weight : 1
chapter : false
pre : " <b> 5.4.1. </b> "
---

Create four **Python 3.12** Lambda functions in **`ap-southeast-1`**, attach the least-privilege execution roles created in Section 5.3.4, and wire the detection workers to their respective SQS queues.

#### 1. Create `IngestLambda` and `StatusLambda`

1. Open the **AWS Lambda** console and click **Create function** → **Author from scratch**.
2. Create **`IngestLambda`**:
   * **Runtime:** `Python 3.12` (ARM64 recommended where dependencies are compatible)
   * **Execution role:** Select the `IngestLambda` IAM role.
   * Deploy the code from `backend/ingest_lambda.py` and confirm the handler matches `ingest_lambda.lambda_handler`.
3. Create **`StatusLambda`**:
   * **Runtime:** `Python 3.12`
   * **Execution role:** Select the `StatusLambda` IAM role.
   * Deploy the code from `backend/status_lambda.py` and confirm the handler matches `status_lambda.lambda_handler`.

#### 2. Create `FastDetectWorker` and `FileDetectWorker`

Upload **`backend/dist/detect-workers.zip`** (built in Section 5.2) to both worker functions and configure their resource allocations according to workload requirements:

| Configuration | `FastDetectWorker` | `FileDetectWorker` |
| :--- | :--- | :--- |
| **Runtime** | Python 3.12 | Python 3.12 |
| **Handler** | `fast_detect_worker.lambda_handler` | `file_detect_worker.lambda_handler` |
| **Memory** | `512 MB` | `1024 MB` |
| **Timeout** | `45 seconds` | `90 seconds` |
| **SQS Event Source** | `phishing-fast-queue` | `phishing-file-queue` |
| **Batch Size** | `1` | `1` |
| **Primary Workload** | URL & email analysis | Static file inspection (S3 objects) |

> **Important:** Verify that `fast_detect_worker.py`, `file_detect_worker.py`, `common/`, and `detectors/` sit directly at the root of `detect-workers.zip` (not nested inside an extra parent folder) to prevent `Runtime.ImportModuleError`.

#### 3. Attach SQS Event Source Mappings

1. Open **`FastDetectWorker`** → **Function overview** → **Add trigger** → select **SQS**.
   * **SQS queue:** `phishing-fast-queue`
   * **Batch size:** `1`
   * Click **Add**.
2. Open **`FileDetectWorker`** → **Add trigger** → select **SQS**.
   * **SQS queue:** `phishing-file-queue`
   * **Batch size:** `1`
   * Click **Add**.

#### 4. Configure Environment Variables

In each function's **Configuration** → **Environment variables**, configure the required variables matching your AWS resources and repository implementation:

| Variable | Purpose |
| :--- | :--- |
| `JOBS_TABLE` | Name of the DynamoDB jobs table (`PhishingScanJobs`) |
| `CACHE_TABLE` | Name of the DynamoDB cache table (`PhishingScanCache`) |
| `FAST_QUEUE_NAME` | Name/identifier of the fast SQS queue (`phishing-fast-queue`) |
| `FILE_QUEUE_NAME` | Name/identifier of the file SQS queue (`phishing-file-queue`) |
| `RAW_BUCKET` | Name of the S3 bucket for uploaded files |
| `REPORTS_BUCKET` | Name of the S3 bucket for JSON audit logs |
| `VT_API_KEY` | VirusTotal API key (or load securely from SSM Parameter Store) |
| `GSB_API_KEY` | Google Safe Browsing API key (or load from SSM Parameter Store) |
| `ABUSECH_AUTH_KEY` | abuse.ch credential for URLhaus / MalwareBazaar (or load from SSM) |

> **Security Reminder:** Never expose real API keys in public repositories or workshop screenshots. If using **SSM Parameter Store** (recommended), grant the workers `ssm:GetParameter` permissions instead of storing plaintext keys in environment variables.