# Stack profile — Next.js (fullstack)

> Bản đầu tiên: structure khởi điểm, sẽ chốt dần qua sử dụng thật.
> Database không gắn cứng vào profile; hỏi chủ dự án ở phỏng vấn khởi động.

## Cấu trúc thư mục

```text
src/
  app/          route và trang (App Router), gồm api/ cho route handler
  components/   component dùng chung, gồm layouts/ (sidebar/header/footer)
  lib/          logic dùng chung, kết nối database, tiện ích
  models/       định nghĩa dữ liệu
  styles/       style toàn cục theo style.md
public/
docker-compose.yml   (nếu database chạy local bằng Docker)
```

## Quy ước

- Đặt tên theo chuẩn của từng ngôn ngữ/framework; một file một trách nhiệm.
- API tổ chức theo resource; lỗi trả về một format thống nhất
  (mã lỗi, thông điệp, chi tiết nếu có), xử lý tập trung một chỗ.
- Giao diện bám `style.md` của dự án; layout sidebar/header/footer
  là component dùng chung, không lặp lại ở từng trang.
- Secrets chỉ trong `.env`, mẫu ở `.env.example`.

## Chạy local

`npm install && npm run dev`. Database theo lựa chọn ở phỏng vấn.

## Build / test

`npm run build` và test của project nếu có.
