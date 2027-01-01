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
   (một yêu cầu tính năng một vòng: grill → branch riêng → BA viết spec →
   dev code → tester test và quay video → BA nghiệm thu video, tạo MR kèm
   video → chủ dự án review và tự merge). Xem `process/README.md`.
2. **Hồ sơ của từng dự án** (`artifacts/` và `spec/`) — artifacts là tài
   liệu tổng (ý tưởng, SRS, SDS, ERD/database, API contract, test plan,
   hồ sơ xác nhận, file cần chốt) để cả BA, tester, dev cùng dựa vào;
   `spec/` chứa mô tả từng tính năng/usecase do BA viết cho dev code,
   tester dựa vào cả hai để viết test case.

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
5. Chốt xong, bootstrap kết thúc. Từ đây mỗi yêu cầu tính năng chạy một
   vòng workflow tính năng: grill, branch riêng, BA viết spec, dev code,
   tester test và quay video, BA nghiệm thu video rồi tạo MR kèm video,
   chủ dự án review và tự merge.

## Nguyên tắc

- Chủ dự án chịu trách nhiệm cuối với code lên GitHub/production;
  agent không tự commit/push/deploy khi chưa được duyệt.
- Không tin báo cáo miệng: xong phải có bằng chứng (test, build, before/after).
- Thiếu thông tin thì grill, không tự bịa business rule/edge case.
- Chưa quyết được thì làm theo phương án đã quyết và ghi vào file cần chốt.
- Factory độc lập agent: lõi là Markdown, agent nào đọc cũng vận hành được.
