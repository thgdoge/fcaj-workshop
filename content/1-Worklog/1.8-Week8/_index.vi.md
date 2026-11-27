+++
title = "Worklog Tuần 8"
date = 2026-11-02
weight = 8
chapter = false
pre = "<b> 1.8. </b>"
+++

# Tuần 8: Tìm hiểu quy trình CI/CD trên AWS

## 1. Mục tiêu công việc

- Nắm vững bức tranh tổng quan về CI/CD (Continuous Integration và Continuous Delivery/Deployment).
- Hiểu rõ vai trò của CI/CD trong việc tự động hóa chu trình đóng gói, kiểm thử và phát hành phần mềm.
- Nghiên cứu bộ dịch vụ hỗ trợ CI/CD trên AWS gồm CodeCommit, CodeBuild, CodeDeploy và CodePipeline.
- Hiểu cách liên kết các dịch vụ riêng lẻ thành một luồng triển khai tự động xuyên suốt.
- Thực hành dựng pipeline theo tài liệu hướng dẫn và kiểm chứng quá trình vận hành thực tế.

## 2. Công việc thực hiện

| STT | Nội dung công việc | Ngày bắt đầu | Ngày hoàn thành |
|---|---|---|---|
| 1 | Tìm hiểu nền tảng lý thuyết về CI/CD và phân biệt rạch ròi giữa Continuous Integration, Continuous Delivery và Continuous Deployment. | 02/11/2026 | 02/11/2026 |
| 2 | Khảo sát AWS CodeCommit cùng chức năng lưu trữ, quản lý phiên bản mã nguồn dự án. | 02/11/2026 | 02/11/2026 |
| 3 | Tìm hiểu AWS CodeBuild, cấu trúc tiến trình build và cách định nghĩa kịch bản biên dịch qua tệp `buildspec.yml`. | 02/11/2026 | 02/11/2026 |
| 4 | Nghiên cứu AWS CodeDeploy và cơ chế tự động đưa ứng dụng lên các máy chủ Amazon EC2. | 02/11/2026 | 02/11/2026 |
| 5 | Tìm hiểu AWS CodePipeline và cách kết nối liền mạch ba giai đoạn Source, Build và Deploy thành một pipeline hoàn chỉnh. | 02/11/2026 | 02/11/2026 |
| 6 | Thực hành thiết lập pipeline triển khai ứng dụng lên EC2 theo hướng dẫn workshop; giám sát tiến trình chạy và xác minh kết quả. | 02/11/2026 | 02/11/2026 |
| 7 | Thực hành theo dõi trạng thái từng bước trong pipeline, đọc nhật ký lỗi và khoanh vùng nguyên nhân khi một giai đoạn gặp sự cố. | 02/11/2026 | 02/11/2026 |

## 3. Kết quả đạt được

- Nắm bắt rõ mục tiêu cốt lõi của CI/CD và giá trị của việc tự động hóa quy trình phát triển, kiểm thử cũng như phát hành ứng dụng.
- Phân định rõ chức năng của **AWS CodeCommit** trong quản lý mã nguồn, **AWS CodeBuild** trong đóng gói bản dựng và **AWS CodeDeploy** trong triển khai tự động.
- Hiểu cách **AWS CodePipeline** điều phối thứ tự thực thi và luồng dữ liệu giữa các giai đoạn của quy trình CI/CD.
- Nắm vững mối liên kết kỹ thuật giữa bộ bốn dịch vụ CodeCommit, CodeBuild, CodeDeploy và CodePipeline trong bài toán triển khai ứng dụng lên EC2.
- Biết cách giám sát trạng thái vận hành của pipeline, kiểm tra chi tiết từng giai đoạn và phân tích thông báo lỗi để hỗ trợ khắc phục sự cố.
- Củng cố kiến thức nền tảng về tự động hóa quy trình phát hành phần mềm trên hạ tầng AWS.

## 4. Tài liệu tham khảo

- [AWS Cloud Journey – Workshop CodePipeline triển khai ứng dụng lên EC2](https://000023.awsfcaj.com/)
- [AWS CodePipeline Documentation](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html)
- [AWS CodeBuild Documentation](https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html)
- [AWS CodeDeploy Documentation](https://docs.aws.amazon.com/codedeploy/latest/userguide/welcome.html)