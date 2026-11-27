---
title : "Ước tính & Tối ưu chi phí"
date : 2026-11-27
weight : 2
chapter : false
pre : " <b> 5.5.2. </b> "
---

#### 1. Giả định lưu lượng hàng tháng

Mô hình ước tính sơ bộ đánh giá triển khai quy mô nhỏ tại vùng **Asia Pacific (Singapore) – `ap-southeast-1`** phục vụ **10.000 lượt quét/tháng** (trung bình ~333 lượt/ngày):

| Thông số | Mức sử dụng ước tính/tháng |
| :--- | :--- |
| **AWS Region** | Asia Pacific (Singapore) – `ap-southeast-1` |
| **Tổng lượt quét** | 10.000 lượt/tháng (8.000 URL/Email + 2.000 File) |
| **Yêu cầu API Gateway** | 50.000 yêu cầu HTTP API/tháng (gửi quét + polling trạng thái) |
| **Lượt gọi AWS Lambda** | 60.000 lượt/tháng (~25.250 GB-giây, kiến trúc ARM64) |
| **Yêu cầu Amazon SQS** | 50.000 yêu cầu/tháng (gửi, nhận, xóa thông điệp) |
| **Lưu trữ Amazon S3** | Trung bình 2 GB |
| **Amazon CloudWatch Logs** | 1 GB dữ liệu log nạp vào/tháng |

---

#### 2. Bảng ước tính chi phí hạ tầng AWS hàng tháng

Các con số dưới đây tính theo đơn giá sử dụng cơ bản (với hai bảng DynamoDB cấu hình Provisioned mỗi bảng 5 RCU / 5 WCU), **chưa khấu trừ AWS Free Tier, credit khuyến mãi và thuế**:

| Dịch vụ AWS | Chi phí ước tính/tháng (USD) | Tỷ trọng |
| :--- | :--- | :--- |
| **Amazon DynamoDB** | $6,42 | 83,6% |
| **Amazon CloudWatch** | $0,73 | 9,5% |
| **AWS Lambda** | $0,35 | 4,6% |
| **Amazon S3** | $0,11 | 1,4% |
| **Amazon API Gateway** | $0,05 | 0,7% |
| **Amazon SQS** | $0,02 | 0,2% |
| **Tổng chi phí ước tính** | **$7,68** | **100%** |

> **Lưu ý về Free Tier & Credit:** Hạn mức AWS Free Tier và credit từ các chương trình đào tạo có thể giảm đáng kể số tiền thực trả ở quy mô nhỏ, nhưng vẫn cần đối chiếu định kỳ trên **AWS Cost Explorer** và **AWS Pricing Calculator**.

*(Tùy chọn: Chụp bổ sung ảnh AWS Pricing Calculator và Cost Explorer lưu tại `static/images/5-cost/pricing-calculator.png` và `static/images/5-cost/cost-explorer.png`.)*

---

#### 3. Các chiến lược tối ưu chi phí

1. **Chuyển DynamoDB sang chế độ On-Demand:** Do DynamoDB Provisioned chiếm tới **83,6%** tổng chi phí ước tính, chuyển sang **On-Demand** với tải nhỏ hoặc thất thường giúp loại bỏ chi phí công suất nhàn rỗi.
2. **Bộ nhớ đệm kết hợp TTL:** Tái sử dụng kết quả hợp lệ từ `PhishingScanCache` (TTL 24 giờ) giúp giảm số lần chạy Lambda, thao tác SQS và lượt gọi API threat intelligence ngoài.
3. **Kiến trúc Serverless & Tách tài nguyên Worker:** Phân tách `FastDetectWorker` (512 MB / 45s) với `FileDetectWorker` (1024 MB / 90s) kết hợp kiến trúc **ARM64** tối ưu hiệu năng trên giá thành mà không phải duy trì máy chủ chạy nền.
4. **Amazon S3 Lifecycle:** Tự động xóa các tệp tải lên tạm sau **1–7 ngày**, tránh phình dung lượng lưu trữ không cần thiết.
5. **Tối ưu HTTP API & Chu kỳ Polling:** Sử dụng HTTP API tiết kiệm hơn REST API và giữ chu kỳ kiểm tra trạng thái hợp lý (khoảng 2 giây) để hạn chế lượt gọi thừa tới API Gateway và `StatusLambda`.
6. **Giám sát ngân sách:** Cấu hình cảnh báo **AWS Budgets** và theo dõi **AWS Cost Explorer** để phát hiện sớm mọi chi phí bất thường.