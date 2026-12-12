+++
title = "Tuần 10: Xây dựng Ứng dụng Serverless Hướng sự kiện trên AWS"
date = 2026-11-16
weight = 10
chapter = false
pre = "<b> 1.10. </b>"
+++

# Tuần 10: Xây dựng Ứng dụng Serverless Hướng sự kiện trên AWS

## 1. Mục tiêu công việc

- **Nền tảng Serverless:** Nắm vững các nguyên lý cốt lõi của Điện toán Phi máy chủ (Serverless Computing) và cách mô hình thực thi hướng sự kiện loại bỏ nhu cầu quản trị máy chủ thủ công.
- **Cấu hình AWS Lambda:** Thành thạo vòng đời khởi tạo, cấu hình và phân quyền bảo mật cho các Lambda Functions.
- **Mở API với API Gateway:** Hiểu cách Amazon API Gateway cung cấp các điểm cuối HTTP được quản lý và điều hướng yêu cầu từ client đến hàm Lambda xử lý ở backend.
- **Kiến trúc Serverless toàn trình:** Phân tích các nguồn kích hoạt sự kiện, khả năng giám sát qua CloudWatch và mô hình ứng dụng hoàn chỉnh kết hợp Lambda, Amazon S3 và Amazon DynamoDB.

## 2. Các công việc đã thực hiện

| STT | Mô tả công việc | Ngày bắt đầu | Ngày hoàn thành |
|---|---|---|---|
| 1 | Tìm hiểu các khái niệm nền tảng của Serverless Computing, mô hình thực thi hướng sự kiện và ưu điểm vận hành trong kiến trúc đám mây hiện đại. | 16/11/2026 | 16/11/2026 |
| 2 | Nghiên cứu AWS Lambda cơ bản, bao gồm quy trình tạo Function, chọn Runtime, điểm khởi chạy Handler và các tham số cấu hình chính. | 17/11/2026 | 17/11/2026 |
| 3 | Phân tích môi trường thực thi của Lambda, IAM Execution Roles, giới hạn Timeout, phân bổ bộ nhớ và ngưỡng đồng thời (concurrency). | 17/11/2026 | 17/11/2026 |
| 4 | Khám phá Amazon API Gateway, cấu trúc định tuyến API và thiết lập endpoint để tiếp nhận yêu cầu từ bên ngoài. | 18/11/2026 | 18/11/2026 |
| 5 | Tìm hiểu cách tích hợp API Gateway với AWS Lambda để xử lý các yêu cầu HTTP đầu vào và trả về phản hồi có cấu trúc. | 19/11/2026 | 19/11/2026 |
| 6 | Nghiên cứu các nguồn kích hoạt sự kiện cho Lambda, so sánh giữa lời gọi đồng bộ qua API Gateway và sự kiện bất đồng bộ từ Amazon S3. | 19/11/2026 | 19/11/2026 |
| 7 | Hệ thống hóa kiến trúc Serverless hoàn chỉnh kết hợp Lambda, S3 và DynamoDB, đi kèm giám sát vận hành qua Amazon CloudWatch. | 20/11/2026 | 20/11/2026 |

## 3. Kết quả đạt được

- **Hiểu rõ mô hình Serverless:** Xây dựng nhận thức rõ ràng về cách Serverless Computing trừu tượng hóa việc cấp phát máy chủ, vá lỗi hệ điều hành và mở rộng hạ tầng cho nhà cung cấp đám mây.
- **Xử lý hướng sự kiện với Lambda:** Làm rõ vai trò của **AWS Lambda** trong việc thực thi logic nghiệp vụ phi trạng thái theo yêu cầu mà không cần quản lý máy ảo.
- **Thành thạo cấu hình Function:** Nắm vững các thành phần cốt lõi của một Lambda Function gồm Runtime, Handler, Execution Role, Timeout và Memory.
- **Cổng giao tiếp API được quản lý:** Hiểu cách **Amazon API Gateway** đóng vai trò cửa ngõ mở rộng linh hoạt, giúp ứng dụng frontend tương tác mượt mà với dịch vụ backend.
- **Tích hợp liền mạch API và Lambda:** Nắm được quy trình API Gateway điều hướng yêu cầu HTTP tới Lambda Function và chuyển tiếp phản hồi về phía người gọi.
- **Đa dạng nguồn kích hoạt sự kiện:** Nhận diện cách Lambda phản hồi nhiều loại sự kiện khác nhau, từ lời gọi API Gateway đồng bộ đến thông báo thay đổi đối tượng bất đồng bộ trên Amazon S3.
- **Bức tranh kiến trúc Serverless toàn diện:** Có cái nhìn tổng thể và mạch lạc về cách kết hợp Lambda, S3 và DynamoDB để xây dựng ứng dụng phi máy chủ hoàn chỉnh.
- **Khả năng quan sát thời gian chạy:** Hiểu cách **Amazon CloudWatch** tự động thu thập Logs và Metrics của Lambda để tối ưu hóa việc theo dõi hiệu năng và gỡ lỗi.

## 4. Tài liệu tham khảo

- https://000078.awsfcaj.com/
- https://000079.awsfcaj.com/
- https://docs.aws.amazon.com/lambda/latest/dg/welcome.html
- https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html