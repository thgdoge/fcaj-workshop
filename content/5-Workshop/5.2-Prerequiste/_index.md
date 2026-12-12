---
title : "Prerequisites"
date : 2026-11-27
weight : 2
chapter : false
pre : " <b> 5.2. </b> "
---

#### 1. Required Tools & Accounts

Before deploying the AWS infrastructure, prepare the following development tools and accounts:

| Technology / Tool | Purpose |
| :--- | :--- |
| **AWS Account** | Permissions to configure DynamoDB, S3, SQS, IAM, SSM Parameter Store, Lambda, API Gateway, and CloudWatch in **`ap-southeast-1` (Singapore)**. |
| **Python 3.12** | Backend development, local testing (`unittest`), and AWS Lambda runtime. |
| **Git & GitHub** | Cloning the project repository and version control. |
| **Visual Studio Code** | Editing configuration files, Lambda code, and frontend scripts. |
| **AWS SDK for Python (Boto3)** | Integrating backend code with AWS services (pre-installed in AWS Lambda Python runtime). |
| **External Threat Intelligence API Keys** | Free-tier API keys from **VirusTotal**, **Google Safe Browsing**, and **abuse.ch** (URLhaus / MalwareBazaar). |

---

#### 2. Source Code Organization

The `AWS-Phishing-Detection/` repository is structured into three main layers: the client-side web interface (`frontend/`), the serverless Python processing engine (`backend/`), and root-level documentation and backups.

![Source Code Organization of AWS Phishing Detection Engine](/images/repo-structure.png)
**Figure 5.3. Source Code Organization of AWS Phishing Detection Engine**

- **Frontend (`frontend/`)** — Static web interface built with HTML, CSS, and JavaScript:
  - `index.html`: Single-page interface for submitting URLs, emails, and files for scanning.
  - `css/style.css`: Page layout and visual styling resources.
  - `js/`: Modular client-side application logic:
    - `config.js`: API endpoint configuration (`API_BASE`).
    - `api.js`: Handles requests to API Gateway (submitting scans, polling job status, and uploading files).
    - `main.js`: Manages overall application flow and user event handling.
    - `ui.js`: Renders the Trust Score, risk classification, and detection indicators.
  - `README.md`: Frontend setup and usage notes.

- **Backend – AWS Lambda (`backend/`)** — Serverless Python backend running on AWS Lambda:
  - **Lambda Handlers:**
    - `ingest_lambda.py` (`IngestLambda`): Validates incoming requests, checks cache, creates jobs, and enqueues tasks.
    - `status_lambda.py` (`StatusLambda`): Returns current job status and completed scan results.
    - `fast_detect_worker.py` (`FastDetectWorker`): Performs URL and email phishing detection.
    - `file_detect_worker.py` (`FileDetectWorker`): Performs static file analysis.
  - **`common/`** — Shared modules used across Lambda handlers:
    - `pipeline.py`: Worker processing flow (analyze, score, store).
    - `scoring.py`: Scoring Engine computing the Trust Score (0–100) and classification.
    - `reputation.py`: External threat intelligence lookups.
    - `net.py`: Restricted HTTP client with built-in SSRF protection.
    - `store.py`: DynamoDB data access layer.
    - `api_keys.py`: Retrieval of external API keys.
    - `textnorm.py`: Text normalization utilities.
  - **`detectors/`** — Specialized detection logic:
    - `link.py`: URL analysis.
    - `email_msg.py`: Email parsing and content analysis.
    - `file.py`: Static file inspection (signatures, entropy, rule matching).
    - `domains.py`: Domain verification (trusted domains and brand impersonation checks).
    - `base.py`: Shared analysis result data structure.
  - **`tests/` & `samples/`:**
    - `tests/` (`test_*.py`, `helpers.py`): Automated Python `unittest` suite covering link, email, file, scoring, pipeline, and API keys.
    - `samples/` (`email_*.txt`): Two sample email files for offline testing.
  - **Utilities & Notes:**
    - `scan_local.py`: Offline command-line scanner.
    - `build_zip.py`: Packages the workers into `dist/detect-workers.zip` for Lambda deployment.
    - `README.md`: Backend notes.

- **Documentation and Backup (Repository Root):**
  - `README.md`: Project overview.
  - `HUONG_DAN_SU_DUNG.md`: Step-by-step deployment and usage guide.
  - `BackUp/`: Backup copies of earlier Lambda handler and `index.html` versions.

---

#### 3. Clone Repository, Run Unit Tests & Build Worker Package

1. Clone the repository and navigate to the `backend` directory:

```bash
git clone [https://github.com/thgdoge/AWS-Phishing-Detection.git](https://github.com/thgdoge/AWS-Phishing-Detection.git)
cd AWS-Phishing-Detection/backend