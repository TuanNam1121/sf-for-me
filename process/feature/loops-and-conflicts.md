# Vòng lặp bug và xử lý conflict

## Vòng lặp dev ↔ tester

- Tester trả bug phải kèm bằng chứng: test case nào fail, bước tái hiện,
  kết quả mong đợi theo spec/artifacts, kết quả thực tế, ảnh/video/log.
  Không có bug báo miệng.
- Trước khi sửa, phân loại bug:
  - **Code sai** → dev sửa trên branch tính năng.
  - **Spec chưa rõ hoặc mâu thuẫn** → quay về BA grill lại, hoặc đưa vào
    file cần chốt; dev không tự đoán.
  - **Test case sai** → tester sửa test case và ghi rõ lý do.
- Giới hạn **3 vòng sửa cho cùng một bug**. Vòng thứ 3 vẫn fail thì dừng
  và báo chủ dự án kèm tóm tắt: bug là gì, đã thử sửa những gì, nghi
  nguyên nhân ở đâu, đề xuất hướng tiếp theo.
- Sửa xong chạy lại toàn bộ test case của tính năng, không chỉ case vừa
  fail, để chắc không sửa chỗ này hỏng chỗ kia.

## Conflict khi tính năng chạy song song

- Mỗi tính năng một branch, một file spec riêng. Điểm nóng conflict là
  artifacts dùng chung và bảng tổng `../../spec/README.md`.
- Branch chỉ sửa file spec của mình và phần artifacts liên quan trực
  tiếp tới tính năng của mình; không sửa lan sang phần của tính năng khác.
- Trước khi tạo MR, branch cập nhật từ branch chính mới nhất và giải
  quyết conflict ngay trên branch. Conflict chạm vào code hoặc spec thì
  sau khi giải quyết phải test lại và quay lại video, vì video cũ không
  còn chứng minh cho code mới.
- Tính năng merge trước, tính năng còn lại rebase theo sau; MR tạo sau
  phải xanh trên nền mới nhất.
- Hai tính năng cùng đụng một module, một bảng dữ liệu hoặc một API thì
  không chạy song song: ghi phụ thuộc vào spec và chạy tuần tự, tính
  năng nền merge xong mới bắt đầu tính năng kia.
