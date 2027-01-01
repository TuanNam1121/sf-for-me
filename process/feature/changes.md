# Sửa tính năng đã merge — change workflow (theo SDLC maintenance)

Sửa không phải quy trình riêng: vẫn là một vòng workflow tính năng, đầu
vào là yêu cầu thay đổi, thêm bước phân loại, impact analysis và
regression test theo change control của SDLC.

## 1. Phân loại yêu cầu sửa

- **Bug**: spec đúng, code sai. Spec giữ nguyên.
- **Thay đổi yêu cầu**: spec phải đổi theo yêu cầu mới.
- **Cải tiến**: bổ sung thêm vào tính năng đã có.

## 2. Grill và impact analysis (BA)

- BA đọc spec/artifacts hiện tại, grill phần thay đổi từng câu kèm đề
  xuất như bước 1 của vòng tính năng.
- Đồng thời phân tích ảnh hưởng: tính năng liên quan, module, bảng dữ
  liệu, API bị chạm tới, và test case cũ nào phải chạy lại. Sửa một chỗ
  thường kéo theo thay đổi phụ ở chỗ khác; bỏ qua là hệ thống lệch nhau.

## 3. Cập nhật spec/artifacts trước khi code

- Thay đổi yêu cầu/cải tiến: BA sửa spec và artifacts liên quan cho khớp
  bản mới trước, dev code theo bản mới.
- Bug: spec giữ nguyên, dev sửa code cho đúng spec.
- Mọi lần sửa ghi vào mục lịch sử thay đổi của file spec: sửa gì, khi
  nào, vì sao.

## 4. Branch và phần còn lại của vòng

- Branch riêng: `fix/<tên-tính-năng>` cho bug,
  `change/<tên-tính-năng>` cho thay đổi yêu cầu/cải tiến.
- Dev sửa, tester chạy test case mới/cập nhật **cộng regression** phần
  liên quan theo impact analysis, quay video, BA nghiệm thu video, tạo
  MR kèm video, chủ dự án review và tự merge — y hệt vòng tính năng.
