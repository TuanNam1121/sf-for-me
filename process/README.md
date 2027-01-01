# Quy trình cố định — các workflow tách bạch

Phần này dùng chung cho mọi dự án, không đổi theo dự án. Nó gồm các
workflow khác nhau, đừng trộn lẫn:

## 1. Bootstrap — chỉ khi dự án còn mới tinh (`bootstrap/`)

Chạy **một lần** ngay sau khi clone factory: phỏng vấn tech stack/database/
style, dựng lát cắt dashboard + user CRUD để chốt UI và cấu trúc code.
Xong là kết thúc, không chạy lại.

## 2. Adopt — đưa factory vào dự án có sẵn (`adopt/`)

Chạy **một lần** khi dự án đã có code/cấu trúc/quy ước riêng: khảo sát
hiện trạng, cài phần factory cạnh code không ghi đè, lập hồ sơ từ hiện
trạng, kiểm chứng nền ở local. Factory thích ứng với dự án, không
refactor code sẵn có chỉ để khớp factory.

## 3. Workflow tính năng — vận hành lặp lại (`feature/`)

Chạy **mỗi khi có yêu cầu tính năng**: chủ dự án đẩy yêu cầu vào, agent nạp
vào artifacts, phân tích và grill cho đủ rõ, lập kế hoạch, implement, test
và xác nhận. Đây là workflow vận hành chính của factory trong suốt dự án.

Artifacts của từng dự án nằm ở `../artifacts/`. Câu hỏi chưa quyết được ở
cả hai workflow đều vào file cần chốt (`open-questions.md`).

Skill theo vai (xem `../skills/README.md`): superpowers làm toàn bộ phần BA
(phỏng vấn, nạp yêu cầu, phân tích/grill); ponytail và ui-ux-pro-max làm
phần code (lát cắt đầu tiên, implement).
