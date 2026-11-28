---
title : "Testing & System Demonstration"
date : 2026-11-27
weight : 1
chapter : false
pre : " <b> 5.5.1. </b> "
---

#### 1. Functional Test Cases

Execute the following 12 test cases to validate normal scanning operations, DynamoDB caching, asynchronous status polling, input validation, and graceful failure handling.

| Test ID | Test Scenario | Expected Result | Status |
| :--- | :--- | :--- | :--- |
| **TC01** | Submit a legitimate URL | Complete scan and return a high Trust Score (`SAFE`). | PASS / *Update* |
| **TC02** | Submit a phishing-like URL | Detect suspicious domain/keyword indicators and classify appropriately. | PASS / *Update* |
| **TC03** | Submit an email with phishing indicators | Identify spoofed headers, urgency language, and malicious links with explanations. | PASS / *Update* |
| **TC04** | Submit a legitimate email | Complete analysis and return a result consistent with benign content. | PASS / *Update* |
| **TC05** | Upload a suspicious test file | Inspect static properties (extension vs. magic signature, hash) and flag risk. | PASS / *Update* |
| **TC06** | Upload a benign file | Upload via Presigned URL, complete static scan, and return benign result. | PASS / *Update* |
| **TC07** | Submit an invalid or nonexistent Job ID | Return a controlled error response without leaking internal details. | PASS / *Update* |
| **TC08** | Retrieve a completed scanning job | Return stored Trust Score, classification, and explanations from DynamoDB. | PASS / *Update* |
| **TC09** | Submit a previously scanned target | Reuse valid cached result from `PhishingScanCache` within TTL window. | PASS / *Update* |
| **TC10** | Submit unsupported or malformed input | Reject invalid input cleanly with validation error message. | PASS / *Update* |
| **TC11** | Retrieve an unfinished scanning job | Return `PENDING` / processing state without prematurely reporting completion. | PASS / *Update* |
| **TC12** | Simulate external threat intelligence failure | Handle API outage gracefully and avoid falsely classifying target as safe. | PASS / *Update* |

---

#### 2. Detection Results Across Classification Levels

The centralized Scoring Engine maps detected indicators into three risk levels: **SAFE (80–100)**, **SUSPICIOUS (50–79)**, and **DANGEROUS (0–49)**.

![Three Trust Score Classification Levels](/images/3level.png)
**Figure 5.4. Three Trust Score Classification Levels**

##### URL Detection Result
Scanning `paypal-security-update-fake.com` produces a **Trust Score of 45/100 (DANGEROUS)** due to brand impersonation (`paypal`), sensitive keywords (`login`, `update`, `security`), excessive hyphens, and lack of HTTPS.

![URL Detection Result](/images/url-result.png)
**Figure 5.5. URL Scanning Result Showing the Trust Score, Security Classification, and Identified Indicators.**
##### Email Detection Result
Scanning a spoofed Vietcombank phishing email produces a **Trust Score of 0/100 (DANGEROUS)** after detecting an impersonated sender/display name, DMARC failure, SPF softfail, mismatched `Reply-To` domain (`vcb-thongbao.xyz` vs. `gmail-collector.net`), urgency language (`trong 24h`, `cảnh báo bảo mật`), and a low-trust embedded link.

![Email Detection Result](/images/email-result.png)
**Figure 5.6. Email Scanning Result Showing Detected Phishing Indicators and Risk Assessment.**
##### File Detection Result
Uploading `hoa_don_thang_11.pdf` (91 bytes, SHA-256 `725b43496571e2eb35910e9cfa668649a59c4c3cb9066eb3fbd80e3b8ad964d2`, entropy `4.079`) produces a **Trust Score of 55/100 (SUSPICIOUS)** because static signature inspection detects a **Windows PE Executable** disguised with a `.pdf` extension.

![File Detection Result](/images/file-result.png)
**Figure 5.7. File Scanning Result Showing Static Analysis Findings and Security Classification.**

---

#### 3. End-to-End System Demonstration

![End-to-End Scan Flow](/images/e2e-flow.png)
**Figure 5.8. End-to-End Scan Flow**

1. **Access the Web Interface:** Open the deployed Trust Check web app and choose **Link**, **Email**, or **File**.

![Trust Check Home Interface](/images/demo-step1.png)
**Figure 5.9. Trust Check Home Interface**

2. **Submit a Sample:** Enter a test URL such as `https://Googl3.com` and click **Kiểm tra**. `IngestLambda` creates a `PENDING` job and queues it while the UI polls `GET /scan/{job_id}`.

![Submitting a URL Sample](/images/demo-step2.png)
**Figure 5.10. Submitting a URL Sample**

3. **Review Completed Result:** Once `FastDetectWorker` finishes heuristic and VirusTotal checks, the interface displays **Trust Score 55/100 (SUSPICIOUS)** with explanations (impersonates `"google"` and flagged suspicious by 1 VirusTotal vendor).

![Completed Detection Result on UI](/images/demo-step4.png)

4. **Verify Backend AWS Resources:** Inspect **Amazon DynamoDB** (`PhishingScanJobs` status `COMPLETED` and `PhishingScanCache` entry), **Amazon CloudWatch** Lambda execution logs, and **Amazon S3** (uploaded object and JSON audit log).

#### Project Links & Evidence

* **GitHub Repository:** [https://github.com/thgdoge/AWS-Phishing-Detection](https://github.com/thgdoge/AWS-Phishing-Detection)
* **Deployed Application:** *[Phishing.io.vn](https://phishing.io.vn/)*
* **Demonstration Video:** *[Insert Demonstration Video URL]*