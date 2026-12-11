# Bàn giao — Chức năng đổi giờ đặt phòng (`ex06/app`)

## 1. Mục tiêu
Sửa chức năng đổi giờ lịch đặt phòng để **bảo toàn toàn bộ lịch sử đặt phòng** phục vụ lễ tân/kế toán tra cứu: khi người dùng đổi giờ, hệ thống không sửa đè dòng cũ mà đánh dấu hủy mềm dòng cũ (`cancelled_at`) và tạo một dòng lịch mới, đồng thời đảm bảo an toàn khi khung giờ mới bị trùng.

## 2. Đã xong
- **Cơ sở dữ liệu (`server/db.js`):** Bảng `bookings` đã có cột `cancelled_at TEXT` (kèm migration `ALTER TABLE` tự động cho `data.db` cũ).
- **Chức năng nền (`server/index.js`):**
  - `GET /api/bookings` đã lọc `WHERE b.cancelled_at IS NULL`.
  - `POST /api/bookings` đã kiểm tra trùng giờ chỉ trên lịch chưa hủy (`cancelled_at IS NULL`).
  - `PATCH /api/bookings/:id/cancel` đã hủy mềm bằng cách ghi `cancelled_at`.
- **Giao diện (`src/MyBookings.jsx`):**
  - Đã có nút **Đổi giờ**, form chọn `Từ`/`Đến`, validate phía client, hiển thị lỗi trả về từ API (`editError`), gọi `PATCH /api/bookings/:id/reschedule`.
  - Khi nhận `{ ok: true, booking }`, UI thay thế item có `item.id === id` bằng `result.booking` và sắp xếp lại danh sách.

## 3. Còn lại
- **Sửa logic `PATCH /api/bookings/:id/reschedule` trong `server/index.js`:**
  - Hiện đang chạy `UPDATE bookings SET start_time = ?, end_time = ? WHERE id = ?` (sai quy tắc nghiệp vụ, làm mất dấu lịch cũ).
  - Cần đổi sang: đánh dấu hủy mềm dòng cũ (`cancelled_at = new Date().toISOString()`) và `INSERT` một dòng lịch mới giữ nguyên `room_id`, `owner`, `title`, `date` cùng `start_time`, `end_time` mới (`cancelled_at = NULL`).
  - Trả về HTTP `200` với `{ ok: true, booking }` là **dòng lịch mới vừa tạo** (có `id` mới theo `BOOKING_SELECT`).
- Kiểm tra lại `src/MyBookings.jsx` đảm bảo sau khi đổi giờ xong có thể tiếp tục đổi giờ hoặc hủy ngay lịch mới mà không cần tải lại trang (dùng `id` mới từ `result.booking`).

## 4. Quyết định đã chốt (Chị Linh)
1. **Không sửa đè dòng cũ:** Đổi giờ bắt buộc giữ nguyên thông tin (`start_time`, `end_time`, ...) của dòng cũ và chỉ ghi thời điểm hủy chuẩn ISO 8601 vào `cancelled_at`.
2. **Tạo dòng mới cho giờ mới:** Dòng mới sao chép `room_id`, `owner`, `title`, `date` từ dòng cũ, lưu `start_time`/`end_time` mới với `cancelled_at = NULL`.
3. **An toàn khi trùng giờ (atomic):**
   - Kiểm tra trùng khung giờ (`room_id = existing.room_id AND date = existing.date AND cancelled_at IS NULL AND id != ? AND start_time < ? AND end_time > ?`) **trước khi thay đổi dữ liệu**.
   - Điều kiện `id != ?` giữ nguyên để cho phép đổi sang khung giờ giao một phần với chính lịch cũ của mình (ví dụ `09:00–10:00` → `09:30–10:30`).
   - Bọc thao tác `UPDATE cancelled_at` (dòng cũ) và `INSERT` (dòng mới) trong **SQLite transaction (`BEGIN` / `COMMIT` / `ROLLBACK`)** để nếu bước nào lỗi thì lịch cũ không bị hủy oan.
   - Nếu trùng với lịch khác đang hiệu lực: trả HTTP `409` `{ error: 'Phòng đã có người đặt trong giờ này' }`, **lịch cũ vẫn nguyên vẹn (`cancelled_at` vẫn `NULL`)** và **không tạo dòng mới**.
4. **Giữ nguyên hợp đồng API:** `PATCH /api/bookings/:id/reschedule`, body `{ startTime, endTime }`, các mã lỗi `400` (giờ không hợp lệ / `endTime <= startTime`), `404` (không tìm thấy hoặc đã hủy), `409` (trùng giờ).

## 5. Bước tiếp
1. Sửa handler `PATCH /api/bookings/:id/reschedule` trong `server/index.js` theo đúng mục 3 và mục 4 (dùng `BEGIN` / `COMMIT` / `ROLLBACK` trên `db`, lấy `lastInsertRowid` để truy vấn lại `booking` mới trả cho client).
2. Xác minh lại `src/MyBookings.jsx` không bị lỗi khi `booking.id` thay đổi sau khi lưu giờ.
3. Chạy đầy đủ các bước kiểm chứng ở mục 6 (bao gồm cả trường hợp đổi sang giờ bị trùng).

## 6. Cách kiểm
*(Trên Windows PowerShell dùng `npm.cmd run show:bookings` nếu `npm` bị chặn `ExecutionPolicy`.)*

1. **Kiểm đổi giờ hợp lệ (không trùng):**
   - Xem bảng trước khi đổi: `npm run show:bookings` (ghi nhận tổng số dòng N).
   - Gọi `PATCH /api/bookings/<id>/reschedule` sang giờ mới hợp lệ không trùng → nhận HTTP `200`, `booking.id` là `id` mới (khác `<id>` cũ).
   - Chạy `npm run show:bookings`:
     - Tổng số dòng tăng thành N + 1.
     - Dòng cũ vẫn giữ `start_time`/`end_time` ban đầu và có giá trị thời gian ISO 8601 trong `cancelled_at`.
     - Có dòng mới với giờ mới và `cancelled_at = null`.
   - Gọi `GET /api/bookings`: chỉ hiện dòng mới, không hiện dòng cũ đã hủy.
   - Kiểm đặt lại khung giờ cũ: gọi `POST /api/bookings` vào đúng phòng/ngày/giờ cũ → trả HTTP `201`.
2. **Kiểm đổi sang giờ giao một phần với chính mình:**
   - Đổi một lịch `10:30–11:30` sang `11:00–12:00` (không trùng lịch khác) → thành công `200`, dòng cũ có `cancelled_at`, thêm dòng mới `11:00–12:00`.
3. **Kiểm đổi sang giờ bị trùng với lịch khác (bắt buộc):**
   - Chuẩn bị 2 lịch đang hiệu lực cùng phòng, cùng ngày (ví dụ Phòng Sen, `2026-12-14`: lịch A `09:00–10:00`, lịch B `11:00–12:00`).
   - Gọi `PATCH /api/bookings/<id_B>/reschedule` với `{ "startTime": "09:30", "endTime": "10:30" }` (trùng lịch A) → phải trả HTTP `409` `{ error: 'Phòng đã có người đặt trong giờ này' }`.
   - Chạy `npm run show:bookings`:
     - **Số dòng không tăng**.
     - **Lịch B vẫn giữ nguyên giờ `11:00–12:00` và `cancelled_at` vẫn là `null`** (không bị hủy oan).
4. **Kiểm build (nếu đã cài `node_modules`):** Chạy `npm run build` thành công không lỗi.
