# Workflow tính năng — Vận hành lặp lại cho từng tính năng

Đây là workflow chạy **mỗi khi có yêu cầu tính năng mới** của dự án, sau khi
bootstrap đã xong. Chủ dự án đẩy yêu cầu tính năng vào (ý tưởng, mô tả chức
năng, SRS/SDS/ERD/database liên quan), agent implement theo đúng workflow này
và cập nhật artifacts của dự án.

| Bước | File | Đầu ra |
|---|---|---|
| 1. Nạp yêu cầu tính năng | `01-requirement-intake.md` | Yêu cầu đã vào artifacts, phạm vi và ảnh hưởng đã rõ |
| 2. Phân tích và grill | `02-analysis-and-grill.md` | Business rule, luồng, exception đủ rõ để implement |
| 3. Kế hoạch implement | `03-implementation-plan.md` | Việc đã chia, thứ tự và cách xác nhận từng việc |
| 4. Implement | `04-implementation.md` | Tính năng chạy được theo artifacts và style/structure đã chốt |
| 5. Test và xác nhận | `05-test-and-confirmation.md` | Test case pass, nghiệm thu có bằng chứng |

Xuyên suốt: câu hỏi chưa quyết được nằm ở file cần chốt
(`../open-questions.md`), làm theo phương án đã quyết trong lúc chờ chốt
với team.
