---
title : "Cấu hình Amazon SQS"
date : 2026-11-27
weight : 3
chapter : false
pre : " <b> 5.3.3. </b> "
---

Tạo ba hàng đợi Amazon SQS loại **Standard** tại vùng **`ap-southeast-1`** nhằm tách biệt tác vụ quét URL/email nhẹ khỏi tác vụ phân tích tệp nặng và gom các thông điệp lỗi về Dead-Letter Queue.

#### 1. Tạo Dead-Letter Queue (`phishing-dlq`) trước

1. Mở giao diện **Amazon SQS** và nhấn **Create queue**.
2. Chọn **Type:** `Standard`.
3. Đặt **Name:** `phishing-dlq`.
4. Giữ nguyên các thiết lập mặc định và nhấn **Create queue**. Ghi lại **ARN** của hàng đợi này để gắn vào chính sách Redrive ở hai bước sau.

#### 2. Tạo Fast Queue (`phishing-fast-queue`)

1. Nhấn **Create queue**, chọn **Type:** `Standard`.
2. Đặt **Name:** `phishing-fast-queue`.
3. Đặt **Visibility timeout:** **`60` giây** (lớn hơn timeout `45` giây của `FastDetectWorker`; có thể tăng thêm nếu cần kéo dài thời gian xử lý trước khi thử lại).
4. Mở mục **Dead-letter queue**, chọn **Enabled**, trỏ về ARN của **`phishing-dlq`** và đặt **Maximum receives** (ví dụ: `3`).
5. Nhấn **Create queue**.

#### 3. Tạo File Queue (`phishing-file-queue`)

1. Nhấn **Create queue**, chọn **Type:** `Standard`.
2. Đặt **Name:** `phishing-file-queue`.
3. Đặt **Visibility timeout:** **`300` giây** (đáp ứng thời gian thực thi `90` giây của `FileDetectWorker` và thời gian đọc tệp từ S3).
4. Mở mục **Dead-letter queue**, chọn **Enabled**, trỏ về ARN của **`phishing-dlq`** và đặt **Maximum receives** (ví dụ: `3`).
5. Nhấn **Create queue**.

> **Lưu ý độ tin cậy:** Hàng đợi SQS Standard đảm bảo cơ chế gửi *ít nhất một lần (at-least-once)*. Các worker trong hệ thống được thiết kế xử lý idempotent (bỏ qua các job đã đạt trạng thái `COMPLETED` trong DynamoDB) để tránh ghi đè sai lệch khi tin nhắn bị nhận trùng.