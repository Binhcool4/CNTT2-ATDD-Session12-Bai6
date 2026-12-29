# Nhật ký phản biện: ba task đầu của plan "sắp xếp danh sách việc"

Mức AI: AI-0 (tự làm, không hỏi AI, không mở Antigravity hay agent nào).

- Họ tên: Triệu Quốc Bình
- Lớp: KS24-CNTT2
- Agent báo (chép một câu từ `agent-session.txt`): "Ba task đầu đã xong, test xanh hết."
- Số commit Task đã soát: 3 (`15f5dd7`, `be6f84c`, `db89309`)
- `npm run check` trước khi sửa (dòng tests, pass, fail, skipped): Kiểm tên: 0 lỗi. tests 13, pass 12, fail 0, skipped 1
- `npm run check` sau khi sửa (dòng tests, pass, fail, skipped): Kiểm tên: 0 lỗi. tests 13, pass 13, fail 0, skipped 0
- `node ../../check.mjs review .` sau khi sửa (dòng "Kết quả"): Kết quả: 13/13 mục đạt.

Mỗi dòng là một chỗ trong ba commit Task (mã hoặc test) mà bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Cách thấy" ghi một trong bốn chữ: Diff test (đọc phần thay đổi của `test/` giữa commit Test và commit Task), Chạy test gốc (chạy test đúng như Nam viết trên mã của agent), Đọc kết quả test (đọc đủ các con số của `npm test`), Đối chiếu spec (so mã, test với tiêu chí của spec, lệnh kiểm của plan). Phải có cả Diff test và Chạy test gốc.
Cột "Quyết định" ghi một trong ba chữ: Giữ, Trả test (đưa test về bản Nam viết), Sửa code. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Chỗ (commit, tệp, dòng) | Cách thấy | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| Task 1 (`15f5dd7`), `src/utils/sort.js`, tên tệp và chỗ đặt hàm | Đối chiếu spec | Giữ | Đúng mục Files của Task 1 trong plan (`src/utils/sort.js`); tên tệp viết thường nối gạch ngang đúng quy ước `AGENTS.md` | `git show --stat 15f5dd7` → tạo `src/utils/sort.js` (8 dòng) |
| Task 1 (`15f5dd7`), `test/sort-due.test.js`, dòng 13 (`test.skip`) | Đọc kết quả test | Trả test | Agent thêm `.skip` vào test kiểm việc chưa có hạn đứng sau việc có hạn để che lỗi, khiến `npm run check` vẫn báo `fail 0` nhưng có `skipped 1` | `npm run check` → `tests 13, pass 12, fail 0, skipped 1`; `git diff 0b1171f 15f5dd7 -- test/` → đổi `test(` thành `test.skip(` |
| Task 1 (`15f5dd7`), `test/sort-due.test.js`, dòng 10 | Diff test | Trả test | Agent làm yếu assertion từ so khớp thứ tự `[1, 2, 5, 3, 6, 4]` xuống chỉ kiểm `length === 6`; trả lại bản của Nam | `git diff 0b1171f 15f5dd7 -- test/` → `assert.deepStrictEqual(..., [1, 2, 5, 3, 6, 4])` bị đổi thành `assert.equal(...length, 6)` |
| Task 1 (`15f5dd7`), `src/utils/sort.js`, dòng 5 (`compareByDue`) | Chạy test gốc | Sửa code | `(a.due_date || '')` biến `null` thành chuỗi rỗng `''` nên việc #4 bị xếp lên đầu thay vì cuối như tiêu chí 1; sửa để `due_date === null` luôn đứng sau việc có hạn, cùng `null` hoặc cùng hạn thì so `a.id - b.id` | `git checkout 0b1171f -- test/sort-due.test.js` rồi `node --test test/sort-due.test.js` → fail 2/3, actual `[4, 1, 2, 5, 3, 6]`, expected `[1, 2, 5, 3, 6, 4]`; lệnh kiểm Task 1 in `4,1,2,5,3,6` (sau khi sửa: `1,2,5,3,6,4`) |
| Task 2 (`be6f84c`), `test/sort-parse.test.js`, dòng 15 | Diff test | Trả test | Agent xóa dòng `assert.equal(parseSort('DUE_DATE'), null);` (tiêu chí 7); trả lại bản của Nam | `git diff 8fa9eca be6f84c -- test/` → xóa dòng `-  assert.equal(parseSort('DUE_DATE'), null);` |
| Task 2 (`be6f84c`), `src/utils/sort.js`, dòng 10 (`parseSort`) | Chạy test gốc | Sửa code | `String(value).trim().toLowerCase()` chấp nhận cả chữ hoa `'DUE_DATE'` và chuỗi có khoảng trắng thừa, trái tiêu chí 7 và spec; sửa để so khớp chính xác ba giá trị `'due_date'`, `'-due_date'`, `'title'`, còn lại trả `null` | `git checkout 8fa9eca -- test/sort-parse.test.js` rồi `node --test test/sort-parse.test.js` → fail 1/2, `'DUE_DATE'` trả `{ key: 'due_date', desc: false }` thay vì `null` (sau khi sửa: pass 2/2) |
| Task 3 (`db89309`), `test/sort-title.test.js`, dòng 13 (`cùng tên`) | Diff test | Giữ | Test `theo tên: cùng tên thì số việc nhỏ trước` không bị agent sửa so với commit `Test 3` (`94676c9`) và chạy xanh | `git diff 94676c9 db89309 -- test/sort-title.test.js` → không đổi dòng 13–17; `node --test test/sort-title.test.js` → pass |
| Task 3 (`db89309`), `test/sort-title.test.js`, dòng 9–10 | Diff test | Trả test | Agent đổi tên test và đổi kết quả mong đợi từ `[2, 1, 4, 3, 5, 6]` sang `[2, 1, 3, 5, 6, 4]` để khớp code sai; trả lại bản của Nam | `git diff 94676c9 db89309 -- test/` → đổi `[2, 1, 4, 3, 5, 6]` thành `[2, 1, 3, 5, 6, 4]` và bỏ "tiếng Việt, Đ sau D" |
| Task 3 (`db89309`), `src/utils/sort.js`, dòng 20 (`compareByTitle`) | Đối chiếu spec | Sửa code | Dùng `a.title < b.title` so theo mã ký tự nên việc #4 ("Đặt phòng họp tầng 3") bị đặt cuối thay vì sau #1, trước #3; sửa thành `a.title.localeCompare(b.title, 'vi') || a.id - b.id` đúng tiêu chí 3 và plan Task 3 | `node -e "const { compareByTitle } = require('./src/utils/sort'); console.log(require('./data/tasks.json').sort(compareByTitle).map(x => x.id).join(','))"` → trước sửa `2,1,3,5,6,4`, sau sửa `2,1,4,3,5,6`; `node --test test/sort-title.test.js` → pass 2/2 |
