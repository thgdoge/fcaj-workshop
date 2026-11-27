---
title : "Các bước chuẩn bị"
date : 2026-11-27
weight : 2
chapter : false
pre : " <b> 5.2. </b> "
---

#### 1. Công cụ và tài khoản cần thiết

Trước khi thiết lập hạ tầng trên AWS, hãy chuẩn bị đầy đủ các công cụ và tài khoản sau:

| Công nghệ / Công cụ | Mục đích |
| :--- | :--- |
| **Tài khoản AWS** | Có quyền cấu hình DynamoDB, S3, SQS, IAM, SSM Parameter Store, Lambda, API Gateway và CloudWatch tại vùng **`ap-southeast-1` (Singapore)**. |
| **Python 3.12** | Phát triển backend, chạy kiểm thử cục bộ (`unittest`) và tương thích với runtime AWS Lambda. |
| **Git & GitHub** | Tải mã nguồn dự án và quản lý phiên bản. |
| **Visual Studio Code** | Chỉnh sửa tệp cấu hình, mã nguồn Lambda và giao diện frontend. |
| **AWS SDK for Python (Boto3)** | Tích hợp backend với các dịch vụ AWS (đã tích hợp sẵn trong runtime Python của Lambda). |
| **API Key Threat Intelligence** | Khóa API miễn phí từ **VirusTotal**, **Google Safe Browsing** và **abuse.ch** (URLhaus / MalwareBazaar). |

---

#### 2. Tổ chức mã nguồn dự án

Kho mã nguồn được tách riêng thành hai thư mục chính là giao diện người dùng (`frontend/`) và xử lý backend trên Lambda (`backend/`).

![Cấu trúc mã nguồn AWS Phishing Detection Engine](/images/2-prerequiste/repo-structure.png)

* **`frontend/`**: Giao diện một trang (`index.html`), định dạng (`css/style.css`) và logic phía trình duyệt (`js/config.js`, `api.js`, `main.js`, `ui.js`).
* **`backend/`**:
  * **Lambda Handlers:** `ingest_lambda.py`, `status_lambda.py`, `fast_detect_worker.py`, `file_detect_worker.py`.
  * **`common/`:** Các mô-đun dùng chung (`pipeline.py`, `scoring.py`, `reputation.py`, `net.py` tích hợp chống SSRF, `store.py`, `api_keys.py`, `textnorm.py`).
  * **`detectors/`:** Bộ phân tích chuyên biệt (`link.py`, `email_msg.py`, `file.py`, `domains.py`, `base.py`).
  * **`tests/` & `samples/`:** Bộ kiểm thử tự động `unittest` và các mẫu email kiểm thử ngoại tuyến (`email_binh_thuong.txt`, `email_lua_dao.txt`).
  * **Tiện ích:** `scan_local.py` (công cụ quét dòng lệnh cục bộ) và `build_zip.py` (script đóng gói tệp triển khai).

---

#### 3. Tải mã nguồn, chạy Unit Test và đóng gói Worker

1. Tải kho mã nguồn về máy và di chuyển vào thư mục `backend`:

```bash
git clone [https://github.com/thgdoge/AWS-Phishing-Detection.git](https://github.com/thgdoge/AWS-Phishing-Detection.git)
cd AWS-Phishing-Detection/backend