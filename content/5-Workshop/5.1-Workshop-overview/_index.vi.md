---
title : "Tổng quan Workshop"
date : 2026-11-27
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

#### 1. Kiến trúc hệ thống

**Hệ thống Phát hiện Lừa đảo trên AWS (Trust Check)** sử dụng kiến trúc serverless hướng sự kiện triển khai tại vùng **Asia Pacific (Singapore) – `ap-southeast-1`**. Kiến trúc tách biệt rõ ràng giữa khâu tiếp nhận yêu cầu, phân tích mối đe dọa bất đồng bộ, chấm điểm rủi ro và lưu trữ dữ liệu trên các dịch vụ quản lý của AWS.

![Kiến trúc tổng quan hệ thống](/images/architecture.png)
**Hình 5.1. Kiến trúc tổng quan hệ thống**


| Dịch vụ AWS | Thành phần | Vai trò chính |
| :--- | :--- | :--- |
| **Amazon API Gateway** | HTTP API | Cung cấp endpoint `POST /scan` và `GET /scan/{job_id}` để gửi yêu cầu quét và tra cứu kết quả. |
| **AWS Lambda** | `IngestLambda` | Kiểm tra hợp lệ đầu vào, băm dữ liệu (SHA-256), tra cứu cache, khởi tạo job `PENDING` và điều phối hàng đợi. |
| **AWS Lambda** | `StatusLambda` | Truy vấn DynamoDB để trả về trạng thái xử lý hoặc kết quả phát hiện đã hoàn tất. |
| **Amazon SQS** | `phishing-fast-queue` | Hàng đợi xử lý bất đồng bộ cho URL và email (visibility timeout: 60 giây). |
| **Amazon SQS** | `phishing-file-queue` | Hàng đợi xử lý bất đồng bộ cho phân tích tệp tĩnh (visibility timeout: 300 giây). |
| **Amazon SQS** | `phishing-dlq` | Dead-Letter Queue lưu giữ các thông điệp xử lý lỗi lặp lại sau số lần thử lại tối đa. |
| **AWS Lambda** | `FastDetectWorker` | Phân tích URL và email bằng luật heuristic kết hợp nguồn dữ liệu mối đe dọa bên ngoài. |
| **AWS Lambda** | `FileDetectWorker` | Phân tích tĩnh tệp lưu trên S3 và đối chiếu mã băm/uy tín tệp. |
| **Amazon DynamoDB** | `PhishingScanJobs` | Lưu trạng thái xử lý, siêu dữ liệu và kết quả hoàn tất của từng job (`job_id`). |
| **Amazon DynamoDB** | `PhishingScanCache` | Lưu kết quả tái sử dụng (`target_hash`, TTL 24 giờ) để giảm quét trùng lặp và tiết kiệm lượt gọi API ngoài. |
| **Amazon S3** | Raw Uploads & Audit Logs | Lưu tệp người dùng tải lên qua Presigned URL và bản ghi kiểm toán dạng JSON. |
| **AWS IAM & CloudWatch** | Bảo mật & Giám sát | Áp dụng quyền tối thiểu theo từng vai trò IAM và ghi nhận nhật ký thực thi Lambda. |

---

#### 2. Luồng xử lý bất đồng bộ

Việc tách riêng hàng đợi xử lý nhanh (URL/Email) và hàng đợi phân tích tệp giúp tác vụ nặng không làm tắc nghẽn phản hồi API hay kéo chậm các yêu cầu nhẹ.

![Luồng phát hiện mối đe dọa và trả kết quả bất đồng bộ](/images/workflow.png)
**Hình 5.2. Luồng phát hiện mối đe dọa và trả kết quả bất đồng bộ**

1. **Gửi yêu cầu:** Người dùng nhập URL, email hoặc chọn tệp trên giao diện web để gửi tới `POST /scan` qua Amazon API Gateway. Với tệp tin, trình duyệt tải trực tiếp lên Amazon S3 bằng Presigned URL (`HTTP PUT`).
2. **Xác thực & Kiểm tra bộ nhớ đệm:** `IngestLambda` kiểm tra đầu vào, tạo mã băm SHA-256 và tra cứu `PhishingScanCache`. Nếu có kết quả hợp lệ trong cache, hệ thống tái sử dụng ngay; ngược lại sẽ tạo job mới ở trạng thái `PENDING` trong `PhishingScanJobs`.
3. **Phân phối tác vụ bất đồng bộ:** `IngestLambda` đẩy yêu cầu URL/email vào `phishing-fast-queue` và yêu cầu phân tích tệp vào `phishing-file-queue`.
4. **Phân tích mối đe dọa:** `FastDetectWorker` hoặc `FileDetectWorker` nhận thông điệp từ SQS (batch size = 1), chạy các bộ phát hiện cục bộ và truy vấn nguồn threat intelligence bên ngoài (**VirusTotal**, **Google Safe Browsing**, **URLhaus**, **MalwareBazaar**, **RDAP**).
5. **Tính điểm Trust Score & Lưu trữ:** **Scoring Engine** tổng hợp các dấu hiệu phát hiện thành **Trust Score (0–100)**, phân loại mức độ (**SAFE** `80–100`, **SUSPICIOUS** `50–79`, **DANGEROUS** `0–49`), cập nhật trạng thái `COMPLETED` vào `PhishingScanJobs`, ghi vào `PhishingScanCache` và lưu