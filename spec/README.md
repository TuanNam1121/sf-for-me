# Spec — Toàn bộ tính năng/usecase của dự án

Đơn vị tính năng là **usecase dạng hành động** (động từ + đối tượng):
`createUser`, `updateUser`, `viewUserDetail`, `viewListUser`,
`checkOut`, `createPayment` — không phải module lớn kiểu
`UserManagement`. Một vòng workflow tính năng xử lý đúng một usecase.

Usecase được **gom theo cụm/domain** để dễ quản lý: mỗi cụm một thư mục
trong `spec/`, ví dụ `spec/user/create-user.md`,
`spec/user/update-user.md`, `spec/order/check-out.md`,
`spec/payment/create-payment.md`. Cụm là hộp chứa để quản lý; usecase
mới là đơn vị làm việc, branch và MR đặt theo usecase, ví dụ
`feature/create-user`.

BA viết mô tả từng usecase theo mẫu `../templates/spec-feature.md`.
Dev đọc spec để code; tester dựa vào cả artifacts lẫn spec để viết
test case.

Bảng tổng dưới đây là bức tranh toàn cảnh tính năng của dự án; agent cập
nhật trạng thái mỗi khi một vòng workflow tính năng chuyển bước.

Mỗi tính năng có một mã ngắn `F-<MODULE>-<số>` để truy vết
yêu cầu → spec → test case → MR/video.

| Mã | Cụm | Usecase | File spec | Trạng thái | Branch/MR |
|---|---|---|---|---|---|
| | | _(chưa có usecase nào)_ | | | |

Trạng thái dùng chung: `chưa làm` → `đang grill` → `đang code` →
`đang test` → `chờ merge` → `đã xác nhận`.
