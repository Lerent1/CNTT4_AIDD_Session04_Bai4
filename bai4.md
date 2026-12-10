# Bài 4: Không tin lời "đã xong"

Họ tên: Tamisimi
Lớp: CNTT4

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao (chạy được; xem `../CHAY_THU.md` để biết gõ lệnh gì) |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.** Đọc `diff.txt` và `ket_qua_lenh.txt`, lập bảng. Mỗi dòng là một điều thấy. Cột "Bằng chứng" chép dòng cụ thể (một dòng trong diff hoặc một dòng kết quả). Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| In thêm dòng `DEBUG` ngoài mẫu hợp đồng | `+  console.log('DEBUG open =', open.length);` (và `DEBUG open = 2` khi chạy `node todo.js next`) | Loại bỏ | Hợp đồng yêu cầu không in gì ngoài mẫu `Việc tiếp theo: #<số>: <tên việc>` |
| Sập chương trình khi không còn việc chưa xong | `TypeError: Cannot read properties of undefined (reading 'id')` (tại dòng `console.log(\`Việc tiếp theo: #${task.id}: ${task.title}\`);` khi `open` rỗng) | Sửa | Hợp đồng yêu cầu in `Không còn việc nào chưa xong.` và thoát mã 0 khi không còn việc chưa xong |
| Thêm hàm thừa `listOpen()` không được gọi ở đâu | `+function listOpen() {` (trong `diff.txt`, `next()` tự lọc `data.tasks.filter(...)` riêng) | Loại bỏ | Hàm dư thừa gây rối mã nguồn, không phục vụ lệnh nào |
| Tự ý thêm tệp `README.md` ngoài phạm vi | `- Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.` (trong `bao_cao_agent.txt` và tệp `ban_giao/README.md`) | Loại bỏ | Hợp đồng ràng buộc chỉ sửa `todo.js`, không thêm tệp khác |
| Lời báo "các test đều qua" sai sự thật | `- Chạy thử, các test đều qua.` (trong khi `ket_qua_lenh.txt` ghi nhận `next` lần 2 bị `TypeError`) | Sửa | Agent tự báo đã xong và qua test dù kết quả chạy ngay trong `ket_qua_lenh.txt` đã sập |
| Đăng ký lệnh `next` và cập nhật dòng `Cách dùng` | `+const commands = { add, list, done, next };` và `+  fail('Cách dùng: node todo.js add "<tên việc>" \| list \| done <số> \| next');` | Giữ | Đúng cấu trúc dispatch lệnh hiện có của `todo.js` |

**Phần B. Kết luận.** Viết 2 đến 3 câu: nhận bản này hay trả lại, và nếu trả lại thì câu bạn gửi lại cho agent là gì (viết đúng câu đó, ngắn, nêu rõ lỗi và cách kiểm).

Trả lại bản này cho agent, không nhận. Câu gửi lại cho agent: "Bản giao chưa đạt hợp đồng: hãy xóa tệp `README.md`, xóa dòng `console.log('DEBUG open =', ...)` và hàm thừa `listOpen()`, xử lý trường hợp `open.length === 0` để in `Không còn việc nào chưa xong.` và thoát mã 0, rồi chạy lại `node todo.js next` cả khi còn việc lẫn khi đã xong hết để kiểm chứng."

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.
