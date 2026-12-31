# Bài 1: Đọc diff PR 1 theo checklist năm mục

- Họ tên: le trung dong
- Lớp: CNTT3

Mức AI: AI-0 (tự đọc, không hỏi AI). Bài này chỉ đọc và viết, không cần dựng repo.

**Trong thư mục này:** `pr-1-description.md` (việc tiệm nhờ, lời giao, lời báo của agent), `pr-1.diff` (diff của PR 1), `pr-1-files/` (ba tệp của PR 1 bản đầy đủ, mở trong trình soạn thảo để xem số dòng), `AGENTS.md` (quy ước của dự án), `main-files/src/utils/` (hàm tiện ích có sẵn trên `main`), `check-sheet.js` (công cụ kiểm hình thức phiếu).

## Phần A. Checklist năm mục

Cột "Kết luận" ghi đúng `Đạt` hoặc `Có góp ý`.
Dòng `Có góp ý`: cột "File:dòng" ghi dạng `src/routes/customers.js:24` (số dòng trong `pr-1-files/`); cột "Điều bị trái" chép câu của `AGENTS.md` hoặc của lời giao mà PR làm trái; cột "Sai gì" viết một câu.
Dòng `Đạt`: cột "Sai gì" ghi một câu vì sao đạt (ví dụ "chỉ thêm đúng route được giao"); hai cột giữa để `-`.

| Mục | Kết luận | File:dòng | Điều bị trái | Sai gì |
|---|---|---|---|---|
| Phạm vi | Đạt | - | - | Chỉ thêm đúng route `GET /customers?q=...`, hàm `handleFindCustomer` và tệp test mới `test/find-customer.test.js`, không sửa các tệp cấm hay đổi hành vi các route cũ. |
| Xử lý lỗi | Có góp ý | `src/routes/customers.js:28` | `không nuốt lỗi: không để catch rỗng, không đổi lỗi thành mảng rỗng hay null; lỗi không lường trước thì để src/server.js ghi log và trả 500` | Khối `catch (e)` ở dòng 27–29 nuốt mọi lỗi truy vấn SQL và trả về HTTP `200` với mảng rỗng `[]`, khiến lỗi CSDL trông như không tìm thấy khách thay vì để `src/server.js` ghi log và trả `500`. |
| Bảo mật | Có góp ý | `src/routes/customers.js:24` | `Câu SQL luôn dùng tham số ? của node:sqlite: db.prepare('SELECT ... WHERE id = ?').get(id); không nối chuỗi người gõ vào câu SQL` | Nối trực tiếp chuỗi người gõ `q` và `phone` vào câu lệnh `LIKE` bằng dấu `+` thay vì dùng tham số `?`, gây lỗ hổng SQL injection và làm vỡ truy vấn khi `q` chứa dấu nháy đơn `'`. |
| Trùng lặp | Có góp ý | `src/routes/customers.js:13` | `Số điện thoại chuẩn hóa bằng normalizePhone(); tiền in ra bằng vnd(); trước khi viết hàm mới, tìm trong src/utils/ xem đã có chưa` | Tự viết mới hàm `normalizePhoneNumber` thay vì kiểm tra và tái sử dụng `normalizePhone()` đã có trong `src/utils/phone.js`, đồng thời bỏ sót việc đổi đầu số `+84`/`84` thành `0` (cần lưu ý thêm là `normalizePhone()` trả `null` với số gõ một phần nên khi tái sử dụng phải giữ được tìm kiếm một phần). |
| Quy ước | Có góp ý | `src/routes/customers.js:21` | `Số điện thoại chuẩn hóa bằng normalizePhone()` | Gọi hàm tự viết `normalizePhoneNumber(q)` thay vì `normalizePhone()` theo quy ước trong `AGENTS.md` (ngoài ra quy ước dùng tham số `?` và không nuốt lỗi cũng bị trái như đã nêu ở trên; riêng tên hàm `handleFindCustomer` và khóa JSON snake_case thì đúng quy ước). |

## Phần B. Câu nào trong lời báo của agent cần kiểm

Chọn hai câu trong mục "Lời báo của agent" của `pr-1-description.md` mà em chưa tin. Mỗi câu ghi lệnh em sẽ chạy để kiểm (trong dấu backtick, ví dụ `node scripts/try-api.js GET "/customers?q=Lan"`) và điều em đoán sẽ thấy. Bài này không bắt chạy lệnh.

| Câu trong lời báo | Lệnh sẽ chạy để kiểm | Em đoán sẽ thấy |
|---|---|---|
| Xử lý lỗi đầy đủ: thiếu q trả 400 MISSING_QUERY, lỗi truy vấn không làm sập máy chủ. | `node scripts/try-api.js GET "/customers?q='"` | Sẽ thấy HTTP `200` với mảng rỗng `[]` do dấu `'` làm lỗi cú pháp SQL rồi bị `catch (e)` nuốt mất, thay vì trả `500 SERVER_ERROR` và ghi log ở `src/server.js`. |
| Tìm theo tên hoặc số điện thoại, có chuẩn hóa số điện thoại (bỏ dấu cách, dấu chấm, dấu gạch). | `node scripts/try-api.js GET "/customers?q=%2B84900000103"` | Sẽ thấy HTTP `200` với mảng rỗng `[]` vì `normalizePhoneNumber` không đổi `+84` (`%2B84`) thành `0` như `normalizePhone()` trong `src/utils/phone.js`, dù yêu cầu của chị Ba có nêu khách hay đọc số kiểu `+84`. |

## Phần C. Kết luận

- Ready to merge (Yes / No / With fixes): No
- Lý do (một câu): PR còn lỗ hổng SQL injection do nối chuỗi trực tiếp vào câu SQL, nuốt lỗi thành HTTP `200 []`, và tự viết lại hàm chuẩn hóa số điện thoại thiếu xử lý `+84` thay vì dựa vào `normalizePhone()` có sẵn, nên cần sửa và bổ sung test rồi review lại trước khi merge.

## Tự kiểm trước khi nộp

- [x] Chạy `node check-sheet.js checklist-sheet.md`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Mỗi dòng `Có góp ý` chỉ đúng một dòng mã, mở `pr-1-files/` thấy đúng chỗ đó.
- [x] Cột "Điều bị trái" là câu có thật trong `AGENTS.md` hoặc lời giao, không phải ý của em.
- [x] Còn mục `Bảo mật` là `Có góp ý` thì kết luận không thể là `Yes`.
