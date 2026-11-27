---
title: "Worklog Tuần 3"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

- Nắm vững kiến trúc tổng thể và chức năng cốt lõi của Amazon Virtual Private Cloud (VPC).
- Hiểu rõ vai trò của các thành phần mạng nền tảng gồm CIDR, Subnet, Route Table và Internet Gateway.
- Phân biệt rạch ròi giữa Public Subnet và Private Subnet dựa trên cơ chế định tuyến.
- Nắm bắt phương thức kiểm soát lưu lượng mạng thông qua Security Group và Network ACL (NACL).
- Thực hành thiết kế, khởi tạo và kiểm thử hạ tầng mạng VPC cơ bản trên AWS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu kiến trúc tổng quan của Amazon Virtual Private Cloud (VPC).<br>- Nghiên cứu cách VPC cô lập tài nguyên trong một môi trường mạng ảo riêng biệt trên AWS.<br>- Nắm vững ký pháp CIDR và cách quy hoạch dải địa chỉ IP phù hợp cho VPC. | 28/09/2026 | 28/09/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/) |
| 2 | - Tìm hiểu khái niệm Subnet và phương pháp chia nhỏ dải mạng VPC thành các phân vùng con.<br>- So sánh sự khác biệt giữa Public Subnet và Private Subnet.<br>- Hiểu ý nghĩa của việc lựa chọn Availability Zone khi triển khai Subnet. | 28/09/2026 | 28/09/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/) |
| 2 | - Nghiên cứu cơ chế điều hướng gói tin của Route Table.<br>- Tìm hiểu chức năng của Internet Gateway (IGW) trong việc kết nối VPC với Internet bên ngoài.<br>- Phân tích mối liên kết giữa Subnet, Route Table và Internet Gateway. | 28/09/2026 | 28/09/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/) |
| 2 | - Khảo sát hai lớp kiểm soát lưu lượng mạng là Security Group và Network ACL (NACL).<br>- Đối chiếu phạm vi tác động, cơ chế theo dõi trạng thái kết nối (stateful và stateless) cũng như thứ tự xử lý luật của hai công cụ.<br>- Nắm rõ cách thiết lập Inbound Rules và Outbound Rules. | 28/09/2026 | 28/09/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/) |
| 2 | - Thực hành khởi tạo một VPC hoàn chỉnh trên AWS.<br>- Tạo các Public Subnet và Private Subnet phân bổ theo từng Availability Zone phù hợp.<br>- Gắn Internet Gateway và cấu hình Route Table tương ứng.<br>- Thiết lập các quy tắc bảo mật trên Security Group và Network ACL.<br>- Kiểm tra cấu hình định tuyến và xác minh khả năng kết nối giữa các thành phần trong VPC. | 28/09/2026 | 28/09/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/) |

### Kết quả đạt được tuần 3:

Trong tuần thứ ba, mình tập trung nghiên cứu **Amazon Virtual Private Cloud (VPC)** — dịch vụ mạng cốt lõi cho phép khởi tạo môi trường mạng ảo cô lập trên AWS. Qua nội dung học tập, mình hiểu rõ cách tổ chức tài nguyên theo từng phân vùng mạng và kiểm soát luồng giao tiếp giữa các thành phần trong hệ thống đám mây.

Trước tiên, mình tìm hiểu cách quy hoạch dải địa chỉ IP cho VPC thông qua ký pháp **CIDR (Classless Inter-Domain Routing)**. Việc nắm vững ý nghĩa của địa chỉ mạng và subnet mask giúp mình biết cách chọn dải IP hợp lý, hạn chế xung đột địa chỉ khi mở rộng hoặc kết nối nhiều hệ thống về sau.

Tiếp đó, mình khảo sát khái niệm **Subnet** cùng phương pháp chia tách không gian mạng VPC thành nhiều mạng con. Trọng tâm của phần này là phân biệt **Public Subnet** và **Private Subnet** dựa trên bảng định tuyến và khả năng truy cập Internet, đồng thời hiểu được vai trò của việc phân bổ Subnet trên nhiều **Availability Zone** nhằm nâng cao tính sẵn sàng và khả năng chịu lỗi cho ứng dụng.

Một nội dung trọng tâm khác trong tuần là cơ chế điều hướng lưu lượng thông qua **Route Table** và **Internet Gateway (IGW)**. Việc phân tích cách Route Table quyết định đường đi của gói tin và cách Internet Gateway đóng vai trò cửa ngõ kết nối với Internet giúp mình xâu chuỗi mạch lạc mối quan hệ giữa VPC, Subnet, Route Table và IGW khi thiết kế hạ tầng.

Về khía cạnh bảo mật mạng, mình đối chiếu hai cơ chế kiểm soát truy cập quan trọng là **Security Group** và **Network ACL (NACL)**. Nắm rõ sự khác biệt giữa Security Group (hoạt động ở cấp tài nguyên và lưu trạng thái kết nối – stateful) với Network ACL (hoạt động ở cấp Subnet và không lưu trạng thái – stateless) giúp mình tự tin hơn khi thiết lập các quy tắc Inbound và Outbound.

Cuối cùng, mình trực tiếp thực hành dựng một hạ tầng VPC hoàn chỉnh trên AWS, từ khâu tạo VPC, phân chia Public/Private Subnet, gắn Internet Gateway cho đến cấu hình Route Table, Security Group và Network ACL. Quá trình thao tác thực tế giúp mình kết nối chặt chẽ lý thuyết với cách các thành phần mạng vận hành đồng bộ.

Khép lại tuần thực tập thứ ba, mình đã xây dựng được nền tảng vững chắc về thiết kế và quản trị mạng trên AWS, tạo tiền đề quan trọng để triển khai các kiến trúc đám mây an toàn và có khả năng mở rộng trong những tuần tiếp theo.