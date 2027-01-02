# Workflow tính năng — một yêu cầu tính năng, một vòng chạy

Workflow vận hành chính của factory sau bootstrap. Chủ dự án đẩy **một yêu
cầu tính năng** vào thì chạy một vòng; không gộp nhiều tính năng một vòng.

Bắt đầu vòng thì tạo file trạng thái theo `../../templates/run-state.md`
cạnh spec của usecase và cập nhật checklist sau mỗi bước. Trước khi code
phải báo được đang ở bước nào, branch nào, spec nào; chưa đủ thì dừng.
Chỉ nói hoàn thành khi test pass có bằng chứng, video đã upload Google
Drive và PR/MR đã tự tạo kèm link video + spec.

## Trình tự một vòng

| Bước | File | Vai | Đầu ra |
|---|---|---|---|
| 1. Nạp yêu cầu và grill | `01-intake-and-grill.md` | BA | Yêu cầu đã rõ tới business rule/edge case |
| 2. Tạo branch, viết spec | `02-branch-and-spec.md` | BA | Branch riêng; spec trong `spec/`; artifacts đã cập nhật |
| 3. Implement | `03-implement.md` | Dev | Tính năng chạy được trên branch |
| 4. Test và quay video | `04-test-and-video.md` | Tester | Test case pass; video tính năng chạy |
| 5. BA nghiệm thu, tạo MR | `05-mr-and-merge.md` | BA → chủ dự án | MR kèm video; chủ dự án review và tự merge |

Không có cổng duyệt spec trước khi code: BA kết luận đã đủ là dev code luôn
trên branch riêng. Hai cổng nghiệm thu nằm ở cuối: BA xem video đối chiếu
spec, oke mới tạo MR; chủ dự án xem video và kiểm tra code trên MR, oke
rồi tự merge. Agent không bao giờ tự merge.

## Phân vai tài liệu

- `../../artifacts/` — tài liệu tổng của dự án (SRS, SDS, ERD/database,
  API contract...), cả BA, tester và dev cùng dựa vào để làm.
- `../../spec/` — BA viết mô tả từng tính năng/usecase; dev đọc spec để
  code; tester dựa vào cả artifacts lẫn spec để viết test case.
- Grill xong, đặc tả cuối ghi vào `spec/` đồng thời cập nhật artifacts
  liên quan, không để hai nơi lệch nhau.
- Câu chưa quyết được nằm ở file cần chốt (`../open-questions.md`), làm
  theo phương án đã quyết trong lúc chờ chốt với team.
- Vòng lặp bug dev ↔ tester (giới hạn 3 vòng) và quy tắc conflict khi
  tính năng chạy song song: xem `loops-and-conflicts.md`.
- Sửa tính năng đã merge vẫn là một vòng tính năng với đầu vào là yêu
  cầu thay đổi, thêm phân loại, impact analysis và regression test:
  xem `changes.md`.
