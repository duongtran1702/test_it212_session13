# TÀI LIỆU ĐẶC TẢ YÊU CẦU PHẦN MỀM (SRS)
**Dự án:** Hệ thống Quản lý Khách sạn & Resort (Smart Hotel Management System)
**Phiên bản:** 1.0 (Bản Tiêu chuẩn Chuyên sâu)

---

## 1. GIỚI THIỆU TỔNG QUAN (INTRODUCTION)

### 1.1 Mục đích (Purpose)
Tài liệu này cung cấp đặc tả chi tiết về các yêu cầu chức năng, phi chức năng và thiết kế kiến trúc cho Hệ thống Quản lý Khách sạn & Resort. Tài liệu đóng vai trò là kim chỉ nam cho đội ngũ phát triển (Dev, QA) và là cam kết nghiệp vụ với các bên liên quan (Stakeholders).

### 1.2 Phạm vi hệ thống (Scope)
Hệ thống giải quyết toàn bộ vòng đời lưu trú của khách hàng: từ lúc tìm kiếm, đặt phòng trực tuyến (Online Booking), thực hiện thủ tục Check-in/Check-out, quản lý dịch vụ phát sinh (Room Service, Spa), cho đến hệ thống tính tiền, báo cáo doanh thu và quản trị chiến lược giá phòng (Dynamic Pricing).

### 1.3 Thuật ngữ & Viết tắt (Definitions & Acronyms)
- **SRS:** Software Requirements Specification (Đặc tả yêu cầu phần mềm).
- **Occupancy Rate:** Công suất lấp đầy phòng (Tỷ lệ phòng có khách so với tổng số phòng).
- **Room Grid:** Sơ đồ phòng trực quan dạng lưới theo thời gian thực.
- **Dynamic Pricing:** Chiến lược định giá linh hoạt dựa trên nhu cầu thực tế.

---

## 2. MÔ TẢ TỔNG QUAN (OVERALL DESCRIPTION)

### 2.1 Danh sách Người dùng (Actors) & Quyền hạn
1. **Khách hàng (Guest):**
   - Người dùng cuối sử dụng Portal/Web App.
   - Quyền hạn: Tra cứu phòng, Đặt phòng, Quản lý giao dịch cá nhân.
2. **Lễ tân (Receptionist):**
   - Nhân viên trực quầy sử dụng Internal Dashboard.
   - Quyền hạn: Quản lý Check-in/out, Ghi nhận dịch vụ phụ trội, Lập hóa đơn, Xử lý thanh toán.
3. **Quản lý (Manager/Admin):**
   - Cấp quản lý/Chủ khách sạn.
   - Quyền hạn: Toàn quyền hệ thống, Thiết lập danh mục (Phòng, Dịch vụ, Giá), Xem báo cáo, Quản lý tài khoản.

### 2.2 Môi trường vận hành (Operating Environment)
- **Kiến trúc:** Web-based (Cloud SaaS).
- **Client:** Hỗ trợ mọi trình duyệt hiện đại (Chrome, Safari, Edge). Responsive design cho Mobile/Tablet (đặc biệt quan trọng với Lễ tân sử dụng iPad).

---

## 3. ĐẶC TẢ YÊU CẦU CHỨC NĂNG (FUNCTIONAL REQUIREMENTS)

### 3.1. Module Đặt phòng (Booking Management)
* **Khách hàng - Tra cứu và Đặt phòng:**
  * Là một Khách hàng, tôi muốn xem danh sách phòng trống theo ngày và hạng phòng để lên kế hoạch lưu trú.
    * *Acceptance Criteria:* Hiển thị chính xác số lượng phòng còn trống, có bộ lọc theo giá và hạng phòng.
  * Là một Khách hàng, tôi muốn thanh toán cọc trực tuyến (Deposit) qua Payment Gateway để giữ chỗ.
  * Là một Khách hàng, tôi muốn nhận email chứa mã QR đặt phòng ngay lập tức sau khi giao dịch thành công.
  * Là một Khách hàng, tôi muốn yêu cầu hủy đặt phòng trực tuyến để được hoàn tiền theo chính sách (VD: hoàn 100% nếu hủy trước 48h).

### 3.2. Module Quản lý Phòng & Lưu trú (Room & Stay Management)
* **Lễ tân - Vận hành hàng ngày:**
  * Là một Lễ tân, tôi muốn quét mã QR của khách để trích xuất tự động thông tin đơn đặt phòng và tiến hành Check-in nhanh.
  * Là một Lễ tân, tôi muốn cập nhật trạng thái phòng thành "Đã Check-in" để hệ thống khóa phòng và bắt đầu tính thời gian lưu trú.
* **Quản lý - Cấu hình hệ thống:**
  * Là một Quản lý, tôi muốn thêm mới/chỉnh sửa các hạng phòng (Room Classes) thay vì sửa từng phòng đơn lẻ để áp dụng chính sách giá hàng loạt.
  * Là một Quản lý, tôi muốn xem sơ đồ tổng quan toàn bộ phòng (Room Grid) theo thời gian thực để nắm bắt công suất lấp đầy phòng.

### 3.3. Module Quản lý Dịch vụ & Thanh toán (Services & Billing Management)
* **Lễ tân - Ghi nhận dịch vụ và Thanh toán:**
  * Là một Lễ tân, tôi muốn thêm phí dịch vụ Spa/Ăn sáng hoặc phí phụ thu (hư hỏng đồ) vào phòng của khách để hệ thống gộp chung vào hóa đơn tổng.
  * Là một Lễ tân, tôi muốn xuất hóa đơn tổng hợp (tiền phòng + dịch vụ - tiền cọc) khi khách Check-out và ghi nhận phương thức thanh toán.
* **Quản lý - Báo cáo:**
  * Là một Quản lý, tôi muốn xem báo cáo doanh thu phân tách rõ ràng theo tiền phòng và tiền dịch vụ để đánh giá hiệu quả kinh doanh.

---

## 4. YÊU CẦU PHI CHỨC NĂNG (NON-FUNCTIONAL REQUIREMENTS)

### 4.1 Hiệu năng (Performance)
- Hệ thống phản hồi các thao tác tra cứu phòng trống dưới **2 giây**.
- Khả năng chịu tải đồng thời (Concurrency) cho ít nhất 500 người dùng (Khách hàng) vào các dịp cao điểm.

### 4.2 Bảo mật (Security)
- Thông tin thẻ tín dụng của khách hàng phải được mã hóa theo tiêu chuẩn **PCI DSS**.
- Mật khẩu của mọi tài khoản phải được băm (Hash) bằng thuật toán bcrypt. Phân quyền truy cập chặt chẽ (RBAC) giữa Lễ tân và Quản lý.

### 4.3 Tính khả dụng (Usability)
- Giao diện (UI) dành cho Lễ tân phải tối ưu hóa số lần nhấp chuột (Click), cho phép thực hiện thao tác Check-in/Check-out nhanh chóng chỉ trong tối đa 3 màn hình.

---

## 5. THIẾT KẾ HỆ THỐNG & SƠ ĐỒ USE CASE

[Chèn hình ảnh sơ đồ Use Case vào đây]

```mermaid
flowchart LR
    KháchHàng((Khách hàng))
    LễTân((Lễ tân))
    QuảnLý((Quản lý))

    subgraph System [Hệ thống Quản lý Khách sạn]
        UC1([Tìm kiếm & Đặt phòng])
        UC2([Hủy đặt phòng])
        UC3([Check-in / Lưu trú])
        UC4([Check-out])
        UC5([Xử lý Thanh toán])
        UC6([Sử dụng dịch vụ Spa/Ăn uống])
        UC7([Xem báo cáo doanh thu & công suất])
        UC8([Quản lý danh mục & Hạng phòng])
    end

    KháchHàng --- UC1
    KháchHàng --- UC2
    
    LễTân --- UC1
    LễTân --- UC2
    LễTân --- UC3
    LễTân --- UC4
    LễTân --- UC5
    LễTân --- UC6
    
    QuảnLý --- UC7
    QuảnLý --- UC8

    %% Các quan hệ Include và Extend
    UC4 -. "<<include>>" .-> UC5
    UC6 -. "<<extend>>" .-> UC3
```

### 5.1 Kịch bản chi tiết Use Case: Check-in
- **Pre-condition (Tiền điều kiện):** Khách hàng đã có mã Booking hợp lệ (Confirmed).
- **Flow of events (Luồng sự kiện):**
  1. Khách hàng cung cấp mã Booking hoặc quét mã QR.
  2. Lễ tân nhập mã vào hệ thống, hệ thống hiển thị chi tiết Đặt phòng.
  3. Lễ tân kiểm tra giấy tờ tùy thân của khách.
  4. Lễ tân bấm nút "Check-in" và phân bổ phòng trống cụ thể (nếu chưa gán phòng).
  5. Hệ thống chuyển trạng thái Booking sang `Checked-in` và cập nhật trạng thái Room sang `Occupied`.
- **Post-condition (Hậu điều kiện):** Hệ thống bắt đầu tính thời gian lưu trú và kích hoạt quyền sử dụng dịch vụ nội bộ của khách.

---

## 6. THIẾT KẾ CƠ SỞ DỮ LIỆU & SƠ ĐỒ ERD

Hệ thống tuân thủ **Chuẩn hóa 3NF** để đảm bảo không dư thừa và toàn vẹn dữ liệu.

### 6.1 Từ điển dữ liệu (Data Dictionary)
1. **Users:** `user_id` (PK), `full_name`, `email`, `password_hash`, `role_id`
2. **Room_Classes:** `class_id` (PK), `class_name` (Standard, Deluxe...), `base_price`
3. **Rooms:** `room_id` (PK), `room_number`, `class_id` (FK), `status` (Available, Occupied, Maintenance)
4. **Bookings:** `booking_id` (PK), `user_id` (FK), `room_id` (FK), `check_in_date`, `check_out_date`, `total_amount`, `status` (Pending, Checked-in, Checked-out, Cancelled)
5. **Services:** `service_id` (PK), `service_name`, `price`
6. **Booking_Services (Bảng trung gian N-N):** `id` (PK), `booking_id` (FK), `service_id` (FK), `quantity`, `sub_total`
7. **Payments:** `payment_id` (PK), `booking_id` (FK), `amount_paid`, `payment_method`, `payment_date`, `payment_type` (Deposit, Final)

### 6.2 Sơ đồ ERD
[Chèn hình ảnh sơ đồ ERD vào đây]

```mermaid
erDiagram
    USERS ||--o{ BOOKINGS : "makes"
    ROOM_CLASSES ||--|{ ROOMS : "defines"
    ROOMS ||--o{ BOOKINGS : "is booked for"
    BOOKINGS ||--o{ BOOKING_SERVICES : "includes"
    SERVICES ||--o{ BOOKING_SERVICES : "is part of"
    BOOKINGS ||--o{ PAYMENTS : "has transactions"

    USERS {
        int user_id PK
        string full_name
        string role
    }

    ROOM_CLASSES {
        int class_id PK
        string class_name
        decimal base_price
    }

    ROOMS {
        int room_id PK
        string room_number
        int class_id FK
        string status
    }

    BOOKINGS {
        int booking_id PK
        int user_id FK
        int room_id FK
        date check_in_date
        date check_out_date
        decimal total_amount
        string status
    }

    SERVICES {
        int service_id PK
        string service_name
        decimal price
    }

    BOOKING_SERVICES {
        int id PK
        int booking_id FK
        int service_id FK
        int quantity
    }

    PAYMENTS {
        int payment_id PK
        int booking_id FK
        decimal amount_paid
        string payment_method
        datetime payment_date
    }
```
