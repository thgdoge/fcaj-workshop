---
title : "Clean Up Resources & Conclusion"
date : 2026-11-27
weight : 6
chapter : false
pre : " <b> 5.6. </b> "
---

#### 1. Clean Up AWS Resources

Follow this dependency order in **`ap-southeast-1`** to delete all workshop resources cleanly and avoid ongoing charges:

1. **Remove SQS Triggers:** Open `FastDetectWorker` and `FileDetectWorker` in **AWS Lambda** → **Configuration** → **Triggers** → delete the SQS Event Source Mappings.
2. **Delete API Gateway & CloudFront:** Delete your HTTP API (`trust-check-http-api`) in **Amazon API Gateway**. If you created a **CloudFront** distribution for the frontend, disable and delete it.
3. **Delete AWS Lambda Functions:** Delete `IngestLambda`, `StatusLambda`, `FastDetectWorker`, and `FileDetectWorker`.
4. **Delete Amazon SQS Queues:** Delete `phishing-fast-queue`, `phishing-file-queue`, and `phishing-dlq`.
5. **Empty and Delete Amazon S3 Buckets:** Select each bucket (**Raw Uploads**, **Audit Logs**, and **Frontend** if created), click **Empty** to remove all objects first, then click **Delete**.
6. **Delete Amazon DynamoDB Tables:** Delete `PhishingScanJobs` and `PhishingScanCache`.
7. **Delete SSM Parameters, IAM Roles & CloudWatch Logs:**
   * Delete your API key parameters in **Systems Manager → Parameter Store**.
   * Delete the custom Lambda execution roles/policies in **AWS IAM**.
   * Delete the `/aws/lambda/*` log groups in **Amazon CloudWatch** to stop log storage retention.

---

#### 2. Conclusion

##### Key Achievements
* Built **Trust Check**, a multi-format phishing detection platform supporting **URL**, **email**, and **file** analysis.
* Implemented an event-driven serverless AWS architecture decoupling API ingestion, asynchronous worker processing, and persistent storage.
* Delivered an explainable **Trust Score (0–100)** with three risk levels (`SAFE`, `SUSPICIOUS`, `DANGEROUS`) and clear human-readable indicators.
* Verified backend logic with **113 automated unit tests** and incorporated caching, workload separation, and lifecycle policies for cost control.

##### Current Limitations
* Relies primarily on heuristics, static analysis, and external reputation APIs, so novel phishing campaigns or zero-day threats may evade detection; a high score is not an absolute guarantee of safety.
* Partially depends on third-party threat intelligence availability, latency, and rate limits.
* File scanning performs static inspection rather than behavioral dynamic sandbox execution.
* Requires load testing and evaluation against a larger labeled dataset to report formal precision, recall, and F1 metrics.

##### Future Improvements
* **AI/NLP Threat Detection:** Add machine learning models for semantic email and URL classification.
* **Dynamic File Sandbox:** Extend static inspection with isolated behavioral malware analysis.
* **Admin Dashboard & Alerting:** Build a monitoring dashboard and integrate **Amazon SNS/SES** for high-risk threat alerts.
* **Load Testing & Benchmarking:** Conduct large-scale performance testing and quantitative accuracy evaluation across verified datasets.