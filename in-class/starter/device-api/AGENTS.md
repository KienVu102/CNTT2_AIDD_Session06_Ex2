# Quy ước dự án device-api

## Lệnh

- `npm start`: chạy API trên `http://localhost:3000/devices`
- `npm test`: chạy toàn bộ test (`node --test test/*.test.js`)
- `npm run check`: chạy test và kiểm tra quy ước đặt tên (`scripts/check_names.js`)
- `git status --short`: xem danh sách tệp thay đổi và tệp mới
- `git diff`: xem chi tiết thay đổi trước khi bàn giao

## Cấu trúc thư mục

- `src/server.js`: khởi tạo máy chủ `node:http` và bảng `routes`
- `src/routes/devices.js`: hàm xử lý route thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`)
- `src/store/device_store.js`: đọc ghi dữ liệu (`readDevices`, `writeDevices`)
- `src/lib/text.js`: hàm xử lý mã và tên dùng chung (`normalizeCode`, `compareCode`, `sameName`)
- `src/lib/reply.js`: hàm trả JSON (`reply`, `replyError`, `readBody`)
- `scripts/check_names.js`: script kiểm tra tên tệp, đường dẫn route và tên hàm xử lý
- `test/`: bộ test (`devices.test.js`, `text.test.js`, `start_server.js`)
- `data/devices.json`: dữ liệu thiết bị đang dùng

## Quy ước code

- Tên tệp chữ thường, nối bằng dấu gạch dưới `_`, ví dụ `device_store.js`, `devices.test.js`.
- Đường dẫn route chữ thường, nối bằng dấu gạch ngang `-`, ví dụ `/devices/:code/borrow`.
- Hàm xử lý route đặt tên bắt đầu bằng `on`, ví dụ `onListDevices`, viết trong `src/routes/devices.js` và khai báo trong `routes` ở `src/server.js`.
- Chuẩn hóa mã và xếp mã phải dùng hàm có sẵn `normalizeCode`, `compareCode`, `sameName` trong `src/lib/text.js`, không viết lại hàm trùng chức năng.
- Trả kết quả thành công bằng `reply` (`{ "ok": true, "data": ... }`) và trả lỗi bằng `replyError` (`{ "ok": false, "code", "message" }`) trong `src/lib/reply.js`.

## Không được làm

- Không sửa tay hoặc để code thử ghi vào `data/devices.json`: đây là sổ mượn thật của nhóm.
- Không sửa `scripts/check_names.js` để bỏ qua lỗi: sai tên thì sửa lại tên trong mã.
- Không cài thêm gói npm: dự án chỉ dùng Node thuần.
- Không tự `git commit`: để Nam đọc diff rồi mới commit.
