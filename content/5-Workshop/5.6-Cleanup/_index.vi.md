---
title : "Dọn dẹp tài nguyên & Kết luận"
date : 2026-11-27
weight : 6
chapter : false
pre : " <b> 5.6. </b> "
---

#### 1. Dọn dẹp tài nguyên AWS

Thực hiện xóa tài nguyên tại vùng **`ap-southeast-1`** theo đúng thứ tự phụ thuộc dưới đây để tránh lỗi ràng buộc và không phát sinh chi phí ngoài ý muốn:

1. **Gỡ SQS Triggers:** Mở `FastDetectWorker` và `FileDetectWorker` trong **AWS Lambda** → tab **Configuration** → **Triggers** → xóa các SQS Event Source Mapping.
2. **Xóa API Gateway & CloudFront:** Xóa HTTP API (`trust-check-http-api`) trong **Amazon API Gateway**. Nếu đã tạo bản phân phối **CloudFront** cho frontend, thực hiện Disable rồi Delete.
3. **Xóa các hàm AWS Lambda:** Xóa `IngestLambda`, `StatusLambda`, `FastDetectWorker` và `FileDetectWorker`.
4. **Xóa các hàng đợi Amazon SQS:** Xóa `phishing-fast-queue`, `phishing-file-queue` và `phishing-dlq`.
5. **Làm rỗng và xóa Amazon S3 Buckets:** Lần lượt chọn từng bucket (**Raw Uploads**, **Audit Logs** và **Frontend** nếu có), nhấn **Empty** để xóa hết đối tượng bên trong trước, sau đó nhấn **Delete**.
6. **Xóa các bảng Amazon DynamoDB:** Xóa `PhishingScanJobs` và `PhishingScanCache`.
7. **Xóa SSM Parameters, IAM Roles & CloudWatch Logs:**
   * Xóa các tham số API key trong **Systems Manager → Parameter Store**.
   * Xóa các IAM Execution Role/Policy đã tạo cho Lambda trong **AWS IAM**.
   * Xóa các nhóm log `/aws/lambda/*` trong **Amazon CloudWatch** để không tốn phí lưu trữ log.

---

#### 2. Kết luận

##### Thành tựu đạt được
* Xây dựng hoàn chỉnh **Trust Check** – nền tảng phát hiện lừa đảo đa định dạng hỗ trợ phân tích **URL**, **email** và **tệp tin**.
* Triển khai kiến trúc serverless hướng sự kiện trên AWS tách biệt rõ giữa tiếp nhận API, xử lý bất đồng bộ qua hàng đợi và lưu trữ bền vững.
* Thiết kế thang điểm **Trust Score (0–100)** kèm ba mức rủi ro (`SAFE`, `SUSPICIOUS`, `DANGEROUS`) và danh sách lý do dễ hiểu cho người dùng cuối.
* Xác minh chất lượng backend với **113 unit test tự động**, đồng thời tối ưu chi phí thông qua bộ nhớ đệm DynamoDB, tách worker và chính sách S3 Lifecycle.

##### Hạn chế hiện tại
* Chủ yếu dựa vào luật heuristic, phân tích tĩnh và dữ liệu uy tín bên ngoài nên có thể bỏ sót các chiến dịch lừa đảo mới tinh vi; điểm cao không đồng nghĩa an toàn tuyệt đối.
* Phụ thuộc một phần vào độ sẵn sàng, độ trễ và giới hạn tần suất của các API bên thứ ba.
* Mô-đun quét tệp mới dừng ở mức phân tích tĩnh, chưa tích hợp môi trường sandbox phân tích hành vi động.
* Cần kiểm thử tải ở quy mô lớn và đánh giá trên tập dữ liệu gán nhãn đủ rộng để tính các chỉ số định lượng như Precision, Recall, F1-score.

##### Hướng phát triển tương lai
* **Phát hiện mối đe dọa bằng AI/NLP:** Bổ sung mô hình học máy phân tích ngữ nghĩa email và đặc trưng URL nâng cao.
* **Sandbox phân tích tệp động:** Thực thi tệp đáng ngờ trong môi trường cô lập để giám sát hành vi mã độc.
* **Dashboard quản trị & Cảnh báo tự động:** Xây dựng trang thống kê xu hướng mối đe dọa và tích hợp **Amazon SNS/SES** gửi cảnh báo khi phát hiện rủi ro cao.
* **Kiểm thử hiệu năng & Đánh giá định lượng:** Thực hiện load testing toàn hệ thống và đo đạc độ chính xác trên bộ dữ liệu chuẩn.