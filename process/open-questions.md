# File cần chốt — quy ước vận hành

Câu hỏi chủ dự án chưa quyết được trong lúc grill không chặn dây chuyền:
agent làm theo phương án đề xuất như giả định làm việc, và ghi câu hỏi vào
`artifacts/can-chot.md` (mẫu: `../templates/artifacts/can-chot.md`).

## Mỗi câu hỏi ghi đủ các trường

- **Câu hỏi**: nội dung chưa quyết được.
- **Thuộc về**: tính năng, spec hay artifact liên quan.
- **Đang làm tạm theo**: phương án giả định đang áp dụng.
- **Mức chặn**: chặn merge, chặn tính năng liên quan, hay chỉ cần chốt
  trước khi release.
- **Ai quyết**: chủ dự án tự quyết, hay phải mang ra team.
- **Hạn chốt**: mốc phải có kết quả, nếu có.
- **Kết quả**: để trống khi còn mở; chốt xong điền quyết định và ngày.

## Vòng chốt với team

1. Agent ghi mọi câu hỏi mở vào file cần chốt theo các trường trên.
2. Khi chủ dự án cần, agent đọc và tổng hợp file cần chốt thành bản ngắn
   gọn, xếp theo mức chặn, để chủ dự án đem chốt với team.
3. Chủ dự án đưa kết quả đã chốt ngược vào project.
4. Agent rà lại những chỗ đã làm theo giả định cũ (spec, artifacts, code,
   test), báo phần nào phải sửa, sửa xong mới chuyển câu hỏi sang mục
   "Đã chốt" kèm kết quả và ngày.
