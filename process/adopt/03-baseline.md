# Adopt 3 — Kiểm chứng nền (checkpoint thay lát cắt đầu tiên)

Mục đích: chủ dự án xác nhận agent đã hiểu đúng dự án và chạy được nó,
trước khi nhận yêu cầu tính năng đầu tiên.

## Việc cần làm

1. Chạy dự án ở local theo cách đã khảo sát; ghi lại lệnh chạy và
   kết quả thật.
2. Chạy build/test hiện có; ghi lại kết quả làm mốc nền. Test đang
   đỏ sẵn thì ghi rõ đỏ ở đâu, không tự sửa trong adopt.
3. Báo cáo cho chủ dự án: tóm tắt hiện trạng, hồ sơ đã lập
   (`artifacts/`, `spec/`, `style.md`, stack profile), kết quả chạy
   và build/test, câu hỏi còn mở trong file cần chốt.

## Cách xác nhận

- Chủ dự án gật: adopt kết thúc. Từ đây mọi yêu cầu tính năng, sửa
  lỗi hay thay đổi đều đi qua workflow tính năng ở `../feature/`.
- Chưa đúng: sửa hồ sơ hoặc cách hiểu, kiểm chứng lại. Không sửa
  code dự án trong adopt trừ khi chủ dự án yêu cầu riêng.
