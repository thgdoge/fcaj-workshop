---
title: "Blog 2"
date: 2026-10-24
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Blog 2 – Tự Động Hóa Kiểm Thử Xâm Nhập (Penetration Testing) Trong Mọi Lần Triển Khai CI/CD Với AWS Continuum

## Giới thiệu

Trong quá trình nghiên cứu về DevSecOps và các giải pháp bảo mật tự động trên đám mây, mình đã tìm hiểu tài liệu chính thức cùng bài phân tích kỹ thuật từ **AWS Security Blog** về **AWS Continuum** (trước đây là AWS Security Agent). Giải pháp này ứng dụng các AI Agent tự hành để mô phỏng kịch bản tấn công thực tế, phát hiện điểm yếu bảo mật và xác minh khả năng khai thác thật sự trên các ứng dụng web cũng như ứng dụng Generative AI đang vận hành.

Bài viết hướng tới việc chuyển dịch mô hình pentest truyền thống (thực hiện định kỳ, tốn kém thời gian và nhân lực) sang kiểm thử bảo mật liên tục bằng cách tích hợp cổng kiểm soát tự động (security gate) ngay trong pipeline CI/CD trước khi đưa mã nguồn lên Production, đồng thời chia sẻ mô hình triển khai này tới cộng đồng AWS Study Group.

## Quá trình thực hiện

Để tổng hợp và hệ thống hóa nội dung bài viết, mình đã triển khai các bước sau:

- Nghiên cứu tài liệu User Guide chính thức của AWS Security Agent / AWS Continuum về quy trình khởi tạo, cấp quyền và vận hành bài kiểm thử xâm nhập.
- Phân tích bài viết kỹ thuật trên AWS Security Blog về mô hình pentest theo từng bản triển khai (*"Penetration testing every deployment with AWS Continuum"*).
- Đối chiếu cơ chế giới hạn phạm vi kiểm thử theo thay đổi mã nguồn (*change-scoped testing*) với phương pháp quét toàn bộ ứng dụng truyền thống.
- Tìm hiểu quy trình xác thực không dùng khóa tĩnh (keyless authentication) thông qua OpenID Connect (OIDC) giữa các nền tảng CI/CD (GitHub Actions, GitLab CI/CD) và AWS STS.
- Khảo sát các yêu cầu cấu hình thực tế: xác minh quyền sở hữu domain, thiết lập IAM role, kết nối mạng VPC nội bộ, viết prompt hướng dẫn AI đăng nhập và giới hạn ngân sách giờ chạy (`task-hours`).
- Biên soạn lại toàn bộ kiến trúc và quy trình triển khai dưới góc nhìn thực hành kỹ thuật.

## Nội dung chính của bài viết

Bài viết tập trung làm rõ năm nhóm nội dung kỹ thuật và vận hành trọng tâm:

- **Chuyển dịch từ kiểm thử định kỳ sang Continuous Pentesting:** Thay vì chỉ cảnh báo dựa trên mẫu tĩnh như các công cụ SAST, DAST hay SCA, AWS Continuum sử dụng AI Agent để tự động lập kế hoạch, thực thi tấn công có kiểm soát và xác thực tính khả thi của lỗ hổng ngay trên môi trường chạy thật.
- **Kiểm thử theo phạm vi thay đổi (Change-Scoped Testing):** Thay vì quét lại toàn bộ hệ thống sau mỗi lần commit, Continuum tính toán phần chênh lệch giữa `base commit` đã đạt chuẩn trước đó và `head commit` mới triển khai. Cách tiếp cận này giúp rút ngắn thời gian chạy và tối ưu chi phí trong quy trình giao hàng liên tục.
- **Quy trình 5 bước cấu hình bài kiểm thử xâm nhập:**
  - *Penetration test details:* Lựa chọn loại ứng dụng (Web Application hoặc Generative AI Application), khai báo URL mục tiêu đã xác minh và cấu hình custom HTTP headers.
  - *VPC Resources:* Thiết lập kết nối an toàn tới các dịch vụ nội bộ không công khai thông qua VPC ID, private Subnets và Security Groups.
  - *Credentials & AI Login Prompts:* Cung cấp tài khoản kiểm thử kèm chỉ dẫn bằng ngôn ngữ tự nhiên (prompt) để AI Agent tự động vượt qua các bước đăng nhập và xác thực nhiều bước.
  - *Network Configuration:* Phân vùng ranh giới mạng rõ ràng gồm `Target` (phạm vi được phép kiểm thử tấn công), `Accessible` (các dịch vụ phụ trợ/CDN/IDP chỉ được phép truy cập điều hướng, không tấn công) và `Out of scope` (các đường dẫn hạn chế và thao tác gây phá hủy dữ liệu).
  - *Additional Configuration:* Đính kèm sơ đồ kiến trúc, đặc tả API OpenAPI/Swagger, liên kết kho mã nguồn GitHub (hỗ trợ tạo PR vá lỗi tự động), thiết lập trần thời gian chạy (`Max task hours`) và cơ chế tự động dọn dẹp tài nguyên sau kiểm thử.
- **Kiến trúc cổng kiểm soát CI/CD 3 bước (ví dụ GitHub Actions):** Triển khai bản dựng lên môi trường Staging, kích hoạt AWS Continuum thông qua thông tin xác thực tạm thời từ OIDC, sau đó tự động chặn hoặc cho phép đưa lên Production dựa trên ngưỡng nghiêm trọng (`severity-threshold` như `HIGH` hoặc `CRITICAL`).
- **Lộ trình áp dụng an toàn và lưu ý vận hành:** Bắt đầu ở chế độ chỉ ghi nhận báo cáo (`report-only mode` với `severity-threshold: NONE`) để theo dõi kết quả mà không làm gián đoạn pipeline — đồng thời lưu ý việc các lần chạy đạt yêu cầu sẽ tự động cập nhật mốc `base commit` — và bật `fail-on-infrastructure-error: true` khi áp dụng cơ chế chặn phát hành chính thức.

## Kiến thức và kỹ năng đạt được

Qua quá trình nghiên cứu và phân tích chuyên sâu, mình đã tích lũy được nhiều kỹ năng thiết thực:

- Nắm vững tư duy "shift-left" trong bảo mật tấn công bằng cách đưa kiểm thử xâm nhập động dùng AI vào quy trình CI/CD tự động.
- Thành thạo thiết kế xác thực không khóa tĩnh giữa CI/CD và AWS thông qua IAM OIDC trust policy cùng AWS STS, loại bỏ nguy cơ lộ lọt credentials dài hạn.
- Hiểu rõ cách khoanh vùng bề mặt tấn công và ranh giới mạng nhằm bảo vệ các dịch vụ dùng chung cũng như dữ liệu nhạy cảm trên môi trường staging.
- Biết cách kiểm soát chi phí và tài nguyên vận hành thông qua giới hạn `task-hours` và quy trình dọn dẹp tự động sau kiểm thử.
- Nâng cao khả năng tổng hợp tài liệu kỹ thuật chuyên sâu của AWS thành quy trình hướng dẫn thực hành mạch lạc.

## Kết quả đạt được & Tài liệu tham khảo

Bài viết hoàn chỉnh đã được chia sẻ tới cộng đồng **AWS Study Group** nhằm giới thiệu phương pháp quản trị bảo mật tự động và ứng dụng AI Agent trong kiểm thử an ninh mạng trên AWS. Việc tiếp cận mô hình pentest theo từng thay đổi triển khai giúp cân bằng giữa tốc độ phát hành phần mềm và yêu cầu tuân thủ bảo mật khắt khe, tạo nền tảng vững chắc để xây dựng pipeline DevSecOps chuẩn doanh nghiệp và chinh phục các chứng chỉ chuyên sâu về bảo mật của AWS.

![AWS Continuum CI/CD Gate Architecture](/images/blog2.png)

### Tài liệu tham khảo
- [AWS Documentation – Create a penetration test (AWS Continuum)](https://docs.aws.amazon.com/securityagent/latest/userguide/perform-penetration-test.html)
- [AWS Security Blog – Penetration testing every deployment with AWS Continuum](https://aws.amazon.com/blogs/security/penetration-testing-every-deployment-with-aws-continuum/)