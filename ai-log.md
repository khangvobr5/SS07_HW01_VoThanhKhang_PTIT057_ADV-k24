# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Hãy đọc hai tệp ex04/docs/team-answers.md và ex04/docs/specs/booking-window.md. Đối chiếu spec với những điều đã chốt trong team-answers.md để tìm tất cả các chỗ hở: chỗ bỏ ngỏ / nói hai đường, chỗ tự thêm, chỗ đổi điều đã chốt, hoặc chỗ thiếu. Liệt kê rõ từng câu trong spec, phân loại lỗi và đề xuất cách chốt lại. Không sửa tệp.` | Liệt kê 9 nhóm vấn đề theo từng dòng của `booking-window.md` (dòng 7, 8, 9, 12, 13, 16, 17, 18, 21–22), phân loại thành 4 nhóm lỗi và đề xuất câu sửa lại, không chỉnh sửa tệp. | Đối chiếu kết quả agent trả về với bảng tự đọc đã lập trước đó trong `answers.md`; ghi rõ 3 chi tiết agent tìm thêm được và các điểm agent bỏ sót (mốc tính "hôm nay", mã lỗi HTTP/lời báo ngày đã qua, cách chốt dứt khoát phần đổi giờ). |
| 2 | `Dựa trên các điều đã chốt trong ex04/docs/team-answers.md và các quyết định đã tự chốt (tính "hôm nay" theo ngày trên máy chủ; máy chủ trả HTTP 400 kèm lời báo ghi rõ ngày xa nhất định dạng DD/MM/YYYY; đổi giờ cùng ngày không kiểm lại giới hạn 14 ngày nhưng không cho đổi lịch ngày đã qua), hãy sửa ex04/docs/specs/booking-window.md để xóa hết các chỗ bỏ ngỏ, tự thêm, đổi điều đã chốt và bổ sung tiêu chí nghiệm thu đo kiểm được. Không viết code.` | Cập nhật toàn bộ `ex04/docs/specs/booking-window.md` giữ nguyên cấu trúc 5 mục (`Vấn đề`, `Phạm vi`, `Hành vi`, `Trường hợp biên`, `Tiêu chí nghiệm thu`) và không tạo/sửa bất kỳ tệp code nào. | Đọc lại từng dòng `booking-window.md` và đối chiếu lần lượt với cả 6 gạch đầu dòng trong `team-answers.md` cùng 3 quyết định tự chốt; kiểm tra không còn từ ngữ nói hai đường ("hoặc", "có thể", "Nếu muốn", "hợp lý", "phù hợp") và kiểm tra thư mục `ex04` không phát sinh tệp code. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Spec gốc tự thêm quy tắc `Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi` dù `team-answers.md` không nhắc tới | Giới hạn 14 ngày chỉ áp dụng khi tạo lịch mới; đổi giờ lịch hiện có trong cùng ngày không kiểm lại giới hạn 14 ngày, nhưng không cho phép đổi giờ lịch có ngày đã qua | Nhất quán với quy tắc đã chốt "Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày", đồng thời không cho phép sửa lịch trong quá khứ |
| `team-answers.md` chưa nói rõ mốc tính "hôm nay" theo máy chủ hay trình duyệt | Tính "hôm nay" theo ngày hiện tại trên máy chủ (múi giờ địa phương của máy chủ), so sánh theo ngày lịch `YYYY-MM-DD` | Đảm bảo máy chủ là nguồn chân lý duy nhất, tránh người dùng lách quy định bằng cách đổi giờ trên trình duyệt/máy cá nhân |
| `team-answers.md` chưa nêu mã lỗi HTTP và định dạng ngày trong lời báo | Máy chủ trả HTTP `400`; khi vượt quá 14 ngày ghi rõ ngày xa nhất theo định dạng `DD/MM/YYYY`; khi ngày đã qua báo `"Không thể đặt phòng cho ngày đã qua."` | Thống nhất với lỗi dữ liệu đầu vào không hợp lệ, người dùng dễ đọc và có tiêu chí kiểm thử rõ ràng |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- **Lệch gì:** Ở bản spec gốc (`booking-window.md`), agent viết spec đã tự đổi mốc từ **14 ngày** thành **"một tháng tới"**, tự mở cửa làm màn quản trị (`Nếu muốn, thêm màn quản trị để đổi số ngày`) trái với quyết định `Không làm màn quản trị`, để bỏ ngỏ hai quy tắc đã chốt (`bị hủy hoặc giữ nguyên`, `có thể được tính hoặc không`), chỉ ghi kiểm tra ở màn Đặt phòng thay vì máy chủ, và tự thêm quy tắc đổi giờ. Còn ở lượt agent duyệt spec mới, agent đã tìm đủ lỗi đối chiếu với `team-answers.md` nhưng **bỏ sót** các điểm chưa được chốt cho bước triển khai (mốc tính "hôm nay" theo máy chủ/trình duyệt, mã lỗi HTTP và lời báo cụ thể cho ngày đã qua).
- **Phát hiện bằng cách nào:** Tự đọc kỹ từng câu trong `booking-window.md` và đối chiếu từng gạch đầu dòng với `team-answers.md` trước khi hỏi agent; sau đó đối chiếu kết quả của agent duyệt mới với góc nhìn kiểm thử/triển khai thực tế.
- **Đã xử lý và kiểm lại ra sao:** Tự chốt rõ 3 điểm còn thiếu thông tin kèm lý do trong `answers.md`, giao agent sửa lại toàn bộ `booking-window.md` theo đúng 6 điều đã chốt + 3 quyết định bổ sung, rồi đọc kiểm lại từng mục để đảm bảo không còn câu mơ hồ, không còn quy tắc tự thêm trái phép và không viết code.
