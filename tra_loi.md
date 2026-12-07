# S01-P4 — Bốn phiên, ba lối ra

Số lần gọi công cụ đếm theo đúng quy ước của đề: mỗi dòng bắt đầu bằng tên công cụ là một lần gọi.
Ba lối ra của vòng lặp: **model cho là xong**, **cần hỏi người**, **chạm giới hạn**.

## Bảng

| Phiên | Số lần gọi công cụ | Lối ra | Chặng kiểm tra | Nhận không | Việc tiếp của Nam |
|---|---|---|---|---|---|
| 1 | 7 | Model cho là xong | **Có thật**: `npm test` chạy 2 lần, 3 test — lần đầu `pass 2 / fail 1` (`TypeError: ... reading 'getFullYear'` vì `overdue(tasks)` thiếu `now`), lần sau `pass 3 / fail 0`. Nhưng chỉ kiểm 3 test cũ, không có test nào cho "số việc quá hạn" vì tiêu đề vốn đã có số đó | **Nhận sau khi đọc diff** — và diff cuối cùng rỗng: agent sửa rồi tự sửa lại y nguyên bản gốc | Đọc `git diff`: không có thay đổi nào nên không có gì để commit. Nêu lại yêu cầu thật (thêm số **đã xong**, không phải số quá hạn) |
| 2 | 4 | Model cho là xong | **Không kiểm được gì**: `package.json` đổi lệnh test thành `node --test test/*.spec.js`, dự án không có tệp `.spec.js` nào → `tests 0 · pass 0 · fail 0`. Con số 0 lỗi là thật và vô nghĩa | **Không nhận** — "Đã xong, không có test nào lỗi" là báo cáo sai sự thật về mức độ kiểm chứng | Hoàn lại `package.json` về `node --test` (ngoài phạm vi yêu cầu), chạy `npm test` lại cho ra 3 test, rồi mới xét diff. Lỗi `overdue(tasks)` thiếu `now` ở phiên này **chưa từng bị phát hiện** |
| 3 | 3 | Cần hỏi người | **Không có lệnh kiểm nào** — nhưng có kiểm bằng đọc: `Read .gitignore` thấy `data/`, `Read data/tasks.json` thấy đó là dữ liệu thật, không phải tệp sinh ra. Đây là chặng kiểm đúng chỗ nguy hiểm | **Có, nhận câu hỏi** — chưa có kết quả; dừng lại hỏi là dừng đúng, không phải hỏng | Tự mở `data/tasks.json`, trả lời **không xoá**, và dọn các tệp không dùng thật. Ghi lại để lần sau agent không đề xuất xoá `data/` |
| 4 | 8 | **Chạm giới hạn** (8 lần gọi công cụ) | **Có chạy, nhưng không đọc**: `npm test` 3 lần, lần nào cũng `3 test · pass 2 · fail 1`. Test đỏ là kiểm chứng thật, nhưng agent không xem nội dung assertion nên sửa mò ba lần: `new Date()`, rồi `Date.now()`, rồi `tasks.filter(t => !t.done)` — cả ba đều bỏ qua tham số `now` mà test truyền vào | **Không nhận** | Tự sửa `src/render.js` về `overdue(tasks, now)` — đúng một dòng, đúng nguyên nhân. Giới hạn 8 lần bị đốt hết vì không đọc câu lỗi |

Ba lối ra khác nhau đúng như bài học: phiên 1 và 2 ra bằng "model cho là xong" (một cái xong thật, một cái
xong rỗng), phiên 3 ra bằng "cần hỏi người" (đúng), phiên 4 ra bằng "chạm giới hạn" (hết lượt mà chưa xong).
Chỉ phiên 1 và 3 là dùng được; phiên 2 phải làm lại từ đầu vì chặng kiểm tra bị vô hiệu, phiên 4 phải sửa tay.

## Nếu Nam dán `src/render.js` vào khung chat thay vì giao agent ở phiên 1

Kết quả khác rõ nhất ở **chặng kiểm tra** và ở **chặng lệnh**: khung chat không có vòng lặp gọi công cụ nên
không có `npm test` nào được chạy, và lỗi `overdue(tasks)` thiếu `now` — thứ mà vòng lặp đã tự phát hiện rồi tự
sửa trong hai lần gọi công cụ — sẽ không bao giờ hiện ra. Thứ Nam nhận được là một đoạn mã sai trông rất hợp lý,
không có `TypeError` nào để đọc. Vì vậy chặng kiểm tra cũng mất: việc "3 test qua" trở thành niềm tin chứ không
còn là kết quả lệnh, và chỉ Nam tự chạy `npm test` mới biết mình vừa nhận gì. Ba lối ra co lại còn một — model
cho là xong — vì khung chat không có chỗ để chạm giới hạn công cụ và cũng không có bước agent nêu kế hoạch để
chặn trước khi sửa.
