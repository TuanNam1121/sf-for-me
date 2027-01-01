# Tính năng 2 — Tạo branch và viết spec (BA)

Grill đủ thì tạo branch riêng cho tính năng và làm việc trên branch đó
đến hết vòng; không commit thẳng vào branch chính.

1. Tạo branch `feature/<tên-tính-năng>` từ branch chính của dự án.
2. BA viết đặc tả tính năng vào `../../spec/<tên-tính-năng>.md` theo mẫu
   `../../templates/spec-feature.md`: actor, luồng chính/thay thế/
   exception, business rule, edge case. Đăng ký tính năng và trạng thái
   vào bảng tổng `../../spec/README.md`.
3. Đồng thời cập nhật artifacts liên quan (`../../artifacts/`: SRS, SDS,
   ERD/database, API contract...) cho khớp đặc tả cuối.
4. Không chờ duyệt spec: spec viết xong chuyển thẳng cho dev implement.
