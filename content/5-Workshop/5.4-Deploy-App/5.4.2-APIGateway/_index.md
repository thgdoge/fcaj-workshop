---
title : "Configure Amazon API Gateway"
date : 2026-11-27
weight : 2
chapter : false
pre : " <b> 5.4.2. </b> "
---

Create an **Amazon API Gateway HTTP API** to expose the scan submission and job status endpoints to the Trust Check frontend. HTTP API provides lower latency and lower cost than REST API for standard Lambda integrations.

#### 1. Create the HTTP API & Lambda Integrations

1. Open the **Amazon API Gateway** console and click **Create API** → **HTTP API** → **Build**.
2. Click **Add integration** twice to register:
   * Integration 1: **Lambda** → `IngestLambda`
   * Integration 2: **Lambda** → `StatusLambda`
3. Enter an **API name** (e.g., `trust-check-http-api`) and click **Next**.

#### 2. Configure Routes

Map the two HTTP routes to their corresponding Lambda integrations:

| HTTP Method | Resource Path | Integration Target | Purpose |
| :--- | :--- | :--- | :--- |
| `POST` | `/scan` | `IngestLambda` | Validates input, checks cache, creates scan job, returns `job_id` (and Presigned URL for files). |
| `GET` | `/scan/{job_id}` | `StatusLambda` | Polls DynamoDB and returns job state or completed Trust Score result. |

Click **Next**, keep the `$default` stage with **Auto-deploy** enabled, review, and click **Create**.

#### 3. Enable CORS and Throttling

1. In the left navigation menu of your API, select **Develop** → **CORS** → **Configure**:
   * **Access-Control-Allow-Origin:** Add `http://localhost:8000` (for local testing) and your deployed frontend origin (e.g., CloudFront URL or custom domain).
   * **Access-Control-Allow-Headers:** `content-type`, `authorization` (or `*` during initial testing).
   * **Access-Control-Allow-Methods:** `GET`, `POST`, `OPTIONS`.
   * Click **Save**.
2. Under **Deploy** → **Throttling**, configure sensible rate and burst limits for the `$default` stage to protect backend Lambda functions and external threat intelligence quotas from traffic spikes.
3. Return to the API overview and copy the **Invoke URL** (e.g., `https://<api-id>.execute-api.ap-southeast-1.amazonaws.com`) for Section 5.4.3.