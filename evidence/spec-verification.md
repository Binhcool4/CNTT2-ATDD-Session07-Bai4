# Bằng chứng: Kiểm tra lại spec sau sửa và xác nhận không viết code

## 1. Bảng kiểm đối chiếu `team-answers.md` với `specs/booking-window.md` sau sửa

| Điều đã chốt trong `team-answers.md` | Vị trí trong `specs/booking-window.md` sau sửa | Trạng thái |
|---|---|---|
| Được đặt xa nhất 14 ngày kể từ hôm nay, **tính cả** ngày thứ 14 | Mục `Phạm vi` (dòng 7), `Hành vi` (mục 1–3, dòng 11–13), `Trường hợp biên` (dòng 19–20), `Tiêu chí nghiệm thu` (mục 2–3, dòng 28–29) | Đạt, không còn nói `"một tháng"` hay `"có thể tính hoặc không"` |
| Hôm nay đặt được. Ngày đã qua thì không. | Mục `Phạm vi` (dòng 7), `Hành vi` (mục 1, 2, 4, dòng 11–14), `Trường hợp biên` (dòng 18), `Tiêu chí nghiệm thu` (mục 1, 4, dòng 27, 30) | Đạt |
| Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày. | Mục `Hành vi` (mục 5, dòng 15), `Trường hợp biên` (dòng 23), `Tiêu chí nghiệm thu` (mục 6, dòng 32) | Đạt, bỏ hẳn câu `"bị hủy hoặc giữ nguyên"` |
| Máy chủ phải từ chối, không chỉ chặn trên màn hình. | Mục `Phạm vi` (dòng 7), `Hành vi` (mục 3–4, dòng 13–14), `Trường hợp biên` (dòng 21, 24), `Tiêu chí nghiệm thu` (mục 5–6, dòng 31–32) | Đạt, quy định rõ HTTP `400` khi gọi API trực tiếp |
| Lời báo ghi rõ ngày xa nhất còn đặt được. | Mục `Phạm vi` (dòng 7), `Hành vi` (mục 3, dòng 13), `Trường hợp biên` (dòng 20), `Tiêu chí nghiệm thu` (mục 3, 5, dòng 29, 31) | Đạt |
| Không làm màn quản trị. | Mục `Phạm vi - Không làm` (dòng 8), `Tiêu chí nghiệm thu` (mục 7, dòng 33) | Đạt, bỏ hẳn câu `"Nếu muốn, thêm màn quản trị..."` |

## 2. Xác nhận phạm vi sửa đổi (không viết code)

- Toàn bộ thay đổi chỉ nằm trong thư mục tài liệu `ex04/docs/`:
  - `ex04/docs/specs/booking-window.md` (spec sau sửa)
  - `ex04/docs/bang-cho-ho.md` (bảng 11 chỗ hở, đối chiếu agent mới và phần tự chốt)
  - `ex04/docs/ai-log.md` (nhật ký giao việc theo mẫu `templates/ai-log.md`)
  - `ex04/docs/evidence/` (bản gốc trước sửa, phản hồi agent ở hội thoại mới, bảng kiểm xác nhận)
- Không có file mã nguồn (`.js`, `.jsx`, `.html`, `.css`, v.v.) nào được tạo mới hoặc chỉnh sửa.
