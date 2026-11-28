---
title : "Điều kiện tiên quyết"
date : 2026-11-27
weight : 2
chapter : false
pre : " <b> 5.2. </b> "
---

#### 1. Công cụ & Tài khoản cần chuẩn bị

Trước khi triển khai hạ tầng trên AWS, cần chuẩn bị đầy đủ các công cụ phát triển và tài khoản sau:

| Công nghệ / Công cụ | Mục đích sử dụng |
| :--- | :--- |
| **Tài khoản AWS** | Có quyền cấu hình DynamoDB, S3, SQS, IAM, SSM Parameter Store, Lambda, API Gateway và CloudWatch tại vùng **`ap-southeast-1` (Singapore)**. |
| **Python 3.12** | Phát triển mã nguồn backend, chạy kiểm thử cục bộ (`unittest`) và môi trường thực thi AWS Lambda. |
| **Git & GitHub** | Tải mã nguồn dự án và quản lý phiên bản. |
| **Visual Studio Code** | Chỉnh sửa các tệp cấu hình, mã nguồn Lambda và tập lệnh frontend. |
| **AWS SDK for Python (Boto3)** | Kết nối mã nguồn backend với các dịch vụ AWS (được cài sẵn trong môi trường Python của AWS Lambda). |
| **Khóa API Threat Intelligence bên ngoài** | Khóa API gói miễn phí từ **VirusTotal**, **Google Safe Browsing** và **abuse.ch** (URLhaus / MalwareBazaar). |

---

#### 2. Tổ chức mã nguồn

Kho mã nguồn `AWS-Phishing-Detection/` được phân tách thành ba phân khu chính: giao diện web phía người dùng (`frontend/`), hệ thống xử lý Python chạy không máy chủ (`backend/`), cùng nhóm tài liệu và bản sao lưu ở thư mục gốc.

![Cấu trúc mã nguồn hệ thống AWS Phishing Detection Engine](/images/repo-structure.png)
**Hình 5.3. Cấu trúc mã nguồn hệ thống AWS Phishing Detection Engine**

- **Frontend (`frontend/`)** — Giao diện web tĩnh xây dựng bằng HTML, CSS và JavaScript:
  - `index.html`: Giao diện một trang (single-page) phục vụ quét URL, email và tệp tin.
  - `css/style.css`: Bố cục trang và tài nguyên định kiểu giao diện.
  - `js/`: Logic ứng dụng phía trình duyệt được tách theo từng mô-đun:
    - `config.js`: Cấu hình địa chỉ điểm cuối API (`API_BASE`).
    - `api.js`: Gửi yêu cầu tới API Gateway (nộp tác vụ quét, truy vấn trạng thái xử lý và tải tệp lên).
    - `main.js`: Điều phối luồng ứng dụng và xử lý sự kiện người dùng.
    - `ui.js`: Hiển thị điểm tin cậy (Trust Score), mức phân loại và các chỉ báo rủi ro.
  - `README.md`: Ghi chú liên quan đến phần giao diện.

- **Backend – AWS Lambda (`backend/`)** — Hệ thống xử lý Python chạy trên AWS Lambda:
  - **Các Lambda Handler:**
    - `ingest_lambda.py` (`IngestLambda`): Xác thực yêu cầu đầu vào, kiểm tra bộ nhớ đệm (cache), tạo job và đẩy tác vụ vào hàng đợi.
    - `status_lambda.py` (`StatusLambda`): Trả về trạng thái hiện tại của job và kết quả quét khi hoàn tất.
    - `fast_detect_worker.py` (`FastDetectWorker`): Thực hiện phát hiện lừa đảo cho URL và email.
    - `file_detect_worker.py` (`FileDetectWorker`): Thực hiện phân tích tĩnh đối với tệp tin.
  - **`common/`** — Các mô-đun dùng chung cho các handler:
    - `pipeline.py`: Luồng xử lý của worker (phân tích, chấm điểm, lưu trữ).
    - `scoring.py`: Bộ chấm điểm (Scoring Engine) tính Trust Score (0–100) và phân loại kết quả.
    - `reputation.py`: Tra cứu tình báo mối đe dọa (threat intelligence) từ nguồn bên ngoài.
    - `net.py`: HTTP client giới hạn truy cập nhằm chống tấn công SSRF.
    - `store.py`: Tầng truy xuất và lưu trữ dữ liệu DynamoDB.
    - `api_keys.py`: Lấy và nạp các khóa API bên ngoài.
    - `textnorm.py`: Các tiện ích chuẩn hóa văn bản.
  - **`detectors/`** — Logic phát hiện chuyên biệt:
    - `link.py`: Phân tích đường dẫn URL.
    - `email_msg.py`: Phân tách cấu trúc và phân tích nội dung email.
    - `file.py`: Kiểm tra tệp tin (chữ ký định dạng, độ hỗn loạn entropy và khớp luật).
    - `domains.py`: Kiểm tra tên miền (tên miền tin cậy và phát hiện giả mạo thương hiệu).
    - `base.py`: Cấu trúc dữ liệu kết quả phân tích dùng chung.
  - **`tests/` & `samples/`:**
    - `tests/` (`test_*.py`, `helpers.py`): Bộ kiểm thử tự động viết bằng Python `unittest` cho link, email, file, chấm điểm, pipeline và khóa API.
    - `samples/` (`email_*.txt`): Hai tệp email mẫu phục vụ kiểm thử ngoại tuyến.
  - **Tiện ích & Ghi chú:**
    - `scan_local.py`: Công cụ quét ngoại tuyến chạy qua dòng lệnh (CLI).
    - `build_zip.py`: Đóng gói các worker thành tệp `dist/detect-workers.zip` phục vụ triển khai Lambda.
    - `README.md`: Ghi chú dành cho phần backend.

- **Tài liệu và Sao lưu (Thư mục gốc):**
  - `README.md`: Tổng quan dự án.
  - `HUONG_DAN_SU_DUNG.md`: Hướng dẫn triển khai và sử dụng chi tiết.
  - `BackUp/`: Bản sao lưu của các phiên bản handler và `index.html` trước đó.

---

#### 3. Tải mã nguồn, chạy Unit Test & Đóng gói Worker

1. Tải (clone) kho mã nguồn và di chuyển vào thư mục `backend`:

```bash
git clone [https://github.com/thgdoge/AWS-Phishing-Detection.git](https://github.com/thgdoge/AWS-Phishing-Detection.git)
cd AWS-Phishing-Detection/backend