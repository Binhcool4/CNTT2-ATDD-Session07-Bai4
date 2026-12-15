# Bài làm Bài 04: Duyệt và sửa spec `booking-window.md`

## 1. Nhận xét sau khi tự đọc spec (trước khi hỏi agent)

Khi đọc lướt, [booking-window.md](evidence/booking-window-before.md) nhìn rất trôi chảy vì có đủ 5 đề mục (`Vấn đề`, `Phạm vi`, `Hành vi`, `Trường hợp biên`, `Tiêu chí nghiệm thu`). Tuy nhiên, khi đối chiếu từng câu với [team-answers.md](team-answers.md), bản spec này có rất nhiều lỗ hổng nghiêm trọng nếu giao thẳng cho lập trình viên hay agent code:

- **Đổi điều đã chốt:** tự đổi giới hạn từ `14 ngày` thành `một tháng tới`; biến quyết định dứt khoát `"Không làm màn quản trị"` thành `"Nếu muốn, thêm màn quản trị..."`; chỉ nhắc kiểm tra ở màn Đặt phòng thay vì bắt buộc máy chủ phải từ chối.
- **Nói hai đường (bỏ ngỏ):** để ngỏ việc ngày cuối cùng *"có thể được tính hoặc không"* và lịch cũ vượt giới hạn *"sẽ bị hủy hoặc giữ nguyên"*, trong khi cả hai ý này đội đã chốt rõ rồi.
- **Tự thêm ngoài buổi hỏi đáp:** tự thêm *"hạn mức theo người; duyệt ngoại lệ"* vào mục `Không làm` và tự thêm quy tắc *"Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi"* dù chưa từng hỏi ý kiến đội.
- **Thiếu & chung chung:** không khẳng định *"Hôm nay đặt được"*; thông báo lỗi chỉ ghi *"phù hợp"* thay vì ghi rõ ngày xa nhất còn đặt được; tiêu chí nghiệm thu chỉ nói *"hợp lý"* nên không kiểm thử được.

---

## 2. Bảng chỗ hở tự lập trước khi hỏi agent

| STT | Câu trong spec (bản gốc) | Loại (`bỏ ngỏ` / `tự thêm` / `đổi điều đã chốt` / `thiếu`) | Chốt lại thế nào |
|---|---|---|---|
| 1 | `Làm: chỉ cho đặt trong khoảng một tháng tới` (dòng 7) | Đổi điều đã chốt & Thiếu | Sửa thành **14 ngày kể từ hôm nay**, tính cả ngày thứ 14; bổ sung luôn trong phạm vi là **không cho đặt ngày đã qua**. |
| 2 | `hiện lời báo khi vượt` (dòng 7) | Thiếu | Chốt rõ lời báo khi vượt quá 14 ngày phải **ghi rõ ngày xa nhất còn đặt được** (định dạng `dd/mm/yyyy`). |
| 3 | `Không làm: hạn mức theo người; duyệt ngoại lệ.` (dòng 8) | Tự thêm | Xóa hai mục tự thêm không có trong `team-answers.md` để spec bám sát đúng điều đã chốt. |
| 4 | `Nếu muốn, thêm màn quản trị để đổi số ngày.` (dòng 9) | Tự thêm & Đổi điều đã chốt | Bỏ tùy chọn mở; ghi dứt khoát **Không làm màn quản trị** cấu hình hay đổi số ngày giới hạn. |
| 5 | `Khi đặt phòng với ngày quá xa hoặc ngày đã qua, web từ chối và báo lỗi phù hợp.` (dòng 12) | Thiếu & Bỏ ngỏ | Làm rõ **máy chủ bắt buộc từ chối** (HTTP `400`, không lưu lịch), màn hình hiển thị lỗi. Tách 2 thông báo: quá 14 ngày ghi rõ ngày xa nhất còn đặt được; ngày đã qua báo `"Không thể đặt phòng cho ngày đã qua"`. |
| 6 | `Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên.` (dòng 13) | Bỏ ngỏ (nói hai đường) | Chốt **giữ nguyên lịch đã đặt từ trước**, kể cả khi xa hơn 14 ngày. |
| 7 | `Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không.` (dòng 16) | Bỏ ngỏ (nói hai đường) | Chốt **tính cả ngày thứ 14** (`hôm nay + 14 ngày` đặt được; từ ngày thứ 15 trở đi mới từ chối). |
| 8 | `Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.` (dòng 17) | Tự thêm | `team-answers.md` chưa chốt ý này. Tự chốt: lịch từ hôm nay trở đi (gồm cả lịch cũ > 14 ngày) được đổi giờ; lịch thuộc ngày đã qua thì máy chủ từ chối đổi giờ. |
| 9 | `Giới hạn được kiểm ở màn Đặt phòng.` (dòng 18) | Đổi điều đã chốt & Thiếu | Sửa thành kiểm tra ở **cả máy chủ (API)** và giao diện màn Đặt phòng; gọi API trực tiếp vi phạm cũng bị từ chối. |
| 10 | *(Không có câu khẳng định mốc hôm nay)* | Thiếu | Bổ sung rõ quy tắc: **hôm nay đặt được**, ngày đã qua bị từ chối. |
| 11 | `1. Đặt một ngày trong khoảng cho phép thì thành công.` / `2. Đặt một ngày quá xa thì hệ thống xử lý hợp lý.` (dòng 21–22) | Bỏ ngỏ & Thiếu | Thay bằng 7 tiêu chí nghiệm thu cụ thể cho từng mốc biên (hôm nay, ngày thứ 14, ngày thứ 15+, ngày đã qua, gọi API trực tiếp, giữ nguyên/đổi giờ lịch cũ, không có màn quản trị). |

---

## 3. Đối chiếu với agent duyệt ở hội thoại mới

Tôi đã mở một hội thoại mới (xem nguyên văn lời giao và phản hồi tại [evidence/new-conversation-agent-review.md](evidence/new-conversation-agent-review.md)) để agent đọc độc lập `team-answers.md` và `specs/booking-window.md` rồi liệt kê chỗ hở. Kết quả đối chiếu như sau:

- **Chỗ agent tìm thêm được / làm rõ hơn:**
  - Chỉ ra được cụm `"một tháng tới"` không những sai con số 14 ngày mà còn mơ hồ về độ dài tháng (28, 29, 30 hay 31 ngày).
  - Phân rã mục `Tiêu chí nghiệm thu` bị thiếu thành từng ca kiểm thử cụ thể (hôm nay, ngày đã qua, ngày thứ 14, ngày thứ 15+, giữ lịch cũ > 14 ngày, máy chủ từ chối, lời báo có ngày xa nhất).
- **Chỗ agent báo nhầm:**
  - Agent xếp câu `Có người giữ chỗ trước cả quý rồi không dùng.` ở mục `## Vấn đề` (dòng 4) vào nhóm **"tự thêm"**. Theo tôi đây là **báo nhầm**, vì `## Vấn đề` chỉ là câu nêu bối cảnh/lý do cần tính năng (giống cấu trúc các spec mẫu khác), không làm thay đổi hay thêm bất kỳ yêu cầu hành vi nào cho phần mềm.
- **Chỗ agent bỏ sót:**
  - Ở dòng 7 (`Làm: chỉ cho đặt trong khoảng một tháng tới...`), agent chỉ bắt lỗi `"một tháng tới"` và thiếu nội dung lời báo, nhưng bỏ sót việc mục `Phạm vi - Làm` không nhắc tới quy tắc **chặn ngày đã qua**.
  - Agent chỉ đối chiếu theo `team-answers.md` chứ không chỉ ra các điểm **chưa có câu trả lời** cần tự chốt trước khi code (cách tính 14 ngày theo ngày dương lịch hay 24 giờ, nội dung thông báo khi đặt ngày đã qua, và cách xử lý nếu người dùng đổi giờ cho một lịch thuộc ngày đã qua).

---

## 4. Các chỗ chưa có câu trả lời và quyết định tự chốt

1. **Cách tính `"14 ngày kể từ hôm nay"`:**
   - **Chốt:** Tính theo **ngày dương lịch** tại múi giờ của máy chủ (từ `hôm nay` đến hết `hôm nay + 14 ngày`), không đếm theo block `14 × 24 giờ`.
   - **Lý do:** Người dùng chọn ngày bằng ô `<input type="date">` không gắn giờ với mốc 14 ngày. Tính theo ngày dương lịch khớp tự nhiên với câu `"tính cả ngày thứ 14"` và tránh trường hợp cùng một ngày nhưng buổi sáng đặt được, buổi chiều lại bị chặn.
2. **Đổi giờ một lịch đã có (`reschedule`, ngày không đổi):**
   - **Chốt:** Nếu lịch thuộc ngày từ `hôm nay` trở đi (kể cả lịch đã đặt từ trước xa hơn 14 ngày) thì cho đổi giờ mà không áp dụng chặn 14 ngày; nếu lịch thuộc **ngày đã qua** thì máy chủ từ chối đổi giờ.
   - **Lý do:** Đáp ứng đúng quyết định *"Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày"* (người dùng vẫn chỉnh được giờ họp trên lịch hợp lệ đó), đồng thời giữ nguyên tắc *"Ngày đã qua thì không"* để không sửa dữ liệu quá khứ.
3. **Lời báo lỗi cho ngày đã qua:**
   - **Chốt:** Máy chủ trả về HTTP `400` kèm câu báo `"Không thể đặt phòng cho ngày đã qua"`.
   - **Lý do:** `team-answers.md` chỉ mới chốt nội dung lời báo cho trường hợp quá xa (phải ghi rõ ngày xa nhất còn đặt được). Tách riêng thông báo cho ngày đã qua giúp người dùng hiểu đúng lý do bị từ chối, tránh hiểu nhầm là vượt mốc 14 ngày.
4. **Phối hợp kiểm tra giữa màn hình và máy chủ:**
   - **Chốt:** Máy chủ (`POST` đặt phòng và `PATCH` đổi giờ) **bắt buộc** kiểm tra và trả HTTP `400` khi vi phạm, không lưu vào cơ sở dữ liệu; màn Đặt phòng hiển thị đúng thông báo lỗi từ máy chủ (có thể kết hợp chặn/gợi ý trên giao diện).
   - **Lý do:** Bảo đảm quy tắc *"Máy chủ phải từ chối, không chỉ chặn trên màn hình"* hoạt động ngay cả khi có người gọi thẳng API.

---

## 5. Kết quả sửa spec và kiểm tra lại

- Đã cập nhật [specs/booking-window.md](specs/booking-window.md) theo đúng 6 điều đã chốt trong [team-answers.md](team-answers.md) và 4 quyết định tự chốt ở trên.
- Đã đọc lại toàn bộ 33 dòng của [specs/booking-window.md](specs/booking-window.md) và đối chiếu từng điều trong bảng kiểm [evidence/spec-verification.md](evidence/spec-verification.md): không còn chỗ nói hai đường, không còn tùy chọn màn quản trị, không còn mục tự thêm ngoài phạm vi, và không viết bất kỳ dòng code nào.
