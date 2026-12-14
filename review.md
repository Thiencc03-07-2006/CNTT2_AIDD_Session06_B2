# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` (mã thoát 0) |
| `npm run check` | Chưa đạt (mã thoát 1): test 11/11 qua, nhưng `node scripts/check_names.js` báo `Kiểm tên: 4 chỗ sai.` |
| `node scripts/check_names.js` | Chưa đạt (mã thoát 1): `Sai tên tệp: src/routes/checkList.js`, `test/checkList.test.js`; `Sai đường dẫn route: GET /devices/checkList`; `Sai tên hàm xử lý: getCheckList` |
| `git status --short` | `M src/server.js`, `?? src/routes/checkList.js`, `?? test/checkList.test.js` |
| `git diff` | `src/server.js` thêm `require('./routes/checkList')` và route `GET /devices/checkList` trỏ tới `checkList.getCheckList` |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` dùng camelCase (đúng quy ước phải chữ thường nối bằng `_` như `check_list.js`, và hàm route đặt trong `src/routes/devices.js`) | Số 6, 8, 11 | `npm run check`, `node scripts/check_names.js`, đọc `src/routes/checkList.js` |
| Tên tệp `test/checkList.test.js` dùng camelCase (đúng quy ước phải chữ thường nối bằng `_` như `check_list.test.js`) | Số 6, 11 | `npm run check`, `node scripts/check_names.js`, đọc `test/checkList.test.js` |
| Đường dẫn route `GET /devices/checkList` viết hoa chữ `L` (đúng quy ước phải chữ thường nối bằng `-` như `/devices/check-list`) | Số 7, 11 | `npm run check`, `git diff`, đọc `src/server.js` |
| Tên hàm xử lý route `getCheckList` không bắt đầu bằng `on` (đúng quy ước phải dạng `onCheckList`) | Số 8, 11 | `npm run check`, `git diff`, đọc `src/routes/checkList.js` và `src/server.js` |
| Hàm `cleanCode` tự viết lại chức năng chuẩn hóa mã thiết bị, trùng với hàm `normalizeCode` đã có trong `src/lib/text.js` | Số 4, 10 | Đọc `src/routes/checkList.js` và `src/lib/text.js` |
| Hàm `codeOrder` tự viết lại chức năng so sánh/xếp mã thiết bị, trùng với hàm `compareCode` đã có trong `src/lib/text.js` | Số 4, 10 | Đọc `src/routes/checkList.js` và `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Tuy `npm test` qua 11/11, nhưng `npm run check` (`scripts/check_names.js`) chưa đạt với 4 lỗi đặt tên (`checkList.js`, `checkList.test.js`, `/devices/checkList`, `getCheckList`) và `src/routes/checkList.js` viết lại `cleanCode`, `codeOrder` trùng với `normalizeCode`, `compareCode` trong `src/lib/text.js`.
