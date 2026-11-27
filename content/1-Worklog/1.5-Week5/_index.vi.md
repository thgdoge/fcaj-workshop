---
title: "Worklog Tuần 5"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

- Nắm vững kiến trúc tổng thể và vai trò quản trị tự động của Amazon Relational Database Service (RDS).
- Tìm hiểu các hệ quản trị cơ sở dữ liệu (Database Engines) được Amazon RDS hỗ trợ.
- Thành thạo quy trình khởi tạo và cấu hình thông số cho một RDS DB Instance.
- Hiểu rõ cơ chế kết nối mạng, kiểm soát truy cập và bảo mật cơ sở dữ liệu trên đám mây.
- Nghiên cứu các tính năng sao lưu tự động, tạo snapshot và phục hồi dữ liệu theo mốc thời gian.
- Thực hành triển khai, kết nối và quản lý vòng đời cơ sở dữ liệu quan hệ trên AWS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu tổng quan về Amazon Relational Database Service (RDS) trong vận hành cơ sở dữ liệu đám mây.<br>- Khảo sát các Database Engines được hỗ trợ gồm MySQL, PostgreSQL, MariaDB và Microsoft SQL Server.<br>- So sánh mô hình quản lý trên Amazon RDS với việc tự cài đặt và vận hành database trên EC2. | 12/10/2026 | 12/10/2026 | [Amazon RDS Workshop](https://000005.awsfcaj.com/) |
| 2 | - Phân tích các thành phần cấu hình cốt lõi của một RDS DB Instance.<br>- Tìm hiểu DB Instance Class, Storage Type, Allocated Storage và Database Port.<br>- Nắm rõ tiêu chí lựa chọn Database Engine cùng phiên bản phù hợp.<br>- Đối chiếu hai mô hình triển khai Single-AZ và Multi-AZ. | 12/10/2026 | 12/10/2026 | [Amazon RDS Workshop](https://000005.awsfcaj.com/) |
| 2 | - Nghiên cứu phương thức kết nối tới RDS DB Instance.<br>- Hiểu rõ vai trò phối hợp của VPC, DB Subnet Group và Security Group trong việc kiểm soát luồng truy cập.<br>- Thiết lập Inbound Rules giới hạn nguồn kết nối tới Database Port.<br>- Thực hành kiểm tra kết nối từ máy khách hoặc ứng dụng tới cơ sở dữ liệu. | 12/10/2026 | 12/10/2026 | [Amazon RDS Workshop](https://000005.awsfcaj.com/) |
| 2 | - Khảo sát các tính năng sao lưu và khôi phục thảm họa của Amazon RDS.<br>- Phân biệt Automated Backups, Manual Snapshots và Point-in-Time Recovery (PITR).<br>- Tìm hiểu ý nghĩa của thiết lập Backup Retention Period.<br>- Đánh giá vai trò của sao lưu trong việc bảo toàn dữ liệu và duy trì tính liên tục của hệ thống. | 12/10/2026 | 12/10/2026 | [Amazon RDS Workshop](https://000005.awsfcaj.com/) |
| 2 | - Thực hành khởi tạo một RDS DB Instance trên AWS.<br>- Cấu hình Database Engine, Instance Class, Storage và thông số Connectivity.<br>- Kết nối tới cơ sở dữ liệu và kiểm thử hoạt động truy vấn.<br>- Thực hành điều chỉnh cấu hình, tạo Manual Snapshot và quản lý trạng thái DB Instance.<br>- Dừng hoặc xóa tài nguyên sau khi hoàn tất bài thực hành để tránh phát sinh chi phí ngoài ý muốn. | 12/10/2026 | 12/10/2026 | [Amazon RDS Workshop](https://000005.awsfcaj.com/) |

### Kết quả đạt được tuần 5:

Trong tuần thực tập thứ năm, mình tập trung nghiên cứu **Amazon Relational Database Service (RDS)** — dịch vụ cơ sở dữ liệu quan hệ được AWS quản lý toàn diện. Nội dung học tập và thực hành giúp mình thấy rõ cách RDS giảm tải đáng kể khối lượng công việc vận hành như cấp phát hạ tầng, vá lỗi phiên bản và bảo trì định kỳ so với việc tự cài đặt hệ quản trị cơ sở dữ liệu trên máy chủ EC2.

Trước tiên, mình khảo sát các hệ quản trị cơ sở dữ liệu phổ biến được RDS hỗ trợ gồm **MySQL, PostgreSQL, MariaDB và Microsoft SQL Server**. Việc đối chiếu giữa mô hình dịch vụ quản lý RDS và tự triển khai trên EC2 giúp mình hiểu rõ sự đánh đổi giữa quyền kiểm soát hệ điều hành và khả năng tự động hóa vận hành.

Tiếp đó, mình đi sâu phân tích các thông số cấu hình của một **RDS DB Instance** như **Instance Class, Storage Type, Allocated Storage và Database Port**. Khi so sánh hai kiến trúc triển khai **Single-AZ** và **Multi-AZ**, mình nắm được cơ chế đồng bộ dữ liệu dự phòng của Multi-AZ giúp nâng cao tính sẵn sàng và tự động chuyển đổi dự phòng (failover) khi xảy ra sự cố hạ tầng.

Cô lập mạng và kiểm soát truy cập là một trọng tâm quan trọng khác trong tuần. Thông qua việc tìm hiểu mối liên kết giữa **VPC, DB Subnet Group và Security Group**, mình củng cố nguyên tắc đặt cơ sở dữ liệu trong các subnet riêng tư và siết chặt **Inbound Rules** để chỉ cho phép những máy chủ ứng dụng hoặc máy khách hợp lệ kết nối tới Database Port.

Về khả năng bảo vệ và phục hồi dữ liệu, mình nghiên cứu ba cơ chế chính trên RDS gồm **Automated Backups, Manual Snapshots và Point-in-Time Recovery (PITR)**. Việc nắm rõ cách thiết lập **Backup Retention Period** quyết định khoảng thời gian có thể khôi phục giúp mình hình dung rõ phương án xây dựng chính sách sao lưu an toàn cho hệ thống thực tế.

Cuối cùng, mình trực tiếp thực hành khởi tạo một RDS DB Instance, kiểm thử kết nối từ client, thao tác tạo Manual Snapshot, chỉnh sửa cấu hình và dọn dẹp tài nguyên sau khi hoàn thành để tối ưu chi phí sử dụng.

Khép lại tuần thứ năm, mình đã nắm vững quy trình triển khai, bảo mật và vận hành cơ sở dữ liệu quan hệ trên AWS — tạo nền tảng dữ liệu vững chắc để xây dựng các kiến trúc ứng dụng hoàn chỉnh ở những tuần tiếp theo.