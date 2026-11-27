---
title: "Blog 3"
date: 2026-11-04
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Blog 3 – Khi AI Trở Thành "Điều Tra Viên" An Ninh Mạng: Tìm Hiểu Amazon GuardDuty Investigation Agent

## Giới thiệu

Trong quá trình tìm hiểu về Cloud Security và xu hướng ứng dụng AI vào vận hành an ninh mạng, mình đã nghiên cứu bài công bố kỹ thuật từ **AWS Security Blog** giới thiệu **Amazon GuardDuty Investigation Agent** (ra mắt ngày 20/07/2026). Trước đây, mình từng hình dung rằng khi hệ thống giám sát phát hiện bất thường và phát cảnh báo, việc xác minh mức độ nguy hiểm sẽ diễn ra khá nhanh chóng. Thực tế hoàn toàn ngược lại: một cảnh báo mới chỉ là điểm khởi đầu, và Security Analyst thường mất hàng giờ để truy vết log, xâu chuỗi sự kiện cũng như khoanh vùng tài nguyên bị ảnh hưởng trên nhiều tài khoản AWS.

Bài viết này phân tích cách AWS tích hợp AI Agent trực tiếp vào GuardDuty để tự động hóa khâu thu thập bằng chứng, liên kết các tín hiệu rời rạc và xuất báo cáo đánh giá rủi ro có cấu trúc — rút ngắn thời gian điều tra từ hàng giờ xuống còn vài phút — đồng thời chia sẻ những góc nhìn SecOps thực tiễn này tới cộng đồng AWS Study Group.

## Quá trình thực hiện

Để hệ thống hóa nội dung bài viết, mình đã triển khai theo các bước sau:

- Nghiên cứu bài giới thiệu chính thức trên AWS Security Blog cùng tài liệu Amazon GuardDuty User Guide về tính năng Investigation Agent.
- Làm rõ các khái niệm nền tảng trong phát hiện mối đe dọa đám mây: Amazon GuardDuty, Security Finding, AI Agent, Threat Investigation và khung tham chiếu MITRE ATT&CK.
- Phân tích quy trình điều tra tự động 4 bước và làm rõ sự khác biệt cốt lõi giữa hai thước đo **Risk Level** và **Confidence**.
- Khảo sát báo cáo điều tra mẫu về một worker node Amazon EKS bị xâm nhập để quan sát cách AI tổng hợp nhiều tín hiệu tấn công cùng lúc.
- Tìm hiểu mô hình tích hợp Investigation Agent vào quy trình xử lý tự động qua Amazon EventBridge, AWS Lambda và SIEM, kèm các lưu ý về phân quyền IAM và xử lý dữ liệu đa vùng.
- Biên soạn lại toàn bộ kiến thức theo góc nhìn thực hành của sinh viên nghiên cứu bảo mật trên AWS.

## Nội dung chính của bài viết

Bài viết tập trung trình bày sáu nhóm nội dung kỹ thuật và vận hành trọng tâm:

- **Giải quyết bài toán quá tải cảnh báo với MITRE ATT&CK:** Một cảnh báo GuardDuty đơn lẻ (chẳng hạn IAM credential đăng nhập từ vị trí bất thường) chưa đủ cơ sở để khẳng định chắc chắn một cuộc tấn công. Investigation Agent khắc phục điểm nghẽn này bằng cách tự động thu thập ngữ cảnh trên nhiều tài khoản và ánh xạ hành vi đáng ngờ theo ma trận **MITRE ATT&CK**.
- **Quy trình điều tra tự động 4 giai đoạn của AI Agent:**
  - *Giai đoạn 1 – Xác định phạm vi điều tra:* Cho phép khởi chạy qua AWS Management Console, CLI, API hoặc SDK nhắm tới một Finding ID cụ thể, toàn bộ một AWS account hoặc các tài khoản thuộc AWS Organization, hỗ trợ truyền thêm ngữ cảnh bằng ngôn ngữ tự nhiên qua tham số `--trigger-prompt` (tối đa 2.048 ký tự).
  - *Giai đoạn 2 – Thu thập và liên kết bằng chứng:* Thay vì đánh giá từng cảnh báo tách rời, Agent đối chiếu các GuardDuty findings liên quan, lịch sử gọi API và cấu hình tài nguyên để dựng lại bức tranh toàn cảnh của sự cố.
  - *Giai đoạn 3 – Xuất báo cáo đánh giá mối đe dọa:* Cung cấp kết quả có cấu trúc rõ ràng gồm **Risk Level** (`Info`, `Low`, `Medium`, `High`, `Critical`), **Confidence** (`Unknown`, `Low`, `Medium`, `High`), **Summary** (tóm tắt điều hành), **MITRE ATT&CK Mapping** và **Resource Mapping**.
  - *Giai đoạn 4 – Đề xuất khắc phục theo mức ưu tiên:* Đưa ra các bước xử lý sắp xếp theo độ khẩn cấp, đính kèm sẵn câu lệnh AWS CLI giúp đội ngũ vận hành hành động ngay.
- **Phân biệt Risk Level và Confidence để tránh kết luận sai:** **Risk Level** đo lường mức độ tác động nghiêm trọng tiềm tàng của mối đe dọa, trong khi **Confidence** phản ánh độ vững chắc của bằng chứng hiện có. Ví dụ, mức `Risk: High | Confidence: Low` cảnh báo rủi ro tiềm ẩn lớn nhưng bằng chứng chưa đủ thuyết phục, đòi hỏi Security Analyst xác minh thêm trước khi thực hiện các thao tác cô lập gây gián đoạn dịch vụ.
- **Tình huống thực tế trên EKS & 3 bước trải nghiệm:** Phân tích báo cáo mẫu trên Amazon EKS (phát hiện root reverse shell, truy cập trái phép Docker socket và khoảng 500 tín hiệu runtime với kết luận `Risk Level: Critical | Confidence: High`), cùng quy trình 3 bước kích hoạt tính năng trong GuardDuty, khởi chạy điều tra (khoảng 2–5 phút cho phạm vi toàn tài khoản và 10–12 phút cho một finding ở giai đoạn preview) và đọc hiểu báo cáo.
- **Tích hợp vào Security Workflow hướng sự kiện:** Thiết kế chuỗi tự động hóa `GuardDuty -> EventBridge -> AWS Lambda -> Investigation Agent -> SIEM` nhằm phân loại tức thì các sự cố nghiêm trọng và chuyển tới hệ thống điều phối tập trung.
- **Nguyên tắc kiểm soát và giới hạn vận hành:** Duy trì yếu tố con người kiểm duyệt (human-in-the-loop) trước các quyết định nhạy cảm như khóa tài khoản hay cô lập workload; cấp quyền IAM tối thiểu (`guardduty:CreateInvestigation`, `guardduty:GetInvestigation`, `guardduty:ListInvestigations`); lưu ý cơ chế định tuyến dữ liệu Cross-Region Inference; và theo dõi hạn mức Public Preview (khả dụng tại 10 Regions, miễn phí tối đa 10 lượt điều tra/tài khoản/ngày và 100 lượt trong suốt giai đoạn preview).

## Kiến thức và kỹ năng đạt được

Qua quá trình nghiên cứu và biên soạn bài viết, mình đã tích lũy được nhiều giá trị thiết thực:

- Nhận thức rõ rằng phát hiện bất thường mới chỉ là bước khởi đầu; hiệu quả ứng phó sự cố phụ thuộc vào tốc độ liên kết nguyên nhân và đánh giá phạm vi ảnh hưởng.
- Hiểu cách AI Agent tích hợp sẵn giúp giải phóng Security Analyst khỏi thao tác đối chiếu log thủ công lặp lại để tập trung vào xác minh và ra quyết định xử lý.
- Rèn luyện tư duy đánh giá cảnh báo chuẩn xác thông qua việc kết hợp đồng thời mức độ nghiêm trọng (`Risk Level`) và độ tin cậy bằng chứng (`Confidence`).
- Nắm vững cách thiết kế quy trình SecOps tự động hóa trên AWS gắn liền với quản trị phân quyền IAM và giám sát của con người.

## Kết quả đạt được & Tài liệu tham khảo

Bài viết hoàn chỉnh đã được chia sẻ tới cộng đồng **AWS Study Group** nhằm mang lại góc nhìn thực tiễn về vai trò của AI trong vận hành an ninh mạng hiện đại: không dừng lại ở việc phát tín hiệu cảnh báo mà giúp đội ngũ bảo vệ hiểu rõ bản chất sự cố và ưu tiên đúng phương án khắc phục. Việc tìm hiểu Amazon GuardDuty Investigation Agent giúp mình củng cố tư duy Cloud Security, thấy rõ sự cộng hưởng giữa tự động hóa và phán đoán của con người, tạo bước đệm vững chắc cho các dự án thực tế và chứng chỉ bảo mật AWS sắp tới.

![Amazon GuardDuty Investigation Agent](/images/blog3.jpg)

### Tài liệu tham khảo
- [AWS Security Blog – Introducing the Amazon GuardDuty investigation agent: on-demand AI-powered threat assessment](https://aws.amazon.com/blogs/security/introducing-the-amazon-guardduty-investigation-agent-on-demand-ai-powered-threat-assessment/)
- [Amazon GuardDuty User Guide](https://docs.aws.amazon.com/guardduty/)