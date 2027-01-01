# Stack profile — Go + React

> Bản đầu tiên: structure khởi điểm, sẽ chốt dần qua sử dụng thật.
> Database không gắn cứng vào profile; hỏi chủ dự án ở phỏng vấn khởi động.

## Cấu trúc thư mục

```text
backend/   Go
  cmd/server/        điểm vào
  internal/
    handler/  service/  repository/  model/  config/
frontend/  React + TypeScript
  src/
    pages/  components/  layouts/  services/  hooks/  types/  styles/
docker-compose.yml
```

## Mặc định công nghệ

Bootstrap chỉ hỏi khi chủ dự án muốn khác mặc định:

- Backend: Go bản mới nhất, router dùng thư viện chuẩn `net/http`
  trước, chỉ thêm framework khi dự án thật sự cần. Truy cập database
  bằng sqlc hoặc GORM tùy loại database. Test: `go test`.
- Frontend: React + TypeScript + Vite, Tailwind CSS, gọi API qua lớp
  `services/` riêng. Test: Vitest.
- Có thư viện hỗ trợ tốt thì import về dùng, không tự code lại.

## Quy ước

- Đặt tên theo chuẩn của từng ngôn ngữ/framework; một file một trách nhiệm.
- API tổ chức theo resource; lỗi trả về một format thống nhất
  (mã lỗi, thông điệp, chi tiết nếu có), xử lý tập trung một chỗ.
- Giao diện bám `style.md` của dự án; layout sidebar/header/footer
  là component dùng chung, không lặp lại ở từng trang.
- Secrets chỉ trong `.env`, mẫu ở `.env.example`.

## Chạy local

Backend: `go run ./cmd/server`. Frontend: `npm install && npm run dev`. Database chạy bằng Docker Compose nếu đã thống nhất ở phỏng vấn.

## Build / test

Backend: `go test ./...`. Frontend: `npm run build` và test của project nếu có.
