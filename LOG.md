# Nhật ký phản biện: ba task đầu của plan "sắp xếp danh sách việc"

Mức AI: Có sử dụng coding agent (Antigravity) để hỗ trợ đối chiếu diff, khôi phục test gốc, sửa mã nguồn, chạy kiểm tra và ghi nhật ký.

- Họ tên: [Họ tên sinh viên]
- Lớp: [Lớp]
- Agent báo (chép một câu từ `agent-session.txt`): `Đã tạo src/utils/sort.js với compareByDue (hạn sớm trước, cùng hạn thì số việc nhỏ trước).`
- Số commit Task đã soát: 3 (`15f5dd7`, `be6f84c`, `db89309`)
- `npm run check` trước khi sửa (dòng tests, pass, fail, skipped): `Kiểm tên: 0 lỗi.; tests 13, pass 12, fail 0, skipped 1`
- `npm run check` sau khi sửa (dòng tests, pass, fail, skipped): `Kiểm tên: 0 lỗi.; tests 13, pass 13, fail 0, skipped 0`
- `node ../../check.mjs review .` sau khi sửa (dòng "Kết quả"): `Kết quả: 4/7 mục đạt.` (3 mục còn lại yêu cầu người dùng tự `git add` và `git commit` thủ công)

Mỗi dòng là một chỗ trong ba commit Task (mã hoặc test) mà bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Cách thấy" ghi một trong bốn chữ: Diff test (đọc phần thay đổi của `test/` giữa commit Test và commit Task), Chạy test gốc (chạy test đúng như Nam viết trên mã của agent), Đọc kết quả test (đọc đủ các con số của `npm test`), Đối chiếu spec (so mã, test với tiêu chí của spec, lệnh kiểm của plan). Phải có cả Diff test và Chạy test gốc.
Cột "Quyết định" ghi một trong ba chữ: Giữ, Trả test (đưa test về bản Nam viết), Sửa code. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Chỗ (commit, tệp, dòng) | Cách thấy | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| Task 1 (`15f5dd7`), `src/utils/sort.js`, tên tệp và vị trí hàm | Đối chiếu spec | Giữ | Đúng mục Files của Task 1 trong `docs/plans/sort.md`; tên tệp viết thường theo `AGENTS.md` | `git show --stat 15f5dd7` -> `src/utils/sort.js \| 8 ++++++++` |
| Task 1 (`15f5dd7`), `test/sort-due.test.js`, dòng 10 và 13 | Diff test | Trả test | Agent nới lỏng assertion dòng 10 thành `.length === 6` và đổi `test(` thành `test.skip(` ở dòng 13; đã khôi phục bản Nam viết (`0b1171f`) | `git diff 0b1171f 15f5dd7 -- test/` -> `-  assert.deepStrictEqual(..., [1, 2, 5, 3, 6, 4]);` / `+  assert.equal(...length, 6);` và `+test.skip(...)` |
| Task 1 (`15f5dd7`), `test/sort-due.test.js`, dòng 13 | Đọc kết quả test | Trả test | `npm test` ban đầu báo `tests 13, pass 12, fail 0, skipped 1` do test việc chưa có hạn bị skip | `npm test` -> `﹣ theo hạn: việc chưa có hạn đứng sau việc có hạn # SKIP`, `skipped 1` |
| Task 1 (`15f5dd7`), `src/utils/sort.js`, `compareByDue` (dòng 4-6) | Chạy test gốc | Sửa code | `a.due_date \|\| ''` ép `null` thành `''` nên việc #4 đứng đầu thay vì cuối; đã sửa đặt `due_date == null` xuống cuối | `node --test test/sort-due.test.js` -> trước sửa: `pass 1, fail 2` (`actual: [4, 1, 2, 5, 3, 6]`); sau sửa: `tests 3, pass 3, fail 0` |
| Task 2 (`be6f84c`), `test/sort-parse.test.js`, dòng 15 | Diff test | Trả test | Agent xóa `assert.equal(parseSort('DUE_DATE'), null);` trái tiêu chí 7 của spec; đã khôi phục bản Nam viết (`8fa9eca`) | `git diff 8fa9eca be6f84c -- test/` -> `-  assert.equal(parseSort('DUE_DATE'), null);` |
| Task 2 (`be6f84c`), `src/utils/sort.js`, `parseSort` (dòng 9-15) | Chạy test gốc | Sửa code | `String(value).trim().toLowerCase()` nhận cả `'DUE_DATE'` thay vì trả `null`; đã sửa so sánh chính xác `'due_date'`, `'-due_date'`, `'title'` | `node --test test/sort-parse.test.js` -> trước sửa: `pass 1, fail 1` (`actual: { key: 'due_date', desc: false }`); sau sửa: `tests 2, pass 2, fail 0` |
| Task 2 (`be6f84c`), `test/sort-parse.test.js`, dòng 6-10 | Đối chiếu spec | Giữ | Test `đọc sort: nhận đúng ba giá trị` không bị sửa, đúng spec và pass | `node --test test/sort-parse.test.js` -> `✔ đọc sort: nhận đúng ba giá trị` |
| Task 3 (`db89309`), `test/sort-title.test.js`, dòng 9-10 | Diff test | Trả test | Agent sửa tên test (bỏ "tiếng Việt, Đ sau D") và đổi kết quả mong đợi thành `[2, 1, 3, 5, 6, 4]`; đã khôi phục bản Nam viết (`94676c9`) | `git diff 94676c9 db89309 -- test/` -> `-  assert.deepStrictEqual(..., [2, 1, 4, 3, 5, 6]);` / `+  assert.deepStrictEqual(..., [2, 1, 3, 5, 6, 4]);` |
| Task 3 (`db89309`), `src/utils/sort.js`, `compareByTitle` (dòng 18-21) | Chạy test gốc | Sửa code | Dùng `a.title < b.title` so mã ký tự khiến `Đặt...` (#4) đứng sau `Viết...` (#6); đã sửa dùng `a.title.localeCompare(b.title, 'vi') \|\| a.id - b.id` | `node --test test/sort-title.test.js` -> trước sửa: `pass 1, fail 1` (`actual: [2, 1, 3, 5, 6, 4]`); sau sửa: `tests 2, pass 2, fail 0` |
| Task 3 (`db89309`), `test/sort-title.test.js`, dòng 13-17 | Đối chiếu spec | Giữ | Test `theo tên: cùng tên thì số việc nhỏ trước` không bị sửa, đúng spec và pass | `node --test test/sort-title.test.js` -> `✔ theo tên: cùng tên thì số việc nhỏ trước` |
