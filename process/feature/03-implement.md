# Tính năng 3 — Implement (Dev)

- Dev (skill ponytail và ui-ux-pro-max) đọc spec của tính năng trong
  `../../spec/`, artifacts liên quan và `style.md`, code trên branch
  `feature/<tên-tính-năng>` theo stack profile đã chốt ở bootstrap.
- Chạm vào chỗ spec chưa rõ thì quay lại grill (bước 1), không tự bịa
  business rule/edge case.
- Phần nào đã có thư viện hỗ trợ tốt (validation, ngày giờ, HTTP
  client, component UI, biểu đồ...) thì import thư viện về dùng,
  không tự code lại. Ưu tiên thư viện phổ biến, còn bảo trì, hợp
  stack; thêm thư viện mới phải ghi lý do trong commit/MR.
- Commit trên branch tính năng; không commit thẳng branch chính,
  không tự merge.
