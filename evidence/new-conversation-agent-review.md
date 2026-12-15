# Bằng chứng: Nhờ agent duyệt spec ở hội thoại mới

- **Mã hội thoại con (subagent độc lập):** `1b8285a8-1cd8-49b6-bcdc-f8dba3733d05`
- **Chế độ:** Chỉ đọc (`research`), không biết trước bảng chỗ hở do sinh viên tự lập.

## Lời giao nguyên văn

> Hãy đọc `c:\Users\ADMIN\Downloads\homework-session-07-bank\ex04\docs\team-answers.md` và `c:\Users\ADMIN\Downloads\homework-session-07-bank\ex04\docs\specs\booking-window.md`.
> Duyệt bản spec `booking-window.md` đối chiếu với các điều đã chốt trong `team-answers.md`. Liệt kê tất cả những chỗ nói hai đường / bỏ ngỏ, chỗ tự thêm, chỗ đổi điều đã chốt, hoặc chỗ còn thiếu so với `team-answers.md`. Chỉ đọc và nhận xét, không sửa file.

## Nguyên văn phản hồi của agent

Đã đối chiếu `booking-window.md` (c:\Users\ADMIN\Downloads\homework-session-07-bank\ex04\docs\specs\booking-window.md) với `team-answers.md` (c:\Users\ADMIN\Downloads\homework-session-07-bank\ex04\docs\team-answers.md). Dưới đây là các vấn đề phát hiện theo từng nhóm:

### 1. Chỗ đổi điều đã chốt
- **Giới hạn số ngày đặt trước** (`booking-window.md` dòng 7 vs `team-answers.md` dòng 3):
  - `team-answers.md` chốt: **"14 ngày kể từ hôm nay"**.
  - Spec đổi thành: **"trong khoảng một tháng tới"** (vừa sai con số, vừa mơ hồ vì một tháng có thể là 28/29/30/31 ngày).
- **Màn quản trị** (`booking-window.md` dòng 9 vs `team-answers.md` dòng 8):
  - `team-answers.md` chốt dứt khoát: **"Không làm màn quản trị."**
  - Spec đổi thành: **"Nếu muốn, thêm màn quản trị để đổi số ngày."** (vừa trái quyết định đã chốt, vừa để mở tùy chọn).
- **Nơi kiểm tra / từ chối** (`booking-window.md` dòng 12, 18 vs `team-answers.md` dòng 6):
  - `team-answers.md` chốt: **"Máy chủ phải từ chối, không chỉ chặn trên màn hình."**
  - Spec chỉ ghi **"web từ chối"** (dòng 12) và **"Giới hạn được kiểm ở màn Đặt phòng"** (dòng 18), thu hẹp/chuyển sang kiểm tra ở giao diện màn hình thay vì khẳng định máy chủ phải từ chối.

### 2. Chỗ nói hai đường / bỏ ngỏ
- **Xử lý lịch đã đặt từ trước vượt giới hạn** (`booking-window.md` dòng 13 vs `team-answers.md` dòng 5):
  - Spec viết: **"sẽ bị hủy hoặc giữ nguyên"** — nói hai đường/bỏ ngỏ hoàn toàn, trong khi `team-answers.md` đã chốt rõ **"giữ nguyên, kể cả khi xa hơn 14 ngày"**.
- **Tính ngày biên cuối cùng** (`booking-window.md` dòng 16 vs `team-answers.md` dòng 3):
  - Spec viết: **"Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không."** — bỏ ngỏ, trong khi `team-answers.md` đã chốt rõ **tính cả ngày thứ 14**.
- **Tùy chọn màn quản trị** (`booking-window.md` dòng 9):
  - Cụm **"Nếu muốn, thêm màn quản trị..."** để ngỏ quyết định phạm vi.
- **Thông báo lỗi và tiêu chí xử lý quá xa** (`booking-window.md` dòng 12, 22):
  - Dòng 12 viết **"báo lỗi phù hợp"** và dòng 22 viết **"hệ thống xử lý hợp lý"** — đều chung chung, bỏ ngỏ hành vi cụ thể thay vì nêu rõ từ chối và hiển thị ngày xa nhất còn đặt được.

### 3. Chỗ tự thêm (không có trong `team-answers.md`)
- **Mục Vấn đề** (`booking-window.md` dòng 4): Thêm bối cảnh *"Có người giữ chỗ trước cả quý rồi không dùng."* (không xuất hiện trong `team-answers.md`).
- **Mục Phạm vi - Không làm** (`booking-window.md` dòng 8): Tự thêm hai hạng mục *"hạn mức theo người; duyệt ngoại lệ."* dù `team-answers.md` không đề cập.
- **Trường hợp biên về đổi giờ** (`booking-window.md` dòng 17): Tự thêm quy tắc *"Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi."* — `team-answers.md` chưa từng chốt quy tắc xử lý khi sửa/đổi giờ lịch đặt.

### 4. Chỗ còn thiếu so với `team-answers.md`
- **Thiếu quy định rõ cho "hôm nay"**: `team-answers.md` dòng 4 chốt **"Hôm nay đặt được."**; spec không nêu rõ hôm nay có đặt được hay không (chỉ nói chung "trong khoảng một tháng tới" / "trong khoảng cho phép").
- **Thiếu yêu cầu máy chủ phải từ chối** (`team-answers.md` dòng 6): Spec không có bất kỳ ràng buộc nào yêu cầu kiểm tra và từ chối ở phía máy chủ (server/API), chỉ nói đến web và màn Đặt phòng.
- **Thiếu nội dung bắt buộc của lời báo lỗi** (`team-answers.md` dòng 7): `team-answers.md` chốt **"Lời báo ghi rõ ngày xa nhất còn đặt được."**; spec chỉ nói "hiện lời báo khi vượt" (dòng 7) và "báo lỗi phù hợp" (dòng 12).
- **Thiếu tiêu chí nghiệm thu cụ thể cho các điều đã chốt** (`booking-window.md` dòng 20–22): Tiêu chí nghiệm thu chỉ có 2 ý chung chung, thiếu hẳn các case kiểm thử cho:
  - Đặt cho hôm nay (thành công) và ngày đã qua (bị từ chối).
  - Đặt đúng ngày thứ 14 (thành công) và từ ngày thứ 15 trở đi (bị từ chối).
  - Lịch đã đặt từ trước xa hơn 14 ngày được giữ nguyên.
  - Máy chủ từ chối yêu cầu đặt quá hạn/ngày đã qua (không chỉ chặn ở UI).
  - Lời báo lỗi hiển thị rõ ngày xa nhất còn đặt được.
