# Lịch sử Lệnh (Prompt History) - AI-Assisted System Design
**Chủ đề:** Hệ thống Quản lý Khách sạn & Resort (Hotel Management System)

---

### Bước 1: Khởi tạo bối cảnh và định nghĩa hệ thống
**Prompt 1:**
> Bạn hãy đóng vai là một IT Consultant và System Analyst chuyên nghiệp. Tôi đang cần xây dựng Tài liệu Đặc tả Hệ thống (SRS) cho một **Hệ thống Quản lý Khách sạn & Resort (Hotel Management System)**. 
> Yêu cầu hệ thống phải có ít nhất 3 đối tượng người dùng (Actors) khác nhau và 3 phân hệ (Modules) cốt lõi. 
> Trước tiên, hãy liệt kê cho tôi:
> 1. Danh sách 3 Actors kèm mô tả ngắn gọn quyền hạn của họ.
> 2. Danh sách 3 Modules cốt lõi kèm chức năng chính của mỗi module.
> Trình bày ngắn gọn, rõ ràng bằng tiếng Việt.

---

### Bước 2: Khai thác Yêu cầu Nghiệp vụ (User Stories)
**Prompt 2:**
> Dựa vào 3 Actors và 3 Modules mà bạn vừa định nghĩa, hãy viết danh sách các User Stories (Câu chuyện người dùng). 
> Cấu trúc chuẩn: 'Là một [Actor], tôi muốn [Hành động] để [Mục đích/Lợi ích]'.
> Mỗi Actor hãy viết 3 User Stories.

**Prompt 3 (Tinh chỉnh & Làm sâu sắc nội dung - Refinement 1):**
> Các User Stories khá cơ bản. Để sát thực tế hơn, ở Actor Lễ tân, hãy bổ sung nghiệp vụ xử lý phụ thu (ví dụ: hỏng hóc đồ đạc) và thêm dịch vụ phát sinh. Đối với Actor Quản lý, hãy thêm User Story về việc xem báo cáo công suất phòng (Occupancy Rate) để tối ưu hóa chiến lược giá (Dynamic Pricing).

---

### Bước 3: Thiết kế Sơ đồ Use Case
**Prompt 4:**
> Hãy chuyển hóa toàn bộ các User Stories thành một sơ đồ Use Case tổng quan bằng cú pháp **Mermaid** (`flowchart LR`). 
> Phân chia rõ ràng các Use Case thuộc về từng Actor.

**Prompt 5 (Nâng cấp Sơ đồ Use Case - Refinement 2):**
> Một sơ đồ Use Case System Design chuẩn cần có các quan hệ `<<include>>` và `<<extend>>`. 
> Hãy sửa lại sơ đồ Mermaid:
> 1. Thêm Use Case "Xử lý Thanh toán", thiết lập quan hệ `<<include>>` từ "Check-out" sang "Xử lý Thanh toán".
> 2. Thiết lập quan hệ `<<extend>>` từ "Sử dụng dịch vụ Spa" sang "Thực hiện Check-in/Lưu trú".
> Hãy viết lại đoạn code Mermaid với các đường nét đứt `-.->` để thể hiện các quan hệ này.

---

### Bước 4: Thiết kế Cơ sở dữ liệu (Database Design)
**Prompt 6:**
> Tiếp theo, hãy thiết kế Cơ sở dữ liệu. Hãy liệt kê các thực thể (Bảng) chính cần có (Users, Rooms, Bookings, Services...). 
> Xác định rõ Khóa chính (PK) và Khóa ngoại (FK) cho từng bảng.

**Prompt 7 (Chuẩn hóa CSDL 3NF & Mở rộng - Refinement 3):**
> Thiết kế CSDL của bạn đang vi phạm chuẩn 3NF ở bảng `Rooms`. Nếu lưu trực tiếp `room_type` và `price` vào `Rooms` sẽ gây dư thừa dữ liệu. 
> 1. Hãy tách ra một bảng `Room_Classes` (Hạng phòng) riêng, và bảng `Rooms` chỉ chứa `room_id`, `room_number`, `class_id` (FK).
> 2. Hệ thống thiếu nghiệp vụ lưu vết dòng tiền. Hãy bổ sung bảng `Payments` (Thanh toán) liên kết với bảng `Bookings` để quản lý việc khách thanh toán nhiều lần (cọc, tất toán).
> Trình bày lại cấu trúc CSDL sau khi chuẩn hóa.

---

### Bước 5: Thiết kế Sơ đồ ERD
**Prompt 8:**
> Dựa trên cấu trúc CSDL vừa chuẩn hóa 3NF (bao gồm cả Room_Classes và Payments), hãy tạo đoạn mã **Mermaid cho sơ đồ ERD (Entity Relationship Diagram)**.

**Prompt 9 (Tinh chỉnh Sơ đồ ERD - Refinement 4):**
> Trong đoạn mã ERD, mối quan hệ giữa `BOOKINGS` và `SERVICES` phải là quan hệ nhiều-nhiều (N-N), cần được phân rã qua bảng trung gian `BOOKING_SERVICES`. 
> Hãy sửa lại code ERD để thể hiện chính xác bảng trung gian này. Đảm bảo mọi Khóa ngoại (FK) đều được đánh dấu rõ ràng trong schema của Mermaid.

---

### Bước 6: Tổng hợp và Format Tài liệu (SRS)
**Prompt 10:**
> Bây giờ, hãy đóng vai một Technical Writer xuất sắc. Tổng hợp toàn bộ các nội dung từ đầu đến giờ thành một **Tài liệu Đặc tả Yêu cầu Phần mềm (SRS)** hoàn chỉnh.
> Bố cục:
> 1. Giới thiệu tổng quan hệ thống.
> 2. Danh sách Actors và Quyền hạn.
> 3. Đặc tả chức năng (Modules & User Stories).
> 4. Sơ đồ Use Case (Để chỗ trống `[Chèn hình ảnh sơ đồ Use Case]`).
> 5. Thiết kế Cơ sở dữ liệu (Mô tả cấu trúc bảng 3NF).
> 6. Sơ đồ ERD (Để chỗ trống `[Chèn hình ảnh sơ đồ ERD]`).
> 
> **Yêu cầu khắt khe:** Format Markdown chuẩn chỉnh. Tuyệt đối không dùng các câu mở đầu/kết thúc giao tiếp kiểu AI (như 'Dưới đây là...', 'Hy vọng...'). Chỉ xuất ra nội dung tài liệu.
