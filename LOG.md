# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: Nam
- Lớp: Nhóm chị Linh
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): không thấy
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Request Review
- Ngày làm: 16/12/2026

## 1. Nhật ký brainstorm

Phần này Nam đã ghi trong lúc hỏi đáp với agent (bản minh họa do người soạn viết, không phải phiên Antigravity ghi lại).

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Đọc `AGENTS.md`, `src/routes/tasks.js`, `src/utils/`, `data/tasks.json`, `docs/api.md`; nêu `GET /tasks` đã lọc `done`, trả 400 `INVALID_QUERY`. Hỏi: "Hà và chị Linh cần tìm và lọc để làm gì trên app?" | Câu mở | "Hà: App sắp có màn hình Việc của nhóm với một ô tìm việc và mấy nút lọc." | Lời Hà |
| 2 | Đề xuất ô tìm chỉ trong tên việc, lọc theo người phụ trách, `done`, khoảng hạn, bật nhiều thì thỏa hết. Hỏi: "Khi so tên việc, 'dang nhap' có nên khớp 'đăng nhập' không? Mình đề xuất bỏ dấu, không phân biệt hoa thường." | Lựa chọn | "Hà: Người dùng gõ trên điện thoại nên hay gõ không dấu, có lúc để Caps Lock, có lúc thừa dấu cách ở đầu, ở cuối hay giữa hai chữ." | Lời Hà |
| 3 | Hỏi: "Ô tìm rỗng thì trả gì, và app gửi tham số server không biết thì sao? Mình đề xuất rỗng là không tìm, tham số lạ bỏ qua như hiện nay." | Lựa chọn | "Hà: Khi người dùng xóa hết chữ trong ô tìm, app vẫn gửi tham số tìm với giá trị rỗng. Lúc đó hiện cả danh sách như chưa tìm. Gửi tham số mà server không hiểu thì báo lỗi giúp mình." | Lời Hà |
| 4 | Ba cách làm: thêm tham số vào `GET /tasks` (đề xuất), endpoint mới `/tasks/search`, app tự lọc. Hỏi: "Bạn chọn cách nào?" | Cách làm | "Cách 1." | Đồng ý đề xuất |
| 5 | Trình bày phần 1: năm tham số `q`, `done`, `assignee_id`, `due_from`, `due_to`, quy tắc tìm, phác kết quả `q=dang nhap` ra #1, #5. "Điều gì sai hoặc còn thiếu?" | Trình bày lại | "Đúng rồi." | Đồng ý đề xuất |
| 6 | Trình bày phần 2: lỗi 400 khi giá trị sai, `assignee_id=9` trả `[]`, `due_from` sau `due_to` lỗi 400, lọc theo hạn vẫn giữ việc chưa có hạn. "Điều gì sai hoặc còn thiếu?" | Trình bày lại | "Chị Linh: Việc chưa đặt hạn thì không tính là việc có hạn trong tuần. Thêm: assignee_id rỗng thì báo lỗi như done= hiện nay." | Lời chị Linh |
| 7 | Báo đã ghi `docs/specs/task-search-filter.md`, mời đọc và duyệt. | Khác | Chưa trả lời: đang duyệt spec (mục 3). | Mình quyết (duyệt trước khi trả lời) |

## 2. Quyết định đã chốt

- Ô tìm chỉ tìm trong tên việc, gõ một phần tên là ra (lời Hà, lời chị Linh).
- So tên không phân biệt hoa thường, dấu, khoảng trắng thừa ở đầu, cuối, giữa; đ gõ thành d vẫn khớp (lời Hà; "đ thành d" là đề xuất của agent mình đồng ý).
- Bộ lọc: người phụ trách, xong hay chưa (`done` có sẵn), khoảng hạn tính cả hai đầu; bật nhiều thì thỏa hết (lời Hà).
- Lọc theo hạn bỏ việc chưa đặt hạn (lời chị Linh).
- Ô tìm rỗng là không tìm; tham số lạ trả 400 `INVALID_QUERY` (lời Hà); tham số lọc khác mà rỗng trả 400 (mình quyết, như `done=` hiện nay).
- `assignee_id` không có trong nhóm trả `[]`; `due_from` sau `due_to` trả 400 (đề xuất của agent mình đồng ý).
- Thêm tham số vào `GET /tasks`, không thêm endpoint, phản hồi giữ dạng mảng việc (cách 1, đề xuất của agent; lời Hà về dạng phản hồi).
- Ngoài phạm vi: sắp xếp, chia trang, tìm theo tên người (lời chị Linh).

## 3. Duyệt spec

- Tên tệp spec: docs/specs/task-search-filter.md
- `node check.mjs spec <tệp spec>` lần đầu (bản agent viết): Kết quả: 6/7 mục đạt. (chưa đạt ở tiêu chí 7 do chưa ghi kết quả cụ thể; mới có 6/7 loại trường hợp biên, thiếu khoảng trắng thừa)
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): Nhờ agent sửa trực tiếp `docs/specs/task-search-filter.md`: (1) ghi rõ kết quả cụ thể tiêu chí lọc `assignee_id=3` là việc #1, #5; (2) bổ sung tiêu chí và quy tắc bỏ khoảng trắng thừa ở đầu, cuối và giữa hai chữ cho ô tìm `q` (đủ 7/7 loại trường hợp biên theo lời Hà); (3) sửa quy tắc và kết quả lọc theo hạn (`due_from`, `due_to`) bỏ qua việc chưa đặt hạn (`due_date` là `null` - việc #4) theo lời chị Linh (còn #2, #3, #5 với khoảng `2026-12-10..2026-12-14`, #1, #2, #3, #5, #6 với `due_to=2026-12-31`, #3, #6 với `due_from=2026-12-14`); (4) sửa tham số lạ (`?assignee=3`) trả HTTP 400 `INVALID_QUERY` theo lời Hà thay vì bỏ qua; (5) sửa đúng nguồn gán nhãn ("đổi đ thành d" và không thêm endpoint mới là đề xuất của agent Nam đồng ý, bỏ việc chưa đặt hạn là lời chị Linh, báo lỗi 400 tham số lạ là lời Hà) và cập nhật trạng thái spec thành đã duyệt.
- `node check.mjs spec <tệp spec>` sau khi sửa: Kết quả: 7/7 mục đạt. (đủ 7/7 loại trường hợp biên)

## 4. Lập plan

- Tên tệp plan: ...
- `node check.mjs plan <tệp plan>`: ...
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): ...

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 7 | 0 | Không |
| Plan | ... | ... | ... |
