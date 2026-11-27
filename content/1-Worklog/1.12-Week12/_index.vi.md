---
title: "Tuần 12: Tìm hiểu về bảo mật và quản trị trên AWS"
date: 2026-11-27
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12:

* Nắm vững các nguyên lý nền tảng về bảo mật và quản trị hệ thống trên AWS.
* Tìm hiểu sâu về AWS Identity and Access Management (IAM) cùng các cơ chế kiểm soát quyền truy cập.
* Hiểu rõ chức năng của các dịch vụ bảo mật AWS trong việc bảo vệ tài nguyên và dữ liệu đám mây.
* Nắm bắt phương pháp giám sát, phát hiện và ứng phó với các mối đe dọa bảo mật tiềm ẩn.
* Hệ thống hóa các thực hành bảo mật tốt nhất (security best practices) khi vận hành tài nguyên AWS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | - Ôn tập các kiến thức nền tảng về bảo mật trên đám mây AWS. <br> - Tìm hiểu chi tiết IAM users, groups, roles và policies. <br> - Nắm vững cách áp dụng nguyên tắc cấp quyền tối thiểu (Least Privilege). | 30/11/2026 | 30/11/2026 | [IAM Workshop](https://000002.awsfcaj.com/) |
| Thứ Ba | - Nghiên cứu thiết kế IAM policies và quản trị phân quyền chặt chẽ. <br> - Khám phá cơ chế kiểm soát truy cập dựa trên vai trò kết hợp với IAM permission boundaries. <br> - Rà soát các phương pháp quản lý quyền truy cập tiêu chuẩn. | 01/12/2026 | 01/12/2026 | [IAM Permission Boundaries](https://000030.awsfcaj.com/) |
| Thứ Tư | - Tìm hiểu dịch vụ quản lý khóa mã hóa AWS Key Management Service (KMS). <br> - Nghiên cứu vòng đời khóa mã hóa và quy trình bảo vệ dữ liệu. <br> - Nắm vững khái niệm cơ bản về mã hóa dữ liệu khi lưu trữ (encryption at rest). <br> - Hiểu cách AWS KMS tích hợp với Amazon S3 để mã hóa và bảo vệ dữ liệu lưu trữ. | 02/12/2026 | 02/12/2026 | [AWS KMS](https://000033.awsfcaj.com/) |
| Thứ Năm | - Tìm hiểu tường lửa ứng dụng web AWS Web Application Firewall (WAF). <br> - Hiểu cơ chế lọc và kiểm tra lưu lượng HTTP/HTTPS nhằm bảo vệ ứng dụng web. <br> - Khảo sát các khái niệm cốt lõi về phòng vệ tầng ứng dụng. | 03/12/2026 | 03/12/2026 | [AWS WAF](https://000026.awsfcaj.com/) |
| Thứ Sáu | - Tìm hiểu các dịch vụ giám sát an ninh và phát hiện mối đe dọa trên AWS gồm Amazon GuardDuty và AWS Security Hub. <br> - Nắm bắt cơ chế phát hiện bất thường và tổng hợp cảnh báo bảo mật. <br> - Hiểu rõ vai trò của việc giám sát bảo mật tập trung trên toàn hệ thống. | 04/12/2026 | 04/12/2026 | [Amazon GuardDuty](https://000098.awsfcaj.com/) / [AWS Security Hub](https://000018.awsfcaj.com/) |
| Thứ Bảy – Chủ Nhật | - Ôn tập tổng thể các phương pháp bảo mật tốt nhất trên AWS. <br> - Tổng hợp kiến thức xuyên suốt về quản trị IAM, mã hóa dữ liệu, bảo vệ ứng dụng web và phát hiện mối đe dọa. <br> - Hệ thống hóa toàn bộ nội dung kỹ thuật đã nghiên cứu trong tuần. | 05/12/2026 | 06/12/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |

### Kết quả đạt được tuần 12:

* Củng cố vững chắc nền tảng kiến thức về bảo mật và quản trị hạ tầng trên AWS.
* Nắm rõ vai trò của IAM users, groups, roles, policies cùng nguyên tắc cấp quyền tối thiểu (Least Privilege).
* Hiểu cách thiết lập kiểm soát phân quyền linh hoạt thông qua các cơ chế như permission boundaries.
* Nắm bắt vai trò của AWS KMS trong việc quản lý khóa mã hóa và bảo vệ dữ liệu lưu trữ.
* Hiểu cách AWS WAF bảo vệ ứng dụng web thông qua việc lọc lưu lượng truy cập độc hại.
* Làm quen với các dịch vụ giám sát an ninh và phát hiện mối đe dọa tập trung như Amazon GuardDuty và AWS Security Hub.
* Nâng cao nhận thức về các tiêu chuẩn bảo mật tốt nhất và tầm quan trọng của việc giám sát liên tục tài nguyên AWS.