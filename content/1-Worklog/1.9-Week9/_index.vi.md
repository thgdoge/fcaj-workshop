+++
title = "Tuần 9: Giám sát và Ghi nhật ký Hệ thống với CloudWatch và CloudTrail"
date = 2026-11-09
weight = 9
chapter = false
pre = "<b> 1.9. </b>"
+++

# Tuần 9: Giám sát và Ghi nhật ký Hệ thống với CloudWatch và CloudTrail

## 1. Mục tiêu công việc

- **Nền tảng khả năng quan sát (Observability):** Hiểu tầm quan trọng của việc giám sát liên tục và thu thập log tập trung trong vận hành hệ thống AWS ổn định.
- **Bộ công cụ Amazon CloudWatch:** Nắm vững các thành phần cốt lõi của CloudWatch — gồm Metrics, Logs, Dashboards và Alarms — để theo dõi sức khỏe và hiệu năng tài nguyên.
- **Cảnh báo tự động:** Tìm hiểu cách CloudWatch Alarms tích hợp với Amazon SNS để gửi thông báo sự cố theo thời gian thực.
- **Quản trị & Kiểm toán API:** Nghiên cứu AWS CloudTrail trong việc ghi lại lịch sử gọi API cấp tài khoản và phân biệt phạm vi hoạt động với CloudWatch.

## 2. Các công việc đã thực hiện

| STT | Mô tả công việc | Ngày bắt đầu | Ngày hoàn thành |
|---|---|---|---|
| 1 | Tìm hiểu các nguyên lý nền tảng về Monitoring và Logging cùng cách chúng duy trì tính ổn định vận hành trên AWS. | 09/11/2026 | 09/11/2026 |
| 2 | Nghiên cứu Amazon CloudWatch và các không gian tên chỉ số (metric namespaces) dùng để đo lường mức sử dụng tài nguyên AWS. | 10/11/2026 | 10/11/2026 |
| 3 | Tìm hiểu sâu về CloudWatch Logs, Log Groups và Log Streams để nắm cách cấu trúc và truy vấn nhật ký hệ thống lẫn ứng dụng. | 10/11/2026 | 10/11/2026 |
| 4 | Phân tích CloudWatch Dashboards và cách tổng hợp các chỉ số hiệu năng quan trọng thành giao diện trực quan thống nhất. | 11/11/2026 | 11/11/2026 |
| 5 | Nghiên cứu CloudWatch Alarms, điều kiện ngưỡng cảnh báo và cơ chế tích hợp với Amazon SNS để gửi thông báo tự động. | 12/11/2026 | 12/11/2026 |
| 6 | Tìm hiểu AWS CloudTrail, Event History và cách ghi nhận nhật ký các lệnh gọi API quản trị trên toàn tài khoản AWS. | 12/11/2026 | 12/11/2026 |
| 7 | So sánh phạm vi ứng dụng của CloudWatch và CloudTrail, phân tích cách hai dịch vụ bổ trợ cho nhau trong giám sát vận hành và kiểm toán bảo mật. | 13/11/2026 | 13/11/2026 |

## 3. Kết quả đạt được

- **Khả năng quan sát hệ thống:** Xây dựng tư duy rõ ràng về cách giám sát và ghi log giúp theo dõi sức khỏe hạ tầng, xu hướng hiệu năng và hành vi thực thi trên AWS.
- **Kiến trúc cốt lõi của CloudWatch:** Nắm vững các thành phần nền tảng của **Amazon CloudWatch**, bao gồm Metrics, Logs, Dashboards và Alarms.
- **Quản lý Log có cấu trúc:** Hiểu cách **CloudWatch Logs** sắp xếp các Log Streams bên trong từng Log Group logic để tối ưu hóa việc tìm kiếm và chính sách lưu trữ.
- **Bảng điều khiển tập trung:** Biết cách sử dụng **CloudWatch Dashboards** để hợp nhất chỉ số từ nhiều dịch vụ vào một màn hình giám sát tổng quan.
- **Quy trình cảnh báo chủ động:** Hiểu cách **CloudWatch Alarms** đánh giá các vi phạm ngưỡng và kích hoạt **Amazon SNS** topics để thông báo kịp thời cho đội ngũ vận hành.
- **Kiểm toán API toàn tài khoản:** Làm rõ vai trò của **AWS CloudTrail** trong việc lưu giữ lịch sử gọi API nhằm phục vụ điều tra bảo mật, tuân thủ và quản trị.
- **Phân biệt CloudWatch và CloudTrail:** Phân tách rõ ràng giữa CloudWatch (tập trung vào chỉ số vận hành, sức khỏe tài nguyên và log thời gian chạy) với CloudTrail (tập trung vào kiểm toán API và theo dõi hoạt động người dùng/dịch vụ).
- **Sẵn sàng xử lý sự cố:** Củng cố kỹ năng nền tảng về giám sát đám mây, phát hiện bất thường và phân tích nguyên nhân gốc rễ.

## 4. Tài liệu tham khảo

- https://000008.awsfcaj.com/
- https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html
- https://docs.aws.amazon.com/sns/latest/dg/welcome.html
- https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html
