# Spec: tìm kiếm và lọc danh sách việc (GET /tasks)

Ngày: 16/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: chờ duyệt
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story
Là người dùng app di động của nhóm (Hà làm app, chị Linh dùng khi họp sáng thứ Hai), mình muốn gõ một phần tên việc và bật các bộ lọc theo người phụ trách, trạng thái xong, khoảng hạn, để thấy ngay đúng những việc mình cần mà không phải cuộn cả danh sách.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về theo thứ tự số việc (hoặc mã lỗi). Lệnh chạy trong Git Bash.
1. Tìm theo một phần tên: `node scripts/try-request.js GET "/tasks?q=đăng nhập"` → HTTP 200, việc #1, #5.
2. Không phân biệt hoa thường: `node scripts/try-request.js GET "/tasks?q=ĐĂNG Nhập"` → HTTP 200, việc #1, #5.
3. Không phân biệt dấu: `node scripts/try-request.js GET "/tasks?q=dang nhap"` → HTTP 200, việc #1, #5.
4. Chữ đ gõ thành d: `node scripts/try-request.js GET "/tasks?q=dat phong"` → HTTP 200, việc #4.
5. Ô tìm rỗng (app gửi khi người dùng xóa ô tìm): `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, đủ sáu việc #1, #2, #3, #4, #5, #6 như `GET /tasks`.
6. Không có kết quả: `node scripts/try-request.js GET "/tasks?q=thanh toán"` → HTTP 200, `[]`.
7. Lọc theo người phụ trách: `node scripts/try-request.js GET "/tasks?assignee_id=3"` → HTTP 200, việc #1, #5 (hai việc của Hà).
8. Kết hợp hai bộ lọc: `node scripts/try-request.js GET "/tasks?assignee_id=3&done=false"` → HTTP 200, việc #5.
9. Kết hợp ô tìm và hai bộ lọc: `node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false"` → HTTP 200, việc #3.
10. Khoảng hạn, tính cả hai đầu, bỏ việc chưa đặt hạn (#4): `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, việc #2, #3, #5.
11. Chỉ một đầu khoảng hạn, việc chưa đặt hạn vẫn bị bỏ: `node scripts/try-request.js GET "/tasks?due_to=2026-12-31"` → HTTP 200, việc #1, #2, #3, #5, #6.
12. Thành viên không có trong nhóm: `node scripts/try-request.js GET "/tasks?assignee_id=9"` → HTTP 200, `[]`.
13. Số thành viên sai dạng: `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, mã `INVALID_QUERY`.
14. Ngày không có thật: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"` → HTTP 400, mã `INVALID_QUERY`.
15. Khoảng hạn ngược: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10"` → HTTP 400, mã `INVALID_QUERY`.
16. Tham số lọc rỗng (khác ô tìm): `node scripts/try-request.js GET "/tasks?assignee_id="` → HTTP 400, mã `INVALID_QUERY`.
17. Tham số lạ (gõ nhầm tên) báo lỗi, không lờ đi: `node scripts/try-request.js GET "/tasks?assignee=3"` → HTTP 400, mã `INVALID_QUERY`.
18. Khoảng trắng thừa ở đầu, cuối và giữa hai chữ: `node scripts/try-request.js GET "/tasks?q=  dang   nhap  "` → HTTP 200, việc #1, #5.
19. Việc của một người có hạn trong tuần họp (thứ Hai 14/12 đến Chủ nhật 20/12): `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-14&due_to=2026-12-20"` → HTTP 200, việc #3.
20. Việc chưa đặt hạn không tính là có hạn trong tuần: `node scripts/try-request.js GET "/tasks?assignee_id=1&due_from=2026-12-14&due_to=2026-12-20"` → HTTP 200, `[]` (việc #4 của chị Linh chưa có hạn).
21. Không ảnh hưởng phần cũ: `node scripts/try-request.js GET /tasks` → HTTP 200, đủ sáu việc; `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400, mã `INVALID_QUERY`; `npm run check` → `Kiểm tên: 0 lỗi.`, test qua hết; `git status --short data/` không in gì.

## Ngoài phạm vi
- Sắp xếp và chia trang danh sách (chị Linh: lần này chưa cần; thứ tự giữ theo số việc).
- Tìm theo tên người phụ trách hay trong trường khác ngoài tên việc (chị Linh: để lần sau).
- Tìm gần đúng khi gõ sai chính tả, xếp kết quả theo mức khớp.
- Endpoint mới hay đổi dạng phản hồi: vẫn là mảng việc như `GET /tasks` (Hà: app đang đọc đúng dạng đó).
- Giao diện ô tìm, nút lọc trên app (việc của Hà).

## Cách tìm và lọc đã chốt
- Ô tìm khớp khi tên việc chứa chuỗi gõ vào, sau khi cả hai bên đổi về chữ thường, bỏ dấu, bỏ khoảng trắng ở đầu, cuối và gộp nhiều dấu cách giữa hai chữ thành một (lời Hà); đổi đ thành d (đề xuất của agent, Nam đồng ý).
- Nhiều bộ lọc cùng bật thì việc phải thỏa hết (lời Hà). Lọc theo hạn (`due_from`, `due_to`, tính cả hai đầu) bỏ việc chưa đặt hạn (lời chị Linh).
- Ô tìm rỗng là không tìm (lời Hà); tham số lọc khác mà rỗng là lỗi, như `done=` hiện nay (Nam quyết, theo cách `done` đang chạy).
- Tham số không hỗ trợ trả 400 `INVALID_QUERY`, không lờ đi (lời Hà).
- `assignee_id` không có trong nhóm trả `[]`, không báo lỗi (đề xuất của agent, Nam đồng ý).
- `due_from` sau `due_to` là lỗi 400 (đề xuất của agent, Nam đồng ý).

## Ràng buộc (từ AGENTS.md)
Tên tham số viết snake_case; lỗi trả bằng `sendError` với mã có sẵn `INVALID_QUERY`, không thêm mã mới; dùng hàm có sẵn trong `src/utils/` (`parseId`, `parseFlag`, `isValidDate`, `cleanTitle`); cập nhật dòng `GET /tasks` trong `docs/api.md`; không sửa `data/`, test có sẵn; không cài gói npm; `npm run check` sạch trước khi báo xong.

## Các cách đã cân nhắc
- Chọn: thêm tham số vào `GET /tasks`. App đang gọi đúng đường này, bộ lọc `done` cũng đã ở đây.
- Bỏ: endpoint mới `GET /tasks/search`. Hai chỗ cùng lọc `done`, app phải đổi đường gọi.
- Bỏ: app tải cả danh sách rồi tự lọc. Không bỏ dấu, không báo lỗi tham số giống nhau ở mọi nơi; danh sách dài dần.

## Để người làm tự chọn
Tên hàm, tên tệp mới trong `src/utils/`; câu báo lỗi đi kèm mã `INVALID_QUERY`.
