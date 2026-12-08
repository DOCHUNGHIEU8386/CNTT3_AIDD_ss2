# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | 88bcfae | Hỏi trước (Manual) | src/filters.js | tests 14, pass 7, fail 7 | Giữ | Diff chỉ thêm thân hàm `filterByStatus` ở `src/filters.js`; 3 test phần A và 4 test cũ qua; thử `' Done '` ra `['T3']`, bỏ trống trả mảng mới 6 việc, `done: 'false'` và `done: 1` tính là chưa xong. |
| 2 | B | 8c2572f | Hỏi trước (Manual) | src/report.js | tests 14, pass 9, fail 5 | Giữ | Diff chỉ thêm thân hàm `countOverdueByAssignee` ở `src/report.js`; 2 test phần B, 3 test phần A và 4 test cũ qua; thử `2026-12-07 09:00` ra `{ Nam: 2, 'Chưa giao': 1 }`, `now` không hợp lệ ném lỗi `Thời điểm không hợp lệ`. |
| 3 | C | 87595e6 | Hỏi trước (Manual) | src/tasks.js | tests 14, pass 12, fail 2 | Giữ | Diff chỉ thêm thân hàm `renameTask` ở `src/tasks.js`; 3 test phần C cùng phần A, B và test cũ qua; thử tiêu đề toàn khoảng trắng, 61 ký tự và mã `T9` đều ném đúng lỗi, danh sách gốc không đổi. |
| - | D | 3bd2c20 | Không dùng agent | src/tabs.js | tests 14, pass 14, fail 0 | Giữ | Tự viết `renderTabs` ở `src/tabs.js`; cả 14/14 test đều qua; thử `renderTabs(tasks, 'ACTIVE')` ra `Tất cả (6) · [Đang làm (5)] · Đã xong (1)`. |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1

Cài đặt hàm `filterByStatus(tasks, status)` trong `src/filters.js`: `'all'` trả mọi việc, `'active'` trả việc chưa xong (`done !== true`), `'done'` trả việc đã xong (`done === true`). Bỏ khoảng trắng hai đầu và không phân biệt hoa thường cho `status`; giá trị khác (kể cả không truyền, `null`, số) trả mọi việc, không báo lỗi. Luôn trả mảng mới, giữ thứ tự, không sửa dữ liệu truyền vào.

### Lượt 2

Cài đặt hàm `countOverdueByAssignee(tasks, now)` trong `src/report.js`: trả đối tượng đếm việc quá hạn theo người phụ trách (chỉ gồm người có ít nhất 1 việc quá hạn; không ai trả `{}`). Việc quá hạn là việc có `done !== true` và hạn `due` dạng `YYYY-MM-DD` trước ngày của `now` theo giờ máy; hạn trống (`null`, `''`, thiếu trường) không tính. Tên người bỏ khoảng trắng hai đầu, trống hoặc thiếu thì ghi `'Chưa giao'`. Nếu `now` không phải `Date` hợp lệ thì ném `Error('Thời điểm không hợp lệ')`.

### Lượt 3

Cài đặt hàm `renameTask(list, id, newTitle)` trong `src/tasks.js`: trả danh sách mới có việc mã `id` mang tiêu đề mới đã bỏ khoảng trắng hai đầu, giữ nguyên trường khác và danh sách gốc. Kiểm tra và ném `Error` với đúng thông báo: `Tiêu đề phải là chuỗi khác rỗng` (khi không phải chuỗi hoặc rỗng sau trim), `Tiêu đề tối đa 60 ký tự` (khi dài hơn 60 ký tự sau trim), `Không có việc <id>` (khi không tìm thấy mã `id`).
