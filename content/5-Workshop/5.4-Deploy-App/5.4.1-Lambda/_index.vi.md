---
title : "Triển khai AWS Lambda"
date : 2026-11-27
weight : 1
chapter : false
pre : " <b> 5.4.1. </b> "
---

Tạo bốn hàm Lambda sử dụng runtime **Python 3.12** tại vùng **`ap-southeast-1`**, gắn các IAM Execution Role đã chuẩn bị ở Mục 5.3.4 và kết nối hai worker phân tích với hàng đợi SQS tương ứng.

#### 1. Tạo `IngestLambda` và `StatusLambda`

1. Mở giao diện **AWS Lambda**, chọn **Create function** → **Author from scratch**.
2. Tạo hàm **`IngestLambda`**:
   * **Runtime:** `Python 3.12` (khuyến nghị kiến trúc `arm64` khi thư viện tương thích)
   * **Execution role:** Chọn IAM Role của `IngestLambda`.
   * Triển khai mã từ `backend/ingest_lambda.py` và kiểm tra Handler là `ingest_lambda.lambda_handler`.
3. Tạo hàm **`StatusLambda`**:
   * **Runtime:** `Python 3.12`
   * **Execution role:** Chọn IAM Role của `StatusLambda`.
   * Triển khai mã từ `backend/status_lambda.py` và kiểm tra Handler là `status_lambda.lambda_handler`.

#### 2. Tạo `FastDetectWorker` và `FileDetectWorker`

Tải tệp **`backend/dist/detect-workers.zip`** (đã đóng gói ở Mục 5.2) lên cả hai worker và thiết lập tài nguyên theo từng nhóm tải:

| Cấu hình | `FastDetectWorker` | `FileDetectWorker` |
| :--- | :--- | :--- |
| **Runtime** | Python 3.12 | Python 3.12 |
| **Handler** | `fast_detect_worker.lambda_handler` | `file_detect_worker.lambda_handler` |
| **Memory (RAM)** | `512 MB` | `1024 MB` |
| **Timeout** | `45 giây` | `90 giây` |
| **SQS Event Source** | `phishing-fast-queue` | `phishing-file-queue` |
| **Batch Size** | `1` | `1` |
| **Tác vụ chính** | Phân tích URL & email | Phân tích tĩnh tệp lưu trên S3 |

> **Lưu ý quan trọng:** Đảm bảo các tệp `fast_detect_worker.py`, `file_detect_worker.py` cùng hai thư mục `common/` và `detectors/` nằm trực tiếp ở thư mục gốc bên trong `detect-workers.zip` (không bọc thêm thư mục cha) để tránh lỗi `Runtime.ImportModuleError`.

#### 3. Gắn SQS Event Source Mapping

1. Mở **`FastDetectWorker`** → mục **Function overview** → nhấn **Add trigger** → chọn **SQS**.
   * **SQS queue:** `phishing-fast-queue`
   * **Batch size:** `1`
   * Nhấn **Add**.
2. Mở **`FileDetectWorker`** → nhấn **Add trigger** → chọn **SQS**.
   * **SQS queue:** `phishing-file-queue`
   * **Batch size:** `1`
   * Nhấn **Add**.

#### 4. Cấu hình Biến môi trường (Environment Variables)

Trong tab **Configuration** → **Environment variables** của từng hàm Lambda, khai báo các biến tương ứng với tài nguyên AWS đã tạo:

| Biến môi trường | Mục đích |
| :--- | :--- |
| `JOBS_TABLE` | Tên bảng DynamoDB lưu job (`PhishingScanJobs`) |
| `CACHE_TABLE` | Tên bảng DynamoDB lưu cache (`PhishingScanCache`) |
| `FAST_QUEUE_NAME` | Tên hàng đợi SQS xử lý nhanh (`phishing-fast-queue`) |
| `FILE_QUEUE_NAME` | Tên hàng đợi SQS xử lý tệp (`phishing-file-queue`) |
| `RAW_BUCKET` | Tên S3 bucket lưu tệp người dùng tải lên |
| `REPORTS_BUCKET` | Tên S3 bucket lưu bản ghi kiểm toán JSON |
| `VT_API_KEY` | Khóa API VirusTotal (hoặc đọc bảo mật từ SSM Parameter Store) |
| `GSB_API_KEY` | Khóa API Google Safe Browsing (hoặc đọc từ SSM Parameter Store) |
| `ABUSECH_AUTH_KEY` | Khóa xác thực abuse.ch cho URLhaus / MalwareBazaar (hoặc đọc từ SSM) |

> **Nhắc nhở bảo mật:** Không để lộ khóa API thật trong kho mã nguồn công khai hoặc ảnh chụp màn hình. Khuyến nghị đọc khóa từ **SSM Parameter Store** để tăng cường bảo mật.