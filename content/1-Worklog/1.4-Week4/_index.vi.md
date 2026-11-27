---
title: "Worklog Tuần 4"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

- Nắm vững kiến trúc tổng thể và chức năng lưu trữ đối tượng của Amazon Simple Storage Service (S3).
- Hiểu rõ các khái niệm nền tảng gồm Bucket, Object, Object Key, Prefix và Region.
- Thành thạo quy trình khởi tạo, quản trị và kiểm soát quyền truy cập vào S3 Bucket.
- Tìm hiểu các cơ chế bảo mật và bảo vệ dữ liệu như Bucket Policy, Block Public Access và Versioning.
- Nghiên cứu tính năng S3 Lifecycle Management nhằm tối ưu chi phí và quản lý vòng đời dữ liệu tự động.
- Thực hành tạo, bảo mật và cấu hình hoàn chỉnh S3 Bucket trên AWS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu tổng quan về Amazon S3 và vai trò lưu trữ đối tượng trên đám mây.<br>- Nắm vững các thành phần cốt lõi gồm Bucket, Object, Key và Region.<br>- Phân biệt đặc điểm của Amazon S3 với các dịch vụ lưu trữ khác trên AWS. | 05/10/2026 | 05/10/2026 | [Amazon S3 Workshop](https://000057.awsfcaj.com/) |
| 2 | - Nghiên cứu quy trình khởi tạo và quản lý S3 Bucket.<br>- Khảo sát các thông số cấu hình cơ bản khi tạo mới một Bucket.<br>- Thực hành tải lên, tải xuống và xóa Object trên giao diện quản lý.<br>- Tìm hiểu cách tổ chức dữ liệu khoa học bằng Object Key và Prefix. | 05/10/2026 | 05/10/2026 | [Amazon S3 Workshop](https://000057.awsfcaj.com/) |
| 2 | - Khảo sát các cơ chế kiểm soát quyền truy cập trên Amazon S3.<br>- Phân tích cú pháp JSON và cấu trúc của S3 Bucket Policy.<br>- Tìm hiểu chức năng Block Public Access cùng các thiết lập bảo vệ đi kèm.<br>- Đánh giá rủi ro an toàn thông tin khi cấu hình quyền công khai thiếu chặt chẽ. | 05/10/2026 | 05/10/2026 | [Amazon S3 Workshop](https://000057.awsfcaj.com/) |
| 2 | - Tìm hiểu tính năng S3 Versioning trong việc lưu giữ nhiều phiên bản của Object.<br>- Nghiên cứu cách khôi phục dữ liệu khi bị ghi đè hoặc xóa nhầm.<br>- Hiểu rõ cơ chế hoạt động của Delete Markers khi xóa đối tượng đã bật Versioning.<br>- Thực hành kích hoạt và kiểm thử Versioning cho S3 Bucket. | 05/10/2026 | 05/10/2026 | [Amazon S3 Workshop](https://000057.awsfcaj.com/) |
| 2 | - Nghiên cứu S3 Lifecycle Management và cách thiết lập quy tắc vòng đời dữ liệu.<br>- Tìm hiểu cơ chế tự động chuyển đổi Object giữa các lớp lưu trữ (Storage Classes).<br>- Nắm vững chính sách tự động xóa dữ liệu hết hạn theo mốc thời gian định trước.<br>- Thực hành cấu hình Lifecycle Rules và rà soát lại toàn bộ thiết lập của Bucket. | 05/10/2026 | 05/10/2026 | [Amazon S3 Workshop](https://000057.awsfcaj.com/) |

### Kết quả đạt được tuần 4:

Trong tuần thực tập thứ tư, mình tập trung nghiên cứu **Amazon Simple Storage Service (S3)** — dịch vụ lưu trữ đối tượng (Object Storage) chủ lực của AWS. Nội dung học tập và thực hành giúp mình hiểu rõ cách S3 lưu trữ, phân cấp và truy xuất dữ liệu phi cấu trúc một cách bền vững trên hạ tầng đám mây.

Trước tiên, mình làm rõ bốn khái niệm nền tảng của S3 gồm **Bucket, Object, Key và Region**. Việc nắm vững nguyên lý Bucket đóng vai trò không gian chứa cấp cao nhất, còn mỗi Object là một đơn vị dữ liệu được định danh duy nhất qua Object Key — kết hợp với cách lựa chọn Region phù hợp — giúp mình hình dung rõ cách tổ chức lưu trữ tối ưu về độ trễ và quản trị dữ liệu.

Tiếp nối phần lý thuyết, mình trực tiếp thực hành khởi tạo S3 Bucket và thao tác tải lên, tải xuống cũng như xóa bỏ Object. Đồng thời, mình tìm hiểu cách tận dụng **Object Key và Prefix** để mô phỏng cấu trúc thư mục logic, giúp việc phân loại và tìm kiếm dữ liệu trở nên gọn gàng, thuận tiện hơn.

Kiểm soát quyền truy cập là một nội dung trọng tâm khác trong tuần. Thông qua việc phân tích **Bucket Policy** dưới định dạng JSON cùng tính năng **Block Public Access**, mình nhận thức sâu sắc tầm quan trọng của việc thiết lập rào chắn phân quyền chặt chẽ nhằm ngăn ngừa nguy cơ rò rỉ hoặc công khai dữ liệu ngoài ý muốn.

Bên cạnh bảo mật truy cập, mình nghiên cứu cơ chế bảo vệ tính toàn vẹn dữ liệu với **S3 Versioning**. Tính năng này cho phép lưu lại toàn bộ lịch sử thay đổi của Object, kết hợp cùng cơ chế đánh dấu **Delete Markers** giúp khôi phục nhanh chóng các tệp tin bị sửa đổi hoặc xóa nhầm trong quá trình vận hành.

Cuối cùng, mình tìm hiểu **S3 Lifecycle Management** để tự động hóa vòng đời lưu trữ và tối ưu ngân sách. Việc thiết lập các **Lifecycle Rules** nhằm chuyển dịch tự động các Object ít truy cập sang những lớp lưu trữ tiết kiệm hơn hoặc xóa bỏ tệp tạm sau thời hạn quy định giúp kiểm soát chi phí lưu trữ dài hạn hiệu quả.

Khép lại tuần thứ tư, mình đã nắm vững kiến thức cốt lõi về Amazon S3 từ khâu tổ chức dữ liệu, phân quyền truy cập, quản lý phiên bản đến tự động hóa vòng đời lưu trữ — tạo hành trang cần thiết để tiếp cận các dịch vụ cơ sở dữ liệu và lưu trữ chuyên sâu hơn ở những tuần tiếp theo.