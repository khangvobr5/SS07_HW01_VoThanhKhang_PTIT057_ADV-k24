# Bài làm Ex04: Duyệt spec còn bỏ ngỏ quyết định

Tài liệu đối chiếu:
- Điều đã chốt: `docs/team-answers.md`
- Spec gốc và spec đã sửa: `docs/specs/booking-window.md`

---

## 1. Bảng chỗ hở tự đọc (trước khi hỏi agent)

| STT | Câu trong spec | Loại (bỏ ngỏ / tự thêm / đổi điều đã chốt / thiếu) | Chốt lại thế nào |
|---|---|---|---|
| 1 | `Làm: chỉ cho đặt trong khoảng một tháng tới; hiện lời báo khi vượt.` | Đổi điều đã chốt / Thiếu | Chỉ cho đặt tối đa **14 ngày** kể từ hôm nay (tính cả hôm nay và ngày thứ 14), không phải "một tháng tới"; lời báo khi vượt phải ghi rõ ngày xa nhất còn đặt được. |
| 2 | `Nếu muốn, thêm màn quản trị để đổi số ngày.` | Đổi điều đã chốt / Tự thêm / Bỏ ngỏ | Xóa hoàn toàn dòng này và ghi rõ **"Không làm màn quản trị để đổi số ngày"** ở mục `Không làm` theo đúng điều đã chốt. |
| 3 | `Khi đặt phòng với ngày quá xa hoặc ngày đã qua, web từ chối và báo lỗi phù hợp.` | Đổi điều đã chốt / Bỏ ngỏ / Thiếu | Phải nêu rõ **máy chủ** từ chối yêu cầu (không chỉ "web từ chối"); thay "báo lỗi phù hợp" bằng quy định cụ thể: khi vượt 14 ngày thì lời báo ghi rõ ngày xa nhất còn đặt được, khi ngày đã qua thì báo không thể đặt cho ngày đã qua. |
| 4 | `Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên.` | Bỏ ngỏ (nói hai đường) / Đổi điều đã chốt | Chốt dứt khoát: lịch đã đặt từ trước được **giữ nguyên**, kể cả khi xa hơn 14 ngày (không hủy). |
| 5 | `Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không.` | Bỏ ngỏ (nói hai đường) / Đổi điều đã chốt | Chốt dứt khoát: **tính cả** ngày thứ 14 kể từ hôm nay (`hôm nay + 14 ngày` đặt được; ngày thứ 15 trở đi bị từ chối), đồng thời nêu rõ **hôm nay đặt được** và **ngày đã qua không đặt được**. |
| 6 | `Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.` | Tự thêm | `team-answers.md` không bàn tới chức năng đổi giờ. Tự chốt rõ (xem mục 3 bên dưới): giới hạn 14 ngày chỉ áp dụng khi tạo lịch mới; đổi giờ cùng ngày không kiểm lại giới hạn 14 ngày để nhất quán với việc giữ nguyên lịch cũ > 14 ngày, nhưng không cho đổi giờ lịch có ngày đã qua. |
| 7 | `Giới hạn được kiểm ở màn Đặt phòng.` | Đổi điều đã chốt / Thiếu | Bắt buộc kiểm tra và từ chối ở **máy chủ** (kể cả khi gọi API trực tiếp); màn Đặt phòng chỉ hỗ trợ hiển thị/chặn sớm, không thay thế kiểm tra phía máy chủ. |
| 8 | `2. Đặt một ngày quá xa thì hệ thống xử lý hợp lý.` (và thiếu tiêu chí nghiệm thu ở mục `Tiêu chí nghiệm thu`) | Bỏ ngỏ / Thiếu | Thay "xử lý hợp lý" bằng tiêu chí đo kiểm cụ thể (máy chủ từ chối HTTP 400, không tạo lịch, lời báo ghi rõ ngày xa nhất); bổ sung tiêu chí cho các biên: hôm nay, ngày thứ 14, ngày đã qua, gọi thẳng API máy chủ, giữ nguyên lịch cũ > 14 ngày và không có màn quản trị. |

---

## 2. Kết quả khi nhờ agent duyệt ở hội thoại mới

Sau khi tự lập bảng ở mục 1, tôi mở một phiên hội thoại mới (không chia sẻ bảng tự đọc) và giao agent đối chiếu `docs/team-answers.md` với `docs/specs/booking-window.md`.

### Chỗ agent tìm thêm được
1. **Dòng 8 (`Không làm: hạn mức theo người; duyệt ngoại lệ.`):** Agent chỉ ra rõ lỗi **thiếu** ngay tại dòng `Không làm` vì chưa liệt kê "màn quản trị", bên cạnh lỗi tự thêm/bỏ ngỏ ở dòng 9.
2. **Dòng 7 (`Làm: chỉ cho đặt trong khoảng một tháng tới; hiện lời báo khi vượt.`):** Ngoài lỗi đổi 14 ngày thành 1 tháng, agent chỉ ra thêm mục `Làm` còn **thiếu** việc nêu rõ chặn **ngày đã qua** và chặn ở **máy chủ**.
3. **Dòng 12 (`Khi đặt phòng với ngày quá xa hoặc ngày đã qua...`):** Agent chỉ ra thêm cụm **"ngày quá xa"** cũng không ghi rõ ngưỡng định lượng (`> hôm nay + 14 ngày`).

### Chỗ agent bỏ sót hoặc báo nhầm
1. **Bỏ sót — Mốc tính "hôm nay" và múi giờ:** Agent không đặt câu hỏi về việc "hôm nay" tính theo đồng hồ máy chủ hay trình duyệt của người dùng, và ngày xa nhất trong lời báo dùng định dạng nào (`DD/MM/YYYY` hay `YYYY-MM-DD`).
2. **Bỏ sót — Mã lỗi HTTP và lời báo cho ngày đã qua:** Agent không chỉ ra rằng `team-answers.md` chưa chốt mã HTTP trả về và nội dung thông báo cụ thể khi đặt ngày đã qua.
3. **Chưa chốt dứt điểm dòng 17 (`Đổi giờ một lịch`):** Agent phát hiện đúng đây là phần tự thêm nhưng chỉ đề xuất "xóa và hỏi lại team" thay vì chốt phương án xử lý nhất quán với quy tắc giữ nguyên lịch cũ.
4. **Báo chưa thật tách bạch (không phải báo sai hoàn toàn):** Agent gộp dòng 21 (`1. Đặt một ngày trong khoảng cho phép thì thành công.`) chung nhóm lỗi "Bỏ ngỏ + Thiếu" với dòng 22; thực tế dòng 21 không sai, chỉ cần tách rõ hai mốc biên (hôm nay và ngày thứ 14) để dễ kiểm thử hơn.

---

## 3. Các chỗ chưa có câu trả lời trong `team-answers.md` — Tự chốt và lý do

| STT | Điểm chưa có câu trả lời | Phương án tự chốt | Lý do |
|---|---|---|---|
| 1 | Thao tác **đổi giờ một lịch** (cùng ngày) có kiểm giới hạn 14 ngày không? (Agent gốc tự thêm vào spec). | Giới hạn 14 ngày chỉ áp dụng khi **tạo lịch đặt mới**. Đổi giờ lịch hiện có không đổi ngày nên **không** kiểm lại giới hạn 14 ngày; tuy nhiên **không** cho phép đổi giờ đối với lịch có ngày đã qua. | Nhất quán với quy tắc đã chốt "Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày" — nếu kiểm lại giới hạn 14 ngày khi đổi giờ thì lịch cũ hợp lệ sẽ không đổi giờ được. Đồng thời chặn đổi giờ lịch quá khứ để tránh sửa dữ liệu đã qua. |
| 2 | Mốc **"hôm nay"** tính theo đồng hồ nào (máy chủ hay trình duyệt) và so sánh theo ngày hay theo giờ? | Tính theo **ngày hiện tại trên máy chủ** (múi giờ địa phương của máy chủ), so sánh theo ngày lịch (`YYYY-MM-DD`), không tính giờ trong ngày. | Đảm bảo máy chủ là nguồn kiểm tra duy nhất đáng tin cậy, người dùng không thể lách bằng cách chỉnh đồng hồ trên máy cá nhân. |
| 3 | Mã lỗi HTTP và định dạng ngày trong lời báo khi bị từ chối. | Máy chủ trả **HTTP `400`** kèm thông báo lỗi JSON. Khi vượt 14 ngày, ghi rõ ngày xa nhất theo định dạng `DD/MM/YYYY` (ví dụ: `"Chỉ được đặt phòng trước tối đa 14 ngày (đến hết ngày DD/MM/YYYY)."`). Khi ngày đã qua, báo `"Không thể đặt phòng cho ngày đã qua."`. | Thống nhất với cách báo lỗi dữ liệu đầu vào không hợp lệ (HTTP `400`), giúp người dùng Việt Nam đọc ngày rõ ràng và QA có tiêu chí kiểm thử cụ thể. |

---

## 4. Kiểm tra lại sau khi giao agent sửa spec

Đã đọc lại toàn bộ `docs/specs/booking-window.md` sau khi sửa và đối chiếu với 6 điều trong `docs/team-answers.md`:
- Đã sửa từ "một tháng tới" về đúng **14 ngày kể từ hôm nay, tính cả ngày thứ 14**.
- Đã chốt rõ **hôm nay đặt được**, **ngày đã qua bị từ chối**.
- Đã chốt dứt khoát **lịch đã đặt từ trước giữ nguyên**, kể cả xa hơn 14 ngày (bỏ hoàn toàn câu nói hai đường "bị hủy hoặc giữ nguyên").
- Đã chốt bắt buộc **máy chủ phải từ chối**, không chỉ chặn trên màn hình, kèm tiêu chí kiểm thử gọi trực tiếp API.
- Đã chốt **lời báo ghi rõ ngày xa nhất còn đặt được** khi vượt 14 ngày.
- Đã bỏ câu "Nếu muốn, thêm màn quản trị..." và đưa rõ **không làm màn quản trị** vào mục `Không làm` và `Tiêu chí nghiệm thu`.
- Không còn câu nói hai đường, bỏ ngỏ hay tiêu chí mơ hồ kiểu "xử lý hợp lý". Không viết code theo đúng yêu cầu đề bài.
