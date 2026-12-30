# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Đề bài / Yêu cầu: [Cơ bản] Gom đoạn đọc dữ liệu bị chép ba lần. Mục tiêu: Refactor một chỗ lặp và chứng minh web trả lời y như trước. Bối cảnh & Vấn đề: Dự án ex06/app: server/index.js đọc dữ liệu gửi lên ở ba nơi, mỗi nơi một kiểu. Quy tắc nghiệp vụ: Không đổi hành vi (dữ liệu trống ở đường đặt, hủy, đổi giờ đang được xử lý khác nhau và phải giữ nguyên); không sửa file test, không thêm tính năng, không tiện tay sửa lỗi khác. Yêu cầu: Chạy `npm test` và `node scripts/capture-responses.js before.txt` trước khi đổi; tách phần đọc dữ liệu thành hàm dùng chung; chạy lại test và `node scripts/capture-responses.js after.txt`, rồi `git diff --no-index before.txt after.txt`; commit riêng; chuẩn bị `ai-log.md`, `answers.md`, `evidence/`. | Agent đã khởi tạo git repo và commit gốc `chore: starting point` (`fa336a0`), chạy `npm test` (27/27 pass) và `node scripts/capture-responses.js before.txt` (15 phản hồi). Sau đó tách hàm dùng chung `readJsonBody(request, {allowEmpty = false} = {})` trong `server/index.js` và thay thế cả 3 chỗ đọc body ở `POST /api/bookings` (`allowEmpty: false`), `PATCH/POST /api/bookings/:id/cancel` (`allowEmpty: true`), `PATCH /api/bookings/:id/reschedule` (`allowEmpty: true`), commit riêng ở `2d714cf`. | Chạy `npm test` (27/27 pass), chạy `node scripts/capture-responses.js after.txt` (15 phản hồi), chạy `git diff --no-index before.txt after.txt` ra kết quả trống (exit code 0), và kiểm tra `git show --stat 2d714cf` chỉ sửa duy nhất `server/index.js` (+22/-28 dòng), không đụng file test nào. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

Không thấy chỗ lệch hoặc làm thiếu trong lần thực hiện này. Cụ thể đã kiểm tra các điểm dễ sai sau và xác nhận đạt yêu cầu:

- **Hành vi dữ liệu trống ở 3 đường API:** Đã kiểm tra trực tiếp trong `before.txt`, `after.txt` và `git diff --no-index before.txt after.txt` (exit code 0, không khác biệt):
  - `POST /api/bookings` với body trống `""` vẫn trả về `400 {"error":"Dữ liệu không hợp lệ"}` (`allowEmpty: false`).
  - `PATCH/POST /api/bookings/:id/cancel` với body trống `""` vẫn coi `scope = 'single'` và hủy lịch thành công `200` (`allowEmpty: true`).
  - `PATCH /api/bookings/:id/reschedule` với body trống `""` vẫn chuyển thành `{}` và trả lỗi kiểm tra giờ `400 {"error":"Giờ kết thúc phải sau giờ bắt đầu"}` (`allowEmpty: true`).
- **Hành vi JSON lỗi (`{bad`) và JSON `null`:** Cả 3 đường đều giữ nguyên phản hồi giống hệt `before.txt`.
- **Phạm vi thay đổi:** Kiểm tra `git show 2d714cf --stat` xác nhận commit refactor chỉ thay đổi duy nhất tệp `server/index.js`, không sửa tệp test nào trong `tests/`, không thêm tính năng và không sửa lỗi khác.
