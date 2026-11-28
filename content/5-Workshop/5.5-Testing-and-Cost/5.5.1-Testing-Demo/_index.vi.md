---
title : "Kiểm thử & Minh họa hệ thống"
date : 2026-11-27
weight : 1
chapter : false
pre : " <b> 5.5.1. </b> "
---

#### 1. Các kịch bản kiểm thử chức năng

Thực thi 12 kịch bản kiểm thử sau để xác minh các chức năng quét cơ bản, bộ nhớ đệm DynamoDB, cơ chế polling trạng thái bất đồng bộ, kiểm tra đầu vào và xử lý lỗi khi dịch vụ ngoài gián đoạn.

| Mã TC | Kịch bản kiểm thử | Kết quả kỳ vọng | Trạng thái |
| :--- | :--- | :--- | :--- |
| **TC01** | Gửi một URL hợp lệ | Hoàn tất quét và trả về Trust Score cao (`SAFE`). | PASS / *Cập nhật* |
| **TC02** | Gửi một URL có dấu hiệu lừa đảo | Phát hiện dấu hiệu tên miền/từ khóa đáng ngờ và phân loại phù hợp. | PASS / *Cập nhật* |
| **TC03** | Gửi email chứa dấu hiệu lừa đảo | Phát hiện giả mạo tiêu đề, ngôn từ hối thúc và link độc hại kèm giải thích. | PASS / *Cập nhật* |
| **TC04** | Gửi một email bình thường | Hoàn tất phân tích và trả kết quả phù hợp với nội dung an toàn. | PASS / *Cập nhật* |
| **TC05** | Tải lên tệp kiểm thử đáng ngờ | Phân tích tĩnh (đuôi tệp lệch chữ ký thực, mã băm) và cảnh báo rủi ro. | PASS / *Cập nhật* |
| **TC06** | Tải lên tệp lành tính | Tải lên qua Presigned URL, hoàn tất phân tích tĩnh và trả kết quả an toàn. | PASS / *Cập nhật* |
| **TC07** | Tra cứu Job ID không hợp lệ/không tồn tại | Trả phản hồi lỗi có kiểm soát, không làm lộ thông tin nội bộ. | PASS / *Cập nhật* |
| **TC08** | Truy xuất một tác vụ đã hoàn tất | Trả về Trust Score, phân loại và chi tiết phát hiện đã lưu trên DynamoDB. | PASS / *Cập nhật* |
| **TC09** | Gửi lại đối tượng đã quét trước đó | Tái sử dụng kết quả hợp lệ từ `PhishingScanCache` trong thời hạn TTL. | PASS / *Cập nhật* |
| **TC10** | Gửi đầu vào sai định dạng hoặc không hỗ trợ | Từ chối đầu vào kèm thông báo kiểm tra hợp lệ phù hợp. | PASS / *Cập nhật* |
| **TC11** | Truy xuất tác vụ đang trong quá trình xử lý | Trả về trạng thái đang xử lý (`PENDING`), không báo hoàn tất sớm. | PASS / *Cập nhật* |
| **TC12** | Mô phỏng lỗi API threat intelligence bên ngoài | Xử lý lỗi an toàn, không kết luận sai rằng đối tượng an toàn. | PASS / *Cập nhật* |

---

#### 2. Kết quả phát hiện theo ba mức rủi ro

Scoring Engine quy đổi các dấu hiệu phát hiện thành ba mức phân loại: **SAFE – An toàn (80–100)**, **SUSPICIOUS – Đáng ngờ (50–79)** và **DANGEROUS – Nguy hiểm (0–49)**.

![Ba mức phân loại Trust Score](/images/3level.png)
**Hình 5.3. Ba mức phân loại Trust Score**

##### Kết quả quét URL
Kiểm tra `paypal-security-update-fake.com` trả về **Trust Score 45/100 (Nguy hiểm)** do tên miền chứa thương hiệu `"paypal"` không chính thức, xuất hiện từ khóa nhạy cảm (`login`, `update`, `security`), nhiều dấu gạch ngang và không dùng HTTPS.

![Kết quả phát hiện URL](/images/url-result.png)
**Hình 5.4. Kết quả phát hiện URL**

##### Kết quả quét Email
Kiểm tra mẫu email giả mạo Vietcombank trả về **Trust Score 0/100 (Nguy hiểm)** nhờ phát hiện giả mạo tên miền/tên hiển thị, vi phạm DMARC, SPF softfail, địa chỉ `Reply-To` lệch tên miền người gửi (`vcb-thongbao.xyz` ≠ `gmail-collector.net`), ngôn từ hối thúc (`trong 24h`, `cảnh báo bảo mật`) và liên kết đáng ngờ.

![Kết quả phát hiện Email](/images/email-result.png)
**Hình 5.5. Kết quả phát hiện Email**


##### Kết quả quét File
Tải lên tệp `hoa_don_thang_11.pdf` (91 bytes, SHA-256 `725b43496571e2eb35910e9cfa668649a59c4c3cb9066eb3fbd80e3b8ad964d2`, entropy `4.079`) trả về **Trust Score 55/100 (Đáng ngờ)** vì phân tích tĩnh phát hiện định dạng thực là **Windows PE Executable** đội lốt đuôi `.pdf`.

![Kết quả phát hiện File](/images/file-result.png)
**Hình 5.6. Kết quả phát hiện File**


---

#### 3. Minh họa luồng hoạt động đầu cuối (End-to-End Demo)

![Luồng quét đầu cuối từ gửi mẫu đến hiển thị kết quả](/images/e2e-flow.png)
**Hình 5.7. Luồng quét đầu cuối từ gửi mẫu đến hiển thị kết quả**


1. **Truy cập ứng dụng web:** Mở giao diện Trust Check và chọn loại nội dung muốn kiểm tra (**Link**, **Email** hoặc **File**).

![Giao diện trang chủ Trust Check](/images/demo-step1.png)
**Hình 5.8. Giao diện trang chủ Trust Check**


2. **Gửi mẫu kiểm tra:** Nhập đường dẫn mẫu `https://Googl3.com` rồi nhấn **Kiểm tra**. `IngestLambda` tạo job `PENDING` và đưa vào hàng đợi trong khi giao diện tự động polling `GET /scan/{job_id}`.

![Gửi mẫu URL kiểm tra trên giao diện](/images/demo-step2.png)
**Hình 5.9. Gửi mẫu URL kiểm tra trên giao diện**


3. **Xem kết quả hoàn tất:** Sau khi `FastDetectWorker` hoàn thành phân tích heuristic và đối chiếu VirusTotal, giao diện hiển thị **Trust Score 55/100 (Đáng ngờ)** kèm giải thích (chứa tên `"google"` không chính thức và 1 công cụ trên VirusTotal cảnh báo đáng ngờ).

![Kết quả phát hiện hoàn tất trên giao diện](/images/demo-step4.png)
**Hình 5.10. Kết quả phát hiện hoàn tất trên giao diện**


4. **Kiểm tra tài nguyên backend trên AWS:** Mở **Amazon DynamoDB** xác nhận bản ghi `COMPLETED` trong `PhishingScanJobs` và dữ liệu lưu trong `PhishingScanCache`, xem log thực thi trong **Amazon CloudWatch** và kiểm tra tệp/audit log trên **Amazon S3**.

#### Liên kết dự án & Minh chứng

* **Kho mã nguồn GitHub:** [https://github.com/thgdoge/AWS-Phishing-Detection](https://github.com/thgdoge/AWS-Phishing-Detection)
* **Ứng dụng đã triển khai:** *[Phishing.io.vn](https://phishing.io.vn/)*
* **Video minh họa:** *[Chèn đường dẫn video demo]*