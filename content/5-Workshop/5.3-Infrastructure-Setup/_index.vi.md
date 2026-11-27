---
title : "Thiết lập hạ tầng AWS"
date : 2026-11-27
weight : 3
chapter : false
pre : " <b> 5.3. </b> "
---

Trong phần này, bạn sẽ khởi tạo các tài nguyên hạ tầng cốt lõi trên AWS tại vùng **Asia Pacific (Singapore) – `ap-southeast-1`** trước khi triển khai các hàm Lambda và giao diện web.

![Các tài nguyên hạ tầng AWS của hệ thống Phishing Detection Engine](/images/3-deployment/infra-overview.png)

#### Tóm tắt các thành phần hạ tầng

| Dịch vụ AWS | Thành phần / Tài nguyên | Vai trò chính |
| :--- | :--- | :--- |
| **Amazon DynamoDB** | `PhishingScanJobs`, `PhishingScanCache` | Lưu trạng thái job, kết quả quét hoàn tất và bộ nhớ đệm 24 giờ. |
| **Amazon S3** | Bucket Raw Uploads & Bucket Audit Logs | Lưu tệp người dùng tải lên qua Presigned URL và bản ghi kiểm toán JSON. |
| **Amazon SQS** | `phishing-fast-queue`, `phishing-file-queue`, `phishing-dlq` | Tách lớp bất đồng bộ giữa khâu tiếp nhận và worker phân tích, kèm Dead-Letter Queue xử lý lỗi. |
| **AWS IAM & SSM** | Execution Roles & Parameter Store | Phân quyền tối thiểu giữa các dịch vụ và lưu trữ bảo mật các khóa API bên ngoài. |

#### Các bước thực hiện

1. [Cấu hình Amazon DynamoDB](5.3.1-dynamodb/)
2. [Cấu hình Amazon S3](5.3.2-s3/)
3. [Cấu hình Amazon SQS](5.3.3-sqs/)
4. [Cấu hình AWS IAM Roles & SSM Parameter Store](5.3.4-iam-ssm/)