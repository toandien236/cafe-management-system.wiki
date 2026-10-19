# Wiki hệ thống Mocha & Miso

Tài liệu vận hành và kiến trúc cần được đọc cùng [Tầm nhìn sản phẩm và yêu cầu](Product-Vision-and-Requirements), là đặc tả chi tiết về phạm vi, hành vi mục tiêu, tiêu chí nghiệm thu, rủi ro và lộ trình.

## Tổng quan

Mocha & Miso là website giới thiệu quán cà phê và bộ công cụ vận hành gồm đặt bàn, gọi món QR, quản trị đơn/thanh toán/doanh thu, kho và nhân sự. Giao diện viết bằng HTML/CSS/JavaScript tĩnh và gọi trực tiếp dịch vụ backend.

### Hiện trạng backend — cần lưu ý

- Cổng quản trị dùng Firebase Authentication và Cloud Firestore cho đặt bàn, đơn và doanh thu.
- Website đặt bàn, kho và nhân sự hiện dùng Supabase Auth/PostgreSQL; gọi món QR ghi đơn vào Firestore, cùng nguồn với dashboard đơn/doanh thu.
- Hai backend **chưa đồng bộ**: đặt bàn mới tạo trong Supabase không tự xuất hiện trong dashboard Firestore.
- Migration Firestore → Supabase có script và SQL chuẩn bị, nhưng chưa được chạy/đối soát trên dữ liệu thật.
- Cấu hình dịch vụ, Rules/RLS và quyền truy cập production cần được xác minh trước khi coi các luồng cloud sẵn sàng vận hành.

Không dùng tài liệu wiki cũ, dữ liệu mẫu hoặc dữ liệu đang hiện ở môi trường local làm bằng chứng rằng hệ thống production đã được cấu hình.

## Các trang

| Trang | Chức năng | Mã nguồn |
|---|---|---|
| Website khách | Thương hiệu, thực đơn và gửi yêu cầu đặt bàn | [`index.html`](https://github.com/toandien236/cafe-management-system/blob/main/index.html), [`js/main.js`](https://github.com/toandien236/cafe-management-system/blob/main/js/main.js) |
| Quản trị | Đăng nhập Firebase; quản lý đặt bàn, hồ sơ khách, đơn và doanh thu | [`admin.html`](https://github.com/toandien236/cafe-management-system/blob/main/admin.html), [`admin.js`](https://github.com/toandien236/cafe-management-system/blob/main/admin.js) |
| Gọi món QR | Thực đơn, giỏ hàng và gửi đơn gắn số bàn | [`order.html`](https://github.com/toandien236/cafe-management-system/blob/main/order.html), [`js/order.js`](https://github.com/toandien236/cafe-management-system/blob/main/js/order.js) |
| Mã QR | Tạo mã QR dẫn tới trang gọi món theo bàn | [`qr.html`](https://github.com/toandien236/cafe-management-system/blob/main/qr.html) |
| Kho | Nguyên liệu, tồn, nhập/xuất và lịch sử giao dịch | [`inventory.html`](https://github.com/toandien236/cafe-management-system/blob/main/inventory.html), [`js/inventory.js`](https://github.com/toandien236/cafe-management-system/blob/main/js/inventory.js) |
| Nhân sự | Hồ sơ, ca, chấm công, lương và báo cáo | [`hr.html`](https://github.com/toandien236/cafe-management-system/blob/main/hr.html), [`employee-management.js`](https://github.com/toandien236/cafe-management-system/blob/main/employee-management.js), [`staff-operations.js`](https://github.com/toandien236/cafe-management-system/blob/main/staff-operations.js) |

## Luồng nghiệp vụ hiện tại

### Đặt bàn

1. Khách nhập tên, email, ngày, giờ, số khách; điện thoại và yêu cầu thêm là tùy chọn.
2. Website gửi đặt bàn tới bảng `reservations` trong Supabase; bản ghi bắt đầu ở trạng thái `pending`.
3. Cổng quản trị hiện đọc collection `reservations` trong Firestore. Hai luồng backend chưa nối với nhau, nên đặt bàn website chưa tự hiện tại dashboard.
4. Dashboard Firestore cho phép quản lý xem/tìm/lọc, xác nhận/hủy và lưu trạng thái email. EmailJS là tích hợp tùy chọn.

### Gọi món và doanh thu

1. QR mở trang theo số bàn, ví dụ `order.html?table=01`.
2. Khách chọn món và số lượng, thêm ghi chú rồi gửi đơn.
3. Trang QR ghi đơn trực tiếp vào collection Firestore `orders`; mã đơn, bàn, món/giá/tổng, ghi chú và trạng thái ban đầu được tạo phía client.
4. Dashboard quản trị nghe cùng collection Firestore theo thời gian thực, hiển thị đơn vừa tạo và cho phép cập nhật tiến độ.
5. Trong dashboard, đánh dấu thanh toán lưu `paymentStatus = paid`, `paidAt` và trạng thái hoàn tất. Doanh thu chỉ tính đơn đã thanh toán, dựa trên thời điểm thanh toán cho tổng ngày/tháng.

**Lưu ý an toàn:** Vì trang QR ghi trực tiếp từ trình duyệt, Rules phải cho phép khách tạo đơn nhưng không cho đọc đơn hay sửa giá/trạng thái/thanh toán. Giá và tổng hiện được tạo ở client, chưa được xác minh lại ở server tin cậy; trước production nên chuyển bước này sang Cloud Function/endpoint và bổ sung chống gửi trùng.

### Kho và nhân sự

- Kho đọc/ghi Supabase: `inventory`, `stock_imports`, `stock_exports`.
- Nhân sự đọc/ghi Supabase: `employees`, `employee_shifts`, `employee_attendance`, `employee_payroll`.
- HR sử dụng Supabase Auth và kiểm tra vai trò `admin`; chính sách RLS cần được triển khai đúng trong project.

## Kiến trúc và cấu hình

```mermaid
flowchart LR
  Guest[Khách] --> Site[index.html]
  Guest --> QR[order.html]
  Site -->|Đặt bàn| SB[(Supabase)]
  QR -->|Ghi đơn QR| FS[(Firestore orders)]
  Admin[Quản trị viên] --> AdminPage[admin.html]
  AdminPage --> FA[Firebase Auth]
  AdminPage -->|Đặt bàn và đơn| FS2[(Firestore reservations / orders)]
  Inv[Kho] --> SB
  HR[Nhân sự] --> SB
  SB -. đặt bàn chưa đồng bộ .-> FS2
```

| Thành phần | Cấu hình/tham chiếu |
|---|---|
| Firebase web config | [`js/firebase-config.js`](https://github.com/toandien236/cafe-management-system/blob/main/js/firebase-config.js) |
| Firebase Auth/Firestore phía admin | [`admin.html`](https://github.com/toandien236/cafe-management-system/blob/main/admin.html), [`admin.js`](https://github.com/toandien236/cafe-management-system/blob/main/admin.js) |
| Supabase browser client | [`js/supabase.js`](https://github.com/toandien236/cafe-management-system/blob/main/js/supabase.js) |
| Schema Supabase | [`database/supabase-schema.sql`](https://github.com/toandien236/cafe-management-system/blob/main/database/supabase-schema.sql) |
| Chính sách RLS và RPC | [`database/firebase-to-supabase.sql`](https://github.com/toandien236/cafe-management-system/blob/main/database/firebase-to-supabase.sql) |
| Schema HR | [`employee-hr.sql`](https://github.com/toandien236/cafe-management-system/blob/main/employee-hr.sql) |
| Migration dữ liệu cũ | [`scripts/migrate-firebase-to-supabase.js`](https://github.com/toandien236/cafe-management-system/blob/main/scripts/migrate-firebase-to-supabase.js) |

Web config Firebase và Supabase anon key là cấu hình client; chúng không thay thế phân quyền. Dữ liệu phải được bảo vệ bằng Firestore Security Rules hoặc Supabase RLS. Không đưa service-role key, service account, mật khẩu hay token vào trình duyệt, repository hoặc wiki.

## Chạy local

Yêu cầu Python 3 hoặc Node.js. Từ thư mục repository chạy:

```powershell
python -m http.server 5500
```

Sau đó mở:

- `http://localhost:5500/index.html` — website khách
- `http://localhost:5500/admin.html` — quản trị
- `http://localhost:5500/order.html?table=01` — gọi món bàn 01
- `http://localhost:5500/qr.html` — tạo QR
- `http://localhost:5500/inventory.html` — kho
- `http://localhost:5500/hr.html` — nhân sự

Trang có thể tải dù chưa cấu hình backend, nhưng thao tác dữ liệu cần Firebase/Supabase hợp lệ, schema đã triển khai và quyền Rules/RLS phù hợp.

## Kiểm thử và phát hành

Các test Node hiện có bao gồm đăng nhập admin Firebase mock, ghi đơn QR Firestore mock, hồ sơ khách, doanh thu, HR Auth và mapping migration:

```powershell
node --test
```

Test mock không xác minh project production. Trước phát hành cần test live có kiểm soát: đăng nhập, Rules/RLS, đặt bàn, QR, đơn, thanh toán, doanh thu, kho, HR, lỗi mạng, sao lưu và khôi phục.

## Quy tắc an toàn dữ liệu

- Không đưa thông tin đăng nhập hoặc secrets vào ticket, chat, commit hay wiki.
- Không chạy schema khởi tạo có `DROP TABLE` lên database có dữ liệu nếu chưa backup và duyệt rõ.
- Migration phải có backup, dry-run, quyền đọc/ghi, kiểm tra số lượng/giá trị trước-sau và giữ dữ liệu nguồn tới khi đối soát xong.
- Không chuyển traffic sang backend mới trước khi chứng minh dashboard nhận đúng đơn/đặt bàn và doanh thu không trùng/thiếu.
- Khi thay kiến trúc hoặc quyền, cập nhật tài liệu này và [đặc tả sản phẩm](Product-Vision-and-Requirements).
