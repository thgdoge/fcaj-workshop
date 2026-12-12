---
title = "Tuần 3: Xây dựng Hạ tầng Mạng Đám mây với Amazon VPC"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu Tuần 3:

- Nắm vững kiến trúc và các khả năng kết nối mạng cốt lõi của Amazon Virtual Private Cloud (VPC).
- Hiểu rõ các thành phần nền tảng của VPC bao gồm CIDR blocks, Subnets, Route Tables và Internet Gateways.
- Phân biệt giữa Public Subnets và Private Subnets dựa trên cơ chế định tuyến và khả năng kết nối Internet.
- Phân tích các cơ chế lọc lưu lượng mạng sử dụng Security Groups (stateful) và Network ACLs (stateless).
- Tích lũy kinh nghiệm thực hành thiết kế, triển khai và kiểm thử một hệ thống mạng VPC cơ bản trên AWS.

### Các công việc cần triển khai trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 2 | - Tìm hiểu mục đích cốt lõi của Amazon Virtual Private Cloud (VPC).<br>- Nghiên cứu cách VPC cô lập các tài nguyên đám mây bên trong một mạng ảo riêng biệt về mặt logic.<br>- Hiểu ký hiệu CIDR và lên kế hoạch phân bổ dải địa chỉ IP không trùng lặp cho VPC. | 28/09/2026 | 28/09/2026 | https://000003.awsfcaj.com/ |
| Thứ 3 | - Tìm hiểu về Subnets và các chiến lược chia nhỏ dải CIDR của VPC thành các phân đoạn mạng nhỏ hơn.<br>- So sánh đặc điểm giữa Public Subnets và Private Subnets.<br>- Hiểu cách bố trí Subnets trên nhiều Availability Zones giúp nâng cao khả năng chịu lỗi. | 29/09/2026 | 29/09/2026 | https://000003.awsfcaj.com/ |
| Thứ 4 | - Nghiên cứu cách Route Tables điều hướng luồng gói tin giữa các tầng mạng.<br>- Tìm hiểu cách Internet Gateways (IGWs) cung cấp kết nối Internet bên ngoài cho VPC.<br>- Hệ thống hóa mối liên kết kiến trúc giữa Subnets, Route Tables và Internet Gateways. | 30/09/2026 | 30/09/2026 | https://000003.awsfcaj.com/ |
| Thứ 5 | - So sánh cơ chế kiểm soát truy cập mạng giữa Security Groups và Network ACLs (NACLs).<br>- Đối chiếu phạm vi áp dụng, cơ chế theo dõi trạng thái (stateful và stateless) và thứ tự đánh giá quy tắc.<br>- Ôn tập các thực hành tốt nhất khi cấu hình quy tắc lưu lượng Inbound và Outbound. | 01/10/2026 | 01/10/2026 | https://000003.awsfcaj.com/ |
| Thứ 6 | - Thực hành xây dựng và triển khai một custom VPC trên AWS.<br>- Khởi tạo các Public và Private Subnets phân bổ trên các Availability Zones phù hợp.<br>- Gắn Internet Gateway và cấu hình các Route Tables tùy chỉnh.<br>- Thiết lập Security Groups và Network ACLs.<br>- Kiểm tra cấu hình định tuyến và xác thực kết nối đầu cuối giữa các thành phần trong VPC. | 02/10/2026 | 02/10/2026 | https://000003.awsfcaj.com/ |

### Kết quả đạt được Tuần 3:

Trong suốt tuần thứ ba, tôi tập trung tìm hiểu **Amazon Virtual Private Cloud (VPC)** — dịch vụ mạng cốt lõi dùng để khởi tạo các mạng ảo cô lập trên AWS. Việc nghiên cứu VPC giúp tôi hiểu rõ cách các tài nguyên đám mây được gom nhóm về mặt logic, phân chia thành nhiều tầng và kiểm soát luồng giao tiếp một cách chặt chẽ.

Tôi bắt đầu bằng việc học cách phân bổ dải địa chỉ IP cho VPC thông qua ký hiệu **Classless Inter-Domain Routing (CIDR)**. Việc nắm vững tiền tố mạng và subnet mask giúp tôi lên kế hoạch các khối IP không chồng chéo — một bước quan trọng nhằm tránh xung đột địa chỉ khi mở rộng hoặc kết nối nhiều mạng về sau.

Tiếp theo, tôi nghiên cứu về **Subnets** và cách chia nhỏ không gian địa chỉ của VPC thành các phân đoạn nhỏ hơn. Cụ thể, tôi đã phân biệt rõ giữa **Public Subnets** và **Private Subnets** dựa trên bảng định tuyến và khả năng truy cập Internet, đồng thời tìm hiểu cách phân bổ Subnets trên nhiều **Availability Zones** để tăng cường khả năng chịu lỗi và tính sẵn sàng cao.

Định tuyến lưu lượng là một trọng tâm quan trọng khác trong tuần, xoay quanh **Route Tables** và **Internet Gateways (IGWs)**. Việc hiểu cách Route Tables điều hướng gói tin và cách Internet Gateway kết nối tài nguyên bên trong VPC với Internet công cộng đã giúp tôi nắm trọn mối liên hệ kiến trúc giữa VPC, Subnets, Route Tables và IGWs.

Về khía cạnh bảo mật mạng, tôi đã so sánh hai lớp lọc lưu lượng bổ trợ cho nhau là **Security Groups** và **Network ACLs (NACLs)**. Việc nắm rõ Security Groups hoạt động ở cấp độ tài nguyên với cơ chế theo dõi trạng thái (stateful), trong khi NACLs hoạt động ở ranh giới Subnet với cơ chế không lưu trạng thái (stateless), đã mang lại khung tư duy thực tế để thiết lập các quy tắc Inbound và Outbound chính xác.

Cuối cùng, tôi đã áp dụng toàn bộ lý thuyết vào thực hành bằng cách tự xây dựng một môi trường custom VPC trên AWS — khởi tạo Public và Private Subnets, gắn Internet Gateway, cấu hình Route Tables và áp dụng Security Groups cùng NACLs. Quá trình triển khai thực tế này giúp củng cố hiểu biết về cách từng thành phần mạng tương tác với nhau.

Kết thúc Tuần 3, tôi đã xây dựng được nền tảng vững chắc về kiến trúc mạng và kiểm soát lưu lượng trên AWS, tạo sự chuẩn bị thiết yếu để triển khai các hệ thống đám mây an toàn, bài bản và dễ mở rộng trong những tuần tiếp theo.