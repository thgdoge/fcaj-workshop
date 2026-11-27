---
title : "Cấu hình Amazon API Gateway"
date : 2026-11-27
weight : 2
chapter : false
pre : " <b> 5.4.2. </b> "
---

Tạo một **Amazon API Gateway HTTP API** để cung cấp hai điểm cuối (endpoint) gửi yêu cầu quét và tra cứu kết quả cho giao diện Trust Check. HTTP API có độ trễ thấp và chi phí tối ưu hơn so với REST API khi tích hợp chuẩn với AWS Lambda.

#### 1. Tạo HTTP API và tích hợp Lambda

1. Mở giao diện **Amazon API Gateway**, chọn **Create API** → mục **HTTP API** → nhấn **Build**.
2. Nhấn **Add integration** hai lần để thêm:
   * Integration 1: **Lambda** → `IngestLambda`
   * Integration 2: **Lambda** → `StatusLambda`
3. Đặt **API name** (ví dụ: `trust-check-http-api`) rồi nhấn **Next**.

#### 2. Cấu hình Routes

Ánh xạ hai đường dẫn HTTP tới đúng hàm Lambda xử lý:

| Phương thức HTTP | Đường dẫn (Route) | Tích hợp Lambda | Chức năng |
| :--- | :--- | :--- | :--- |
| `POST` | `/scan` | `IngestLambda` | Xác thực đầu vào, kiểm tra cache, tạo job quét, trả về `job_id` (kèm Presigned URL nếu là file). |
| `GET` | `/scan/{job_id}` | `StatusLambda` | Truy vấn DynamoDB để trả về trạng thái xử lý hoặc kết quả Trust Score hoàn tất. |

Nhấn **Next**, giữ nguyên stage `$default` có bật **Auto-deploy**, kiểm tra lại rồi nhấn **Create**.

#### 3. Bật CORS và Throttling

1. Ở thanh điều hướng bên trái của API, chọn **Develop** → **CORS** → **Configure**:
   * **Access-Control-Allow-Origin:** Thêm `http://localhost:8000` (để thử cục bộ) và tên miền frontend khi triển khai thực tế (ví dụ URL CloudFront hoặc tên miền riêng).
   * **Access-Control-Allow-Headers:** `content-type`, `authorization` (hoặc `*` khi kiểm thử ban đầu).
   * **Access-Control-Allow-Methods:** `GET`, `POST`, `OPTIONS`.
   * Nhấn **Save**.
2. Trong mục **Deploy** → **Throttling**, thiết lập giới hạn tốc độ yêu cầu (rate/burst limit) cho stage `$default` nhằm bảo vệ Lambda và hạn mức API threat intelligence bên ngoài khỏi lưu lượng đột biến.
3. Quay lại trang tổng quan API và sao chép **Invoke URL** (dạng `https://<api-id>.execute-api.ap-southeast-1.amazonaws.com`) để dùng ở Mục 5.4.3.