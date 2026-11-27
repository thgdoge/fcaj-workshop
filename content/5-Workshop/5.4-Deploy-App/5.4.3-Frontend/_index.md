---
title : "Configure & Run the Frontend"
date : 2026-11-27
weight : 3
chapter : false
pre : " <b> 5.4.3. </b> "
---

The **Trust Check** frontend is built with vanilla HTML, CSS, and JavaScript (`frontend/`), supporting URL, email, and file scanning with automatic polling (`GET /scan/{job_id}`) and direct S3 Presigned URL uploads.

#### 1. Update the API Endpoint Configuration

Open **`frontend/js/config.js`** and replace `API_BASE` with the **Invoke URL** copied from Amazon API Gateway in Section 5.4.2 (without a trailing slash):

```javascript
// frontend/js/config.js
export const API_BASE = "https://<your-api-id>.execute-api.ap-southeast-1.amazonaws.com";