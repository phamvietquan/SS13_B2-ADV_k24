# Báo cáo Refactor — Ex06: Gom đoạn đọc dữ liệu bị chép ba lần

## 1. Tóm tắt thay đổi

Trong `server/index.js`, đoạn mã đọc luồng dữ liệu HTTP (`for await (const chunk of request) raw += chunk`) và phân tích JSON trước đây bị lặp lại ở 3 route với 3 cách xử lý body trống khác nhau.

Đã tách thành một hàm dùng chung:

```js
const readJsonBody = async (request, {allowEmpty = false} = {}) => {
  let raw = '';
  for await (const chunk of request) raw += chunk;
  if (!raw.trim()) {
    return allowEmpty ? {ok: true, body: {}} : {ok: false};
  }
  try {
    return {ok: true, body: JSON.parse(raw) || {}};
  } catch {
    return {ok: false};
  }
};
```

Commit refactor riêng: `2d714cf` (`refactor: extract shared readJsonBody helper in server/index.js`) — chỉ chỉnh sửa duy nhất `server/index.js` (`+22/-28` dòng), không sửa file test, không thêm tính năng mới, không sửa lỗi ngoài phạm vi.

## 2. Bảng đối chiếu hành vi 3 đường API (trước & sau refactor)

| Route | Cách gọi `readJsonBody` | Body trống (`""`) | JSON lỗi (`"{bad"`) | JSON `"null"` | Giữ nguyên hành vi? |
|---|---|---|---|---|---|
| `POST /api/bookings` | `readJsonBody(request)` (`allowEmpty: false`) | `400 {"error":"Dữ liệu không hợp lệ"}` | `400 {"error":"Dữ liệu không hợp lệ"}` | `400 {"error":"Thông tin chưa hợp lệ"}` | Giống 100% |
| `PATCH / POST /api/bookings/:id/cancel` | `readJsonBody(request, {allowEmpty: true})` | `200` (mặc định `scope = 'single'`) | `400 {"error":"Dữ liệu không hợp lệ"}` | `200` (mặc định `scope = 'single'`) | Giống 100% |
| `PATCH /api/bookings/:id/reschedule` | `readJsonBody(request, {allowEmpty: true})` | `400 {"error":"Giờ kết thúc phải sau giờ bắt đầu"}` | `400 {"error":"Dữ liệu không hợp lệ"}` | `400 {"error":"Giờ kết thúc phải sau giờ bắt đầu"}` | Giống 100% |

## 3. Bảng kết quả kiểm chứng

| Bước kiểm tra | Lệnh thực thi | Kết quả | Bằng chứng |
|---|---|---|---|
| Test trước refactor | `npm test` | 27/27 pass, 0 fail (3 suites) | `evidence/01-before-test-and-capture.txt` |
| Ghi phản hồi trước refactor | `node scripts/capture-responses.js before.txt` | Ghi 15 phản hồi vào `before.txt` | `before.txt`, `evidence/01-before-test-and-capture.txt` |
| Test sau refactor | `npm test` | 27/27 pass, 0 fail (3 suites) | `evidence/02-after-test-capture-and-diff.txt` |
| Ghi phản hồi sau refactor | `node scripts/capture-responses.js after.txt` | Ghi 15 phản hồi vào `after.txt` | `after.txt`, `evidence/02-after-test-capture-and-diff.txt` |
| So sánh trước & sau | `git diff --no-index before.txt after.txt` | Không có khác biệt (output trống, exit code `0`) | `evidence/02-after-test-capture-and-diff.txt` |
| Kiểm tra phạm vi commit | `git show --stat 2d714cf` | Chỉ sửa `server/index.js` (+22/-28 dòng) | `evidence/03-refactor-diff-and-log.txt` |
