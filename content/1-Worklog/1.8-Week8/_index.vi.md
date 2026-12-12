+++
title = "Tuần 8: Xây dựng Quy trình CI/CD Tự động trên AWS"
date = 2026-11-02
weight = 8
chapter = false
pre = "<b> 1.8. </b>"
+++

# Tuần 8: Xây dựng Quy trình CI/CD Tự động trên AWS

## 1. Mục tiêu công việc

- **Khái niệm cốt lõi CI/CD:** Nắm vững nguyên lý của Continuous Integration, Continuous Delivery và Continuous Deployment, cùng cách chúng tối ưu hóa chu kỳ phát hành phần mềm.
- **Bộ công cụ AWS Developer Tools:** Hiểu rõ vai trò riêng biệt của AWS CodeCommit, CodeBuild, CodeDeploy và CodePipeline trong việc tự động hóa phân phối ứng dụng.
- **Tích hợp đầu cuối:** Nắm được cách kết nối các dịch vụ AWS riêng lẻ thành một quy trình phát hành tự động hoàn chỉnh hướng tới Amazon EC2.
- **Thực hành kiểm thử:** Xây dựng, vận hành và xử lý sự cố cho một pipeline CI/CD thực tế theo hướng dẫn workshop.

## 2. Các công việc đã thực hiện

| STT | Mô tả công việc | Ngày bắt đầu | Ngày hoàn thành |
|---|---|---|---|
| 1 | Tìm hiểu các khái niệm nền tảng của CI/CD và phân biệt giữa Continuous Integration, Continuous Delivery và Continuous Deployment. | 02/11/2026 | 02/11/2026 |
| 2 | Nghiên cứu AWS CodeCommit cùng vai trò lưu trữ mã nguồn, theo dõi phiên bản và quản lý repository. | 03/11/2026 | 03/11/2026 |
| 3 | Tìm hiểu AWS CodeBuild, môi trường build được quản lý và cách cấu hình các giai đoạn build thông qua tệp `buildspec.yml`. | 04/11/2026 | 04/11/2026 |
| 4 | Phân tích AWS CodeDeploy và quy trình triển khai ứng dụng tự động lên các máy chủ Amazon EC2. | 04/11/2026 | 04/11/2026 |
| 5 | Khám phá AWS CodePipeline và cách dịch vụ này điều phối các giai đoạn Source, Build và Deploy thành một luồng làm việc tự động. | 05/11/2026 | 05/11/2026 |
| 6 | Thực hành theo tài liệu lab để xây dựng pipeline CI/CD triển khai ứng dụng lên EC2, theo dõi quá trình chạy và kiểm tra kết quả. | 05/11/2026 | 05/11/2026 |
| 7 | Thực hành theo dõi trạng thái thực thi pipeline, kiểm tra log từng giai đoạn và chẩn đoán nguyên nhân gốc rễ khi có bước gặp lỗi. | 06/11/2026 | 06/11/2026 |

## 3. Kết quả đạt được

- **Nền tảng phân phối tự động:** Xây dựng tư duy rõ ràng về mục tiêu của CI/CD và cách tự động hóa các bước build, kiểm thử, phát hành giúp giảm thiểu sai sót thủ công.
- **Vai trò bộ công cụ CI/CD trên AWS:** Làm rõ trách nhiệm từng dịch vụ gồm **AWS CodeCommit** để quản lý mã nguồn, **AWS CodeBuild** để biên dịch và đóng gói artifact, và **AWS CodeDeploy** để tự động hóa việc triển khai ứng dụng.
- **Điều phối tập trung:** Hiểu cách **AWS CodePipeline** đóng vai trò điều phối trung tâm, kết nối liền mạch quá trình chuyển tiếp giữa các giai đoạn Source, Build và Deploy.
- **Kiến trúc Pipeline trên EC2:** Hệ thống hóa quy trình tích hợp đầu cuối giữa CodeCommit, CodeBuild, CodeDeploy và CodePipeline khi triển khai ứng dụng lên Amazon EC2.
- **Giám sát & Xử lý sự cố:** Tích lũy kinh nghiệm thực tế trong việc theo dõi tiến trình chạy pipeline, kiểm tra đầu ra của từng giai đoạn và đọc log lỗi để khắc phục sự cố triển khai.
- **Sẵn sàng cho Cloud DevOps:** Củng cố kiến thức nền tảng về quy trình phân phối phần mềm tự động trên môi trường đám mây AWS.

## 4. Tài liệu tham khảo

- https://000023.awsfcaj.com/
- https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html
- https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html
- https://docs.aws.amazon.com/codedeploy/latest/userguide/welcome.html