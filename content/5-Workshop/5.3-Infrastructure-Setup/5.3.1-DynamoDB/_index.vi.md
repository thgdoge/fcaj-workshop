---
title : "Cấu hình Amazon DynamoDB"
date : 2026-11-27
weight : 1
chapter : false
pre : " <b> 5.3.1. </b> "
---

Tạo hai bảng Amazon DynamoDB tại vùng **`ap-southeast-1`** để quản lý vòng đời tác vụ quét và lưu bộ nhớ đệm cho các đối tượng đã phân tích trước đó.

#### 1. Tạo bảng `PhishingScanJobs`

1. Mở giao diện **Amazon DynamoDB** trên AWS Console, chọn **Tables** → **Create table**.
2. Nhập các thông số:
   * **Table name:** `PhishingScanJobs`
   * **Partition key:** `job_id` (Kiểu: **String**)
   * **Capacity mode:** Chọn **On-demand** cho lưu lượng nhỏ hoặc không ổn định (khuyến nghị để tối ưu chi phí), hoặc **Provisioned** nếu theo kịch bản ước tính cơ bản.
3. Nhấn **Create table**.

Bảng này lưu mã tác vụ, trạng thái xử lý (`PENDING`, `COMPLETED`, `FAILED`), điểm Trust Score, phân loại rủi ro, danh sách dấu hiệu phát hiện và siêu dữ liệu.

#### 2. Tạo bảng `PhishingScanCache` và bật TTL

1. Tiếp tục chọn **Create table** với các thông số:
   * **Table name:** `PhishingScanCache`
   * **Partition key:** `target_hash` (Kiểu: **String**)
   * **Capacity mode:** **On-demand** (khuyến nghị).
2. Nhấn **Create table**.
3. Khi bảng chuyển sang trạng thái **Active**, mở bảng `PhishingScanCache` → tab **Additional settings** → mục **Time to Live (TTL)** → nhấn **Turn on**.
4. Nhập tên thuộc tính TTL là **`expires_at`** rồi xác nhận.

> **Lưu ý:** Cơ chế xóa TTL của DynamoDB chạy bất đồng bộ nên bản ghi hết hạn không bị xóa ngay lập tức. Mã nguồn backend vẫn tự kiểm tra giá trị `expires_at` trước khi tái sử dụng dữ liệu cache (thời hạn 24 giờ).

*(Tùy chọn: Chụp ảnh 2 bảng DynamoDB đã tạo thành công và lưu tại `static/images/3-deployment/dynamodb-tables.png`.)*