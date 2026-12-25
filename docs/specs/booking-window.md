# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ trước cả quý rồi không dùng, làm lãng phí phòng họp trong ngắn hạn.

## Phạm vi
- **Làm:**
  - Chỉ cho phép tạo lịch đặt phòng mới trong khoảng từ **hôm nay** đến hết **ngày thứ 14 kể từ hôm nay** (`hôm nay <= ngày đặt <= hôm nay + 14 ngày`, tính cả hôm nay và ngày thứ 14).
  - Từ chối đặt phòng cho **ngày đã qua** (`ngày đặt < hôm nay`) và **ngày vượt quá 14 ngày** (`ngày đặt > hôm nay + 14 ngày`).
  - Kiểm tra và từ chối bắt buộc ở **máy chủ** (backend/API), đồng thời hiển thị thông báo lỗi trên màn Đặt phòng.
  - Khi vượt quá giới hạn 14 ngày, lời báo lỗi phải **ghi rõ ngày xa nhất còn đặt được**.
- **Không làm:**
  - Hạn mức đặt phòng theo người.
  - Duyệt ngoại lệ cho các yêu cầu vượt giới hạn.
  - Màn quản trị để thay đổi số ngày giới hạn (cố định 14 ngày).

## Hành vi
- **Đặt phòng hợp lệ:** Khi người dùng tạo lịch đặt phòng mới với ngày nằm trong đoạn `[hôm nay, hôm nay + 14 ngày]`, hệ thống tiếp tục xử lý đặt phòng bình thường theo các quy tắc hiện có.
- **Đặt ngày vượt quá 14 ngày:** Máy chủ từ chối yêu cầu (HTTP `400`, không tạo lịch mới) và trả về thông báo lỗi ghi rõ ngày xa nhất còn đặt được (định dạng `DD/MM/YYYY`, ví dụ: `"Chỉ được đặt phòng trước tối đa 14 ngày (đến hết ngày 07/01/2027)."`). Màn Đặt phòng hiển thị đúng thông báo này.
- **Đặt ngày đã qua:** Máy chủ từ chối yêu cầu (HTTP `400`, không tạo lịch mới) và trả về thông báo lỗi `"Không thể đặt phòng cho ngày đã qua."`. Màn Đặt phòng hiển thị thông báo này.
- **Lịch đã đặt từ trước:** Tất cả lịch đã đặt trước khi áp dụng quy định này được **giữ nguyên**, kể cả các lịch có ngày xa hơn 14 ngày kể từ hôm nay (không tự động hủy hoặc ẩn).

## Trường hợp biên
- **Hôm nay:** Đặt phòng cho đúng ngày hôm nay là hợp lệ và được phép.
- **Ngày thứ 14:** Ngày thứ 14 kể từ hôm nay (`hôm nay + 14 ngày`) **được tính** là hợp lệ và đặt được; từ ngày thứ 15 trở đi (`hôm nay + 15 ngày`) bị từ chối.
- **Ngày đã qua:** Mọi ngày nhỏ hơn hôm nay (`<= hôm nay - 1 ngày`) bị từ chối.
- **Mốc tính "hôm nay":** Tính theo ngày hiện tại trên máy chủ (múi giờ địa phương của máy chủ), so sánh theo ngày lịch (`YYYY-MM-DD`), không phụ thuộc vào đồng hồ trên trình duyệt của người dùng.
- **Kiểm tra ở máy chủ và màn hình:** Máy chủ luôn kiểm tra và từ chối mọi yêu cầu đặt phòng vi phạm giới hạn, kể cả khi gọi trực tiếp API mà không đi qua màn Đặt phòng. Màn Đặt phòng có thể chặn chọn ngày ngoài khoảng cho phép để hỗ trợ người dùng, nhưng không thay thế việc kiểm tra ở máy chủ.
- **Đổi giờ lịch đã có (cùng ngày):** Thao tác đổi giờ không làm thay đổi ngày đặt nên không áp dụng giới hạn đặt trước 14 ngày (nhất quán với quy tắc giữ nguyên lịch đã đặt từ trước > 14 ngày); không cho phép đổi giờ đối với lịch có ngày đã qua.

## Tiêu chí nghiệm thu
1. Đặt phòng mới cho **hôm nay** thành công.
2. Đặt phòng mới cho **đúng ngày thứ 14** kể từ hôm nay (`hôm nay + 14 ngày`) thành công.
3. Đặt phòng mới cho **ngày thứ 15 trở đi** (`>= hôm nay + 15 ngày`) bị máy chủ từ chối (HTTP `400`), không tạo lịch mới, và lời báo ghi rõ ngày xa nhất còn đặt được.
4. Đặt phòng mới cho **ngày đã qua** (`< hôm nay`) bị máy chủ từ chối (HTTP `400`), không tạo lịch mới, và hiện lời báo lỗi rõ ràng.
5. Gửi yêu cầu tạo lịch với ngày đã qua hoặc ngày vượt quá 14 ngày **trực tiếp tới API máy chủ** (bỏ qua màn Đặt phòng) vẫn bị máy chủ từ chối và không ghi dữ liệu mới.
6. Các **lịch đã đặt từ trước** có ngày xa hơn 14 ngày vẫn còn nguyên trong danh sách, không bị hủy.
7. Hệ thống **không** có màn quản trị để chỉnh sửa số ngày giới hạn.
