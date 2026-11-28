---
title : "Proposal"
date : 2026-11-27
weight : 2
chapter : false
pre : " <b> 2. </b> "
---

# AWS Phishing Detection Engine (Trust Check)

## 1. Executive Summary & Problem Statement

Phishing remains a major cybersecurity threat, exploiting fraudulent websites, deceptive emails, and malicious file attachments to steal sensitive credentials and distribute malware. Existing security tools often rely heavily on reputation databases or static rules without explaining why an item is flagged, making it difficult for everyday users to evaluate emerging threats.

**Trust Check** is a cloud-based, event-driven serverless phishing detection platform built on Amazon Web Services (AWS). It enables users to submit suspicious **URLs**, **emails**, and **files** via a web interface and receive an explainable **Trust Score (0–100)** accompanied by clear risk classifications and human-readable threat indicators.

## 2. Project Objectives

* **Multi-Format Threat Detection:** Support automated scanning for URLs, email content, and uploaded files through specialized detection modules.
* **Hybrid Analysis Approach:** Combine heuristic rules, static inspection, metadata/domain analysis, and external threat intelligence (**VirusTotal**, **Google Safe Browsing**, **URLhaus**, **MalwareBazaar**, and **RDAP**).
* **Explainable Risk Assessment:** Compute a standardized **Trust Score (0–100)** with clear explanations of detected indicators:

| Trust Score | Classification | Interpretation |
| :--- | :--- | :--- |
| **80 – 100** | **SAFE** | No significant threat indicators identified by available detection methods. |
| **50 – 79** | **SUSPICIOUS** | Potential security risks detected; further verification is recommended. |
| **0 – 49** | **DANGEROUS** | Significant malicious indicators identified; users should avoid interacting with the content. |

* **Serverless Cloud Architecture:** Leverage AWS managed services for asynchronous processing, workload isolation, scalability, and minimal server maintenance.
* **Resource & Cost Efficiency:** Use DynamoDB caching with TTL and workload separation to reduce redundant scans and external API calls.

## 3. Proposed System Architecture

All AWS resources are deployed in the **Asia Pacific (Singapore) Region (`ap-southeast-1`)**.

![High-Level Architecture of AWS Phishing Detection Engine](/images/architecture.png)

**Figure 2.1. High-Level Architecture of the AWS Phishing Detection Engine.**
### Core AWS Services

| AWS Service | Component | Responsibility |
| :--- | :--- | :--- |
| **Amazon CloudFront & S3** | Frontend Hosting | Delivers the static web interface (`HTML/CSS/JS`) over HTTPS. |
| **Amazon API Gateway** | HTTP API | Exposes `POST /scan` and `GET /scan/{job_id}` endpoints with CORS and throttling. |
| **AWS Lambda** | `IngestLambda` | Validates submissions, checks cache, creates `PENDING` jobs, generates S3 Presigned URLs, and enqueues tasks. |
| **AWS Lambda** | `StatusLambda` | Queries DynamoDB to return live job status or completed scan results. |
| **Amazon SQS** | `phishing-fast-queue`, `phishing-file-queue`, `phishing-dlq` | Decouples API ingestion from analysis, isolates fast URL/email tasks from heavier file inspection, and captures failed messages via Dead-Letter Queue. |
| **AWS Lambda** | `FastDetectWorker` & `FileDetectWorker` | Execute URL/email analysis (512 MB / 45s) and static file analysis (1024 MB / 90s), query external threat intelligence, and run the centralized Scoring Engine. |
| **Amazon DynamoDB** | `PhishingScanJobs` & `PhishingScanCache` | Persists scan jobs/results (`job_id`) and reusable cached results (`target_hash`, 24-hour TTL). |
| **Amazon S3** | Raw Uploads & Audit Logs Buckets | Stores user-uploaded files via Presigned URLs and JSON audit logs. |
| **AWS SSM Parameter Store, IAM & CloudWatch** | Security & Monitoring | Securely stores external API keys, enforces least-privilege IAM roles, and records Lambda execution logs. |

## 4. Cost Estimation & Optimization

For a preliminary workload of **10,000 scans/month** (8,000 URL/email scans and 2,000 file scans) in `ap-southeast-1`, the estimated monthly infrastructure cost before Free Tier allowances and promotional credits is **$7.68/month**:

| AWS Service | Estimated Monthly Cost (USD) |
| :--- | :--- |
| Amazon DynamoDB (Provisioned: 2 tables, 5 RCU / 5 WCU each) | $6.42 |
| Amazon CloudWatch (1 GB log ingestion) | $0.73 |
| AWS Lambda (60,000 invocations, ARM64) | $0.35 |
| Amazon S3 (2 GB average storage) | $0.11 |
| Amazon API Gateway (50,000 HTTP API requests) | $0.05 |
| Amazon SQS (50,000 requests) | $0.02 |
| **Total Estimated Cost** | **$7.68** |

**Optimization Strategies:**
* Switch DynamoDB from Provisioned to **On-Demand** capacity for low or unpredictable workloads (reducing the largest 83.6% cost share).
* Reuse results via `PhishingScanCache` with **TTL** to cut redundant Lambda executions and external API calls.
* Apply **S3 Lifecycle policies** (1–7 day expiration for temporary uploads), **ARM64 Lambda**, and **AWS Budgets** alerts.

## 5. Expected Outcomes & Future Scope

* **Deliverables:** Working web platform (**Trust Check**), modular Python 3.12 backend verified by **113 automated unit tests**, reproducible AWS deployment architecture, and end-to-end testing documentation.
* **Source Code Repository:** [https://github.com/thgdoge/AWS-Phishing-Detection](https://github.com/thgdoge/AWS-Phishing-Detection)
* **Future Enhancements:** Integrating AI/NLP phishing classifiers, isolated dynamic sandbox analysis for files, an administrative monitoring dashboard, and automated alerts via Amazon SNS/SES.