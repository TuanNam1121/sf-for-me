# Tính năng 1 — Nạp yêu cầu tính năng

Điểm bắt đầu của mỗi vòng workflow tính năng: chủ dự án đẩy yêu cầu vào.

## Đầu vào có thể là

- Ý tưởng/mô tả chức năng bằng lời.
- Tài liệu có sẵn: SRS, SDS, ERD, database, tài liệu liên quan.
- Thay đổi trên tính năng đã có.

## Agent làm gì

1. Đọc yêu cầu và các artifacts hiện có của dự án trong `../../artifacts/`.
2. Phân loại, điền nội dung vào đúng file artifact theo mẫu
   `../../templates/artifacts/`; giữ tài liệu gốc để đối chiếu.
3. Xác định phạm vi tính năng và phần bị ảnh hưởng: module, màn hình, API,
   bảng dữ liệu, tính năng liên quan.
4. Báo lại phạm vi hiểu được trước khi sang phân tích sâu; chỗ chưa rõ
   để grill ở bước 2, không tự suy diễn.

Phần BA của bước này do skill **superpowers** đảm nhiệm.
