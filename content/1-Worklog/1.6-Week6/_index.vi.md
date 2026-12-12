---
title = "Tuần 6: Tính sẵn sàng cao và Co giãn tự động với ELB & EC2 Auto Scaling"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu Tuần 6:

- **Phân phối lưu lượng:** Hiểu cách Elastic Load Balancing (ELB) điều phối tải đến các máy chủ backend và so sánh giữa ALB, NLB, GWLB.
- **Định tuyến Tầng 7 & Giám sát:** Nắm vững các thành phần của Application Load Balancer (ALB) gồm Listeners, Listener Rules, Target Groups và Health Checks.
- **Co giãn tài nguyên động:** Hiểu cách EC2 Auto Scaling tự động điều chỉnh năng lực tính toán thông qua Launch Templates và Scaling Policies.
- **Thực hành kiến trúc:** Triển khai và kiểm thử một hệ thống EC2 có khả năng chịu tải và tự động mở rộng, kết hợp giữa ALB và Auto Scaling Group.

### Kế hoạch công việc trong tuần:

| Thứ | Trọng tâm & Hoạt động | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 2 | **Nền tảng ELB & Các loại Load Balancer:**<br>- Tìm hiểu cách Elastic Load Balancing phân bổ lưu lượng truy cập đến nhiều máy chủ backend.<br>- Khảo sát các loại Load Balancer trên AWS cùng từng trường hợp sử dụng cụ thể.<br>- So sánh Application Load Balancer (ALB), Network Load Balancer (NLB) và Gateway Load Balancer (GWLB). | 19/10/2026 | 19/10/2026 | https://000006.awsfcaj.com/ |
| Thứ 3 | **Application Load Balancer (ALB):**<br>- Nghiên cứu kiến trúc ALB và quy trình định tuyến lưu lượng HTTP/HTTPS ở Tầng 7.<br>- Tìm hiểu Listeners, Listener Rules và Target Groups.<br>- Thực hành tạo Target Group và đăng ký các EC2 Instances làm target. | 20/10/2026 | 20/10/2026 | https://000006.awsfcaj.com/ |
| Thứ 4 | **Health Checks & Cơ chế dự phòng:**<br>- Tìm hiểu cách Target Group Health Checks kiểm tra định kỳ trạng thái sẵn sàng của backend.<br>- Xem xét các trạng thái sức khỏe (health states) và cơ chế tự động cô lập instance gặp sự cố.<br>- Thực hành kiểm tra trạng thái Health Check của các EC2 Instances đã đăng ký. | 21/10/2026 | 21/10/2026 | https://000006.awsfcaj.com/ |
| Thứ 5 | **EC2 Auto Scaling & Launch Templates:**<br>- Hiểu rõ các ngưỡng dung lượng của Auto Scaling Group (Minimum, Desired và Maximum Capacity).<br>- Khám phá Launch Templates để chuẩn hóa cấu hình khi khởi tạo EC2 instance.<br>- Hệ thống hóa cách Auto Scaling Group tích hợp với Elastic Load Balancer. | 22/10/2026 | 22/10/2026 | https://000006.awsfcaj.com/ |
| Thứ 6 | **Scaling Policies & Lab Tích hợp:**<br>- Nghiên cứu các chính sách co giãn dựa trên chỉ số, bao gồm Target Tracking Scaling và cảnh báo CloudWatch.<br>- Tích hợp Auto Scaling Group với Application Load Balancer.<br>- Kiểm thử khả năng tự động mở rộng (scale-out), thu hẹp (scale-in) và phân phối lưu lượng khi tải thay đổi. | 23/10/2026 | 23/10/2026 | https://000006.awsfcaj.com/ |

### Kết quả & Bài học trọng tâm:

- **Lựa chọn Load Balancer phù hợp:** Hiểu rõ sự khác biệt giữa ALB, NLB và GWLB ở các tầng khác nhau của mô hình OSI, giúp chọn đúng dịch vụ cân bằng tải cho từng giao thức và yêu cầu hiệu năng.
- **Làm chủ định tuyến Tầng 7:** Nắm vững cách ALB đánh giá lưu lượng HTTP/HTTPS qua Listeners và Listener Rules để chuyển tiếp chính xác đến các EC2 target trong Target Group.
- **Tăng cường khả năng chịu lỗi tự động:** Thấy rõ cách Target Group Health Checks giám sát liên tục và tự động ngừng điều hướng lưu lượng tới các instance lỗi, hạn chế tối đa gián đoạn dịch vụ.
- **Chuẩn hóa co giãn hạ tầng:** Biết cách dùng Launch Templates để đảm bảo cấu hình đồng nhất cho các máy chủ mới sinh ra, kết hợp cùng các ngưỡng Minimum, Desired và Maximum Capacity của Auto Scaling Group.
- **Kiến trúc co giãn toàn trình:** Tích hợp thành công Auto Scaling Group với ALB bằng Target Tracking Scaling, xác nhận các instance mới tự động đăng ký vào Target Group khi tải tăng đột biến và tự hủy gọn gàng khi nhu cầu giảm xuống.

Nhìn chung, Tuần 6 đã giúp tôi xây dựng nền tảng vững chắc trong việc thiết kế các hệ thống cân bằng tải và tự động co giãn trên AWS — yếu tố cốt lõi để duy trì tính sẵn sàng cao cho ứng dụng đám mây.