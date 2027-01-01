# Tính năng 1 — Nạp yêu cầu và grill (BA)

Điểm bắt đầu của một vòng: chủ dự án đẩy một yêu cầu tính năng vào — ý
tưởng/mô tả bằng lời, hoặc tài liệu có sẵn (SRS, SDS, ERD, database...).

Đơn vị của một vòng là **một usecase dạng hành động** (`createUser`,
`updateUser`, `checkOut`, `createPayment`...), không phải cả module
(`UserManagement`). Usecase thuộc về một **cụm/domain** (user, order,
payment...) để gom quản lý trong `spec/<cụm>/`; xem `../../spec/README.md`.
Yêu cầu đẩy vào mà lớn hơn một usecase thì BA tách thành các usecase
thuộc cụm tương ứng và grill để chủ dự án chốt thứ tự chạy từng cái.

1. BA (skill superpowers) đọc yêu cầu cùng artifacts và spec hiện có của
   dự án, xác định usecase, cụm của nó, phạm vi và phần bị ảnh hưởng.
2. BA đánh giá còn thiếu chỗ nào tới mức **business rule, edge case**,
   luồng chính, luồng thay thế, exception, chỗ mâu thuẫn giữa tài liệu.
3. Grill chủ dự án: **từng câu một, mỗi câu kèm đề xuất** và lý do.
   Không tự bịa business rule/edge case thay cho việc grill.
4. Lặp đánh giá → grill cho đến khi **đủ**: toàn bộ luồng chính, luồng
   thay thế và exception đã định nghĩa đủ, toàn bộ business rule đã phân
   tích đủ. BA là người phân tích và kết luận đã đủ hay chưa.
5. Câu chủ dự án chưa quyết được: làm theo phương án đã quyết như giả
   định làm việc, ghi vào file cần chốt để chốt với team sau.
