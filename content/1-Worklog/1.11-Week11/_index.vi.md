+++
title = "Worklog Tuần 11"
date = 2026-11-23
weight = 11
chapter = false
pre = "<b> 1.11. </b>"
+++

# Tuần 11: Tìm hiểu Containerization với Docker và AWS

## 1. Mục tiêu công việc

- Nắm vững khái niệm Containerization và vai trò của công nghệ container trong triển khai ứng dụng hiện đại.
- Hiểu rõ các thành phần nền tảng của Docker gồm Images, Containers, Dockerfile và Docker Engine.
- Thành thạo quy trình đóng gói Docker Image và khởi chạy, quản lý Container.
- Tìm hiểu Amazon Elastic Container Registry (ECR) trong việc lưu trữ và quản lý phiên bản Docker Images trên AWS.
- Nghiên cứu kiến trúc Amazon Elastic Container Service (ECS) cùng các thành phần cốt lõi như Clusters, Task Definitions, Tasks và Services.
- Khảo sát quy trình triển khai ứng dụng container hoàn chỉnh trên AWS thông qua sự kết hợp giữa Docker, ECR và ECS.

## 2. Công việc thực hiện

| STT | Nội dung công việc | Ngày bắt đầu | Ngày hoàn thành |
|---|---|---|---|
| 1 | Tìm hiểu nguyên lý nền tảng của Containerization và so sánh sự khác biệt kiến trúc giữa Container với máy ảo truyền thống (Virtual Machine – VM). | 23/11/2026 | 23/11/2026 |
| 2 | Khảo sát hệ sinh thái Docker cùng các thành phần chính gồm Docker Engine, Docker Image, Container và Dockerfile. | 23/11/2026 | 23/11/2026 |
| 3 | Nghiên cứu quy trình viết Dockerfile, đóng gói Docker Image, khởi chạy Container và thực hiện các thao tác quản trị vòng đời cơ bản. | 23/11/2026 | 23/11/2026 |
| 4 | Tìm hiểu dịch vụ Amazon ECR, cách tổ chức Repository và phương thức lưu trữ, quản lý Docker Images trên AWS. | 23/11/2026 | 23/11/2026 |
| 5 | Nghiên cứu Amazon ECS cùng các thành phần điều phối trọng tâm như Cluster, Task Definition, Task và Service. | 23/11/2026 | 23/11/2026 |
| 6 | Tìm hiểu quy trình phối hợp giữa Docker và Amazon ECR để gắn thẻ (tag), đẩy (push) và chuẩn bị Container Image sẵn sàng cho triển khai trên ECS. | 23/11/2026 | 23/11/2026 |
| 7 | Khảo sát quy trình triển khai và vận hành ứng dụng container trên Amazon ECS, bao gồm cách giám sát trạng thái hoạt động của Task và Service. | 23/11/2026 | 23/11/2026 |

## 3. Kết quả đạt được

- Hiểu rõ bản chất của Containerization và lợi ích khi đóng gói trọn vẹn mã nguồn ứng dụng cùng các thư viện phụ thuộc vào trong container.
- Phân biệt rạch ròi đặc điểm kiến trúc và mức độ tối ưu tài nguyên giữa Container và Virtual Machine.
- Nắm vững chức năng của **Docker Engine**, **Docker Image**, **Container** và **Dockerfile** trong toàn bộ chu trình xây dựng, đóng gói và chạy ứng dụng.
- Thành thạo quy trình khởi tạo Docker Image từ Dockerfile và chạy các Container độc lập từ Image đó.
- Hiểu được vai trò của **Amazon ECR** như một kho lưu trữ tập trung, an toàn cho các Container Images trên hạ tầng AWS.
- Nắm bắt kiến trúc tổng thể của **Amazon ECS** cùng mối liên kết vận hành giữa Cluster, Task Definition, Task và Service.
- Hình dung rõ luồng triển khai xuyên suốt từ khâu đóng gói Docker Image trên máy cục bộ, đẩy lên ECR cho đến khởi chạy ứng dụng trên ECS.
- Nhận thức rõ tầm quan trọng của việc theo dõi trạng thái Task và Service nhằm đảm bảo ứng dụng container vận hành ổn định.

## 4. Tài liệu tham khảo

- [AWS Cloud Journey – Docker Workshop](https://000015.awsfcaj.com/)
- [AWS Cloud Journey – Amazon ECS Workshop](https://000016.awsfcaj.com/)
- [Docker Documentation](https://docs.docker.com/)
- [Amazon ECR Documentation](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html)
- [Amazon ECS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)