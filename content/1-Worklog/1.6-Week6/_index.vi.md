---
title: "Worklog Tuần 6"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

- Nắm vững vai trò và cơ chế điều phối lưu lượng của Elastic Load Balancing (ELB).
- Phân biệt các loại Load Balancer trên AWS, trọng tâm là Application Load Balancer (ALB).
- Hiểu rõ nguyên lý hoạt động của Target Groups và cơ chế kiểm tra sức khỏe Health Checks.
- Nắm bắt cơ chế tự động mở rộng và thu hẹp tài nguyên tính toán thông qua EC2 Auto Scaling.
- Tìm hiểu cách thiết lập Launch Templates và các chính sách Scaling Policies.
- Thực hành triển khai hệ thống EC2 tích hợp Application Load Balancer và Auto Scaling Group.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu tổng quan về Elastic Load Balancing (ELB) và cơ chế phân tán lưu lượng truy cập qua nhiều máy chủ.<br>- Khảo sát các dòng Load Balancer trên AWS cùng đặc điểm vận hành của từng loại.<br>- So sánh Application Load Balancer (ALB), Network Load Balancer (NLB) và Gateway Load Balancer (GWLB). | 19/10/2026 | 19/10/2026 | [AWS Auto Scaling & Load Balancing Workshop](https://000006.awsfcaj.com/) |
| 2 | - Nghiên cứu kiến trúc và luồng điều hướng yêu cầu của Application Load Balancer (ALB).<br>- Tìm hiểu vai trò của Listener, Listener Rules và Target Groups.<br>- Hiểu cách ALB tiếp nhận và định tuyến lưu lượng HTTP/HTTPS tới các EC2 Instances.<br>- Thực hành cấu hình Target Group và đăng ký các EC2 Instances làm Targets. | 19/10/2026 | 19/10/2026 | [AWS Auto Scaling & Load Balancing Workshop](https://000006.awsfcaj.com/) |
| 2 | - Tìm hiểu cơ chế kiểm tra sức khỏe Health Checks của Target Groups.<br>- Khảo sát các trạng thái hoạt động của từng Target được đăng ký.<br>- Hiểu cách Load Balancer phát hiện và cô lập các máy chủ gặp sự cố để tránh gián đoạn dịch vụ.<br>- Thực hành theo dõi trạng thái Health Check của các EC2 Instances. | 19/10/2026 | 19/10/2026 | [AWS Auto Scaling & Load Balancing Workshop](https://000006.awsfcaj.com/) |
| 2 | - Tìm hiểu tổng quan về dịch vụ EC2 Auto Scaling.<br>- Phân tích các tham số dung lượng của Auto Scaling Group gồm Minimum Capacity, Desired Capacity và Maximum Capacity.<br>- Nghiên cứu Launch Templates trong việc chuẩn hóa thông số khởi tạo EC2 Instances.<br>- Làm rõ mối liên kết giữa Auto Scaling Group và Load Balancer. | 19/10/2026 | 19/10/2026 | [AWS Auto Scaling & Load Balancing Workshop](https://000006.awsfcaj.com/) |
| 2 | - Khảo sát các loại Scaling Policies và ngưỡng chỉ số kích hoạt mở rộng hoặc thu hẹp tài nguyên.<br>- Tìm hiểu Target Tracking Scaling cùng các chỉ số giám sát liên quan.<br>- Thực hành kết hợp Auto Scaling Group với Application Load Balancer.<br>- Kiểm thử khả năng tự động co giãn số lượng máy chủ và phân phối lưu lượng khi tải thay đổi. | 19/10/2026 | 19/10/2026 | [AWS Auto Scaling & Load Balancing Workshop](https://000006.awsfcaj.com/) |

### Kết quả đạt được tuần 6:

Trong tuần thực tập thứ sáu, mình tập trung nghiên cứu **Elastic Load Balancing (ELB)** và **EC2 Auto Scaling** — hai dịch vụ nền tảng giúp phân phối lưu lượng đồng đều và tự động điều chỉnh năng lực tính toán theo nhu cầu thực tế trên AWS.

Trước tiên, mình tìm hiểu cách Elastic Load Balancing chia tải lưu lượng truy cập đến nhiều máy chủ backend nhằm loại bỏ điểm lỗi đơn lẻ. Việc đối chiếu giữa **Application Load Balancer (ALB)**, **Network Load Balancer (NLB)** và **Gateway Load Balancer (GWLB)** giúp mình phân biệt rõ tầng mạng hoạt động cũng như bài toán ứng dụng phù hợp cho từng loại.

Đi sâu vào **Application Load Balancer (ALB)**, mình nghiên cứu cơ chế xử lý lưu lượng HTTP/HTTPS ở tầng ứng dụng thông qua **Listener, Listener Rules và Target Groups**. Quá trình thực hành tạo Target Group và đăng ký các EC2 Instances giúp mình nắm vững cách ALB đánh giá quy tắc và chuyển tiếp yêu cầu tới đúng nhóm máy chủ đích.

Khía cạnh đảm bảo độ tin cậy dẫn tới nội dung về **Health Checks**. Hiểu rõ cách Target Group gửi các kiểm tra định kỳ để theo dõi tình trạng từng Target — và cách Load Balancer tự động ngắt lưu lượng tới các máy chủ không phản hồi cho đến khi phục hồi — cho thấy rõ vai trò của ELB trong việc nâng cao khả năng chịu lỗi của hệ thống.

Song song với cân bằng tải, mình tìm hiểu **EC2 Auto Scaling** cùng ba mốc quản lý dung lượng: **Minimum Capacity, Desired Capacity và Maximum Capacity**. Bên cạnh đó, việc nghiên cứu **Launch Templates** giúp mình hiểu cách đóng gói sẵn cấu hình mẫu (AMI, Instance Type, Key Pair, Security Group) để Auto Scaling Group có thể tự động khởi tạo thêm máy chủ đồng nhất mỗi khi cần mở rộng.

Cuối cùng, mình tìm hiểu **Scaling Policies**, trọng tâm là **Target Tracking Scaling**, để nắm cơ chế tự động tăng hoặc giảm số lượng máy chủ dựa trên chỉ số giám sát. Qua bài thực hành kết hợp Auto Scaling Group với Application Load Balancer, mình quan sát được cách các máy chủ mới tạo tự động gia nhập Target Group để gánh tải khi lưu lượng tăng và tự thu hồi khi tải giảm.

Khép lại tuần thứ sáu, mình đã nắm vững phương pháp xây dựng kiến trúc có khả năng cân bằng tải và tự động mở rộng linh hoạt trên AWS — tạo cơ sở quan trọng để triển khai các hệ thống đạt tính sẵn sàng cao trong những tuần tiếp theo.