---
title : "Workshop Overview"
date : 2026-11-27
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

#### 1. System Architecture

The **AWS Phishing Detection Engine (Trust Check)** adopts an event-driven serverless architecture deployed in the **Asia Pacific (Singapore) Region (`ap-southeast-1`)**. It separates request handling, asynchronous threat analysis, risk scoring, and persistent storage into independent AWS managed services.

![High-Level Architecture](/images/architecture.png)
**Figure 5.1. High-Level Architecture**

| AWS Service | Component | Primary Responsibility |
| :--- | :--- | :--- |
| **Amazon API Gateway** | HTTP API | Exposes `POST /scan` and `GET /scan/{job_id}` endpoints for request submission and result polling. |
| **AWS Lambda** | `IngestLambda` | Validates incoming requests, hashes payloads (SHA-256), checks cache, initializes `PENDING` jobs, and dispatches tasks. |
| **AWS Lambda** | `StatusLambda` | Queries DynamoDB to retrieve scanning status and completed detection results. |
| **Amazon SQS** | `phishing-fast-queue` | Queues asynchronous URL and email scanning requests (visibility timeout: 60s). |
| **Amazon SQS** | `phishing-file-queue` | Queues asynchronous static file analysis requests (visibility timeout: 300s). |
| **Amazon SQS** | `phishing-dlq` | Dead-Letter Queue capturing messages that fail repeatedly after configured retries. |
| **AWS Lambda** | `FastDetectWorker` | Performs URL and email analysis using heuristic rules and external threat intelligence. |
| **AWS Lambda** | `FileDetectWorker` | Performs static file inspection and hash/reputation checks on S3 objects. |
| **Amazon DynamoDB** | `PhishingScanJobs` | Stores scan job states, metadata, and completed results (`job_id`). |
| **Amazon DynamoDB** | `PhishingScanCache` | Stores reusable results (`target_hash`, 24-hour TTL) to minimize redundant scans and external API calls. |
| **Amazon S3** | Raw Uploads & Audit Logs | Stores user-uploaded files via Presigned URLs and JSON audit logs. |
| **AWS IAM & CloudWatch** | Security & Monitoring | Enforces least-privilege access roles and records Lambda execution logs. |

---

#### 2. Asynchronous Processing Workflow

Separating lightweight URL/email scans from heavier file inspections prevents slow tasks from blocking API responses or delaying fast scans.

![Asynchronous Threat Detection and Result Retrieval Workflow](/images/workflow.png)
**Figure 5.2. Asynchronous Threat Detection and Result Retrieval Workflow**

1. **Request Submission:** Users submit a URL, email, or file through the web frontend to `POST /scan` on Amazon API Gateway. For files, the browser uploads directly to Amazon S3 via a temporary Presigned URL (`HTTP PUT`).
2. **Validation & Cache Check:** `IngestLambda` validates the input, computes a SHA-256 target hash, and checks `PhishingScanCache`. If a valid cached entry exists, it is reused; otherwise, a `PENDING` job is created in `PhishingScanJobs`.
3. **Asynchronous Dispatch:** `IngestLambda` sends URL/email tasks to `phishing-fast-queue` and file tasks to `phishing-file-queue`.
4. **Threat Analysis:** `FastDetectWorker` or `FileDetectWorker` consumes messages (batch size 1), runs local detection rules, and queries external threat intelligence (**VirusTotal**, **Google Safe Browsing**, **URLhaus**, **MalwareBazaar**, and **RDAP**).
5. **Trust Score & Storage:** The centralized **Scoring Engine** computes a **Trust Score (0–100)**, classifies the result (**SAFE** `80–100`, **SUSPICIOUS** `50–79`, **DANGEROUS** `0–49`), saves the `COMPLETED` job to `PhishingScanJobs`, writes a cache entry to `PhishingScanCache`, and stores a JSON audit log in S3.
6. **Result Retrieval:** The frontend polls `GET /scan/{job_id}` every 2 seconds via `StatusLambda` until the final score, classification, and explanations are displayed.

---

#### 3. AWS Well-Architected Framework Alignment

* **Operational Excellence:** Modular Lambda functions separate ingestion, status checks, and detection logic, supported by DynamoDB job tracking, S3 audit logs, and CloudWatch monitoring.
* **Security:** Least-privilege IAM roles isolate service permissions, S3 Presigned URLs avoid exposing AWS credentials to clients, external API keys are managed in backend configuration/SSM Parameter Store, and strict URL validation mitigates SSRF risks.
* **Reliability:** Decoupled SQS queues, Dead-Letter Queue (`phishing-dlq`) redrive policies, persistent DynamoDB state, and idempotent worker logic ensure resilience against transient failures and duplicate deliveries.
* **Performance Efficiency:** Independent worker configurations (`FastDetectWorker` vs. `FileDetectWorker`), event-driven scaling, and 24-hour DynamoDB caching reduce latency and external API rate-limit pressure.
* **Cost Optimization:** Pay-per-use serverless compute, result caching, S3 Lifecycle rules, and workload-matched memory settings keep operational costs low.
* **Sustainability:** On-demand execution eliminates idle server overhead, while caching and data retention policies minimize redundant compute and storage usage.