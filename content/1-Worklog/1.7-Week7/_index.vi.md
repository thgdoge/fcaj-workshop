---
title = "Tuần 7: Tự động hóa Hạ tầng Đám mây với AWS CloudFormation"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu Tuần 7:

- **Nguyên lý Infrastructure as Code (IaC):** Nắm vững lợi ích vận hành của việc mô hình hóa hạ tầng bằng mã khai báo so với thao tác thủ công trên console.
- **Cấu trúc Template:** Thành thạo bố cục của một AWS CloudFormation template — bao gồm `Parameters`, `Resources`, `Outputs` và `Mappings` — dưới cả hai định dạng YAML và JSON.
- **Quản lý phụ thuộc tài nguyên:** Sử dụng các hàm nội tại (`Ref`, `Fn::GetAtt`) để truyền thuộc tính động và điều phối thứ tự khởi tạo giữa các tài nguyên liên kết.
- **Vòng đời & Triển khai Stack:** Thực hành triển khai, xem trước thay đổi qua Change Sets, xử lý lỗi rollback và dọn dẹp CloudFormation Stacks an toàn.

### Kế hoạch công việc trong tuần:

| Thứ | Trọng tâm & Hoạt động | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 2 | **Nền tảng IaC & AWS CloudFormation:**<br>- Tìm hiểu tư duy cốt lõi của Infrastructure as Code (IaC).<br>- So sánh phương pháp cấp phát hạ tầng bằng mã khai báo với cấu hình thủ công trên console.<br>- Khám phá cách AWS CloudFormation tự động hóa vòng đời tài nguyên. | 26/10/2026 | 26/10/2026 | https://000037.awsfcaj.com/ |
| Thứ 3 | **Cấu trúc & Cú pháp Template:**<br>- Phân tích bố cục chuẩn của một CloudFormation template (`Parameters`, `Resources`, `Outputs`, `Mappings`).<br>- Thực hành đọc và viết cú pháp template chuẩn xác bằng YAML và JSON.<br>- Nghiên cứu cách khai báo loại tài nguyên AWS và các thuộc tính bên trong khối `Resources`. | 27/10/2026 | 27/10/2026 | https://000037.awsfcaj.com/ |
| Thứ 4 | **Liên kết Phụ thuộc & Hàm nội tại:**<br>- Khai báo các tài nguyên AWS có mối liên hệ phụ thuộc lẫn nhau trong cùng một template.<br>- Áp dụng các hàm nội tại như `Ref` và `Fn::GetAtt` để truyền ID và thuộc tính động giữa các tài nguyên.<br>- Cấu hình `Parameters` để tái sử dụng template và định nghĩa `Outputs` để xuất các thông số quan trọng. | 28/10/2026 | 28/10/2026 | https://000037.awsfcaj.com/ |
| Thứ 5 | **Vận hành Stack & Change Sets:**<br>- Tìm hiểu toàn bộ vòng đời của CloudFormation Stack và ý nghĩa các trạng thái chuyển đổi.<br>- Thực hành cập nhật hạ tầng hiện có một cách an toàn thông qua bản sửa đổi template.<br>- Tạo và rà soát `Change Sets` để xem trước các thay đổi và đánh giá tác động trước khi thực thi. | 29/10/2026 | 29/10/2026 | https://000037.awsfcaj.com/ |
| Thứ 6 | **Lab Triển khai YAML Toàn trình:**<br>- Viết một CloudFormation template hoàn chỉnh bằng YAML để tự động khởi tạo các tài nguyên AWS mục tiêu.<br>- Khởi chạy Stack, theo dõi sự kiện triển khai và áp dụng các cập nhật cấu hình.<br>- Kiểm tra tài nguyên đã tạo, chẩn đoán lỗi rollback và xóa Stack gọn gàng sau khi hoàn tất bài lab. | 30/10/2026 | 30/10/2026 | https://000037.awsfcaj.com/ |

### Kết quả & Bài học trọng tâm:

- **Mô hình hóa hạ tầng nhất quán:** Hiểu rõ cách định nghĩa môi trường đám mây bằng mã nguồn giúp loại bỏ sai lệch cấu hình thủ công, dễ dàng quản lý phiên bản và tái lập toàn bộ hạ tầng một cách đồng nhất.
- **Thành thạo thiết kế Template:** Nắm vững vai trò của `Parameters`, `Resources`, `Outputs` và `Mappings` trên cả YAML lẫn JSON, giúp xây dựng các template linh hoạt và có tính tái sử dụng cao.
- **Liên kết tài nguyên động:** Làm chủ các hàm nội tại (`Ref` và `Fn::GetAtt`) để truyền giá trị thời gian chạy giữa các thành phần, giúp CloudFormation tự động xác định đúng thứ tự khởi tạo.
- **Quản trị Stack an toàn:** Biết cách theo dõi trạng thái chuyển đổi của Stack và tận dụng Change Sets để xem trước các thao tác thêm, sửa hoặc xóa trước khi áp dụng lên hệ thống đang vận hành.
- **Thực hành triển khai & dọn dẹp:** Tự viết và triển khai thành công các template YAML, xử lý sự cố rollback và thực hiện xóa Stack đúng quy trình để tránh phát sinh chi phí dư thừa.

Nhìn chung, Tuần 7 đã xây dựng nền tảng vững chắc về quản trị hạ tầng bằng mã khai báo với AWS CloudFormation — trang bị quy trình triển khai tự động và ổn định cho các kiến trúc đám mây phức tạp ở những học phần tiếp theo.