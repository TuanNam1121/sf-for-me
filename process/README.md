# Quy trình cố định — hai workflow tách bạch

Phần này dùng chung cho mọi dự án, không đổi theo dự án. Nó gồm **hai
workflow khác nhau**, đừng trộn lẫn:

## 1. Bootstrap — chỉ khi dự án còn mới tinh (`bootstrap/`)

Chạy **một lần** ngay sau khi clone factory: phỏng vấn tech stack/database/
style, dựng lát cắt dashboard + user CRUD để chốt UI và cấu trúc code.
Xong là kết thúc, không chạy lại.

## 2. Workflow tính năng — vận hành lặp lại (`feature/`)

Chạy **mỗi khi có yêu cầu tính năng**: chủ dự án đẩy yêu cầu vào, agent nạp
vào artifacts, phân tích và grill cho đủ rõ, lập kế hoạch, implement, test
và xác nhận. Đây là workflow vận hành chính của factory trong suốt dự án.

Artifacts của từng dự án nằm ở `../artifacts/`. Câu hỏi chưa quyết được ở
cả hai workflow đều vào file cần chốt (`open-questions.md`).

Skill theo vai (xem `../skills/README.md`): superpowers làm toàn bộ phần BA
(phỏng vấn, nạp yêu cầu, phân tích/grill); ponytail và ui-ux-pro-max làm
phần code (lát cắt đầu tiên, implement).
