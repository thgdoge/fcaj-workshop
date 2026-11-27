---
title : "Cấu hình Amazon S3"
date : 2026-11-27
weight : 2
chapter : false
pre : " <b> 5.3.2. </b> "
---

Tạo hai bucket Amazon S3 tách biệt tại vùng **`ap-southeast-1`**: một bucket lưu tệp người dùng tải lên để phân tích tĩnh (`RAW_BUCKET`) và một bucket lưu bản ghi kiểm toán JSON cùng kết quả phân tích (`REPORTS_BUCKET`).

#### 1. Tạo hai S3 Bucket

1. Mở giao diện **Amazon S3** và nhấn **Create bucket**.
2. Tạo **Raw Uploads Bucket** (ví dụ: `phishing-raw-uploads-<chuoi-duy-nhat>`):
   * **AWS Region:** `ap-southeast-1`
   * **Block Public Access:** Giữ nguyên tùy chọn **Block all public access**.
   * **Default encryption:** Bật mã hóa phía máy chủ (**SSE-S3**).
3. Lặp lại thao tác để tạo **Audit Logs / Reports Bucket** (ví dụ: `phishing-audit-logs-<chuoi-duy-nhat>`) cũng bật **Block all public access** và **SSE-S3**.

#### 2. Cấu hình CORS cho Raw Uploads Bucket

Vì giao diện web Trust Check tải tệp trực tiếp từ trình duyệt lên S3 thông qua **Presigned URL (`HTTP PUT`)**, bạn cần cho phép truy cập khác nguồn (CORS) từ tên miền frontend:

1. Mở **Raw Uploads Bucket** → tab **Permissions** → kéo xuống mục **Cross-origin resource sharing (CORS)** → nhấn **Edit**.
2. Dán cấu hình JSON sau (thay `https://your-frontend-domain.com` bằng tên miền thực tế của bạn và giữ `http://localhost:8000` khi chạy thử cục bộ):

```json
[
  {
    "AllowedHeaders": ["*"],
    "AllowedMethods": ["PUT", "GET", "HEAD"],
    "AllowedOrigins": [
      "http://localhost:8000",
      "[https://your-frontend-domain.com](https://your-frontend-domain.com)"
    ],
    "ExposeHeaders": ["ETag"],
    "MaxAgeSeconds": 3000
  }
]