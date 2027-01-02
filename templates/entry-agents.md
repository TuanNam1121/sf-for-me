# AGENTS.md — Entry tối thiểu cho repo chỉ chứa code

> Dùng khi repo dự án chỉ chứa code, hồ sơ factory (process, spec,
> artifacts) nằm ngoài repo. Copy file này thành `AGENTS.md` ở **gốc
> repo code** — thư mục agent mở ra làm workspace — và điền đường dẫn
> factory bên dưới. Không có file này ở gốc repo, agent không nhìn thấy
> workflow và sẽ code như agent bình thường.

Dự án này vận hành bằng software factory tại: <đường dẫn/link factory>

Trước khi làm bất cứ việc gì, đọc `AGENTS.md` của factory và làm theo
workflow ở đó. Cổng chặn bắt buộc:

- Một yêu cầu tính năng = một vòng workflow cho một usecase hành động.
- Trước khi viết dòng code đầu tiên, báo rõ: đang ở bước nào, branch
  nào, file spec nào. Chưa grill đủ, chưa có spec, chưa có branch
  riêng thì **dừng, không code**.
- Cập nhật file trạng thái vòng (`templates/run-state.md` của factory)
  sau mỗi bước; không dựa vào trí nhớ trong hội thoại.
- Chỉ được nói "hoàn thành" khi đủ: test pass có bằng chứng, video
  chứng minh đã upload Google Drive, PR/MR đã tự tạo kèm link video
  và spec. Thiếu một thứ là chưa xong, báo rõ còn thiếu gì.
- Không tự merge, không commit thẳng branch chính.
