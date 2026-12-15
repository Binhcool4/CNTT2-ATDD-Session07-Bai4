# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ trước cả quý rồi không dùng.

## Phạm vi
- Làm: chỉ cho đặt phòng từ hôm nay đến hết 14 ngày tới (tính cả ngày thứ 14); từ chối ở cả máy chủ và giao diện khi chọn ngày đã qua hoặc quá 14 ngày; hiện lời báo ghi rõ ngày xa nhất còn đặt được khi vượt giới hạn.
- Không làm: màn quản trị để cấu hình hay đổi số ngày giới hạn.

## Hành vi
1. Khoảng ngày cho phép đặt mới tính theo ngày dương lịch tại múi giờ của máy chủ: từ `hôm nay` đến hết `hôm nay + 14 ngày` (tính cả hôm nay và ngày thứ 14).
2. Khi đặt phòng cho `hôm nay` hoặc bất kỳ ngày nào trong vòng 14 ngày tới (đến hết ngày thứ 14): hệ thống cho phép đặt bình thường (nếu đủ các điều kiện hợp lệ khác).
3. Khi đặt phòng với ngày quá 14 ngày (từ ngày thứ 15 trở đi): máy chủ bắt buộc từ chối (HTTP `400`, không lưu lịch) và trả lời báo lỗi ghi rõ ngày xa nhất còn đặt được (hiển thị ngày cụ thể theo định dạng `dd/mm/yyyy`); màn Đặt phòng hiển thị lời báo lỗi này.
4. Khi đặt phòng với ngày đã qua (trước `hôm nay`): máy chủ bắt buộc từ chối (HTTP `400`, không lưu lịch) và trả lời báo lỗi `"Không thể đặt phòng cho ngày đã qua"`; màn Đặt phòng hiển thị lời báo lỗi này.
5. Lịch đã đặt từ trước khi áp dụng quy định vẫn được giữ nguyên, kể cả khi ngày đặt xa hơn 14 ngày.

## Trường hợp biên
- Ngày biên đầu (`hôm nay`): được phép đặt.
- Ngày biên cuối (`hôm nay + 14 ngày`, tức ngày thứ 14): **tính cả** ngày thứ 14, được phép đặt.
- Ngày vượt biên (`hôm nay + 15 ngày` trở đi): bị từ chối và thông báo ghi rõ ngày xa nhất còn đặt được (`hôm nay + 14 ngày`).
- Gọi API đặt phòng trực tiếp (bỏ qua màn Đặt phòng) với ngày đã qua hoặc quá 14 ngày: máy chủ vẫn từ chối tương tự như trên giao diện.
- Đổi giờ một lịch đã đặt từ trước (ngày giữ nguyên, chỉ đổi giờ):
  - Nếu lịch thuộc ngày từ `hôm nay` trở đi (kể cả lịch đã đặt từ trước xa hơn 14 ngày): không áp dụng chặn 14 ngày vì lịch cũ được giữ nguyên và ngày không đổi.
  - Nếu lịch thuộc ngày đã qua (trước `hôm nay`): máy chủ từ chối đổi giờ.

## Tiêu chí nghiệm thu
1. Đặt phòng cho ngày `hôm nay`: thành công.
2. Đặt phòng cho ngày thứ 14 kể từ hôm nay (`hôm nay + 14 ngày`): thành công.
3. Đặt phòng cho ngày thứ 15 trở đi (`hôm nay + 15 ngày`) qua giao diện: bị từ chối, không lưu lịch, và lời báo hiển thị rõ ngày xa nhất còn đặt được.
4. Đặt phòng cho ngày đã qua (trước `hôm nay`) qua giao diện: bị từ chối, không lưu lịch, và báo lỗi không thể đặt cho ngày đã qua.
5. Gọi trực tiếp API tạo lịch ở máy chủ với ngày đã qua hoặc ngày thứ 15 trở đi: máy chủ trả về lỗi từ chối (HTTP `400`), không lưu dữ liệu, và khi vượt 14 ngày thì thông báo lỗi có ghi rõ ngày xa nhất còn đặt được.
6. Danh sách lịch hiện có vẫn giữ nguyên các lịch đã đặt từ trước có ngày xa hơn 14 ngày (không tự động hủy hoặc ẩn); đổi giờ một lịch đã đặt từ trước xa hơn 14 ngày vẫn thành công, còn đổi giờ lịch thuộc ngày đã qua bị máy chủ từ chối.
7. Không có màn hình hoặc chức năng quản trị để thay đổi giới hạn 14 ngày.
