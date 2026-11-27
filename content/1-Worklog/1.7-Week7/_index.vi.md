---
title: "Worklog Tuần 7"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

- Nắm vững khái niệm cốt lõi và vai trò của Infrastructure as Code (IaC) trong vận hành đám mây.
- Hiểu rõ chức năng của AWS CloudFormation trong việc tự động hóa khởi tạo và quản lý hạ tầng.
- Phân tích cấu trúc tổng thể cùng các thành phần chính của một CloudFormation Template.
- Thành thạo cú pháp YAML và JSON khi mô tả tài nguyên AWS.
- Nắm bắt quy trình khởi tạo, xem trước thay đổi, cập nhật và xóa bỏ CloudFormation Stacks.
- Thực hành triển khai và xử lý lỗi tài nguyên AWS thông qua CloudFormation.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu tư duy nền tảng của Infrastructure as Code (IaC).<br>- Phân tích lợi ích khi quản trị hạ tầng bằng mã nguồn thay cho thao tác cấu hình thủ công.<br>- Nghiên cứu vai trò của AWS CloudFormation trong tự động hóa cấp phát tài nguyên AWS.<br>- So sánh quy trình triển khai thủ công trên Console với phương pháp áp dụng IaC. | 26/10/2026 | 26/10/2026 | [AWS CloudFormation Workshop](https://000037.awsfcaj.com/) |
| 2 | - Khảo sát cấu trúc chuẩn của một CloudFormation Template.<br>- Nghiên cứu chức năng của các khối `Parameters`, `Resources`, `Outputs` và `Mappings`.<br>- Làm quen với cách viết và định dạng cú pháp YAML, JSON trong Template.<br>- Phân tích cách khai báo loại tài nguyên và thuộc tính đi kèm trong phần `Resources`. | 26/10/2026 | 26/10/2026 | [AWS CloudFormation Workshop](https://000037.awsfcaj.com/) |
| 2 | - Thực hành khai báo nhiều tài nguyên AWS có liên kết với nhau trong CloudFormation Template.<br>- Sử dụng các hàm nội tại như `Ref` và `Fn::GetAtt` để tham chiếu giá trị và thuộc tính giữa các tài nguyên.<br>- Thiết lập `Parameters` giúp tái sử dụng Template với nhiều bộ tham số đầu vào.<br>- Khai báo `Outputs` nhằm xuất ra các thông tin cần thiết sau khi triển khai Stack. | 26/10/2026 | 26/10/2026 | [AWS CloudFormation Workshop](https://000037.awsfcaj.com/) |
| 2 | - Tìm hiểu vòng đời khởi tạo và quản trị CloudFormation Stacks.<br>- Theo dõi và giải mã các trạng thái chuyển đổi của Stack khi tạo mới, cập nhật hoặc rollback.<br>- Nghiên cứu quy trình cập nhật hạ tầng hiện có thông qua phiên bản Template mới.<br>- Sử dụng `Change Sets` để xem trước toàn bộ thay đổi và đánh giá tác động trước khi thực thi. | 26/10/2026 | 26/10/2026 | [AWS CloudFormation Workshop](https://000037.awsfcaj.com/) |
| 2 | - Thực hành biên soạn CloudFormation Template hoàn chỉnh bằng cú pháp YAML.<br>- Triển khai tự động các tài nguyên AWS mục tiêu thông qua CloudFormation.<br>- Thực hành khởi tạo Stack, giám sát tiến trình triển khai và cập nhật cấu hình.<br>- Kiểm tra tài nguyên sau khởi tạo và tìm hiểu cách khoanh vùng, khắc phục lỗi triển khai.<br>- Thực hiện xóa Stack để thu hồi tài nguyên gọn gàng sau khi hoàn tất bài lab. | 26/10/2026 | 26/10/2026 | [AWS CloudFormation Workshop](https://000037.awsfcaj.com/) |

### Kết quả đạt được tuần 7:

Trong tuần thực tập thứ bảy, mình tập trung nghiên cứu **Infrastructure as Code (IaC)** và **AWS CloudFormation** — dịch vụ cho phép mô hình hóa, cấp phát và quản lý toàn bộ tài nguyên AWS tự động thông qua các tệp Template khai báo.

Trước hết, mình tìm hiểu triết lý cốt lõi của Infrastructure as Code cùng những giá trị thực tiễn mà phương pháp này mang lại. Thay vì phải thao tác thủ công từng bước trên giao diện quản lý dễ phát sinh sai sót, việc định nghĩa hạ tầng bằng mã nguồn đảm bảo tính nhất quán cao giữa các môi trường, dễ dàng kiểm soát phiên bản và cho phép tái sử dụng cấu hình nhanh chóng.

Tiếp nối phần nền tảng, mình đi sâu phân tích cấu trúc của **CloudFormation Template** với bốn thành phần trọng tâm gồm **`Parameters`**, **`Resources`**, **`Outputs`** và **`Mappings`**. Việc nắm rõ cách `Resources` định nghĩa hạ tầng đích, `Parameters` truyền linh hoạt dữ liệu đầu vào lúc chạy và `Outputs` hiển thị thông tin kết quả sau triển khai — song song với việc sử dụng thành thạo cú pháp **YAML** và **JSON** — giúp mình tự tin hơn khi thiết kế các mẫu triển khai chuẩn hóa.

Xử lý sự phụ thuộc giữa các thành phần hạ tầng là một nội dung quan trọng khác trong tuần. Thông qua việc vận dụng các hàm nội tại như **`Ref`** và **`Fn::GetAtt`**, mình hiểu cách truy xuất mã định danh và thuộc tính động giữa các tài nguyên khai báo trong cùng Template, giúp CloudFormation tự động xác định thứ tự khởi tạo chính xác.

Bên cạnh khâu viết Template, mình nghiên cứu quy trình vận hành thực tế thông qua **CloudFormation Stacks**. Việc theo dõi các trạng thái hoạt động của Stack, cập nhật cấu hình bằng Template mới và sử dụng **Change Sets** để kiểm tra trước mọi thay đổi thêm, sửa hoặc xóa trước khi áp dụng cho thấy rõ vai trò của IaC trong việc giảm thiểu rủi ro gián đoạn hệ thống đang chạy.

Cuối cùng, mình trực tiếp thực hành viết CloudFormation Template bằng YAML để triển khai tài nguyên AWS, giám sát sự kiện khởi tạo Stack, phân tích nguyên nhân khi gặp lỗi cấu hình và xóa Stack để dọn dẹp tài nguyên sau khi hoàn thành bài thực hành.

Khép lại tuần thứ bảy, mình đã nắm vững phương pháp quản trị hạ tầng bằng mã nguồn với AWS CloudFormation — tạo nền tảng quan trọng giúp nâng cao tính đồng bộ, khả năng tái sử dụng và hiệu quả vận hành cho các kiến trúc đám mây ở những tuần tiếp theo.