# Tính năng 5 — BA nghiệm thu video, tạo MR, chủ dự án merge

1. BA xem video tính năng chạy, đối chiếu với spec. Chưa oke thì trả lại
   dev/tester sửa trên branch, quay lại video mới.
2. Trước khi tạo MR, branch cập nhật từ branch chính mới nhất và giải
   quyết conflict theo `loops-and-conflicts.md`; conflict chạm code/spec
   thì test lại và quay lại video.
3. BA thấy oke mới tạo MR từ branch tính năng về branch chính theo mẫu
   `../../templates/mr.md`: tính năng và link spec, video chứng minh
   (lưu tại `evidence/<tên-tính-năng>/` kèm ngày quay, hoặc đính kèm
   trực tiếp vào MR; MR luôn chứa link video), test case và kết quả,
   artifacts đã cập nhật, cần chốt còn mở, thư viện mới và lý do,
   rủi ro/phần chưa làm.
4. Chủ dự án xem video, kiểm tra lại code trên MR. Oke rồi **chủ dự án
   tự merge**; chưa oke thì comment trên MR, agent sửa tiếp trên branch.
5. Merge xong cập nhật trạng thái tính năng trong `../../spec/README.md`
   và hồ sơ xác nhận trong artifacts.
