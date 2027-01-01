# Spec — Toàn bộ tính năng/usecase của dự án

BA viết mô tả từng tính năng/usecase vào thư mục này, mỗi tính năng một
file `spec/<tên-tính-năng>.md` theo mẫu `../templates/spec-feature.md`.
Dev đọc spec để code; tester dựa vào cả artifacts lẫn spec để viết
test case.

Bảng tổng dưới đây là bức tranh toàn cảnh tính năng của dự án; agent cập
nhật trạng thái mỗi khi một vòng workflow tính năng chuyển bước.

Mỗi tính năng có một mã ngắn `F-<MODULE>-<số>` để truy vết
yêu cầu → spec → test case → MR/video.

| Mã | Tính năng/usecase | File spec | Trạng thái | Branch/MR |
|---|---|---|---|---|
| | _(chưa có tính năng nào)_ | | | |

Trạng thái dùng chung: `chưa làm` → `đang grill` → `đang code` →
`đang test` → `chờ merge` → `đã xác nhận`.
