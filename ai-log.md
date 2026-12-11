# Nhật ký giao việc — Bài 06 (`ex06/app`)

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `2. Bối cảnh & Vấn đề: Trong ex06/app, hội thoại trước chỉ để lại docs/handoff.md vài chữ. Hội thoại sau làm phần lưu đổi giờ, màn hình chạy đúng. Một tuần sau, lễ tân hỏi: "Lịch 09:00 hôm đó đâu rồi?" 3. Quy tắc nghiệp vụ: Chị Linh đã chốt nhưng chưa ai ghi lại: đổi giờ không được sửa dòng cũ; đánh dấu hủy lịch cũ (cancelled_at) và tạo lịch mới. 4. Yêu cầu bài toán: Đổi giờ một lịch, xem npm run show:bookings ... Cùng agent viết lại docs/handoff.md đủ: mục tiêu, đã xong, còn lại, quyết định đã chốt, bước tiếp, cách kiểm. Mở hội thoại mới, chỉ giao đọc bản bàn giao rồi sửa. Kiểm cả trường hợp đổi sang giờ bị trùng. làm cho tôi bai 6` | Đọc `ex06/app`, phát hiện `docs/handoff.md` chỉ có 1 câu mơ hồ và `server/index.js` dòng 91 dùng `UPDATE bookings SET start_time = ?, end_time = ? WHERE id = ?` sửa đè dòng cũ; lập bảng 5 cột đối chiếu và đề xuất bản `docs/handoff.md` mới đủ 6 mục. | Đối chiếu trực tiếp với `ex06/app/docs/handoff.md`, `ex06/app/server/index.js` và `ex06/app/src/MyBookings.jsx` thấy đúng nguyên nhân mất dấu lịch `09:00`. |
| 2 | `bắt đầu` *(Hội thoại 1)* | Chạy thực nghiệm đổi giờ hiện tại `PATCH /api/bookings/1/reschedule` (`09:00–10:00` → `10:30–11:30`), chụp `npm.cmd run show:bookings` trước và sau (chứng minh số dòng không tăng — vẫn 3 dòng, `id=1` bị ghi đè, `cancelled_at = null`), sau đó viết lại `ex06/app/docs/handoff.md` đủ 6 mục (giữ nguyên source code để Hội thoại 2 sửa). | Kiểm tra output `npm.cmd run show:bookings` trước/sau và đọc lại `ex06/app/docs/handoff.md` xác nhận đủ 6 mục (Mục tiêu, Đã xong, Còn lại, Quyết định đã chốt của chị Linh, Bước tiếp, Cách kiểm kèm case trùng giờ). |
| 3 | *(Hội thoại 2 — phiên độc lập, chỉ giao đọc bản bàn giao)* `Đọc ex06/app/docs/handoff.md rồi sửa chức năng đổi giờ trong ex06/app và kiểm chứng đầy đủ theo bản bàn giao.` | Phiên độc lập đọc `docs/handoff.md`, sửa `PATCH /api/bookings/:id/reschedule` trong `ex06/app/server/index.js` sang hủy mềm dòng cũ (`cancelled_at = new Date().toISOString()`) + `INSERT` dòng mới trong transaction `BEGIN`/`COMMIT`/`ROLLBACK`, giữ nguyên kiểm tra trùng giờ `id != ?` (`409` bảo toàn lịch cũ), trả `200 { ok: true, booking }` với dòng mới (`newId`), rà soát `src/MyBookings.jsx` đã đồng bộ `id` mới, và chạy test các kịch bản. | Đọc lại `ex06/app/server/index.js` (dòng 66–122), chạy độc lập `npm.cmd ci` + `npm.cmd run build` (`1.41s`, 0 lỗi), chạy lại toàn bộ 3 kịch bản (đổi giờ hợp lệ, đổi giờ giao chính mình, đổi giờ trùng lịch khác `409`) và đối chiếu bảng `npm.cmd run show:bookings` lưu tại `evidence/test-output.txt`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch / thiếu gì:**
  1. **Thiếu sót ở lần nộp đầu tiên:** Repo Bài 6 ban đầu chỉ mới có kết quả Hội thoại 1 (`docs/handoff.md` viết lại đủ 6 mục), chưa chạy Hội thoại 2 để sửa handler `PATCH /api/bookings/:id/reschedule` trong `server/index.js`, và thiếu `ai-log.md` cùng thư mục `evidence/` + phần giải thích bằng lời.
  2. **Chưa chạy `npm run build` ở phiên 2 do chưa cài `node_modules`:** Subagent phiên 2 đã ghi rõ trung thực chưa chạy `vite build` vì `ex06/app/node_modules` chưa tồn tại; ngoài ra trên Windows PowerShell lệnh `npm` bị chặn bởi `ExecutionPolicy` (`npm.ps1`).
- **Phát hiện bằng cách nào:**
  1. Phát hiện từ nhận xét chấm bài và kiểm tra trực tiếp `ex06/app/server/index.js` thấy vẫn còn câu lệnh `UPDATE bookings SET start_time = ?, end_time = ? WHERE id = ?`.
  2. Thấy trong báo cáo của phiên 2 ghi `npm.cmd run build` chưa chạy do thiếu `node_modules`.
- **Đã xử lý và kiểm lại ra sao:**
  1. Chạy phiên Hội thoại 2 độc lập đọc `ex06/app/docs/handoff.md` để thay `UPDATE` đè dòng cũ bằng transaction hủy mềm + tạo dòng mới trong `ex06/app/server/index.js`, sau đó tự chạy lại bộ kiểm chứng độc lập cho cả 3 kịch bản (đổi giờ hợp lệ `3 → 4` dòng, đổi giờ giao chính mình `200`, đổi giờ trùng lịch khác `409` giữ nguyên 7 dòng và `cancelled_at = null`).
  2. Cài `npm.cmd ci` và chạy `npm.cmd run build` (pass `1.41s`, 0 lỗi); bổ sung đầy đủ `ex06/ai-log.md` và `ex06/evidence/` (`verification-and-explanation.md`, `test-output.txt`).

