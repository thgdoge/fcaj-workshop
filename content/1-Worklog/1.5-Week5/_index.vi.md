---
title = "Tuần 5: Quản trị Cơ sở Dữ liệu Quan hệ với Amazon RDS"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu Tuần 5:

- **Kiến trúc CSDL được quản lý:** Hiểu cách Amazon RDS đơn giản hóa việc triển khai, vận hành và mở rộng cơ sở dữ liệu quan hệ trên AWS.
- **Cấu hình Engine & Instance:** Khám phá các hệ quản trị CSDL được hỗ trợ và nắm vững các thông số khởi tạo quan trọng (Instance Classes, Storage, Multi-AZ).
- **Bảo mật mạng:** Áp dụng cô lập VPC, DB Subnet Groups và các quy tắc Security Group để bảo vệ điểm cuối cơ sở dữ liệu.
- **Sao lưu & Phục hồi:** Tận dụng Automated Backups, Manual Snapshots và Point-in-Time Recovery (PITR) nhằm đảm bảo độ bền vững dữ liệu.

### Kế hoạch công việc trong tuần:

| Thứ | Trọng tâm & Hoạt động | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 2 | **Nền tảng RDS & Database Engines:**<br>- Tìm hiểu vai trò của Amazon RDS trong quản trị CSDL quan hệ trên đám mây.<br>- Khảo sát các engine được hỗ trợ (MySQL, PostgreSQL, MariaDB, Microsoft SQL Server).<br>- So sánh giữa triển khai Amazon RDS được quản lý với tự cài đặt CSDL trên Amazon EC2. | 12/10/2026 | 12/10/2026 | https://000005.awsfcaj.com/ |
| Thứ 3 | **Cấu hình Instance & Tính sẵn sàng cao:**<br>- Phân tích DB Instance Classes, Storage Types, Allocated Storage và Database Ports.<br>- Tìm hiểu tiêu chí lựa chọn Database Engine và phiên bản phù hợp.<br>- So sánh mô hình triển khai Single-AZ và Multi-AZ. | 13/10/2026 | 13/10/2026 | https://000005.awsfcaj.com/ |
| Thứ 4 | **Mạng & Kiểm soát Truy cập:**<br>- Hệ thống hóa cách VPC, DB Subnet Groups và Security Groups kiểm soát kết nối CSDL.<br>- Cấu hình Inbound Rules để giới hạn lưu lượng truy cập chặt chẽ vào Database Port.<br>- Kiểm thử và xác thực kết nối từ client đến instance đang chạy. | 14/10/2026 | 14/10/2026 | https://000005.awsfcaj.com/ |
| Thứ 5 | **Sao lưu & Khôi phục sau thảm họa:**<br>- Phân biệt giữa Automated Backups, Manual Snapshots và Point-in-Time Recovery (PITR).<br>- Hiểu cách Backup Retention Period quy định khung thời gian khôi phục.<br>- Đánh giá vai trò của chính sách sao lưu trong việc đảm bảo độ bền dữ liệu và tính liên tục của hệ thống. | 15/10/2026 | 15/10/2026 | https://000005.awsfcaj.com/ |
| Thứ 6 | **Thực hành Triển khai & Dọn dẹp:**<br>- Khởi tạo một RDS DB Instance với cấu hình engine, instance class, lưu trữ và mạng tùy chỉnh.<br>- Kết nối vào CSDL và kiểm tra các thao tác đọc/ghi dữ liệu.<br>- Thực hành thay đổi thông số, tạo Manual Snapshots và dừng/xóa tài nguyên thử nghiệm để tránh phát sinh chi phí. | 16/10/2026 | 16/10/2026 | https://000005.awsfcaj.com/ |

### Kết quả & Bài học trọng tâm:

- **Giảm tải vận hành:** Thấy rõ cách Amazon RDS tự động hóa các tác vụ quản trị thường nhật — như cấp phát hạ tầng, cập nhật bản vá và bảo trì — giúp vận hành hiệu quả hơn nhiều so với tự quản lý CSDL trên EC2.
- **Thiết kế Tính sẵn sàng cao:** Nắm rõ cách lựa chọn cấu hình DB Instance và cách cơ chế đồng bộ standby của kiến trúc Multi-AZ tăng cường khả năng chịu lỗi cũng như tự động chuyển đổi dự phòng (failover) khi có sự cố hạ tầng.
- **Gia cố Bảo mật Mạng CSDL:** Củng cố thực hành tốt nhất trong việc đặt RDS instance bên trong private subnets thông qua DB Subnet Groups và giới hạn Inbound Rules của Security Group chỉ cho phép các tầng ứng dụng được ủy quyền truy cập.
- **Chiến lược Bảo vệ Dữ liệu:** Hiểu cách kết hợp Automated Backups, thời gian lưu trữ (Retention Period), Manual Snapshots và PITR để xây dựng phương án phục hồi dữ liệu đáng tin cậy.
- **Thực hành Toàn trình:** Triển khai, truy vấn, tạo snapshot và dọn dẹp thành công một RDS instance thực tế, rèn luyện thêm thói quen kiểm soát chi phí đám mây song song với kỹ năng kỹ thuật.

Nhìn chung, Tuần 5 đã xây dựng nền tảng vững chắc về triển khai, bảo mật và duy trì cơ sở dữ liệu quan hệ được quản lý trên AWS — hành trang thiết yếu để hỗ trợ các ứng dụng đám mây hướng dữ liệu ở những học phần tiếp theo.