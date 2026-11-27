+++
title = "Worklog Tuần 9"
date = 2026-11-09
weight = 9
chapter = false
pre = "<b> 1.9. </b>"
+++

# Tuần 9: Giám sát và ghi nhật ký trên AWS

## 1. Mục tiêu công việc

- Nắm vững tầm quan trọng của giám sát (Monitoring) và ghi nhật ký (Logging) trong vận hành hệ thống AWS ổn định.
- Làm quen với Amazon CloudWatch cùng các thành phần trọng tâm gồm Metrics, Logs, Dashboards và Alarms.
- Hiểu cách ứng dụng CloudWatch để theo dõi trạng thái sức khỏe và hiệu năng tài nguyên AWS.
- Tìm hiểu Amazon SNS và cơ chế gửi cảnh báo tự động khi hệ thống vượt ngưỡng giám sát.
- Nghiên cứu AWS CloudTrail và vai trò kiểm toán, truy vết lịch sử thao tác trên tài khoản AWS.
- Phân biệt rõ phạm vi sử dụng giữa CloudWatch và CloudTrail.

## 2. Công việc thực hiện

| STT | Nội dung công việc | Ngày bắt đầu | Ngày hoàn thành |
|---|---|---|---|
| 1 | Tìm hiểu nguyên lý nền tảng về Monitoring và Logging cùng vai trò duy trì tính ổn định cho hạ tầng AWS. | 09/11/2026 | 09/11/2026 |
| 2 | Khảo sát Amazon CloudWatch và các nhóm chỉ số (Metrics) dùng để đo lường hiệu năng tài nguyên AWS. | 09/11/2026 | 09/11/2026 |
| 3 | Nghiên cứu CloudWatch Logs, cấu trúc phân cấp Log Groups, Log Streams và phương pháp tổ chức dữ liệu nhật ký. | 09/11/2026 | 09/11/2026 |
| 4 | Tìm hiểu CloudWatch Dashboards và cách trực quan hóa nhiều chỉ số giám sát trên cùng một màn hình tập trung. | 09/11/2026 | 09/11/2026 |
| 5 | Phân tích CloudWatch Alarms, cách thiết lập ngưỡng cảnh báo và kết hợp Amazon SNS để gửi thông báo tức thời. | 09/11/2026 | 09/11/2026 |
| 6 | Nghiên cứu AWS CloudTrail, Event History và cơ chế ghi lại toàn bộ lịch sử gọi API trên tài khoản AWS. | 09/11/2026 | 09/11/2026 |
| 7 | Đối chiếu mục đích sử dụng giữa CloudWatch và CloudTrail; tìm hiểu cách phối hợp hai dịch vụ trong giám sát vận hành và kiểm toán bảo mật. | 09/11/2026 | 09/11/2026 |

## 3. Kết quả đạt được

- Hiểu rõ giá trị của Monitoring và Logging trong việc theo dõi trạng thái, hiệu năng và hành vi hoạt động của hệ thống AWS.
- Nắm vững các thành phần cốt lõi của **Amazon CloudWatch**, bao gồm Metrics, Logs, Dashboards và Alarms.
- Hiểu cách **CloudWatch Logs** phân tách và quản lý dữ liệu nhật ký thông qua Log Groups và Log Streams.
- Nắm bắt công dụng của **CloudWatch Dashboards** trong việc tổng hợp và trực quan hóa các chỉ số vận hành quan trọng.
- Hiểu rõ cơ chế kích hoạt của **CloudWatch Alarms** và cách tích hợp **Amazon SNS** để gửi thông báo tự động khi chạm ngưỡng cảnh báo.
- Nắm được vai trò của **AWS CloudTrail** trong việc lưu vết lịch sử gọi API, phục vụ kiểm tra và truy vết thao tác trên tài khoản AWS.
- Phân định rõ ràng giữa CloudWatch (chuyên theo dõi hiệu năng, trạng thái tài nguyên và log ứng dụng) với CloudTrail (chuyên ghi nhận sự kiện API và lịch sử tác động tài khoản).
- Bổ sung kiến thức nền tảng về khả năng quan sát hệ thống (observability), phát hiện bất thường và hỗ trợ điều tra sự cố trên AWS.

## 4. Tài liệu tham khảo

- [AWS Cloud Journey – CloudWatch Workshop](https://000008.awsfcaj.com/)
- [Amazon CloudWatch Documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [Amazon SNS Documentation](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)
- [AWS CloudTrail User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)