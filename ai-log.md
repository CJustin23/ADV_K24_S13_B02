# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Tái hiện lỗi `SyntaxError: Expected property name or '}' in JSON at position 1` khi gửi `{bad` vào `/api/bookings` và `/api/bookings/1/cancel`, viết test trượt trước, sau đó sửa mọi đường cùng kiểu lỗi để trả `400` kèm thông báo tiếng Việt và không sập server. | Agent đã tái hiện lỗi sập server, thêm 2 test mới vào `tests/safety.api.test.js` (chạy trượt trước khi sửa), sau đó viết helper `readJsonObject` trong `server/index.js` áp dụng cho đặt lịch, hủy lịch và đổi giờ. | Chạy `npm.cmd test` thấy 28/28 test đều qua; chạy lại kịch bản gửi `{bad`, `""`, `null`, `{}` vào các endpoint thấy đều trả `400`/`200` hợp lệ và server vẫn chạy. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không có chỗ lệch.
- Phát hiện bằng cách nào: Kiểm tra trực tiếp diff của `server/index.js` và `tests/safety.api.test.js`, chạy `npm test` (28/28 pass) và kiểm tra thủ công từng payload trong bảng.
- Đã xử lý và kiểm lại ra sao: Đã lưu kết quả chạy lệnh vào `evidence/` và bảng đối chiếu vào `answers.md`.
