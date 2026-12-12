---
title: "Tuần 12: Làm chủ Bảo mật và Quản trị Đám mây trên AWS"
date: 2026-11-27
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu Tuần 12:

- Xây dựng nền tảng vững chắc về các mô hình bảo mật đám mây và khung quản trị trên AWS.
- Đào sâu kiến thức về AWS Identity and Access Management (IAM) cùng các cơ chế kiểm soát quyền truy cập chi tiết.
- Khám phá các dịch vụ bảo mật cốt lõi của AWS giúp bảo vệ hạ tầng đám mây và dữ liệu nhạy cảm.
- Phát triển kỹ năng giám sát, phát hiện và xử lý các mối đe dọa bảo mật trong môi trường AWS.
- Áp dụng các thực hành bảo mật tốt nhất (best practices) được khuyến nghị khi quản lý và kiểm toán tài nguyên đám mây.

### Các công việc cần triển khai trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 2 | - Ôn tập các trụ cột cốt lõi về bảo mật đám mây trên AWS. <br> - Phân tích các thực thể trong IAM bao gồm user, group, role và policy. <br> - Áp dụng nguyên tắc đặc quyền tối thiểu (least privilege) để hạn chế quyền truy cập dư thừa. | 30/11/2026 | 30/11/2026 | [IAM Workshop](https://000002.awsfcaj.com/) |
| Thứ 3 | - Tìm hiểu sâu về kiến trúc IAM policy và quản trị phân quyền tập trung. <br> - Nghiên cứu cơ chế kiểm soát truy cập dựa trên vai trò (RBAC) kết hợp với IAM permission boundaries. <br> - Xem xét các mô hình quản lý truy cập có khả năng mở rộng cho môi trường nhiều nhóm làm việc. | 01/12/2026 | 01/12/2026 | [IAM Permission Boundaries](https://000030.awsfcaj.com/) |
| Thứ 4 | - Tìm hiểu AWS Key Management Service (KMS) trong việc quản lý vòng đời khóa mã hóa. <br> - Nắm rõ cách thức hoạt động của khóa mã hóa trong quy trình bảo vệ dữ liệu trên đám mây. <br> - Ôn tập các khái niệm nền tảng về mã hóa dữ liệu khi lưu trữ (encryption at rest). <br> - Khám phá cách AWS KMS tích hợp liền mạch với Amazon S3 để bảo vệ các đối tượng lưu trữ. | 02/12/2026 | 02/12/2026 | [AWS KMS](https://000033.awsfcaj.com/) |
| Thứ 5 | - Nghiên cứu AWS Web Application Firewall (WAF) và cơ chế lọc yêu cầu dựa trên quy tắc tùy chỉnh. <br> - Hiểu cách chặn lưu lượng HTTP/HTTPS độc hại để bảo vệ ứng dụng web trước các lỗ hổng phổ biến. <br> - Hệ thống lại các nguyên tắc cơ bản về bảo mật ứng dụng web. | 03/12/2026 | 03/12/2026 | [AWS WAF](https://000026.awsfcaj.com/) |
| Thứ 6 | - Khám phá khả năng phát hiện mối đe dọa liên tục và quản lý trạng thái bảo mật qua Amazon GuardDuty và AWS Security Hub. <br> - Tìm hiểu cách phát hiện bất thường tự động và ưu tiên cảnh báo giúp tối ưu hóa quy trình ứng phó sự cố. <br> - Đánh giá lợi ích của việc giám sát bảo mật hợp nhất và tập trung. | 04/12/2026 | 04/12/2026 | [Amazon GuardDuty](https://000098.awsfcaj.com/) / [AWS Security Hub](https://000018.awsfcaj.com/) |
| Thứ 7 – Chủ nhật | - Ôn tập tổng thể các thực hành bảo mật tốt nhất trên AWS. <br> - Xâu chuỗi các kiến thức trọng tâm giữa quản trị IAM, mã hóa dữ liệu, lọc lưu lượng web và phát hiện mối đe dọa. <br> - Tổng hợp và ghi chép lại toàn bộ các nội dung kỹ thuật đã tích lũy trong tuần. | 05/12/2026 | 06/12/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |

### Kết quả đạt được Tuần 12:

- Củng cố kiến thức nền tảng về bảo mật và quản trị đám mây trên AWS.
- Hiểu rõ vai trò và cách vận hành thực tế của IAM user, group, role, policy cùng việc thực thi nguyên tắc đặc quyền tối thiểu.
- Nắm được cách ủy quyền truy cập an toàn thông qua các công cụ quản trị có cấu trúc như IAM permission boundaries.
- Hiểu cách AWS KMS điều phối khóa mã hóa để bảo vệ dữ liệu nhạy cảm khi lưu trữ trên các dịch vụ như Amazon S3.
- Nắm rõ cách AWS WAF bảo vệ ứng dụng web thông qua việc kiểm tra và lọc lưu lượng HTTP/HTTPS đầu vào.
- Làm quen với cơ chế phát hiện mối đe dọa liên tục và giám sát bảo mật tập trung thông qua Amazon GuardDuty và AWS Security Hub.
- Củng cố nhận thức về các thực hành bảo mật tốt nhất trên AWS và tầm quan trọng của việc chủ động giám sát tài nguyên đám mây.
