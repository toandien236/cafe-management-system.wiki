Wiki này mô tả cách sử dụng và cấu trúc hiện tại của website quản lý quán cà phê của sinh viên trường cmc. Đối chiếu với mã nguồn trong repository; khi kiến trúc thay đổi, cập nhật tài liệu cùng lúc với chức năng.

## Mục lục

- [Tổng quan](#tổng-quan)
- [Các trang và chức năng](#các-trang-và-chức-năng)
- [Luồng nghiệp vụ](#luồng-nghiệp-vụ)
- [Kiến trúc và lưu trữ dữ liệu](#kiến-trúc-và-lưu-trữ-dữ-liệu)
- [Chạy trên máy phát triển](#chạy-trên-máy-phát-triển)
- [Kiểm thử và triển khai](#kiểm-thử-và-triển-khai)
- [Bảo mật và vận hành](#bảo-mật-và-vận-hành)
- [Cấu trúc repository](#cấu-trúc-repository)

## Tổng quan

Mocha & Miso là website giới thiệu quán cà phê và bộ công cụ vận hành gồm đặt bàn, gọi món bằng mã QR, theo dõi doanh thu, quản lý kho và quản lý nhân sự. Giao diện được xây dựng bằng HTML, CSS và JavaScript; dữ liệu và xác thực được kết nối trực tiếp từ trình duyệt đến các dịch vụ Firebase hoặc Supabase tùy phân hệ.

> **Lưu ý kiến trúc:** README gốc còn mô tả Supabase là backend chính cho toàn hệ thống. Hiện trạng mã nguồn là kiến trúc kết hợp: Firebase/Firestore phục vụ đặt bàn, gọi món và doanh thu; Supabase/PostgreSQL phục vụ kho và nhân sự.

## Các trang và chức năng

| Trang | Chức năng | Mã nguồn chính |
|---|---|---|
| [`index.html`](../index.html) | Website khách hàng, thông tin quán, thực đơn và form đặt bàn | [`main.js`](../main.js), [`css/style.css`](../css/style.css) |
| [`admin.html`](../admin.html) | Đăng nhập quản trị; xử lý đặt bàn, hồ sơ khách, lượt ghé và đơn gọi món | [`admin.js`](../admin.js) |
| [`revenue.html`](../revenue.html) | Báo cáo doanh thu dựa trên các đơn gọi món đã thanh toán; tra cứu theo ngày, tháng, năm | [`admin.js`](../admin.js) |
| [`order.html`](../order.html) | Thực đơn và giỏ hàng gọi món tại bàn qua QR | [`js/order.js`](../js/order.js), [`css/order.css`](../css/order.css) |
| [`qr.html`](../qr.html) | Tạo và in mã QR dẫn đến trang gọi món theo số bàn | QRCode.js tải từ CDN |
| [`inventory.html`](../inventory.html) | Quản lý nguyên liệu, tồn kho, phiếu nhập và phiếu xuất | [`js/inventory.js`](../js/inventory.js) |
| [`hr.html`](../hr.html) | Quản lý nhân viên, ca làm, chấm công và bảng lương | [`employee-management.js`](../employee-management.js), [`staff-operations.js`](../staff-operations.js) |

## Luồng nghiệp vụ

### Đặt bàn

1. Khách gửi thông tin từ form trên website.
2. Đặt bàn được xử lý qua Firebase/Firestore; Cloud Function `createReservationWithTable` hỗ trợ gán bàn theo ngày và khung giờ.
3. Nhân viên xem danh sách đặt bàn trong `admin.html`, lọc/tìm kiếm và cập nhật trạng thái.
4. Đặt bàn đã xác nhận có thể được ghi nhận lượt ghé. Lịch sử lượt ghé lưu trong `reservationVisits`.
5. Cloud Functions có trigger gửi email khi đặt bàn được tạo hoặc trạng thái thay đổi. Cấu hình SMTP cần được cung cấp an toàn cho môi trường Functions.

### Gọi món và thanh toán

1. Mã QR mở `order.html?table=01` (thay `01` bằng số bàn).
2. Khách chọn món và gửi đơn. Đơn mới có `status: new`, `paymentStatus: unpaid`.
3. Nhân viên theo dõi đơn trong trang quản trị và chuyển qua các trạng thái chuẩn bị/phục vụ.
4. Khi thu tiền, thao tác **Đã thanh toán** cập nhật đơn thành `paymentStatus: paid`, `status: completed` và ghi `paidAt`.
5. `revenue.html` lắng nghe collection `orders` theo thời gian thực, chỉ lấy đơn có trạng thái `paid`. Doanh thu là dữ liệu tổng hợp từ các đơn này, không phải bản ghi doanh thu độc lập.
6. Bộ lọc ngày, tháng và năm áp dụng lên ngày thanh toán; bộ lọc có thể kết hợp. **Xóa lọc** hiển thị lại toàn bộ đơn đã thanh toán.

### Kho nguyên liệu

Trang `inventory.html` sử dụng Supabase để quản lý bảng `inventory`, `stock_imports` và `stock_exports`. Phiếu nhập/xuất cập nhật số lượng tồn và lưu lịch sử giao dịch.

### Nhân sự

Trang `hr.html` dùng xác thực Firebase cho quyền truy cập. Dữ liệu nghiệp vụ nhân sự được đọc/ghi qua Supabase, gồm nhân viên, ca làm, chấm công và bảng lương.

## Kiến trúc và lưu trữ dữ liệu

### Firebase

- Cấu hình ứng dụng trình duyệt: [`js/firebase-config.js`](../js/firebase-config.js).
- Khởi tạo Firebase Auth và Firestore (compat): [`firebase.js`](../firebase.js).
- Luật Firestore: [`firestore.rules`](../firestore.rules).
- Firebase Hosting và tham chiếu luật: [`firebase.json`](../firebase.json).
- Cloud Functions: [`functions/index.js`](../functions/index.js).

Các collection Firestore được quy tắc truy cập hiện tại mô tả:

| Collection | Nội dung |
|---|---|
| `reservations` | Đặt bàn |
| `reservationRequests` | Dấu idempotency cho yêu cầu đặt bàn |
| `reservationVisits` | Lịch sử lượt ghé của khách |
| `orders` | Đơn gọi món và trạng thái thanh toán |
| `tableAllocationDays` | Bộ đếm phiên bản dùng để đồng bộ phân bàn theo ngày |

### Supabase

- Khởi tạo client: [`js/supabase.js`](../js/supabase.js).
- Schema bảng: [`database/supabase-schema.sql`](../database/supabase-schema.sql).
- Kho dùng các bảng `inventory`, `stock_imports`, `stock_exports`.
- Nhân sự dùng các bảng `employees`, `employee_shifts`, `employee_attendance`, `employee_payroll`; schema khởi tạo nhân viên có trong [`employee-management.sql`](../employee-management.sql).

Firebase Web config và Supabase anon key là thông tin phía client, không thay thế phân quyền. Quyền truy cập phải được cấu hình đúng bằng Firestore Rules và Supabase RLS. Không đưa service-role key, mật khẩu SMTP, token hay bí mật khác vào mã frontend hoặc tài liệu.

## Chạy trên máy phát triển

Yêu cầu: Python 3 hoặc Node.js (để chạy server/test), cùng cấu hình Firebase và Supabase hợp lệ nếu cần kết nối dữ liệu.

Trong PowerShell, chuyển đến thư mục repository rồi chạy một server tĩnh:

```powershell
python -m http.server 5500
```

Hoặc dùng extension Live Server trong VS Code. Không nên mở trực tiếp HTML bằng `file://`, vì SDK, module và các yêu cầu mạng cần một origin HTTP.

Các địa chỉ thường dùng:

- Website khách: `http://localhost:5500/index.html`
- Quản trị: `http://localhost:5500/admin.html`
- Doanh thu: `http://localhost:5500/revenue.html`
- Gọi món bàn 01: `http://localhost:5500/order.html?table=01`
- QR: `http://localhost:5500/qr.html`
- Kho: `http://localhost:5500/inventory.html`
- Nhân sự: `http://localhost:5500/hr.html`

Một số phân hệ cần credentials và rules/policies đã triển khai trước khi có thể sử dụng đầy đủ. Nếu Firebase hoặc Supabase chưa được cấu hình, trang tĩnh vẫn có thể tải nhưng thao tác dữ liệu sẽ không hoạt động.

## Kiểm thử và triển khai

### Kiểm thử

Các kiểm thử nằm trong [`tests/`](../tests/), sử dụng test runner tích hợp của Node.js:

```powershell
node --test
```

Các trường hợp bao gồm gọi món QR, phân bàn, nghiệp vụ lượt ghé khách hàng và quy tắc mã lỗi Functions. Đây là kiểm thử tự động; vẫn cần kiểm tra thủ công luồng đăng nhập, đồng bộ Firestore/Supabase và các thao tác giao diện trong môi trường cấu hình thật.

### Triển khai Firebase Hosting và Firestore Rules

1. Cài Firebase CLI và đăng nhập vào đúng tài khoản/project.
2. Kiểm tra alias project trong `.firebaserc` cục bộ; không sao chép thông tin nhạy cảm vào wiki.
3. Triển khai Hosting và rules theo cấu hình trong `firebase.json`:

```powershell
firebase deploy --only hosting,firestore:rules
```

`firebase.json` hiện không khai báo mục `functions`; triển khai Functions cần xác nhận cấu hình, runtime và secrets của project trước khi chạy deploy riêng.

Hosting đang loại trừ `docs/`, `tests/`, `functions/`, SQL và các tệp cấu hình khỏi nội dung public. Do đó wiki này phục vụ người bảo trì trong repository, không phải trang được xuất bản cùng website.

## Bảo mật và vận hành

- Không coi việc ẩn giao diện quản trị là kiểm soát quyền. Firestore Rules và Supabase RLS phải giới hạn dữ liệu thực sự.
- Tài khoản có email khớp trong mã client vẫn cần được cấp quyền đúng ở Firebase Auth và Rules; client-side email check chỉ phục vụ giao diện.
- Không commit hoặc chia sẻ `.env`, mật khẩu, token, Firebase service account hoặc Supabase service-role key.
- Khi thay đổi schema, cập nhật Rules/RLS, mã đọc/ghi, dữ liệu mẫu, kiểm thử và wiki liên quan.
- Khi sửa logic dùng `admin.js` trên nhiều trang, cập nhật query version trong HTML để trình duyệt không tiếp tục dùng file cũ trong cache.
- Doanh thu hiện phản ánh các đơn gọi món có `paymentStatus = paid`; doanh thu không tự bao gồm đặt bàn, kho hoặc khoản thu khác.

## Cấu trúc repository

```text
assets/                   Hình ảnh và nhận diện thương hiệu
css/                      CSS website, quản trị và gọi món
database/                 Schema và seed SQL cho Supabase
docs/                     Tài liệu kiến trúc và wiki
functions/                Firebase Cloud Functions
js/                       Client JavaScript theo phân hệ
tests/                    Kiểm thử Node.js
admin.html, admin.js      Cổng quản trị
revenue.html              Báo cáo doanh thu từ đơn đã thanh toán
order.html                Gọi món qua QR
inventory.html            Quản lý kho
hr.html                   Quản lý nhân sự
index.html                Website khách hàng
firestore.rules           Quy tắc truy cập Firestore
firebase.json             Cấu hình Firebase Hosting và Firestore Rules
```

Tài liệu hướng dẫn chi tiết sẵn có:

- [README.md](../README.md) — hướng dẫn phát triển và tài liệu nền hiện có; một số phần mô tả Supabase có thể chưa phản ánh toàn bộ kiến trúc Firebase hiện tại.
- [architecture.md](./architecture.md) — góc nhìn kiến trúc chi tiết.
- [CUSTOMER_CARE_GUIDE.md](../CUSTOMER_CARE_GUIDE.md) — hồ sơ khách và lượt ghé.
- [CUSTOMER_CARE_TEST_PLAN.md](../CUSTOMER_CARE_TEST_PLAN.md) — kế hoạch kiểm thử chăm sóc khách hàng.

