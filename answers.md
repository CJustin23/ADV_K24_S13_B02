# Kết quả kiểm tra và sửa lỗi (S13 Bài 02)

## 1. Bảng kết quả trước khi sửa

| STT | Đường gọi | Dữ liệu gửi | Máy chủ trả | Còn chạy? |
|---|---|---|---|---|
| 1 | Đặt lịch (`POST /api/bookings`) | `{bad` | Không trả lời (`SyntaxError: Expected property name or '}' in JSON at position 1`) | Không |
| 2 | Đặt lịch (`POST /api/bookings`) | `""` (để trống) | Không trả lời (`SyntaxError: Unexpected end of JSON input`) | Không |
| 3 | Đặt lịch (`POST /api/bookings`) | `null` | Không trả lời (`TypeError` khi destructure `null`) | Có |
| 4 | Đặt lịch (`POST /api/bookings`) | `{}` (thiếu trường) | Không trả lời / 400 | Có |
| 5 | Hủy lịch (`POST /api/bookings/1/cancel`) | `{bad` | Không trả lời (`SyntaxError: Expected property name or '}' in JSON at position 1`) | Không |
| 6 | Hủy lịch (`POST /api/bookings/1/cancel`) | `""` (để trống) | `200` (`{"ok":true,"id":1,"status":"cancelled","cancelledIds":[1]}`) | Có |
| 7 | Hủy lịch (`POST /api/bookings/1/cancel`) | `null` | `200` (`{"ok":true,"id":1,"status":"cancelled","cancelledIds":[]}`) | Có |
| 8 | Hủy lịch (`POST /api/bookings/1/cancel`) | `{}` (thiếu trường) | `200` (`{"ok":true,"id":1,"status":"cancelled","cancelledIds":[]}`) | Có |

## 2. Nguyên nhân gốc rễ

- `POST /api/bookings` (`server/index.js:110`) và `PATCH/POST /api/bookings/:id/cancel` (`server/index.js:201`) gọi `JSON.parse(raw)` trực tiếp không bọc `try/catch`, khiến mọi request gửi JSON sai dạng (`{bad`) hoặc rỗng (`""`) làm văng `SyntaxError` chưa được bắt và đánh sập toàn bộ tiến trình máy chủ.
- `POST /api/bookings` cũng chưa kiểm tra kiểu object khi `JSON.parse("null")` trả về `null`.

## 3. Cách sửa

- Viết hàm dùng chung `readJsonObject(request, {allowEmpty = false})` trong `server/index.js` để đọc body, bọc `try/catch` quanh `JSON.parse(raw)`, kiểm tra kết quả phải là object khác `null` và không phải mảng; nếu sai trả về `400` kèm `{error: 'Dữ liệu không hợp lệ'}`.
- Áp dụng đồng nhất cho `POST /api/bookings`, `PATCH/POST /api/bookings/:id/cancel` (`allowEmpty: true`), và `PATCH /api/bookings/:id/reschedule` (`allowEmpty: true`).
- Bổ sung 2 test trong `tests/safety.api.test.js` kiểm tra dữ liệu sai dạng, rỗng, `null`, thiếu trường.

## 4. Bảng kết quả sau khi sửa

| STT | Đường gọi | Dữ liệu gửi | Máy chủ trả | Còn chạy? |
|---|---|---|---|---|
| 1 | Đặt lịch (`POST /api/bookings`) | `{bad` | `400` (`{"error":"Dữ liệu không hợp lệ"}`) | Có |
| 2 | Đặt lịch (`POST /api/bookings`) | `""` (để trống) | `400` (`{"error":"Dữ liệu không hợp lệ"}`) | Có |
| 3 | Đặt lịch (`POST /api/bookings`) | `null` | `400` (`{"error":"Dữ liệu không hợp lệ"}`) | Có |
| 4 | Đặt lịch (`POST /api/bookings`) | `{}` (thiếu trường) | `400` (`{"error":"Thông tin chưa hợp lệ"}`) | Có |
| 5 | Hủy lịch (`POST /api/bookings/1/cancel`) | `{bad` | `400` (`{"error":"Dữ liệu không hợp lệ"}`) | Có |
| 6 | Hủy lịch (`POST /api/bookings/1/cancel`) | `""` (để trống) | `200` (`{"ok":true,"id":1,"status":"cancelled","cancelledIds":[]}`) | Có |
| 7 | Hủy lịch (`POST /api/bookings/1/cancel`) | `null` | `400` (`{"error":"Dữ liệu không hợp lệ"}`) | Có |
| 8 | Hủy lịch (`POST /api/bookings/1/cancel`) | `{}` (thiếu trường) | `200` (`{"ok":true,"id":1,"status":"cancelled","cancelledIds":[]}`) | Có |
