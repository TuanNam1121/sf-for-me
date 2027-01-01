# Bootstrap 2 — Lát cắt đầu tiên (checkpoint UI + cấu trúc code)

Mục đích duy nhất: chủ dự án nhìn bản chạy được mà xác nhận **style UI** và
**cấu trúc code** đã đúng mong đợi hay chưa, trước khi xây tiếp.

## Phạm vi

- Dashboard đúng `style.md`: sidebar/header/footer chứa thông tin đã define
  ở bước 1.
- Module quản lý người dùng: CRUD thông tin cơ bản, kèm tìm kiếm/phân trang
  nếu đã thống nhất. **Chưa phân quyền, chưa đăng nhập** ở lát cắt này.
- Dựng từ frontend tới backend theo đúng stack profile đã chọn:
  package structure, file structure, code structure/style của profile đó.
- Chạy được thật ở local bằng cách chạy ghi trong stack profile;
  dữ liệu người dùng lưu ở database đã chọn.

## Tiêu chí nghiệm thu

- Dashboard + module người dùng chạy được thật ở local, CRUD hoạt động
  trên database đã chọn.
- Giao diện đúng `style.md` đã chốt: layout sidebar/header/footer,
  màu sắc, mật độ thông tin.
- Code đúng cấu trúc của stack profile: thư mục, package, naming,
  tổ chức API và xử lý lỗi.
- Lệnh build/test của stack profile chạy xanh, có kết quả thật kèm theo.

## Cách xác nhận

1. Agent báo cáo: cách chạy, ảnh/video dashboard và module người dùng,
   cấu trúc thư mục đã dựng, lệnh build/test đã chạy và kết quả.
2. Chủ dự án xem và chốt: đúng style chưa, đúng cấu trúc chưa.
3. Chưa đúng: sửa `style.md` hoặc structure, dựng lại lát cắt.
   Lặp đến khi chốt.
4. Chốt xong, bootstrap kết thúc. Từ đây mọi tính năng của dự án đi qua
   workflow tính năng ở `../feature/`, không quay lại bootstrap.
