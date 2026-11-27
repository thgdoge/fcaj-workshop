+++
title = "Worklog Tuần 10"
date = 2026-11-16
weight = 10
chapter = false
pre = "<b> 1.10. </b>"
+++

# Tuần 10: Tìm hiểu kiến trúc Serverless trên AWS

## 1. Mục tiêu công việc

- Nắm vững khái niệm Serverless Computing cùng những đặc trưng cốt lõi của mô hình điện toán phi máy chủ.
- Hiểu rõ vai trò của AWS Lambda trong việc thực thi mã nguồn hướng sự kiện mà không cần trực tiếp quản trị máy chủ.
- Thành thạo quy trình khởi tạo, cấu hình và vận hành các Lambda Functions.
- Tìm hiểu Amazon API Gateway và chức năng xây dựng, quản lý giao diện lập trình ứng dụng (API).
- Nắm bắt cách kết nối API Gateway với Lambda để tiếp nhận và xử lý yêu cầu từ người dùng.
- Nghiên cứu các nguồn kích hoạt (Triggers), phân quyền thực thi và cơ chế giám sát của Lambda.
- Khảo sát kiến trúc ứng dụng Serverless hoàn chỉnh kết hợp bộ ba Lambda, S3 và DynamoDB.

## 2. Công việc thực hiện

| STT | Nội dung công việc | Ngày bắt đầu | Ngày hoàn thành |
|---|---|---|---|
| 1 | Tìm hiểu nền tảng lý thuyết về Serverless Computing, nguyên lý vận hành và lợi ích mang lại trong phát triển ứng dụng đám mây. | 16/11/2026 | 16/11/2026 |
| 2 | Khảo sát dịch vụ AWS Lambda, bao gồm quy trình tạo Function, lựa chọn Runtime, khai báo Handler và các thông số cơ bản. | 16/11/2026 | 16/11/2026 |
| 3 | Nghiên cứu cơ chế thực thi của Lambda, IAM Execution Role, ngưỡng Timeout, cấu hình bộ nhớ và các giới hạn tài nguyên. | 16/11/2026 | 16/11/2026 |
| 4 | Tìm hiểu Amazon API Gateway, cấu trúc định tuyến cơ bản của API và cách thiết lập Endpoint tiếp nhận lưu lượng. | 16/11/2026 | 16/11/2026 |
| 5 | Nghiên cứu phương thức tích hợp API Gateway với AWS Lambda để xử lý yêu cầu HTTP và trả về phản hồi cho phía client. | 16/11/2026 | 16/11/2026 |
| 6 | Khảo sát các nguồn kích hoạt Lambda (Triggers), trọng tâm là yêu cầu đồng bộ từ API Gateway và sự kiện phát sinh từ Amazon S3. | 16/11/2026 | 16/11/2026 |
| 7 | Phân tích mô hình ứng dụng Serverless kết hợp Lambda, S3 và DynamoDB; tìm hiểu cách giám sát vận hành thông qua CloudWatch. | 16/11/2026 | 16/11/2026 |

## 3. Kết quả đạt được

- Nắm bắt rõ bản chất của mô hình Serverless Computing, trong đó nhà cung cấp đám mây đảm nhận toàn bộ việc quản lý hạ tầng máy chủ bên dưới.
- Hiểu rõ vai trò của **AWS Lambda** trong việc chạy mã nguồn theo sự kiện mà không phát sinh gánh nặng bảo trì máy chủ.
- Nắm vững các thành phần cấu thành một Lambda Function gồm Runtime, Handler, Execution Role, Timeout và Memory.
- Hiểu được chức năng của **Amazon API Gateway** trong việc khởi tạo và quản lý API giúp ứng dụng hoặc người dùng giao tiếp với hệ thống backend.
- Nắm rõ cơ chế phối hợp giữa API Gateway và Lambda để tiếp nhận yêu cầu HTTP, xử lý logic và trả kết quả phản hồi.
- Hiểu cách Lambda Function được kích hoạt linh hoạt từ nhiều nguồn sự kiện khác nhau như API Gateway và Amazon S3.
- Hình dung rõ bức tranh kiến trúc của một ứng dụng Serverless thực tế khi kết hợp Lambda, S3 và DynamoDB.
- Nắm được vai trò của **Amazon CloudWatch** trong việc thu thập Logs, Metrics và hỗ trợ khoanh vùng lỗi trong quá trình Lambda thực thi.

## 4. Tài liệu tham khảo

- [AWS Cloud Journey – Serverless với Lambda, S3 và DynamoDB](https://000078.awsfcaj.com/)
- [AWS Cloud Journey – Frontend và API Gateway](https://000079.awsfcaj.com/)
- [AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [Amazon API Gateway Documentation](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html)