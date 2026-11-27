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

The repository separates the client-side web interface (`frontend/`) from the serverless Python processing modules (`backend/`).

![Source Code Organization of AWS Phishing Detection Engine](/images/2-prerequiste/repo-structure.png)

* **`frontend/`**: Single-page interface (`index.html`), styling (`css/style.css`), and modular JavaScript (`js/config.js`, `api.js`, `main.js`, `ui.js`).
* **`backend/`**:
  * **Lambda Handlers:** `ingest_lambda.py`, `status_lambda.py`, `fast_detect_worker.py`, `file_detect_worker.py`.
  * **`common/`:** Shared modules (`pipeline.py`, `scoring.py`, `reputation.py`, `net.py` with SSRF protection, `store.py`, `api_keys.py`, `textnorm.py`).
  * **`detectors/`:** Specialized detection logic (`link.py`, `email_msg.py`, `file.py`, `domains.py`, `base.py`).
  * **`tests/` & `samples/`:** Automated `unittest` suite and offline sample email inputs (`email_binh_thuong.txt`, `email_lua_dao.txt`).
  * **Utilities:** `scan_local.py` (offline CLI scanner) and `build_zip.py` (deployment packaging script).

---

#### 3. Clone Repository, Run Unit Tests & Build Worker Package

1. Clone the repository and navigate to the `backend` directory:

```bash
git clone [https://github.com/thgdoge/AWS-Phishing-Detection.git](https://github.com/thgdoge/AWS-Phishing-Detection.git)
cd AWS-Phishing-Detection/backend