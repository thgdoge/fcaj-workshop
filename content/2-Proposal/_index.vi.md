---
title : "Đề xuất dự án"
date : 2026-11-27
weight : 2
chapter : false
pre : " <b> 2. </b> "
---

# Hệ thống Phát hiện Lừa đảo trên AWS (Trust Check)

## 1. Tóm tắt & Đặt vấn đề

Tấn công lừa đảo (Phishing) tiếp tục là mối đe dọa an ninh mạng phổ biến thông qua website giả mạo, email lừa đảo và tệp đính kèm độc hại nhằm đánh cắp thông tin nhạy cảm hoặc phát tán mã độc. Nhiều công cụ hiện nay chủ yếu dựa vào danh sách đen hoặc luật tĩnh và không giải thích rõ lý do cảnh báo, khiến người dùng phổ thông khó đánh giá các mối đe dọa mới phát sinh.

**Trust Check** là nền tảng phát hiện lừa đảo theo kiến trúc serverless hướng sự kiện trên Amazon Web Services (AWS). Người dùng có thể gửi **đường dẫn (URL)**, **nội dung email** hoặc **tệp tin** qua giao diện web để nhận về **Điểm tin cậy (Trust Score từ 0–100)** kèm mức phân loại rủi ro và giải thích cụ thể các dấu hiệu bất thường.

## 2. Mục tiêu dự án

* **Phát hiện đa định dạng:** Hỗ trợ phân tích tự động URL, email và tệp tải lên bằng các mô-đun phát hiện chuyên biệt.
* **Phương pháp phân tích lai:** Kết hợp luật heuristic, phân tích tĩnh, kiểm tra siêu dữ liệu/tên miền và đối chiếu các nguồn dữ liệu mối đe dọa bên ngoài (**VirusTotal**, **Google Safe Browsing**, **URLhaus**, **MalwareBazaar**, **RDAP**).
* **Đánh giá rủi ro có giải thích:** Chuẩn hóa thang điểm **Trust Score (0–100)** kèm các lý do phát hiện cụ thể:

| Trust Score | Phân loại | Ý nghĩa |
| :--- | :--- | :--- |
| **80 – 100** | **SAFE (An toàn)** | Chưa phát hiện dấu hiệu đe dọa đáng kể qua các phương pháp kiểm tra hiện có. |
| **50 – 79** | **SUSPICIOUS (Đáng ngờ)** | Phát hiện một số dấu hiệu rủi ro tiềm ẩn; cần xác minh thêm trước khi tương tác. |
| **0 – 49** | **DANGEROUS (Nguy hiểm)** | Phát hiện dấu hiệu lừa đảo hoặc độc hại rõ ràng; không nên mở liên kết hoặc tệp. |

* **Kiến trúc Serverless trên AWS:** Ứng dụng các dịch vụ quản lý của AWS để xử lý bất đồng bộ, tách biệt khối lượng công việc, tự động mở rộng và giảm tải vận hành máy chủ.
* **Tối ưu tài nguyên và chi phí:** Áp dụng bộ nhớ đệm DynamoDB kết hợp TTL để hạn chế quét lặp lại và giảm số lần gọi API bên ngoài.

## 3. Kiến trúc hệ thống đề xuất

Toàn bộ tài nguyên AWS được triển khai tại vùng **Asia Pacific (Singapore) – `ap-southeast-1`**.

![Kiến trúc tổng quan hệ thống AWS Phishing Detection Engine](/images/architecture.png)

**Hình 2.1. Kiến trúc tổng quan của AWS Phishing Detection Engine.**

### Các dịch vụ AWS cốt lõi

| Dịch vụ AWS | Thành phần | Vai trò chính |
| :--- | :--- | :--- |
| **Amazon CloudFront & S3** | Lưu trữ Frontend | Phân phối giao diện web tĩnh (`HTML/CSS/JS`) qua HTTPS. |
| **Amazon API Gateway** | HTTP API | Cung cấp endpoint `POST /scan` và `GET /scan/{job_id}`, cấu hình CORS và giới hạn lưu lượng (throttling). |
| **AWS Lambda** | `IngestLambda` | Kiểm tra hợp lệ đầu vào, tra cứu cache, khởi tạo job `PENDING`, cấp S3 Presigned URL và đẩy tác vụ vào hàng đợi. |
| **AWS Lambda** | `StatusLambda` | Truy vấn DynamoDB để trả về trạng thái xử lý hoặc kết quả quét đã hoàn tất. |
| **Amazon SQS** | `phishing-fast-queue`, `phishing-file-queue`, `phishing-dlq` | Tách biệt khâu tiếp nhận và xử lý phân tích, phân luồng tác vụ nhẹ (URL/Email) riêng với phân tích tệp nặng và lưu thông điệp lỗi tại Dead-Letter Queue. |
| **AWS Lambda** | `FastDetectWorker` & `FileDetectWorker` | Thực thi phân tích URL/Email (512 MB / 45s) và phân tích tĩnh tệp (1024 MB / 90s), truy vấn threat intelligence và chạy Scoring Engine tập trung. |
| **Amazon DynamoDB** | `PhishingScanJobs` & `PhishingScanCache` | Lưu trạng thái/kết quả job (`job_id`) và lưu kết quả tái sử dụng (`target_hash`, TTL 24 giờ). |
| **Amazon S3** | Raw Uploads & Audit Logs | Lưu tệp người dùng tải lên qua Presigned URL và lưu bản ghi kiểm toán (JSON). |
| **AWS SSM Parameter Store, IAM & CloudWatch** | Bảo mật & Giám sát | Lưu trữ bảo mật API key, phân quyền tối thiểu theo IAM Role và ghi nhật ký thực thi Lambda. |

## 4. Ước tính và tối ưu chi phí

Với giả định tải **10.000 lượt quét/tháng** (8.000 lượt URL/Email và 2.000 lượt File) tại vùng `ap-southeast-1`, chi phí hạ tầng ước tính sơ bộ (chưa trừ AWS Free Tier và credit) là **$7,68/tháng**:

| Dịch vụ AWS | Chi phí ước tính/tháng (USD) |
| :--- | :--- |
| Amazon DynamoDB (Provisioned: 2 bảng, mỗi bảng 5 RCU / 5 WCU) | $6,42 |
| Amazon CloudWatch (1 GB log ingestion) | $0,73 |
| AWS Lambda (60.000 lượt gọi, kiến trúc ARM64) | $0,35 |
| Amazon S3 (lưu trữ trung bình 2 GB) | $0,11 |
| Amazon API Gateway (50.000 yêu cầu HTTP API) | $0,05 |
| Amazon SQS (50.000 yêu cầu) | $0,02 |
| **Tổng chi phí ước tính** | **$7,68** |

**Chiến lược tối ưu:**
* Chuyển DynamoDB sang chế độ **On-Demand** khi lưu lượng nhỏ hoặc không ổn định (giảm phần chi phí lớn nhất chiếm 83,6%).
* Tận dụng `PhishingScanCache` kết hợp **TTL** để tránh chạy lại Lambda và giảm số lần gọi API bên thứ ba.
* Thiết lập **S3 Lifecycle** (xóa tệp tải lên tạm sau 1–7 ngày), dùng **Lambda ARM64** và cấu hình cảnh báo **AWS Budgets**.

## 5. Kết quả kỳ vọng & Hướng phát triển

* **Sản phẩm bàn giao:** Ứng dụng web **Trust Check** hoạt động hoàn chỉnh, backend Python 3.12 mô-đun hóa vượt qua **113 unit test tự động**, kiến trúc AWS có thể tái triển khai và tài liệu kiểm thử chi tiết.
* **Kho mã nguồn:** [https://github.com/thgdoge/AWS-Phishing-Detection](https://github.com/thgdoge/AWS-Phishing-Detection)
* **Hướng mở rộng:** Tích hợp mô hình AI/NLP phát hiện lừa đảo ngữ nghĩa, bổ sung sandbox phân tích động cho tệp tin, xây dựng bảng điều khiển quản trị và gửi cảnh báo tự động qua Amazon SNS/SES.