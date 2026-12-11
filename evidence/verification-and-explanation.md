# Bằng chứng kiểm chứng & Giải thích — Bài 06 (`ex06/app`)

## 1. Bảng đối chiếu Trước khi sửa vs Sau khi sửa

| STT | Điều cần kiểm | Trước khi sửa (đang thấy ở Hội thoại 1) | Phải là & Kết quả sau khi sửa (Hội thoại 2) | Bằng chứng |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Số dòng sau khi đổi giờ hợp lệ | Không tăng (vẫn 3 dòng vì `UPDATE` đè dòng cũ). | Tăng thêm 1 dòng (`3 → 4` dòng khi đổi `id=1` từ `10:30–11:30` sang `15:00–16:00`). | `npm.cmd run show:bookings` trong `evidence/test-output.txt` (Mục 0 & Mục 1c) |
| 2 | Dấu vết lịch cũ (`start_time`, `end_time`, `cancelled_at`) | Giờ cũ bị ghi đè mất dấu hoàn toàn (`09:00–10:00` biến thành `10:30–11:30`), `cancelled_at = null`. | Dòng cũ `id=1` giữ nguyên giờ cũ (`10:30–11:30`) và ghi thời điểm ISO 8601 vào `cancelled_at` (`2026-12-11T08:59:15.675Z`). | `evidence/test-output.txt` (Mục 1c) & `app/server/index.js` dòng 100–111 |
| 3 | Dòng mới, danh sách hiển thị & giải phóng giờ cũ | Không tạo dòng mới; trả về `booking.id = 1` (trùng `id` cũ). | Tạo dòng mới `id=4` (`15:00–16:00`, `cancelled_at = null`), `GET /api/bookings?owner=Nam` chỉ hiện `id=4` & `id=2` (ẩn `id=1`), đặt lại giờ cũ (`POST /api/bookings`) trả `HTTP 201`. | `evidence/test-output.txt` (Mục 1, 1b, 1d) |
| 4 | Đổi sang giờ giao một phần với chính mình | Không kiểm tra trong `handoff.md` cũ. | Đổi `id=5` (`10:30–11:30`) sang `11:00–12:00` trả `HTTP 200` (tạo `id=6`, hủy mềm `id=5`) nhờ điều kiện `id != ?`. | `evidence/test-output.txt` (Mục 2) |
| 5 | Đổi sang giờ bị trùng với lịch khác (bắt buộc) | Chưa có quy định bảo toàn lịch cũ khi chuyển sang mô hình hủy cũ + tạo mới. | Đổi `id=6` (`11:00–12:00`) sang `09:30–10:30` (trùng `id=7` `09:00–10:00`) trả `HTTP 409`; tổng số dòng giữ nguyên **7 dòng**; `id=6` vẫn giữ `11:00–12:00` và `cancelled_at = null`. | `evidence/test-output.txt` (Mục 3 & Mục 3b) |
| 6 | Biên dịch giao diện (`vite build`) | Chưa kiểm chứng build. | `npm.cmd run build` thành công (`31 modules transformed`, `1.41s`, 0 lỗi). | Kết quả `npm.cmd run build` |

---

## 2. Bằng chứng dữ liệu Trước – Sau (`npm.cmd run show:bookings`)

### A. Lỗi ban đầu trước khi sửa (Hội thoại 1 — `UPDATE` sửa đè dòng cũ)
Khi gọi `PATCH /api/bookings/1/reschedule` (`09:00–10:00` → `10:30–11:30`) trên code gốc:
- **Trước đổi giờ:** 3 dòng (`id=1` là `09:00–10:00`, `cancelled_at = null`).
- **Sau đổi giờ:** vẫn chỉ có **3 dòng**, dòng `id=1` bị ghi đè thành `10:30–11:30`, `cancelled_at = null` — lịch `09:00–10:00` biến mất không còn vết:

```text
┌─────────┬────┬─────────┬───────┬──────────────────┬──────────────┬────────────┬──────────┬──────────────┐
│ (index) │ id │ room_id │ owner │ title            │ date         │ start_time │ end_time │ cancelled_at │
├─────────┼────┼─────────┼───────┼──────────────────┼──────────────┼────────────┼──────────┼──────────────┤
│ 0       │ 1  │ 1       │ 'Nam' │ 'Họp nhóm tuần'  │ '2026-12-14' │ '10:30'    │ '11:30'  │ null         │
│ 1       │ 2  │ 3       │ 'Nam' │ 'Demo cho khách' │ '2026-12-15' │ '14:00'    │ '15:30'  │ null         │
│ 2       │ 3  │ 2       │ 'Hà'  │ 'Phỏng vấn'      │ '2026-12-14' │ '13:30'    │ '14:30'  │ null         │
└─────────┴────┴─────────┴───────┴──────────────────┴──────────────┴────────────┴──────────┴──────────────┘
```

### B. Sau khi sửa — Trường hợp 1: Đổi giờ hợp lệ (`id=1`: `10:30–11:30` → `15:00–16:00`)
- Gọi `PATCH /api/bookings/1/reschedule` với `{"startTime":"15:00","endTime":"16:00"}` → `HTTP 200`, trả `booking.id = 4`.
- `npm.cmd run show:bookings` tăng **3 → 4 dòng**: dòng `id=1` vẫn giữ `10:30–11:30` kèm `cancelled_at`, dòng `id=4` mang giờ mới `15:00–16:00` với `cancelled_at = null`:

```text
┌─────────┬────┬─────────┬───────┬──────────────────┬──────────────┬────────────┬──────────┬────────────────────────────┐
│ (index) │ id │ room_id │ owner │ title            │ date         │ start_time │ end_time │ cancelled_at               │
├─────────┼────┼─────────┼───────┼──────────────────┼──────────────┼────────────┼──────────┼────────────────────────────┤
│ 0       │ 1  │ 1       │ 'Nam' │ 'Họp nhóm tuần'  │ '2026-12-14' │ '10:30'    │ '11:30'  │ '2026-12-11T08:59:15.675Z' │
│ 1       │ 2  │ 3       │ 'Nam' │ 'Demo cho khách' │ '2026-12-15' │ '14:00'    │ '15:30'  │ null                       │
│ 2       │ 3  │ 2       │ 'Hà'  │ 'Phỏng vấn'      │ '2026-12-14' │ '13:30'    │ '14:30'  │ null                       │
│ 3       │ 4  │ 1       │ 'Nam' │ 'Họp nhóm tuần'  │ '2026-12-14' │ '15:00'    │ '16:00'  │ null                       │
└─────────┴────┴─────────┴───────┴──────────────────┴──────────────┴────────────┴──────────┴────────────────────────────┘
```

### C. Sau khi sửa — Trường hợp 2 & 3: Đổi giờ giao chính mình (`200`) và Đổi sang giờ bị trùng lịch khác (`409`)
- Tạo `id=5` (đặt lại khung `10:30–11:30` → `HTTP 201`), đổi `id=5` sang `11:00–12:00` (giao một phần với chính mình) → `HTTP 200`, hủy mềm `id=5` và tạo mới `id=6`.
- Tạo thêm `id=7` ở Phòng Sen `2026-12-14 09:00–10:00` (tổng **7 dòng** trước khi thử đổi trùng).
- Gọi `PATCH /api/bookings/6/reschedule` với `{"startTime":"09:30","endTime":"10:30"}` (trùng `id=7`) → trả `HTTP 409: {"error":"Phòng đã có người đặt trong giờ này"}`.
- `npm.cmd run show:bookings` sau khi gọi bị từ chối `409`: **vẫn đúng 7 dòng**, dòng `id=6` giữ nguyên `11:00–12:00` và `cancelled_at = null`:

```text
┌─────────┬────┬─────────┬────────┬──────────────────┬──────────────┬────────────┬──────────┬────────────────────────────┐
│ (index) │ id │ room_id │ owner  │ title            │ date         │ start_time │ end_time │ cancelled_at               │
├─────────┼────┼─────────┼────────┼──────────────────┼──────────────┼────────────┼──────────┼────────────────────────────┤
│ 0       │ 1  │ 1       │ 'Nam'  │ 'Họp nhóm tuần'  │ '2026-12-14' │ '10:30'    │ '11:30'  │ '2026-12-11T08:59:15.675Z' │
│ 1       │ 2  │ 3       │ 'Nam'  │ 'Demo cho khách' │ '2026-12-15' │ '14:00'    │ '15:30'  │ null                       │
│ 2       │ 3  │ 2       │ 'Hà'   │ 'Phỏng vấn'      │ '2026-12-14' │ '13:30'    │ '14:30'  │ null                       │
│ 3       │ 4  │ 1       │ 'Nam'  │ 'Họp nhóm tuần'  │ '2026-12-14' │ '15:00'    │ '16:00'  │ null                       │
│ 4       │ 5  │ 1       │ 'Lan'  │ 'H?p k? ho?ch'   │ '2026-12-14' │ '10:30'    │ '11:30'  │ '2026-12-11T08:59:16.893Z' │
│ 5       │ 6  │ 1       │ 'Lan'  │ 'H?p k? ho?ch'   │ '2026-12-14' │ '11:00'    │ '12:00'  │ null                       │
│ 6       │ 7  │ 1       │ 'Minh' │ 'Review sprint'  │ '2026-12-14' │ '09:00'    │ '10:00'  │ null                       │
└─────────┴────┴─────────┴────────┴──────────────────┴──────────────┴────────────┴──────────┴────────────────────────────┘
```

*(Chi tiết log chạy đầy đủ lưu tại `evidence/test-output.txt`.)*

---

## 3. Phần giải thích bằng lời

### Nguyên nhân gốc của sự cố "Lịch 09:00 hôm đó đâu rồi?"
Ở trạng thái ban đầu của `ex06/app`, tệp bàn giao `docs/handoff.md` chỉ có đúng một câu chung chung (*"Đang làm dở chức năng đổi giờ, giao diện ổn rồi. Làm tiếp nhé."*), không ghi lại quyết định nghiệp vụ chị Linh đã chốt. Vì vậy hội thoại sau đã làm theo cách đơn giản nhất là chạy `UPDATE bookings SET start_time = ?, end_time = ? WHERE id = ?`. Nhìn trên màn hình giao diện thì thấy giờ đã đổi bình thường, nhưng dưới cơ sở dữ liệu thì khung giờ `09:00` cũ bị ghi đè mất hẳn — đến khi lễ tân cần tra lại lịch sử thì không còn bất kỳ dấu vết nào.

### Vai trò của bản bàn giao `docs/handoff.md` mới
Khi viết lại `ex06/app/docs/handoff.md` đủ 6 phần (**Mục tiêu, Đã xong, Còn lại, Quyết định đã chốt, Bước tiếp, Cách kiểm**), mọi quy ước quan trọng đều trở thành tiêu chí đo kiểm được:
- Ghi rõ yêu cầu không sửa đè dòng cũ mà phải đánh dấu `cancelled_at` và chèn dòng mới.
- Ghi rõ yêu cầu kiểm tra trùng giờ **trước** khi ghi DB (giữ điều kiện `id != ?` để cho phép đổi sang khung giờ giao với chính mình) và bọc cặp thao tác `UPDATE` + `INSERT` trong transaction SQLite (`BEGIN` / `COMMIT` / `ROLLBACK`) để không bao giờ hủy oan lịch cũ khi có lỗi hoặc trùng giờ.
- Ghi rõ hợp đồng trả về `booking` là **dòng mới vừa tạo** (`newId`) để `src/MyBookings.jsx` tự đồng bộ `id` mới trong state ngay trên giao diện.

Nhờ bản bàn giao đầy đủ này, khi mở phiên Hội thoại 2 độc lập và chỉ giao đọc `docs/handoff.md` mà không nhắc lại quy tắc, agent đã sửa đúng ngay handler trong `server/index.js` và vượt qua toàn bộ các trường hợp kiểm chứng (đổi giờ hợp lệ tăng dòng + giữ `cancelled_at`, đổi giờ giao với chính mình thành công, và đổi sang giờ bị trùng trả `409` mà lịch cũ vẫn nguyên vẹn).

