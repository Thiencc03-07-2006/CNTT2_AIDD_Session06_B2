## Lệnh

- `npm start` khởi động API tại cổng 3000.
- `npm test` chạy toàn bộ test trong thư mục `test`.
- `npm run check` chạy toàn bộ test và kiểm tra quy ước đặt tên.
- `node scripts/check_names.js` kiểm tra tên tệp, đường dẫn route và tên hàm xử lý route.
- `git status --short` xem trạng thái các tệp đang thay đổi.

## Cấu trúc thư mục

- `src/server.js`: khởi tạo máy chủ HTTP và khai báo bảng `routes`.
- `src/routes/devices.js`: chứa các hàm xử lý route thiết bị.
- `src/store/device_store.js`: `readDevices` và `writeDevices` đọc ghi dữ liệu thiết bị.
- `src/lib/text.js`: `normalizeCode`, `compareCode`, `sameName` xử lý mã và tên.
- `src/lib/reply.js`: `reply`, `replyError`, `readBody` đọc thân yêu cầu và trả JSON.
- `data/devices.json`: dữ liệu thiết bị thật của nhóm.
- `scripts/check_names.js`: script kiểm tra quy ước đặt tên.
- `test/devices.test.js`: kiểm thử các API của `/devices`.

## Quy ước code

- Tên tệp dùng chữ thường nối bằng dấu gạch dưới, ví dụ `device_store.js`, `devices.test.js`.
- Đường dẫn route dùng chữ thường nối bằng dấu gạch ngang, ví dụ `/devices/:code/borrow`.
- Hàm xử lý route bắt đầu bằng `on` theo việc, ví dụ `onListDevices`, viết trong `src/routes/devices.js` và khai báo trong `routes` của `src/server.js`.
- Chuẩn hóa mã và xếp mã dùng hàm có sẵn `normalizeCode`, `compareCode` (cùng `sameName`) trong `src/lib/text.js`, không viết lại.
- Trả kết quả thành công bằng `reply` và trả lỗi bằng `replyError` trong `src/lib/reply.js`.

## Không được làm

- Không sửa tay `data/devices.json` hoặc để test ghi vào tệp này (vì đây là sổ mượn thật của nhóm).
- Không sửa `scripts/check_names.js` để bỏ qua lỗi (vì đây là luật chung của nhóm, sai tên thì sửa tên).
- Không cài thêm gói npm (vì dự án chỉ dùng Node thuần).
- Không tự ý `git commit` thay Nam (vì Nam đọc diff trước khi commit).
