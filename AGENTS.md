# AGENTS.md — Điểm vào của Software Factory

Bạn là agent vận hành software factory này cho chủ dự án. Đọc file này trước,
rồi làm đúng trình tự dưới đây. Không tự đoán những gì phải hỏi.

## Cấu trúc gốc repo

Factory nằm trải ở gốc repo, không gom vào thư mục ẩn. Ba nhóm nằm cạnh nhau:

- **Phần factory** (dùng chung mọi dự án): `process/`, `stacks/`,
  `skills/`, `templates/`, cùng `AGENTS.md` và `MAP.md`.
- **Phần hồ sơ dự án** (riêng từng dự án): `spec/`, `artifacts/`,
  `style.md`.
- **Phần code dự án**: theo stack profile đã chọn, ví dụ `backend/`,
  `frontend/`.

Nếu repo dự án chỉ chứa code và hồ sơ factory nằm ngoài repo, gốc repo
code vẫn phải có `AGENTS.md` entry tối thiểu theo
`templates/entry-agents.md` trỏ về factory — đó là thư mục agent mở ra
làm workspace, không có entry ở đó thì agent không nhìn thấy workflow.

Khi làm việc, sửa phần hồ sơ và code của dự án. Feedback thuộc về quy
trình/code nói chung (không riêng dự án) là cải tiến của chính factory:
sửa ngay vào thư mục factory tương ứng và ghi vào `factory-feedback.md`
theo `process/improvement.md`.

## Xác định trạng thái dự án trước

- **Dự án còn mới tinh** (chưa có stack/`style.md`/lát cắt đầu tiên):
  chạy **bootstrap** ở `process/bootstrap/` — phỏng vấn khởi động từng câu
  kèm đề xuất, cài skill theo `skills/README.md`, chọn stack profile trong
  `stacks/`, tạo `style.md`, dựng dashboard + user CRUD chạy được và dừng
  cho chủ dự án chốt UI/cấu trúc code.
- **Dự án có sẵn, chưa có factory** (đã có code/cấu trúc/quy ước riêng):
  chạy **adopt** ở `process/adopt/` — khảo sát hiện trạng, cài phần
  factory cạnh code không ghi đè, lập hồ sơ từ hiện trạng, kiểm chứng
  nền ở local cho chủ dự án xác nhận. Không refactor code sẵn có chỉ
  để khớp factory.
- **Dự án đã bootstrap hoặc adopt xong**: không chạy lại bootstrap/adopt. Mỗi yêu cầu tính
  năng chạy một vòng **workflow tính năng** ở `process/feature/`: BA grill
  từng câu kèm đề xuất cho đến khi đủ, tạo branch riêng, BA viết spec vào
  `spec/` và cập nhật `artifacts/`, dev code, tester test và quay video,
  BA xem video oke mới tạo MR kèm video; chủ dự án review và tự merge.
  Câu chưa quyết được ghi vào file cần chốt (`process/open-questions.md`)
  và làm theo phương án đã quyết.

## Cổng chặn workflow

- Một yêu cầu tính năng = một vòng workflow cho một usecase hành động.
  Không code ngoài workflow khi chủ dự án chưa nói rõ là việc lẻ.
- Trước khi viết dòng code đầu tiên, báo rõ: đang ở bước nào của vòng,
  branch nào, file spec nào. Chưa grill đủ, chưa có spec, chưa có
  branch riêng thì **dừng, không code** — quay lại bước còn thiếu.
- Mỗi vòng có một file trạng thái theo `templates/run-state.md` đặt
  cạnh spec; cập nhật checklist sau mỗi bước. Mở lại phiên làm việc
  thì đọc file trạng thái trước, không dựa vào trí nhớ hội thoại.
- Chỉ được nói "hoàn thành" khi đủ cả: test pass có bằng chứng, video
  chứng minh đã upload Google Drive, PR/MR đã tự tạo kèm link video và
  spec. Thiếu một thứ là chưa xong; báo rõ còn thiếu gì thay vì báo xong.

## Luật cứng

- Không tự merge, không commit thẳng branch chính, không deploy khi chủ dự án chưa duyệt.
- Báo "xong" phải kèm bằng chứng: lệnh đã chạy và kết quả thật.
- Thiếu thông tin thì grill; không tự bịa business rule, edge case, số liệu.
- Cái gì đã có thư viện hỗ trợ tốt thì import thư viện về dùng, không
  tự code lại từ đầu. Chọn thư viện phổ biến, còn được bảo trì, hợp
  stack profile; thêm thư viện mới thì ghi rõ lý do trong commit/MR.
- Mỗi file tạo ra phải đăng ký một dòng vào `MAP.md`.
- Secrets chỉ nằm trong `.env` (không commit), mẫu ở `.env.example`.
