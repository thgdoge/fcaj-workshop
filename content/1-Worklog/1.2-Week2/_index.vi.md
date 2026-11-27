---
title: "Worklog Tuần 2"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

- Nắm vững vai trò và cơ chế hoạt động của AWS Identity and Access Management (IAM).
- Thành thạo cách khởi tạo và quản lý IAM Users, Groups, Roles và Policies.
- Hiểu rõ và vận dụng nguyên tắc cấp quyền tối thiểu (Principle of Least Privilege).
- Tìm hiểu các lớp bảo vệ tài khoản AWS gồm xác thực đa yếu tố (MFA) và quản lý Access Keys.
- Thực hành tạo người dùng, phân nhóm và thiết lập quyền truy cập chi tiết trên AWS IAM.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu tổng quan về dịch vụ AWS Identity and Access Management (IAM).<br>- Nghiên cứu cách IAM quản lý định danh và kiểm soát truy cập tới các tài nguyên AWS.<br>- Phân biệt rõ chức năng của IAM User, Group, Role và Policy. | 21/09/2026 | 21/09/2026 | [AWS IAM Workshop](https://000002.awsfcaj.com/) |
| 2 | - Tìm hiểu quy trình tạo và quản trị IAM Users.<br>- Thực hành khởi tạo IAM User và cấu hình thông tin đăng nhập.<br>- Nghiên cứu cách gom nhóm người dùng thông qua IAM Groups.<br>- Thực hành thêm người dùng vào nhóm và kiểm tra quyền kế thừa từ nhóm. | 21/09/2026 | 21/09/2026 | [AWS IAM Workshop](https://000002.awsfcaj.com/) |
| 2 | - Nghiên cứu cấu trúc JSON của IAM Policies.<br>- Phân tích chi tiết các thành phần `Effect`, `Action`, `Resource` và `Condition`.<br>- Thực hành gán policy cho IAM User và IAM Group.<br>- So sánh sự khác nhau giữa AWS managed policies và customer managed policies. | 21/09/2026 | 21/09/2026 | [AWS IAM Workshop](https://000002.awsfcaj.com/) |
| 2 | - Tìm hiểu IAM Roles và điểm khác biệt cốt lõi so với IAM Users.<br>- Nghiên cứu cơ chế dùng IAM Role để cấp quyền tạm thời giữa các dịch vụ AWS.<br>- Nắm vững nguyên tắc cấp quyền tối thiểu (Principle of Least Privilege). | 21/09/2026 | 21/09/2026 | [AWS IAM Workshop](https://000002.awsfcaj.com/) |
| 2 | - Tìm hiểu Multi-Factor Authentication (MFA) trong việc gia cố bảo mật tài khoản AWS.<br>- Đánh giá quy trình quản lý Access Keys và rủi ro khi lưu trữ thông tin xác thực dài hạn.<br>- Rà soát các khuyến nghị bảo mật IAM và kiểm tra lại quyền truy cập đã thiết lập. | 21/09/2026 | 21/09/2026 | [AWS IAM Workshop](https://000002.awsfcaj.com/)<br>[AWS MFA Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html) |

### Kết quả đạt được tuần 2:

Trong tuần thứ hai, mình tập trung nghiên cứu dịch vụ **AWS Identity and Access Management (IAM)** — thành phần cốt lõi đảm nhiệm việc quản lý danh tính và kiểm soát quyền truy cập trên toàn bộ hệ sinh thái AWS.

Trước hết, mình tìm hiểu cách IAM vận hành cơ chế xác thực và phân quyền, đồng thời phân biệt rõ vai trò của **IAM User, IAM Group, IAM Role và IAM Policy**. Việc nắm bắt mối liên kết giữa bốn thành phần này giúp mình hình dung rõ cách thiết kế hệ thống quản trị truy cập chặt chẽ cho hạ tầng đám mây.

Chuyển sang phần thực hành, mình tiến hành khởi tạo các IAM Users và sắp xếp vào từng IAM Groups tương ứng. Việc phân quyền theo nhóm giúp đơn giản hóa khâu quản trị, tránh tình trạng gán chính sách rời rạc cho từng tài khoản cá nhân. Song song đó, mình sử dụng IAM Policies để quy định cụ thể hành động nào được phép hoặc bị từ chối trên từng tài nguyên AWS.

Đối với **IAM Policies**, mình đi sâu phân tích cấu trúc tệp JSON cùng bốn thành phần trọng tâm gồm **`Effect`**, **`Action`**, **`Resource`** và **`Condition`**, qua đó hiểu cách viết điều kiện kiểm soát truy cập chính xác. Việc đối chiếu giữa **AWS managed policies** và **customer managed policies** cũng giúp mình xác định khi nào nên tận dụng bộ quy tắc có sẵn của AWS và khi nào cần tự định nghĩa chính sách riêng.

Một trọng tâm khác trong tuần là **IAM Roles** gắn liền với **nguyên tắc cấp quyền tối thiểu (Principle of Least Privilege)**. Quyền hạn chỉ nên giới hạn đúng trong phạm vi công việc yêu cầu nhằm giảm thiểu bề mặt tấn công; đồng thời, việc sử dụng IAM Role cho phép các dịch vụ AWS trao đổi dữ liệu qua thông tin xác thực tạm thời mà không cần nhúng khóa tĩnh của người dùng.

Cuối cùng, mình tìm hiểu các biện pháp tăng cường an toàn tài khoản thông qua **Multi-Factor Authentication (MFA)** và quản lý vòng đời **Access Keys** — nhấn mạnh tầm quan trọng của việc bảo vệ thông tin đăng nhập, hạn chế phát sinh khóa truy cập dài hạn không cần thiết và định kỳ rà soát lại quyền hạn đã cấp.

Khép lại tuần thực tập thứ hai, mình đã nắm vững nền tảng về quản trị danh tính và phân quyền trên AWS, tạo cơ sở bảo mật vững chắc cho quá trình triển khai các kiến trúc đám mây ở những tuần tiếp theo.