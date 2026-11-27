---
title : "Workshop"
date : 2026-11-27
weight : 5
chapter : false
pre : " <b> 5. </b> "
---

# Hệ thống Phát hiện Lừa đảo trên AWS (Trust Check)

#### Tổng quan

Trong bài thực hành (workshop) này, bạn sẽ xây dựng và triển khai **Trust Check** – nền tảng phát hiện lừa đảo theo kiến trúc serverless hướng sự kiện trên Amazon Web Services (AWS). Hệ thống phân tích các **đường dẫn (URL)**, **email** và **tệp tin tải lên** đáng ngờ bằng cách kết hợp luật heuristic, phân tích tĩnh và các nguồn dữ liệu mối đe dọa bên ngoài (**VirusTotal**, **Google Safe Browsing**, **URLhaus**, **MalwareBazaar** và **RDAP**) để tính toán **Điểm tin cậy (Trust Score từ 0–100)** kèm giải thích chi tiết.

![Kiến trúc tổng quan hệ thống AWS Phishing Detection Engine](/images/1-introduce/architecture.png)

#### Nội dung chính

1. [Tổng quan Workshop](5.1-workshop-overview/)
2. [Các bước chuẩn bị](5.2-prerequiste/)
3. [Thiết lập hạ tầng AWS](5.3-infrastructure-setup/)
4. [Triển khai ứng dụng](5.4-deploy-app/)
5. [Kiểm thử, Minh họa & Tối ưu chi phí](5.5-testing-and-cost/)
6. [Dọn dẹp tài nguyên & Kết luận](5.6-cleanup/)