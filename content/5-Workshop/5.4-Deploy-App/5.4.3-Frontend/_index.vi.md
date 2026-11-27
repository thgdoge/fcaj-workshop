---
title : "Cấu hình và Chạy Frontend"
date : 2026-11-27
weight : 3
chapter : false
pre : " <b> 5.4.3. </b> "
---

Giao diện **Trust Check** được viết bằng HTML, CSS và JavaScript thuần (`frontend/`), hỗ trợ quét URL, email và tải tệp trực tiếp lên S3 bằng Presigned URL kèm cơ chế kiểm tra trạng thái định kỳ (`GET /scan/{job_id}`).

#### 1. Cập nhật địa chỉ API Gateway

Mở tệp **`frontend/js/config.js`** và cập nhật giá trị `API_BASE` bằng **Invoke URL** vừa sao chép ở Mục 5.4.2 (không có dấu `/` ở cuối):

```javascript
// frontend/js/config.js
export const API_BASE = "https://<your-api-id>.execute-api.ap-southeast-1.amazonaws.com";