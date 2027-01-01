# Cải tiến factory từ feedback khi sử dụng

Factory tốt dần qua từng dự án dùng nó. Feedback phát sinh ngay trong
quá trình sử dụng, không chờ đến cuối dự án.

## Phân loại feedback

- **Thuộc về quy trình/code nói chung** (không riêng dự án nào), ví dụ:
  viết test trước khi code theo TDD, grill còn sót một loại câu hỏi,
  stack profile thiếu quy ước — đây là cải tiến của chính factory.
  Agent sửa ngay vào các thư mục factory tương ứng (`process/`,
  `stacks/`, `skills/`, `templates/`) trong project đang chạy, đồng
  thời ghi vào `factory-feedback.md` ở gốc project.
- **Chỉ thuộc về dự án hiện tại** (business rule, lựa chọn riêng của
  dự án) — không đưa vào factory; xử lý qua spec/artifacts/cần chốt
  của dự án đó.

## File factory-feedback.md

Mỗi mục ghi: ngày, gặp ở bước nào, vấn đề gì, đã sửa vào đâu trong
factory (hoặc đề xuất sửa), và lý do. Mẫu: `../templates/factory-feedback.md`.

## Vòng cải tiến mỗi tối

Cuối ngày, chủ dự án đẩy `factory-feedback.md` của các dự án đang chạy
lên cho Quýt Béo. Mỗi tối, job cải tiến factory kiểm tra ghi chú mới:

1. Không có ghi chú mới: không làm gì, không báo cáo.
2. Có ghi chú mới: Quýt Béo tổng hợp, áp dụng cải tiến vào repo gốc
   sf-for-me (phần factory dùng chung), đẩy lên GitHub và báo lại
   chủ dự án đã cải tiến gì, kèm commit.
3. Ghi chú nào chưa rõ hoặc mâu thuẫn với quy trình hiện tại: hỏi chủ
   dự án trước khi áp dụng, không tự đoán.
