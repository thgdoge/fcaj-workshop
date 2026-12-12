---
title: "Tuần 2: Tìm hiểu chuyên sâu về AWS IAM và Kiểm soát Truy cập"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu Tuần 2:

- Nắm vững chức năng cốt lõi và mô hình bảo mật của AWS Identity and Access Management (IAM).
- Thành thạo việc khởi tạo và quản trị IAM Users, Groups, Roles và Policies.
- Áp dụng Nguyên tắc Đặc quyền Tối thiểu (Principle of Least Privilege) nhằm hạn chế các quyền truy cập không cần thiết trên hạ tầng đám mây.
- Tăng cường bảo mật tài khoản AWS thông qua Xác thực Đa yếu tố (MFA) và quản lý Access Key đúng chuẩn.
- Tích lũy kinh nghiệm thực hành tạo danh tính, phân nhóm và cấp quyền chi tiết trong AWS IAM.

### Các công việc cần triển khai trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 2 | - Tìm hiểu các khái niệm nền tảng của AWS Identity and Access Management (IAM).<br>- Phân tích cách IAM xử lý xác thực (authentication) và phân quyền chi tiết (authorization) trên các dịch vụ AWS.<br>- Phân biệt rõ giữa IAM Users, Groups, Roles và Policies. | 21/09/2026 | 21/09/2026 | https://000002.awsfcaj.com/ |
| Thứ 3 | - Tìm hiểu quy trình khởi tạo và quản trị IAM Users.<br>- Thực hành tạo IAM Users và cấu hình thông tin đăng nhập AWS Console.<br>- Nghiên cứu cách quản lý quyền theo nhóm bằng IAM Groups.<br>- Thực hành thêm user vào group và kiểm tra các quyền được kế thừa. | 22/09/2026 | 22/09/2026 | https://000002.awsfcaj.com/ |
| Thứ 4 | - Tìm hiểu sâu về IAM Policies và cấu trúc tài liệu JSON.<br>- Phân tích các thành phần cốt lõi trong policy gồm `Effect`, `Action`, `Resource` và `Condition`.<br>- Thực hành gắn policy cho cả IAM Users và IAM Groups.<br>- So sánh giữa AWS managed policies và customer managed policies. | 23/09/2026 | 23/09/2026 | https://000002.awsfcaj.com/ |
| Thứ 5 | - Nghiên cứu IAM Roles và sự khác biệt so với IAM Users thông thường.<br>- Khám phá cách ủy quyền tạm thời giữa các dịch vụ thông qua IAM Roles.<br>- Tìm hiểu Nguyên tắc Đặc quyền Tối thiểu và vai trò của nó trong việc giảm thiểu rủi ro bảo mật. | 24/09/2026 | 24/09/2026 | https://000002.awsfcaj.com/ |
| Thứ 6 | - Tìm hiểu Xác thực Đa yếu tố (MFA) và cách nâng cao khả năng bảo vệ tài khoản AWS.<br>- Đánh giá quy trình quản lý vòng đời Access Key cùng các rủi ro của thông tin xác thực tĩnh, dài hạn.<br>- Ôn tập các thực hành bảo mật IAM tốt nhất và kiểm toán lại các quyền đã cấu hình. | 25/09/2026 | 25/09/2026 | https://000002.awsfcaj.com/<br>[AWS MFA Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html) |

### Kết quả đạt được Tuần 2:

Trong suốt tuần thứ hai, tôi tập trung tìm hiểu **AWS Identity and Access Management (IAM)** — dịch vụ nền tảng chịu trách nhiệm quản trị danh tính và kiểm soát quyền truy cập trên toàn bộ môi trường AWS.

Tôi bắt đầu bằng việc nghiên cứu cách IAM tách biệt giữa xác thực và phân quyền, làm rõ vai trò riêng biệt của **IAM Users, Groups, Roles và Policies**. Việc hiểu rõ cách bốn thành phần này phối hợp với nhau đã mang lại một khung tư duy mạch lạc để thiết kế hệ thống kiểm soát truy cập có cấu trúc.

Chuyển sang phần thực hành, tôi tiến hành tạo các IAM Users và sắp xếp chúng vào các IAM Groups. Việc quản lý quyền ở cấp độ nhóm thay vì gắn policy riêng lẻ cho từng tài khoản giúp tối ưu hóa quá trình vận hành và giảm thiểu sai lệch cấu hình. Tiếp đó, tôi thực hành định nghĩa các quyền cho phép và từ chối trên từng tài nguyên AWS cụ thể thông qua IAM Policies.

Để viết và đánh giá phân quyền chính xác, tôi đã phân tích cấu trúc JSON của IAM Policies, đặc biệt chú trọng vào các thành phần **`Effect`**, **`Action`**, **`Resource`** và **`Condition`**. Việc so sánh giữa **AWS managed policies** và **customer managed policies** cũng giúp tôi nắm rõ khi nào nên dùng mẫu dựng sẵn và khi nào cần tự xây dựng policy tùy chỉnh để kiểm soát chặt chẽ hơn.

Một trọng tâm quan trọng khác trong tuần là **IAM Roles** và **Nguyên tắc Đặc quyền Tối thiểu**. Thay vì cấp quyền quá rộng làm tăng bề mặt tấn công, quyền truy cập cần được giới hạn đúng với những gì tác vụ yêu cầu. Sử dụng IAM Roles cho phép các dịch vụ AWS nhận thông tin xác thực tạm thời một cách an toàn mà không cần nhúng khóa tĩnh của người dùng.

Cuối cùng, tôi đã ôn tập các biện pháp gia cố tài khoản xoay quanh **Xác thực Đa yếu tố (MFA)** và quản lý **Access Key** — qua đó củng cố tầm quan trọng của việc bảo vệ tài khoản root lẫn user, tránh sử dụng khóa dài hạn không cần thiết và thường xuyên rà soát quyền truy cập.

Kết thúc Tuần 2, tôi đã xây dựng được nền tảng vững chắc về quản trị danh tính và kiểm soát truy cập trên AWS, tạo tiền đề bảo mật thiết yếu cho việc triển khai các kiến trúc đám mây trong những tuần tiếp theo.