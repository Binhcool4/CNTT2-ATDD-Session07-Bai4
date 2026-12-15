# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Hãy đọc c:\Users\ADMIN\Downloads\homework-session-07-bank\ex04\docs\team-answers.md và c:\Users\ADMIN\Downloads\homework-session-07-bank\ex04\docs\specs\booking-window.md. Duyệt bản spec booking-window.md đối chiếu với các điều đã chốt trong team-answers.md. Liệt kê tất cả những chỗ nói hai đường / bỏ ngỏ, chỗ tự thêm, chỗ đổi điều đã chốt, hoặc chỗ còn thiếu so với team-answers.md. Chỉ đọc và nhận xét, không sửa file.` | Agent ở hội thoại mới trả về danh sách 4 nhóm vấn đề (đổi điều đã chốt, bỏ ngỏ/hai đường, tự thêm, còn thiếu), liệt kê đúng các lỗi lớn như `"một tháng tới"`, `"Nếu muốn, thêm màn quản trị"`, `"bị hủy hoặc giữ nguyên"`, `"có thể được tính hoặc không"`, thiếu kiểm ở máy chủ, thiếu mốc `"hôm nay"` và thiếu nội dung ngày xa nhất trong lời báo. Chi tiết lưu tại [evidence/new-conversation-agent-review.md](evidence/new-conversation-agent-review.md). | Tự lập bảng 11 chỗ hở trước tại [bang-cho-ho.md](bang-cho-ho.md), sau đó đối chiếu từng dòng với kết quả của agent: ghi nhận chỗ agent phân tích sâu thêm (tháng có 28–31 ngày, tách chi tiết test case), chỗ agent báo nhầm (gắn nhãn mục `## Vấn đề` là tự thêm) và chỗ agent bỏ sót (mục `Phạm vi - Làm` thiếu chặn ngày đã qua; chưa chỉ ra các điểm chưa có câu trả lời cần tự chốt). |
| 2 | `Cập nhật ex04/docs/specs/booking-window.md dựa trên toàn bộ các điều đã chốt trong team-answers.md, bảng chỗ hở và các quyết định đã chốt cho phần chưa có câu trả lời. Không tự thêm tính năng, không bỏ ngỏ câu nào, giữ cấu trúc 5 mục, chỉ sửa file spec và không viết code.` | Agent viết lại hoàn chỉnh [specs/booking-window.md](specs/booking-window.md) (33 dòng) với 5 mục rõ ràng, 5 quy tắc hành vi, 5 trường hợp biên và 7 tiêu chí nghiệm thu cụ thể; không tạo hay sửa file code nào. | Đọc lại toàn bộ 33 dòng của [specs/booking-window.md](specs/booking-window.md), kiểm chéo từng điều với 6 gạch đầu dòng trong [team-answers.md](team-answers.md), đối chiếu bản gốc trong [evidence/booking-window-before.md](evidence/booking-window-before.md) và chạy kiểm tra thư mục làm việc để chắc chắn không có code nào được viết (lưu tại [evidence/spec-verification.md](evidence/spec-verification.md)). |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Cách tính `"14 ngày kể từ hôm nay"` | Tính theo ngày dương lịch tại múi giờ của máy chủ (`hôm nay` đến hết `hôm nay + 14 ngày`), không tính theo `14 × 24 giờ`. | Form đặt phòng nhập theo ngày (`date`), không gắn giờ đặt với mốc 14 ngày; tính theo ngày lịch khớp đúng câu `"tính cả ngày thứ 14"` và tránh lỗi lệch biên theo thời điểm trong ngày. |
| Đổi giờ một lịch đã có (ngày không đổi) | Lịch từ `hôm nay` trở đi (kể cả lịch đã đặt trước xa hơn 14 ngày) được đổi giờ; lịch thuộc ngày đã qua bị máy chủ từ chối đổi giờ. | Vừa giữ đúng cam kết giữ nguyên lịch cũ > 14 ngày, vừa bảo đảm nguyên tắc không cho thao tác với ngày đã qua. |
| Lời báo lỗi khi đặt ngày đã qua | Máy chủ trả HTTP `400` với thông báo `"Không thể đặt phòng cho ngày đã qua"`. | `team-answers.md` mới quy định lời báo cho trường hợp vượt 14 ngày (ghi rõ ngày xa nhất còn đặt được); cần thông báo riêng để người dùng biết đúng lỗi thay vì nhầm sang lỗi vượt hạn 14 ngày. |
| Nơi kiểm tra và từ chối yêu cầu sai | Máy chủ (`POST` tạo lịch và `PATCH` đổi giờ) bắt buộc kiểm tra và trả HTTP `400`; màn Đặt phòng hiển thị thông báo lỗi từ máy chủ. | Tuân thủ đúng điều đã chốt *"Máy chủ phải từ chối, không chỉ chặn trên màn hình"*, tránh bị lách khi gọi trực tiếp API. |
| Hai mục `Không làm` tự thêm (`hạn mức theo người; duyệt ngoại lệ`) | Xóa khỏi bản spec. | Quy tắc bài toán yêu cầu spec không được thêm điều chưa chốt trong `team-answers.md`; chỉ giữ đúng hạng mục *"Không làm: màn quản trị để cấu hình hay đổi số ngày giới hạn"*. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- **Lệch gì:**
  1. **Agent viết spec ban đầu** tự đoán và viết trái điều đã chốt ở nhiều chỗ: đổi `14 ngày` thành `"một tháng tới"`, mở đường làm màn quản trị (`"Nếu muốn, thêm màn quản trị..."`), bỏ ngỏ ngày thứ 14 và việc giữ/hủy lịch cũ, tự thêm `"hạn mức theo người; duyệt ngoại lệ"` cùng quy tắc đổi giờ, và bỏ sót kiểm tra ở máy chủ.
  2. **Agent duyệt ở hội thoại mới** báo nhầm câu mô tả bối cảnh ở `## Vấn đề` (*"Có người giữ chỗ trước cả quý rồi không dùng."*) là `"tự thêm"`, đồng thời bỏ sót việc mục `Phạm vi - Làm` thiếu chặn ngày đã qua và chưa nêu các điểm chưa có câu trả lời cần chốt.
- **Phát hiện bằng cách nào:**
  - Tự đọc từng dòng của bản spec gốc ([evidence/booking-window-before.md](evidence/booking-window-before.md)) đối chiếu 1-1 với 6 gạch đầu dòng trong [team-answers.md](team-answers.md) để lập bảng 11 chỗ hở trước khi hỏi agent; sau đó so sánh phản hồi của agent hội thoại mới với bảng tự lập và đối chiếu cấu trúc spec mẫu của môn học (`ex06/docs/specs/room-search.md`).
- **Đã xử lý và kiểm lại ra sao:**
  - Giữ lại câu nêu vấn đề ở mục `## Vấn đề` vì đây là bối cảnh chuẩn của spec, loại bỏ toàn bộ các mục tự thêm/đổi điều đã chốt/nói hai đường, tự chốt các tình huống biên chưa có câu trả lời, rồi sửa lại [specs/booking-window.md](specs/booking-window.md).
  - Sau khi sửa, đọc lại toàn bộ 33 dòng của [specs/booking-window.md](specs/booking-window.md), xác nhận khớp 6/6 điều trong [team-answers.md](team-answers.md) và kiểm tra không có file code nào được tạo hoặc chỉnh sửa (xem [evidence/spec-verification.md](evidence/spec-verification.md)).
