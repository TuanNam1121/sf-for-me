# SF for me — Software Factory cá nhân

Một repo để clone về mỗi khi có dự án mới. Agent đọc `AGENTS.md`, phỏng vấn
chủ dự án về tech stack, database và style, dựng lát cắt đầu tiên chạy được
để chốt UI + cấu trúc code, rồi vận hành quy trình cố định trên artifacts
của dự án cho tới khi sản phẩm hoàn thành và được xác nhận.

> Trạng thái: **bản đầu tiên (v0.1)** — khung quy trình, stack profile và
> template. Nhiều chi tiết còn để mở, sẽ chốt dần qua sử dụng thật.

## Hai phần của repo

1. **Quy trình cố định** (`process/`, `stacks/`, `skills/`, `templates/`) —
   dùng chung cho mọi dự án, gồm hai workflow tách bạch: **bootstrap**
   (chỉ chạy một lần khi dự án còn mới tinh) và **workflow tính năng**
   (lặp lại mỗi khi có yêu cầu tính năng: nạp yêu cầu → phân tích/grill →
   kế hoạch → implement → test/xác nhận). Xem `process/README.md`.
2. **Artifacts của từng dự án** (`artifacts/`) — toàn bộ hồ sơ requirement
   của dự án đang chạy: ý tưởng, SRS, SDS, ERD/database, API contract,
   kế hoạch implement, test plan, hồ sơ xác nhận, file cần chốt.
   Dự án có sẵn tài liệu thì đẩy vào đây; thiếu phần nào agent grill
   (phỏng vấn từng câu kèm đề xuất) cho đến khi đủ.

## Bắt đầu một dự án mới

1. Clone repo này về thư mục dự án.
2. Cho agent đọc `AGENTS.md`. Agent sẽ phỏng vấn từng câu một:
   dự án gì, tech stack nào, database nào, style ra sao (lời + ảnh).
3. Agent cài các skill trong `skills/README.md` vào project, tạo `style.md`
   từ mô tả + ảnh, và dựng **lát cắt đầu tiên**: dashboard đúng style với
   sidebar/header/footer, cộng module quản lý người dùng CRUD cơ bản
   (chưa phân quyền).
4. Chủ dự án xem bản chạy được, chốt UI và cấu trúc code. Chưa đúng thì
   sửa `style.md`/structure rồi dựng lại lát cắt.
5. Chốt xong, bootstrap kết thúc. Từ đây mỗi tính năng đi qua workflow
   tính năng: đẩy yêu cầu vào, agent nạp vào artifacts, grill phần thiếu,
   lập kế hoạch, implement, test và xác nhận.

## Nguyên tắc

- Chủ dự án chịu trách nhiệm cuối với code lên GitHub/production;
  agent không tự commit/push/deploy khi chưa được duyệt.
- Không tin báo cáo miệng: xong phải có bằng chứng (test, build, before/after).
- Thiếu thông tin thì grill, không tự bịa business rule/edge case.
- Chưa quyết được thì làm theo phương án đã quyết và ghi vào file cần chốt.
- Factory độc lập agent: lõi là Markdown, agent nào đọc cũng vận hành được.
