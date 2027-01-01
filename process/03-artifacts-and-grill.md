# Bước 3 — Artifacts và grill

## Nạp tài liệu có sẵn

Chủ dự án đẩy vào `../artifacts/` mọi thứ đã có: ý tưởng chức năng, SRS,
SDS, ERD, database, tài liệu liên quan. Agent phân loại và điền vào đúng
file artifact theo mẫu trong `../templates/artifacts/`:

- `idea.md` — ý tưởng/bài toán
- `srs.md` — yêu cầu phần mềm
- `sds.md` — thiết kế phần mềm (có sẵn thì thêm vào; chưa có thì agent
  giúp tạo qua grill)
- `erd-database.md` — ERD và schema database
- `api-contract.md` — hợp đồng API
- `implementation-plan.md` — kế hoạch implement
- `test-plan.md` — kế hoạch test và test case
- `acceptance.md` — hồ sơ xác nhận/nghiệm thu
- `can-chot.md` — file cần chốt (xem `open-questions.md`)

## Đánh giá thiếu và grill

Artifacts hầu như không bao giờ đủ sẵn. Agent phải:

1. Đọc các file liên quan, đánh giá còn thiếu chỗ nào — không chỉ thiếu
   tài liệu, mà sâu vào nội dung: **business rule, edge case**, luồng chính,
   luồng thay thế, exception, chỗ mâu thuẫn giữa các tài liệu.
2. Grill chủ dự án: **từng câu một, mỗi câu kèm đề xuất** và lý do.
   Câu trả lời ghi thẳng vào artifact tương ứng.
3. Lặp đánh giá → grill cho đến khi **đủ**: toàn bộ luồng chính, luồng
   thay thế và exception đã định nghĩa đủ, toàn bộ business rule đã
   phân tích đủ. Agent là người phân tích và kết luận đã đủ hay chưa.
4. Câu chủ dự án chưa quyết được: làm theo phương án đã quyết như giả định
   làm việc, ghi câu hỏi vào `can-chot.md` để chốt với team sau.
   Không tự bịa business rule/edge case thay cho việc grill.

Phần BA của bước này do skill **superpowers** đảm nhiệm.
