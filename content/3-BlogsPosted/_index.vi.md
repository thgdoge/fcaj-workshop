---
title: "Các bài blogs đã đăng"
date: 2026-11-16
weight: 3
chapter: false
pre: " <b> 3. </b> "
---


### [Blog 1 - Tìm Hiểu và Giảm Thiểu Lỗ Hổng PHP2Shell RCE (CVE-2026-109618 & CVE-2026-109619) Trong AWS WAF](3.1-Blog1/)

Nội dung đi sâu vào chiến dịch khai thác lỗ hổng **PHP2Shell (CVE-2024-4577)**, làm rõ cơ chế thực thi mã từ xa (RCE) cùng cách tin tặc phát tán mã độc lên máy chủ mục tiêu. Qua góc nhìn từ dữ liệu của AWS Threat Intelligence, bài viết đúc kết cách thiết lập quy tắc trên AWS WAF để phát hiện và chặn đứng nỗ lực khai thác thực tế, đồng thời nhấn mạnh tầm quan trọng của phòng thủ chủ động trên môi trường đám mây.

### [Blog 2 - Tự Động Hóa Kiểm Thử Xâm Nhập (Penetration Testing) Trong Mọi Lần Triển Khai CI/CD Với AWS Continuum](3.2-Blog2/)

Xoay quanh bài toán tích hợp bảo mật ngay trong quy trình phát hành phần mềm, bài viết giới thiệu **AWS Continuum** (trước đây là AWS Security Agent) với khả năng kiểm thử xâm nhập tự động theo đúng phạm vi thay đổi (scoped testing) trên pipeline CI/CD. Những điểm rút ra đáng chú ý gồm cách dựng cổng kiểm soát bảo mật (security gate) bằng xác thực IAM OIDC, cơ chế dừng triển khai khi phát hiện lỗ hổng mức độ cao có thể khai thác và giá trị của kiểm thử liên tục trước khi đưa ứng dụng lên production.

### [Blog 3 - Khi AI Trở Thành “Điều Tra Viên” An Ninh Mạng: Tìm Hiểu Amazon GuardDuty Investigation Agent](3.3-Blog3/)

Bài viết khám phá **Amazon GuardDuty Investigation Agent** — tính năng ứng dụng AI hỗ trợ tự động điều tra các cảnh báo bảo mật (security findings), xâu chuỗi chứng cứ trên nhiều tài nguyên AWS và đối chiếu hành vi bất thường theo khung MITRE ATT&CK. Bên cạnh việc phân biệt rõ giữa mức độ rủi ro (Risk Level) và độ tin cậy (Confidence), nội dung còn trình bày cách kết hợp EventBridge với Lambda để tự động hóa quy trình điều tra mà vẫn giữ vững vai trò kiểm soát của con người (human-in-the-loop) khi ứng phó sự cố.