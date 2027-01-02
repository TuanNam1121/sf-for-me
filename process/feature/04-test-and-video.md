# Tính năng 4 — Test và quay video (Tester)

- Tester (skill webapp-testing) dựa vào **artifacts + spec** viết test
  case cho tính năng: luồng chính, luồng thay thế, exception, từng
  business rule và edge case. Mỗi test case có mã `TC-<MODULE>-<số>`
  và ghi mã tính năng `F-<MODULE>-<số>` mà nó kiểm chứng, để truy vết
  và lọc đúng test khi chạy regression. Test case và kết quả ghi vào
  `../../artifacts/test-plan.md` của dự án.
- Chạy test trên branch tính năng: giao diện bằng Playwright qua
  webapp-testing, backend/API bằng lệnh test của stack profile.
- Thấy bug thì trả lại dev sửa trên cùng branch, test lại; lặp đến khi
  pass hết, theo quy tắc vòng lặp ở `loops-and-conflicts.md` (bug kèm
  bằng chứng, phân loại trước khi sửa, tối đa 3 vòng cho cùng một bug).
  Người code không tự chấm bài của mình.
- Pass hết thì quay **video tính năng đang chạy** làm bằng chứng chuyển
  cho BA nghiệm thu ở bước 5. Agent tự **upload video lên Google Drive**
  của chủ dự án và lấy link chia sẻ để đính kèm vào PR/MR; không commit
  file video vào repo. Link phải mở xem được bởi chủ dự án (kiểm tra lại
  sau khi upload), đặt tên file theo mã + tên usecase và ngày quay.
