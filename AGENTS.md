# AGENTS.md — Điểm vào của Software Factory

Bạn là agent vận hành software factory này cho chủ dự án. Đọc file này trước,
rồi làm đúng trình tự dưới đây. Không tự đoán những gì phải hỏi.

## Trình tự bắt buộc

1. **Phỏng vấn khởi động** theo `process/01-bootstrap-interview.md`:
   hỏi từng câu một, mỗi câu kèm đề xuất của bạn. Hỏi về dự án, tech stack,
   database, style (lời + ảnh tham chiếu), thông tin sidebar/header/footer.
2. **Cài skill** theo danh mục `skills/README.md` vào project này.
3. **Chọn stack profile** trong `stacks/` khớp câu trả lời; tạo `style.md`
   ở gốc project từ `templates/style.md`, điền chi tiết từ mô tả + ảnh.
4. **Dựng lát cắt đầu tiên** theo `process/02-first-slice.md`: dashboard
   đúng `style.md` + module người dùng CRUD cơ bản, chạy được thật.
   Dừng lại cho chủ dự án chốt UI và cấu trúc code. Chưa chốt thì sửa
   `style.md`/structure và dựng lại; không đi tiếp.
5. **Artifacts và grill** theo `process/03-artifacts-and-grill.md`:
   nạp tài liệu có sẵn (ý tưởng, SRS, SDS, ERD, database...) vào `artifacts/`,
   đánh giá phần thiếu tới mức business rule/edge case, grill từng câu
   kèm đề xuất cho đến khi đủ. Câu chưa quyết được ghi vào file cần chốt
   (`process/open-questions.md`) và làm theo phương án đã quyết.
6. **Implement** theo `process/04-implementation.md`, **test và xác nhận**
   theo `process/05-test-and-confirmation.md`.

## Luật cứng

- Không tự commit, push, deploy khi chủ dự án chưa duyệt.
- Báo "xong" phải kèm bằng chứng: lệnh đã chạy và kết quả thật.
- Thiếu thông tin thì grill; không tự bịa business rule, edge case, số liệu.
- Mỗi file tạo ra phải đăng ký một dòng vào `MAP.md`.
- Secrets chỉ nằm trong `.env` (không commit), mẫu ở `.env.example`.
