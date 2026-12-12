---
title = "Sự kiện 1: AWS Cloud & AI Day Hanoi - Watch Party: Ho Chi Minh City"
date: 2026-09-29
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch: AWS Cloud & AI Day Hanoi – Watch Party: Ho Chi Minh City (Chuyên đề *GenAI-Powered App-DB Modernization*)

### Mục đích của sự kiện

- Chia sẻ các thực hành tốt nhất (best practices) trong thiết kế kiến trúc ứng dụng hiện đại trên nền tảng đám mây.
- Giới thiệu phương pháp thiết kế hướng miền (Domain-Driven Design – DDD) kết hợp cùng kiến trúc hướng sự kiện (Event-Driven Architecture).
- Định hướng tiêu chí lựa chọn dịch vụ tính toán (compute) phù hợp cho từng loại bài toán thực tế.
- Giới thiệu các công cụ AI tạo sinh hỗ trợ tăng tốc toàn bộ vòng đời phát triển phần mềm (SDLC).

### Danh sách diễn giả

- **Jignesh Shah** – Director, Open Source Databases
- **Erica Liu** – Sr. GTM Specialist, AppMod
- **Fabrianne Effendi** – Associate Specialist Solutions Architect, Serverless, Amazon Web Services

### Nội dung nổi bật

#### Nhận diện hạn chế của kiến trúc ứng dụng truyền thống

- **Chu kỳ phát hành kéo dài:** Sự phụ thuộc chéo khiến việc ra mắt tính năng mới chậm trễ, làm bỏ lỡ cơ hội kinh doanh và suy giảm doanh thu.
- **Vận hành kém hiệu quả:** Kiến trúc gắn kết chặt chẽ làm giảm năng suất đội ngũ kỹ thuật và gia tăng chi phí bảo trì.
- **Rủi ro bảo mật và tuân thủ:** Hệ thống cũ khó đáp ứng các tiêu chuẩn an toàn thông tin hiện đại, dễ dẫn tới sự cố rò rỉ dữ liệu và ảnh hưởng uy tín.

#### Chuyển dịch sang kiến trúc Microservices hiện đại

Tái cấu trúc hệ thống nguyên khối thành mô hình mô-đun — nơi mỗi chức năng nghiệp vụ vận hành như một **dịch vụ độc lập** và giao tiếp qua **sự kiện (events)** dựa trên ba trụ cột kỹ thuật cốt lõi:

- **Queue Management:** Quản lý hàng đợi để điều tiết và xử lý các tác vụ bất đồng bộ ổn định khi lưu lượng tăng đột biến.
- **Caching Strategy:** Tối ưu bộ nhớ đệm nhằm giảm tải truy vấn cho cơ sở dữ liệu và rút ngắn độ trễ phản hồi.
- **Message Handling:** Đảm bảo cơ chế định tuyến và truyền thông điệp linh hoạt, chịu lỗi tốt giữa các dịch vụ phân tán.

#### Thiết kế hướng miền – Domain-Driven Design (DDD)

- **Quy trình mô hình hóa 4 bước:** Xác định các sự kiện nghiệp vụ (domain events) $\rightarrow$ sắp xếp theo dòng thời gian $\rightarrow$ xác định tác nhân tham gia $\rightarrow$ phân định ranh giới ngữ cảnh (bounded contexts).
- **Nghiên cứu tình huống Bookstore:** Minh họa trực quan cách áp dụng DDD để phân tách một bài toán kinh doanh thực tế thành các dịch vụ gọn nhẹ.
- **Context Mapping:** 7 mẫu tích hợp (patterns) chuẩn hóa cách các bounded contexts giao tiếp và chia sẻ dữ liệu với nhau.

#### Kiến trúc hướng sự kiện – Event-Driven Architecture

- **3 mẫu tích hợp chính:** Publish/Subscribe (xuất bản/đăng ký), Point-to-Point (điểm nối điểm) và Event Streaming (luồng sự kiện).
- **Lợi ích kiến trúc:** Giảm sự phụ thuộc chặt chẽ (loose coupling), nâng cao khả năng mở rộng độc lập và tăng sức chịu lỗi của toàn hệ thống.
- **Đánh đổi giữa đồng bộ và bất đồng bộ (Sync vs. Async):** Phân tích sự cân bằng về độ trễ, tính nhất quán dữ liệu và khả năng cô lập lỗi khi lựa chọn phương thức giao tiếp.

#### Tiến hóa hạ tầng tính toán – Compute Evolution

- **Mô hình chia sẻ trách nhiệm:** Dịch chuyển dần lên các tầng trừu tượng cao hơn từ **Amazon EC2 $\rightarrow$ Amazon ECS $\rightarrow$ AWS Fargate $\rightarrow$ AWS Lambda** để giảm gánh nặng quản trị máy chủ.
- **Lợi thế của Serverless:** Loại bỏ hoàn toàn khâu cấp phát và vá lỗi hạ tầng, tự động co giãn theo tải thực tế và chỉ tính phí theo mức sử dụng.
- **So sánh Functions và Containers:** Tiêu chí lựa chọn dựa trên thời gian thực thi, mức độ tùy biến môi trường chạy, độ nhạy khởi động nguội (cold start) và đặc thù lưu lượng.

#### Amazon Q Developer

- **Tự động hóa vòng đời phát triển (SDLC):** Trợ lý AI hỗ trợ xuyên suốt từ khâu lên kế hoạch, viết mã, kiểm thử đến bảo trì hệ thống.
- **Chuyển đổi mã nguồn tự động (Code Transformation):** Hỗ trợ nâng cấp phiên bản Java và hiện đại hóa các ứng dụng .NET nhanh chóng.
- **AWS Transform Agents:** Tự động hóa các tác vụ di chuyển (migration) phức tạp từ môi trường VMware, Mainframe và .NET lên đám mây.

### Những gì học được

#### Tư duy thiết kế hệ thống

- **Lấy nghiệp vụ làm trọng tâm (Business-first approach):** Mọi quyết định kiến trúc cần xuất phát từ bài toán và giá trị kinh doanh cốt lõi thay vì chạy theo công nghệ thuần túy.
- **Ngôn ngữ chung (Ubiquitous language):** Xây dựng bộ thuật ngữ thống nhất giúp thu hẹp khoảng cách giao tiếp giữa khối nghiệp vụ (business) và đội ngũ kỹ thuật (tech).
- **Ranh giới ngữ cảnh (Bounded contexts):** Khoanh vùng rõ phạm vi từng miền nghiệp vụ để kiểm soát độ phức tạp khi hệ thống mở rộng quy mô.

#### Kiến trúc kỹ thuật

- **Kỹ thuật Event Storming:** Phương pháp thực hành trực quan giúp mô hình hóa các quy trình nghiệp vụ thành chuỗi sự kiện miền rõ ràng.
- **Ưu tiên giao tiếp hướng sự kiện:** Thay thế các chuỗi gọi đồng bộ dễ gây nghẽn bằng luồng sự kiện bất đồng bộ để nâng cao khả năng chịu lỗi.
- **Lựa chọn mẫu tích hợp:** Nắm rõ bối cảnh áp dụng từng cơ chế giao tiếp như đồng bộ, hàng đợi bất đồng bộ, pub/sub hay streaming.
- **Đánh giá phổ dịch vụ tính toán:** Biết cách cân nhắc linh hoạt giữa máy ảo (VM), container và serverless cho từng thành phần ứng dụng.

#### Chiến lược hiện đại hóa

- **Tiếp cận theo từng giai đoạn (Phased approach):** Triển khai chuyển đổi từng bước theo lộ trình rõ ràng, tránh rủi ro khi đập đi xây lại toàn bộ hệ thống cùng lúc.
- **Khung chiến lược 7Rs:** Lựa chọn hướng chuyển dịch phù hợp (như Refactor, Replatform, Rehost...) tùy theo đặc thù kỹ thuật và mức độ ưu tiên của từng ứng dụng.
- **Đo lường hiệu quả đầu tư (ROI):** Đánh giá kết quả hiện đại hóa dựa trên cả yếu tố tối ưu chi phí vận hành lẫn tốc độ thích ứng kinh doanh.

### Ứng dụng vào công việc và dự án

- **Vận dụng tư duy DDD:** Tổ chức các phiên phân tích luồng sự kiện (event storming) cùng thành viên nhóm để làm rõ nghiệp vụ trước khi thiết kế hệ thống.
- **Tái cấu trúc mô-đun rõ ràng:** Áp dụng khái niệm bounded contexts để phân tách ranh giới trách nhiệm giữa các thành phần xử lý trong dự án cloud.
- **Áp dụng cơ chế bất đồng bộ:** Thay thế các luồng xử lý đồng bộ dễ tắc nghẽn bằng hàng đợi và sự kiện bất đồng bộ ở những tác vụ cần độ tin cậy cao.
- **Khai thác kiến trúc Serverless:** Thử nghiệm và triển khai các luồng xử lý hướng sự kiện phù hợp trên **AWS Lambda** nhằm tối ưu chi phí và khả năng mở rộng.
- **Tích hợp Amazon Q Developer:** Đưa công cụ AI vào quy trình lập trình hằng ngày để hỗ trợ rà soát, tái cấu trúc mã nguồn và nâng cao năng suất phát triển.

### Trải nghiệm trong sự kiện

Tham gia buổi **AWS Cloud & AI Day Hanoi – Watch Party: Ho Chi Minh City** (với chuyên đề *GenAI-Powered App-DB Modernization*) là một trải nghiệm giá trị, mang lại cho mình bức tranh toàn diện về cách hiện đại hóa ứng dụng và cơ sở dữ liệu bằng các phương pháp kiến trúc mới cùng công cụ AI.

#### Học hỏi từ các chuyên gia AWS
- Đội ngũ diễn giả từ AWS đã chia sẻ nhiều **kinh nghiệm thực tiễn** trong việc thiết kế ứng dụng hiện đại trên đám mây.
- Thông qua các tình huống minh họa cụ thể, mình hiểu sâu hơn cách vận dụng **Domain-Driven Design (DDD)** và **Event-Driven Architecture** vào những hệ thống quy mô lớn.

#### Tiếp cận kiến trúc thực chiến
- Nội dung hướng dẫn về **event storming** giúp mình hình dung rõ cách chuyển hóa quy trình nghiệp vụ thành các sự kiện miền mạch lạc.
- Nắm bắt phương pháp **phân tách microservices** và xác định **bounded contexts** nhằm kiểm soát độ phức tạp của hệ thống.
- Hiểu rõ sự đánh đổi giữa **giao tiếp đồng bộ và bất đồng bộ** cũng như cách phối hợp các mẫu **pub/sub, point-to-point và streaming**.

#### Khám phá công cụ phát triển ứng dụng AI
- Trực tiếp tìm hiểu khả năng của **Amazon Q Developer** trong việc hỗ trợ vòng đời phát triển phần mềm từ khâu thiết kế đến bảo trì.
- Nắm bắt quy trình tự động hóa **chuyển đổi mã nguồn** và triển khai serverless với **AWS Lambda** giúp rút ngắn thời gian đưa sản phẩm ra thực tế.

#### Giao lưu và trao đổi góc nhìn
- Không khí theo dõi và thảo luận cùng các bạn tham dự tại đầu cầu TP.HCM giúp mình nhận thức rõ hơn giá trị của **ngôn ngữ chung (ubiquitous language)** giữa khối kỹ thuật và nghiệp vụ.
- Các ví dụ thực tế củng cố tư duy **lấy bài toán kinh doanh làm gốc (business-first)** thay vì chỉ tập trung vào công cụ kỹ thuật.

#### Bài học rút ra
- Kết hợp DDD và kiến trúc hướng sự kiện giúp giảm thiểu **sự phụ thuộc chéo**, đồng thời gia tăng **khả năng mở rộng** và **tính bền vững** cho hệ thống.
- Quá trình hiện đại hóa cần đi theo **lộ trình từng bước** gắn với **đo lường ROI** cụ thể thay vì nóng vội chuyển đổi ồ ạt.
- Các công cụ AI như **Amazon Q Developer** mang lại bước nhảy vọt về năng suất nếu được tích hợp đúng cách vào quy trình làm việc hiện tại.

### Một số hình ảnh khi tham gia sự kiện

![](/images/photo.JPEG)

![](/images/photo2.jpg)

> Nhìn chung, sự kiện không chỉ củng cố kiến thức chuyên môn về kiến trúc serverless và hướng sự kiện mà còn giúp mình hoàn thiện tư duy thiết kế miền nghiệp vụ, lộ trình hiện đại hóa hệ thống và kỹ năng phối hợp đa vai trò trong dự án.