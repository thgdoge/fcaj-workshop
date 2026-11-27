---
title: "Blog 1"
date: 2026-10-23
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Blog 1 – Tìm Hiểu và Giảm Thiểu Lỗ Hổng PHP2Shell RCE (CVE-2026-109618 & CVE-2026-109619) Trong AWS WAF

## Giới thiệu

Trong quá trình tìm hiểu về bảo mật ứng dụng web và phòng thủ biên mạng trên đám mây, mình đã nghiên cứu và tổng hợp hai bài phân tích chuyên sâu từ **AWS Security Blog**. Nội dung xoay quanh bộ đôi lỗ hổng thực thi mã từ xa (RCE) đặc biệt nghiêm trọng trong lõi PHP mang tên **PHP2Shell** (CVE-2026-109618 và CVE-2026-109619), cùng dữ liệu cảnh báo sớm được mạng lưới honeypot toàn cầu MadPot của Amazon ghi nhận.

Bài viết này giúp làm rõ cơ chế hoạt động của lỗ hổng PHP2Shell, cách triển khai **AWS WAF** như một lớp vá lỗi ảo (virtual patch) trong chiến lược phòng thủ chiều sâu (defense-in-depth) khi chưa kịp nâng cấp máy chủ, đồng thời rút ra bài học thực tế về tốc độ khai thác lỗ hổng hiện nay.

## Quá trình thực hiện

Để hệ thống hóa nội dung bài viết, mình đã triển khai theo các bước sau:

- Đối chiếu và phân tích hai bài công bố kỹ thuật chính thức từ AWS Security Blog về lỗ hổng PHP2Shell và dữ liệu thu thập từ MadPot.
- Tìm hiểu cơ chế hoạt động của bộ quy tắc quản lý trên AWS WAF (`AWSManagedRulesPHPRuleSet`), trọng tâm là hai quy tắc `PHP2Shell_BODY` và `PHP2Shell_BODY_Extended`.
- So sánh các giải pháp giảm thiểu rủi ro tại tầng biên mạng (WAF) với các cấu hình gia cố trực tiếp trên máy chủ PHP.
- Đánh giá dữ liệu tình báo mối đe dọa (Threat Intelligence) cho thấy lỗ hổng đã bị khai thác trước thời điểm công bố công khai.
- Tổng hợp và trình bày lại kiến thức theo góc nhìn thực hành của kỹ sư tìm hiểu kiến trúc bảo mật trên AWS.

## Nội dung chính của bài viết

Bài viết tập trung làm rõ năm nhóm nội dung kỹ thuật cốt lõi:

- **Bản chất lỗ hổng PHP2Shell:** Hai lỗ hổng RCE không cần xác thực (CVE-2026-109618 và CVE-2026-109619, điểm CVSS 9.2) phát sinh ngay trong giai đoạn PHP phân tích cú pháp request `multipart/form-data` và tái sử dụng trạng thái toàn cục cũ của tiến trình, trước cả khi mã nguồn ứng dụng được thực thi.
- **Chặn khai thác tại biên mạng với AWS WAF:** Kích hoạt bộ quy tắc quản lý `AWSManagedRulesPHPRuleSet` (phiên bản 2.3 và 2.4 trở lên) kèm hai quy tắc `PHP2Shell_BODY` và `PHP2Shell_BODY_Extended` để nhận diện và ngăn chặn các mẫu payload độc hại ngay tại lớp biên.
- **Xây dựng quy tắc tùy chỉnh (Custom Rules):** Thiết lập thêm các lớp kiểm soát gồm chặn toàn bộ request `multipart` đối với dịch vụ không cần tải tệp, giới hạn kích thước phần thân request (`SizeRestrictions_BODY`), chặn kết hợp tham số liên quan đến tiến trình upload session (`session upload progress`) và giới hạn tần suất gửi request (rate-limiting).
- **Gia cố cấu hình phía máy chủ (Server-side Hardening):** Cập nhật PHP lên các bản đã vá lỗi (8.5.12, 8.4.27, 8.3.36, 8.2.35), đồng thời thiết lập `session.upload_progress.enabled=0`, `fatal_error_backtraces=0` và kiểm soát chặt chẽ `memory_limit`.
- **Góc nhìn tình báo mối đe dọa từ MadPot:** Dữ liệu honeypot của AWS ghi nhận các đợt dò quét và khai thác diễn ra trước cả thời điểm kết thúc lệnh cấm vận thông tin (embargo window), cho thấy thời gian phản ứng và vá lỗi hiện nay cần tính bằng giờ thay vì hàng tuần.

## Kiến thức và kỹ năng đạt được

Qua quá trình nghiên cứu và biên soạn bài viết, mình đã củng cố nhiều kỹ năng quan trọng:

- Nắm rõ bản chất các lỗ hổng tràn bộ nhớ và RCE mức độ nghiêm trọng cao (CVSS 9.2) trong lõi PHP khi xử lý dữ liệu `multipart`.
- Thành thạo cách cấu hình, cập nhật phiên bản và tinh chỉnh quy tắc bảo vệ trên AWS WAF.
- Hiểu sâu tư duy phòng thủ nhiều lớp (defense-in-depth): kết hợp chặn lọc tức thì ở biên mạng (WAF) với cập nhật triệt để ở tầng máy chủ.
- Nâng cao khả năng đọc hiểu báo cáo sự cố an ninh mạng và vận dụng dữ liệu threat intelligence từ các hệ thống giám sát quy mô lớn như AWS.

## Kết quả đạt được & Tài liệu tham khảo

Bài viết hoàn chỉnh đã được chia sẻ tới cộng đồng **AWS Study Group** nhằm phổ biến kinh nghiệm bảo vệ ứng dụng web và phản ứng nhanh trước lỗ hổng mới trên hạ tầng AWS. Quá trình thực hiện giúp mình rèn luyện tư duy an toàn thông tin thực chiến, tạo nền tảng vững chắc cho việc vận hành hệ thống đám mây an toàn và chinh phục các chứng chỉ bảo mật chuyên sâu của AWS.

![AWS WAF PHP Protection](/images/blog1.jpg)

### Tài liệu tham khảo
- [AWS Security Blog – Using AWS WAF to Apply Mitigations for PHP2Shell RCE Vulnerabilities (CVE-2026-109618 and CVE-2026-109619)](https://aws.amazon.com/blogs/security/using-aws-waf-to-apply-mitigations-for-php2shell-rce-vulnerabilities-cve-2026-109618-and-cve-2026-109619/)
- [AWS Security Blog – Amazon Threat Intelligence Identifies PHP2Shell Exploitation Prior to Public Disclosure in MadPot](https://aws.amazon.com/blogs/security/amazon-threat-intelligence-identifies-php2shell-exploitation-prior-to-public-disclosure-in-madpot/)