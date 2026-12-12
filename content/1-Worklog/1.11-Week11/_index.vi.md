+++
title = "Tuần 11: Đóng gói và Điều phối Ứng dụng Container với Docker và Amazon ECS"
date = 2026-11-23
weight = 11
chapter = false
pre = "<b> 1.11. </b>"
+++

# Tuần 11: Đóng gói và Điều phối Ứng dụng Container với Docker và Amazon ECS

## 1. Mục tiêu công việc

- **Nguyên lý Containerization:** Nắm vững cách đóng gói ứng dụng kèm các thư viện phụ thuộc để đảm bảo tính di động và thực thi đồng nhất trên mọi môi trường.
- **Quy trình làm việc với Docker:** Thành thạo các thành phần cốt lõi của Docker (Engine, Images, Containers, Dockerfiles) cùng vòng đời build và vận hành container.
- **Kho lưu trữ Image được quản lý:** Hiểu cách Amazon Elastic Container Registry (ECR) lưu trữ, quản lý phiên bản và bảo mật container image trên AWS.
- **Điều phối Container:** Khám phá Amazon Elastic Container Service (ECS) — gồm Clusters, Task Definitions, Tasks và Services — cùng quy trình triển khai hoàn chỉnh từ Docker qua ECR lên ECS.

## 2. Các công việc đã thực hiện

| STT | Mô tả công việc | Ngày bắt đầu | Ngày hoàn thành |
|---|---|---|---|
| 1 | Tìm hiểu các nguyên lý nền tảng của Containerization và so sánh kiến trúc container với Máy ảo (Virtual Machines) truyền thống. | 23/11/2026 | 23/11/2026 |
| 2 | Nghiên cứu hệ sinh thái Docker và các thành phần cốt lõi gồm Docker Engine, Docker Images, Containers và Dockerfiles. | 24/11/2026 | 24/11/2026 |
| 3 | Thực hành viết Dockerfiles, build Docker Images tùy chỉnh, khởi chạy Containers và quản lý vòng đời hoạt động của container. | 24/11/2026 | 24/11/2026 |
| 4 | Tìm hiểu Amazon ECR, các private repository và thực hành tốt nhất để lưu trữ, gắn thẻ (tagging) và bảo mật container image trên AWS. | 25/11/2026 | 25/11/2026 |
| 5 | Nghiên cứu Amazon ECS và các thành phần điều phối chính bao gồm Clusters, Task Definitions, Tasks và Services. | 26/11/2026 | 26/11/2026 |
| 6 | Hệ thống hóa quy trình tích hợp giữa Docker và Amazon ECR để gắn thẻ, đẩy (push) và chuẩn bị image cho các bản triển khai ECS. | 26/11/2026 | 26/11/2026 |
| 7 | Phân tích quy trình triển khai và vận hành đầu cuối các ứng dụng container trên Amazon ECS, bao gồm giám sát trạng thái Task và Service. | 27/11/2026 | 27/11/2026 |

## 3. Kết quả đạt được

- **Đóng gói ứng dụng linh hoạt:** Xây dựng hiểu biết rõ ràng về Containerization và cách đóng gói mã nguồn cùng môi trường phụ thuộc giúp loại bỏ sự sai lệch giữa các hệ thống.
- **So sánh Container và Máy ảo:** Phân biệt rõ ưu thế về kiến trúc và hiệu suất sử dụng tài nguyên của container cấp hệ điều hành so với Máy ảo chạy trên hypervisor.
- **Thành thạo Docker cốt lõi:** Làm rõ cách **Docker Engine**, **Docker Images**, **Containers** và **Dockerfiles** phối hợp xuyên suốt từ khâu tạo image, đóng gói đến thực thi.
- **Thực hành xây dựng Image:** Nắm vững quy trình viết Dockerfile, biên dịch Docker Image tùy chỉnh và khởi chạy các container cô lập trên máy cục bộ.
- **Quản trị Registry bảo mật:** Hiểu cách **Amazon ECR** hoạt động như một kho lưu trữ container riêng tư, tích hợp chặt chẽ với AWS IAM và ECS.
- **Điều phối với Amazon ECS:** Nắm vững kiến trúc **Amazon ECS** — gồm Clusters, Task Definitions, Tasks và Services — cùng cách chúng điều phối lịch chạy và duy trì tính sẵn sàng của container.
- **Pipeline Container toàn trình:** Xâu chuỗi trọn vẹn quy trình phân phối từ build Docker Image ở máy cục bộ, đẩy lên ECR cho đến vận hành dưới dạng Service được quản lý trên ECS.
- **Giám sát sức khỏe vận hành:** Nhận thức rõ tầm quan trọng của việc theo dõi trạng thái thực thi của Task và độ ổn định của Service trong quá trình vận hành liên tục.

## 4. Tài liệu tham khảo

- https://000015.awsfcaj.com/
- https://000016.awsfcaj.com/
- https://docs.docker.com/
- https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html
- https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html