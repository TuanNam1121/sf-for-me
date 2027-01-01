# Adopt — đưa factory vào dự án có sẵn (chạy một lần)

Dự án có sẵn đã có code, cấu trúc và quy ước riêng, nên không bootstrap
kiểu dựng dashboard + user CRUD. Adopt là quy trình tiếp nhận: factory
thích ứng với dự án, không bắt dự án thích ứng ngược.

Nguyên tắc xuyên suốt:

- Không refactor, không đổi cấu trúc code sẵn có chỉ để khớp factory.
- Không ghi đè file nào của dự án; file trùng tên thì báo và hỏi chủ
  dự án trước.
- Quy ước của dự án khác factory thì ghi vào hồ sơ dự án, agent làm
  theo quy ước dự án.

## Các bước

1. **Khảo sát** (`01-survey.md`): đọc repo hiện tại, chưa sửa gì.
2. **Cài factory và lập hồ sơ** (`02-install-and-profile.md`): thêm
   phần factory cạnh code, xếp tài liệu sẵn có vào `artifacts/`,
   liệt kê tính năng đang có vào `spec/`, trích `style.md` và stack
   profile của dự án từ hiện trạng.
3. **Kiểm chứng nền** (`03-baseline.md`): chạy dự án ở local, chạy
   build/test hiện có, ghi mốc kết quả. Chủ dự án xác nhận agent hiểu
   đúng dự án thì adopt kết thúc; từ đó mọi yêu cầu đi qua workflow
   tính năng ở `../feature/`.
