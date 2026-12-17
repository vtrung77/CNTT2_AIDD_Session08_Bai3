# Spec: tìm kiếm và lọc danh sách việc (GET /tasks)

Ngày: 16/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story
Là người dùng app di động của nhóm (Hà làm app, chị Linh dùng khi họp sáng thứ Hai), mình muốn gõ một phần tên việc và bật các bộ lọc theo người phụ trách, trạng thái xong, khoảng hạn, để thấy ngay đúng những việc mình cần mà không phải cuộn cả danh sách.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về theo thứ tự số việc (hoặc mã lỗi). Lệnh chạy trong Git Bash.
1. Tìm theo một phần tên: `node scripts/try-request.js GET "/tasks?q=đăng nhập"` → HTTP 200, việc #1, #5.
2. Không phân biệt hoa thường: `node scripts/try-request.js GET "/tasks?q=ĐĂNG Nhập"` → HTTP 200, việc #1, #5.
3. Không phân biệt dấu: `node scripts/try-request.js GET "/tasks?q=dang nhap"` → HTTP 200, việc #1, #5.
4. Chữ đ gõ thành d: `node scripts/try-request.js GET "/tasks?q=dat phong"` → HTTP 200, việc #4.
5. Khoảng trắng thừa ở đầu, cuối và giữa hai chữ: `node scripts/try-request.js GET "/tasks?q=  dang   nhap  "` → HTTP 200, việc #1, #5.
6. Ô tìm rỗng (app gửi khi người dùng xóa ô tìm): `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, đủ 6 việc #1, #2, #3, #4, #5, #6 như `GET /tasks`.
7. Không có kết quả: `node scripts/try-request.js GET "/tasks?q=thanh toán"` → HTTP 200, `[]`.
8. Lọc theo người phụ trách: `node scripts/try-request.js GET "/tasks?assignee_id=3"` → HTTP 200, việc #1, #5.
9. Kết hợp hai bộ lọc: `node scripts/try-request.js GET "/tasks?assignee_id=3&done=false"` → HTTP 200, việc #5.
10. Kết hợp ô tìm và hai bộ lọc: `node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false"` → HTTP 200, việc #3.
11. Khoảng hạn, tính cả hai đầu, bỏ việc chưa đặt hạn: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, việc #2, #3, #5.
12. Chỉ một đầu khoảng hạn (`due_to`), bỏ việc chưa đặt hạn: `node scripts/try-request.js GET "/tasks?due_to=2026-12-31"` → HTTP 200, việc #1, #2, #3, #5, #6.
13. Chỉ đầu từ ngày (`due_from`), bỏ việc chưa đặt hạn: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"` → HTTP 200, việc #3, #6.
14. Thành viên không có trong nhóm: `node scripts/try-request.js GET "/tasks?assignee_id=9"` → HTTP 200, `[]`.
15. Số thành viên sai dạng: `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, mã `INVALID_QUERY`.
16. Ngày không có thật: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"` → HTTP 400, mã `INVALID_QUERY`.
17. Khoảng hạn ngược: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10"` → HTTP 400, mã `INVALID_QUERY`.
18. Tham số lọc rỗng (khác ô tìm, áp dụng cho `done`, `assignee_id`, `due_from`, `due_to`): `node scripts/try-request.js GET "/tasks?assignee_id="` → HTTP 400, mã `INVALID_QUERY`.
19. Tham số lạ (gõ nhầm tên, server không hỗ trợ): `node scripts/try-request.js GET "/tasks?assignee=3"` → HTTP 400, mã `INVALID_QUERY`.
20. Không ảnh hưởng phần cũ: `node scripts/try-request.js GET /tasks` → HTTP 200, đủ 6 việc #1, #2, #3, #4, #5, #6; `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400, mã `INVALID_QUERY`; `npm run check` → `Kiểm tên: 0 lỗi.`, test qua hết; `git status --short data/` không in gì.

## Ngoài phạm vi
- Sắp xếp và chia trang danh sách (lời chị Linh: lần này chưa cần; thứ tự giữ nguyên như danh sách hiện nay).
- Tìm theo tên người phụ trách hay trong trường khác ngoài tên việc (lời chị Linh: ô tìm chỉ tìm trong tên việc, tìm theo tên người phụ trách để lần sau).
- Tìm gần đúng khi gõ sai chính tả, xếp kết quả theo mức khớp.
- Endpoint mới hay đổi dạng phản hồi: không thêm endpoint mới (đề xuất của agent, Nam đồng ý); phản hồi vẫn là mảng việc, mỗi việc đủ các trường như `GET /tasks` hiện nay (lời Hà: app đang đọc đúng dạng đó).
- Giao diện ô tìm, nút lọc và dòng chữ "Không tìm thấy việc nào" trên app (việc của Hà).

## Cách tìm và lọc đã chốt
- Năm tham số truy vấn cho `GET /tasks`: `q`, `done`, `assignee_id`, `due_from`, `due_to` (đề xuất của agent, Nam đồng ý; lời Hà: tên tham số do nhóm backend đặt và ghi vào bảng trong `docs/api.md`).
- Ô tìm `q` chỉ tìm trong tên việc (`title`), gõ một phần tên là ra (lời Hà, lời chị Linh).
- Ô tìm khớp khi tên việc chứa chuỗi gõ vào, sau khi cả hai bên bỏ khoảng trắng thừa ở đầu và cuối, gộp nhiều khoảng trắng liên tiếp ở giữa thành một dấu cách, đổi về chữ thường, bỏ dấu (lời Hà) và đổi `đ` thành `d` (đề xuất của agent, Nam đồng ý).
- Bộ lọc gồm người phụ trách (`assignee_id`), xong hay chưa (`done`, API đã có), và khoảng hạn từ ngày `due_from` đến ngày `due_to` tính cả hai đầu; khi bật nhiều bộ lọc cùng lúc (hoặc kết hợp với ô tìm `q`), kết quả phải thỏa hết các điều kiện đang bật (lời Hà).
- Lọc theo hạn (khi có `due_from` hoặc `due_to`) bỏ qua việc chưa đặt hạn (`due_date` là `null`) (lời chị Linh).
- Ô tìm rỗng (`q=` hoặc chỉ gồm khoảng trắng) coi như không tìm, trả danh sách như chưa gõ ô tìm (lời Hà); các tham số lọc khác (`done`, `assignee_id`, `due_from`, `due_to`) mà rỗng thì trả HTTP 400 `INVALID_QUERY` (Nam quyết, như `done=` hiện nay).
- Tham số lạ (không nằm trong năm tham số `q`, `done`, `assignee_id`, `due_from`, `due_to`) trả HTTP 400 `INVALID_QUERY` để app biết khi gọi nhầm tên tham số (lời Hà).
- `assignee_id` đúng dạng số nguyên dương nhưng không có thành viên hoặc không có việc khớp thì trả HTTP 200 với mảng rỗng `[]`, không báo lỗi (đề xuất của agent, Nam đồng ý; khớp lời Hà: không tìm thấy gì thì trả mảng rỗng).
- `due_from` hoặc `due_to` sai định dạng/ngày không có thật, hoặc `due_from` sau `due_to`, trả HTTP 400 `INVALID_QUERY` (`due_from` sau `due_to` là đề xuất của agent, Nam đồng ý; mã lỗi 400 `INVALID_QUERY` theo lời Hà và `AGENTS.md`).
- Không sắp xếp, không chia trang; thứ tự việc trả về giữ nguyên như danh sách hiện nay (lời chị Linh); phản hồi giữ nguyên dạng mảng các việc đủ trường như `GET /tasks` hiện nay (lời Hà).

## Ràng buộc (từ AGENTS.md)
Tên tham số viết snake_case; lỗi trả bằng `sendError` với mã có sẵn `INVALID_QUERY`, không thêm mã mới; dùng hàm có sẵn trong `src/utils/` (`parseId`, `parseFlag`, `isValidDate`, `cleanTitle`); cập nhật dòng `GET /tasks` trong `docs/api.md`; không sửa `data/`, test có sẵn; không cài gói npm; `npm run check` sạch trước khi báo xong.

## Các cách đã cân nhắc
- Chọn: thêm tham số vào `GET /tasks` (đề xuất của agent, Nam đồng ý; khớp yêu cầu gốc của chị Linh). App đang gọi đúng đường này, bộ lọc `done` cũng đã ở đây.
- Bỏ: endpoint mới `GET /tasks/search`. Hai chỗ cùng lọc `done`, app phải đổi đường gọi.
- Bỏ: app tải cả danh sách rồi tự lọc. Không bỏ dấu, không báo lỗi tham số giống nhau ở mọi nơi; danh sách dài dần.

## Để người làm tự chọn
Tên hàm, tên tệp mới trong `src/utils/`; câu báo lỗi đi kèm mã `INVALID_QUERY`.
