---
title: "Sự kiện 2: Cloud Mastery x FCAJ - Practical CloudOps Workshop"
date: 2026-12-12
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

### Tổng quan sự kiện

- **Tên sự kiện:** Cloud Mastery x FCAJ - Practical CloudOps Workshop
- **Thời gian:** 09:00, Thứ Bảy, ngày 12/12/2026
- **Địa điểm:** Tầng 26, Tòa nhà Bitexco, Số 02 Hải Triều, Phường Sài Gòn, Thành phố Hồ Chí Minh
- **Vai trò:** Người tham dự

### Nội dung chính & Các phiên chia sẻ chuyên sâu

Buổi workshop khép lại chuỗi sự kiện **Cloud Mastery** (phối hợp tổ chức giữa Đại học FPT và First Cloud AI Journey — FCAJ) với 4 phiên chia sẻ chuyên sâu xoay quanh vận hành hệ thống chuẩn doanh nghiệp:

1. **From Secure Code to Safe Release** — *Anh Duy Khánh (NAB)*
   - Mang đến bức tranh toàn cảnh về CloudOps tại doanh nghiệp quy mô lớn với tư duy **Shift-Left Security**, tích hợp quét lỗ hổng bảo mật tự động (**Snyk**) ngay từ giai đoạn viết mã.
   - Chia sẻ chiến lược triển khai tính năng mới không gián đoạn dịch vụ (zero-downtime) thông qua **Rolling, Blue/Green, Canary** kết hợp **Feature Flag**.

2. **Build, Heal, Break: The Journey Toward Autonomous Cloud Operations on AWS** — *Phúc Khang (FCAJ Member)*
   - Giải quyết bài toán quá tải khi đội ngũ CloudOps xử lý yêu cầu thủ công thông qua vòng đời tự động hóa khép kín:
     - **Build:** Nền tảng tự phục vụ (Self-Service) với **Backstage** và khởi tạo môi trường tạm theo từng Pull Request.
     - **Break:** Chủ động kiểm thử chịu lỗi có kiểm soát bằng **Chaos Engineering** trên **AWS Fault Injection Service (FIS)**.
     - **Heal:** Cơ chế tự phục hồi (Self-Healing) tiến tới mô hình **Agentic Ops**.

3. **VPC Peering & Transit Gateway: Connecting the Sky** — *Anh Lê Lực (LPC Co., Ltd) & Anh Duy Khiêm (Styl Solutions)*
   - Phân tích bài toán phân tách hạ tầng đa tài khoản (Multi-Account) khắt khe trong lĩnh vực Ngân hàng.
   - So sánh chi tiết trường hợp sử dụng **VPC Peering** và **AWS Transit Gateway**, kết hợp mô hình **Inspection VPC** cùng kết nối Hybrid Cloud (**VPN / Direct Connect**) để tối ưu cả bảo mật lẫn chi phí vận hành.

4. **Collapse or Survive: Khi một Availability Zone (AZ) sập** — *Anh Đỗ Hoàng Hiếu (LPC Co., Ltd)*
   - Phân tích lý do nhiều kiến trúc Multi-AZ đúng về mặt lý thuyết nhưng vẫn gặp sự cố khi vận hành thực tế.
   - Làm rõ khái niệm **Gray Failure (lỗi xám)**, các chỉ số **RTO / RPO / SLO**, nguyên tắc dự phòng tĩnh (**Static Stability**) và phương án cô lập vùng lỗi kịp thời với **ARC Zonal Shift**.

### Hoạt động tương tác & Giá trị thu nhận

- **Thử thách "Đồng lòng diệt Boss":** Cùng gần 200 sinh viên tham gia giải các tình huống CloudOps thực tế trên nền tảng thi đấu tương tác do đội ngũ nội bộ FCAJ phát triển.
- **Bài học rút ra:** Củng cố tư duy thiết kế hệ thống chịu lỗi cao (High Availability & Resilience), tự động hóa bảo mật trong CI/CD và quy hoạch mạng AWS quy mô doanh nghiệp.
