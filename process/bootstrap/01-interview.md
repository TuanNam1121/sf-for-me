# Bootstrap 1 — Phỏng vấn khởi động (chỉ chạy một lần khi dự án còn mới tinh)

Agent hỏi **từng câu một**, mỗi câu kèm **đề xuất** để chủ dự án quyết.
Không hỏi dồn, không tự đoán. Câu chưa quyết được: làm theo đề xuất và ghi
vào file cần chốt (`open-questions.md`).

## Nội dung cần hỏi

1. Dự án là gì, phục vụ ai, bài toán chính là gì?
2. Tech stack: chọn một stack profile trong `../../stacks/`
   (Spring Boot + React, Spring Boot + Angular, Next.js,
   Go + React, Go + Angular) hay stack khác?
3. Database nào? (Hỏi riêng, không mặc định theo stack.)
4. Style UI: mô tả bằng lời + ảnh tham chiếu. Từ đó agent tạo `style.md`
   chi tiết ở gốc project theo `../../templates/style.md`.
5. Layout dashboard: sidebar gồm mục nào, header chứa gì, footer chứa gì?
6. Thông tin người dùng cơ bản trong module CRUD gồm trường nào?
   (Đề xuất mặc định: họ tên, email, số điện thoại, avatar,
   trạng thái hoạt động, ngày tạo/cập nhật.)
7. Dự án đã có sẵn tài liệu gì (ý tưởng, SRS, SDS, ERD, database)?
   Ghi nhận để nạp vào `artifacts/` ở bước 3.

## Đầu ra của bước này

- Stack profile đã chọn, database đã rõ.
- `style.md` đã tạo ở gốc project.
- Danh mục skill trong `../../skills/README.md` đã cài vào project.
- Câu hỏi chưa quyết đã nằm trong file cần chốt.
