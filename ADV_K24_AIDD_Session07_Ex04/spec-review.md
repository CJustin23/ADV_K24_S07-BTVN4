# Báo cáo rà soát Spec — `ex04/docs/specs/booking-window.md`

- **Tài liệu đối chiếu (quy tắc đã chốt):** `ex04/docs/team-answers.md`
- **Tài liệu được rà soát:** `ex04/docs/specs/booking-window.md`
- **Phạm vi bài tập:** Chỉ duyệt, chốt quyết định và sửa spec. Không viết code.

---

## 1. Bảng chỗ hở tự rà soát (trước khi hỏi agent)

| STT | Câu trong spec | Loại (bỏ ngỏ / tự thêm / đổi điều đã chốt / thiếu) | Chốt lại thế nào |
|---|---|---|---|
| 1 | `Làm: chỉ cho đặt trong khoảng một tháng tới; hiện lời báo khi vượt.` *(Phạm vi, dòng 7)* | Đổi điều đã chốt / Thiếu | Đổi "một tháng tới" thành **14 ngày kể từ hôm nay, tính cả ngày thứ 14** (`hôm nay <= ngày đặt <= hôm nay + 14 ngày`). Bổ sung rõ việc chặn ngày đã qua, kiểm tra bắt buộc ở máy chủ, và lời báo khi vượt phải **ghi rõ ngày xa nhất còn đặt được**. |
| 2 | `Không làm: hạn mức theo người; duyệt ngoại lệ.` *(Phạm vi, dòng 8)* | Thiếu | Bổ sung **"Màn quản trị (bao gồm chức năng cấu hình/đổi số ngày giới hạn)"** vào danh sách **Không làm** theo đúng điều đã chốt (`Không làm màn quản trị`). |
| 3 | `Nếu muốn, thêm màn quản trị để đổi số ngày.` *(Phạm vi, dòng 9)* | Tự thêm / Đổi điều đã chốt / Bỏ ngỏ | **Xóa hoàn toàn** dòng này. Trái trực tiếp với điều đã chốt *"Không làm màn quản trị"*, tự ý thêm tính năng mới và dùng cụm nói hai đường *"Nếu muốn"*. |
| 4 | `Khi đặt phòng với ngày quá xa hoặc ngày đã qua, web từ chối và báo lỗi phù hợp.` *(Hành vi, dòng 12)* | Bỏ ngỏ / Thiếu / Đổi điều đã chốt | Thay *"web từ chối"* bằng **máy chủ bắt buộc kiểm tra và từ chối** (không chỉ chặn trên màn hình/giao diện). Thay *"báo lỗi phù hợp"* bằng thông điệp rõ ràng: khi quá 14 ngày phải **ghi rõ ngày xa nhất còn đặt được**; khi ngày đã qua báo rõ không thể đặt cho ngày trong quá khứ. Ghi rõ thêm hành vi hợp lệ: **hôm nay đặt được** và các ngày đến hết ngày thứ 14 đặt được. |
| 5 | `Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên.` *(Hành vi, dòng 13)* | Bỏ ngỏ / Đổi điều đã chốt | Bỏ cách nói hai đường *"bị hủy hoặc giữ nguyên"*. Chốt dứt khoát theo `team-answers.md`: **Giữ nguyên toàn bộ lịch đã đặt từ trước, không tự hủy, kể cả khi xa hơn 14 ngày.** |
| 6 | `Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không.` *(Trường hợp biên, dòng 16)* | Bỏ ngỏ / Đổi điều đã chốt | Bỏ cách nói hai đường *"có thể được tính hoặc không"*. Chốt dứt khoát: **Tính cả ngày thứ 14** (`hôm nay + 14 ngày` đặt được; từ `hôm nay + 15 ngày` trở đi bị từ chối), kèm ví dụ ngày cụ thể. |
| 7 | `Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.` *(Trường hợp biên, dòng 17)* | Tự thêm | `team-answers.md` không đề cập nghiệp vụ đổi giờ; spec tự thêm giả định và còn bỏ hở trường hợp đổi giờ lịch thuộc ngày đã qua. Tự chốt: **cho phép đổi giờ** với lịch đã đặt trước có ngày `>= hôm nay` (kể cả lịch > 14 ngày đang được giữ nguyên, vì ngày không đổi), nhưng **từ chối đổi giờ** nếu lịch thuộc ngày đã qua (`< hôm nay`). |
| 8 | `Giới hạn được kiểm ở màn Đặt phòng.` *(Trường hợp biên, dòng 18)* | Đổi điều đã chốt / Thiếu | Chỉ nhắc màn Đặt phòng dễ dẫn đến chỉ chặn ở frontend. Đổi thành: **Bắt buộc kiểm tra và từ chối tại máy chủ** (ngay cả khi gọi API trực tiếp không qua màn Đặt phòng); màn Đặt phòng chỉ hỗ trợ giới hạn chọn ngày và hiển thị lỗi trả về từ máy chủ. |
| 9 | `1. Đặt một ngày trong khoảng cho phép thì thành công.` / `2. Đặt một ngày quá xa thì hệ thống xử lý hợp lý.` *(Tiêu chí nghiệm thu, dòng 21–22)* | Bỏ ngỏ / Thiếu | Bỏ cụm mơ hồ *"xử lý hợp lý"*. Viết lại thành bộ tiêu chí kiểm thử cụ thể, đo được: đặt **hôm nay** (thành công), đặt **đúng ngày thứ 14** (thành công), đặt **ngày thứ 15** (từ chối + lời báo ghi rõ ngày xa nhất còn đặt được), đặt **ngày đã qua** (từ chối), gọi thẳng **API máy chủ** vượt giới hạn/quá khứ (máy chủ từ chối HTTP 400), **lịch cũ > 14 ngày** còn nguyên, **không có màn quản trị**, và kiểm các ca biên tự chốt. |
| 10 | *(Không đề cập trong spec)* Mốc xác định "hôm nay" (múi giờ máy chủ hay trình duyệt), phạm vi giờ trong ngày hôm nay, mã HTTP & định dạng ngày trong lời báo lỗi, chuỗi ngày sai định dạng. | Thiếu / Bỏ ngỏ | Chưa có trong `team-answers.md` và spec bỏ trống. Tự chốt rõ ràng kèm lý do ở Mục 3 để lập trình viên/agent không phải tự đoán khi triển khai. |


---

## 2. Kết quả nhờ agent duyệt ở hội thoại mới & Đối chiếu

### 2.1. Lời giao nguyên văn ở hội thoại mới (phiên `Independent Spec Reviewer`)
> Hãy đọc hai tệp sau trong thư mục dự án:
> 1. `ex04/docs/team-answers.md` (quy tắc nghiệp vụ đã chốt)
> 2. `ex04/docs/specs/booking-window.md` (spec cần duyệt)
>
> Chỉ đọc hai tệp này, không đọc tệp khác, không sửa tệp và không viết code.
> Hãy duyệt kỹ spec đối chiếu với các điều đã chốt trong `team-answers.md` và liệt kê toàn bộ chỗ hở theo bảng gồm các cột: STT, Câu/đoạn trong spec, Loại lỗi (bỏ ngỏ / tự thêm / đổi điều đã chốt / thiếu), Giải thích ngắn gọn, và Gợi ý chốt lại.
> Ngoài ra, hãy liệt kê riêng các tình huống/câu hỏi biên chưa có câu trả lời trong `team-answers.md` mà cần người làm sản phẩm tự chốt trước khi đưa cho dev triển khai.

### 2.2. Tóm tắt kết quả agent trả về
Agent độc lập chỉ ra **14 mục chỗ hở** trong `booking-window.md` (tách chi tiết từng vế của các câu dòng 7, 8, 9, 12, 13, 16, 17, 18, 21, 22 và các nội dung bị thiếu ở mục Hành vi / Tiêu chí nghiệm thu) cùng **7 nhóm câu hỏi biên** chưa có trong `team-answers.md`.

### 2.3. Đối chiếu chi tiết với bảng tự rà soát ban đầu

- **Điểm trùng khớp (cả hai bên đều phát hiện):**
  - Đổi mốc 14 ngày thành "một tháng tới" (dòng 7); thiếu yêu cầu lời báo ghi rõ ngày xa nhất còn đặt được (dòng 7 & 12).
  - Mục `Không làm` thiếu "màn quản trị" (dòng 8); dòng 9 tự thêm và bỏ ngỏ *"Nếu muốn, thêm màn quản trị để đổi số ngày"* trái điều đã chốt.
  - Dòng 12 viết *"web từ chối và báo lỗi phù hợp"* vừa bỏ ngỏ nội dung báo lỗi vừa làm mờ yêu cầu **máy chủ phải từ chối**, và thiếu khẳng định **hôm nay đặt được**.
  - Dòng 13 (*"bị hủy hoặc giữ nguyên"*) và dòng 16 (*"có thể được tính hoặc không"*) nói hai đường, trái điều đã chốt.
  - Dòng 17 (*"Đổi giờ một lịch không cần kiểm giới hạn..."*) là quy tắc tự thêm chưa có trong `team-answers.md`.
  - Dòng 18 (*"Giới hạn được kiểm ở màn Đặt phòng"*) chỉ nhắc giao diện, thiếu/lệch yêu cầu từ chối ở máy chủ.
  - Dòng 21–22 (*"hệ thống xử lý hợp lý"*) mơ hồ và thiếu hàng loạt tiêu chí nghiệm thu bắt buộc.

- **Chỗ agent tìm thêm được (mà bảng tự rà soát ban đầu chưa tách rõ):**
  1. **Chi tiết tại dòng 8 (`hạn mức theo người; duyệt ngoại lệ`):** Agent chỉ thêm rằng hai mục loại trừ này cũng không xuất hiện trong `team-answers.md`, cần xác nhận rõ có giữ làm phạm vi ngoài bài hay không (bảng tự rà soát ban đầu mới chỉ chú ý thiếu "màn quản trị").
  2. **Các câu hỏi biên sâu hơn về mốc thời gian và vận hành:**
     - Phân biệt **14 ngày lịch liên tiếp** (gồm cuối tuần/ngày lễ) với 14 ngày làm việc; phân biệt **hết ngày lịch thứ 14 (23:59)** với **đủ 14 × 24 giờ**.
     - Tình huống giao ngày **23:59 → 00:00** (mở màn hình trước nửa đêm, bấm gửi sau nửa đêm).
     - Quyền **hủy** lịch đã đặt từ trước có ngày > 14 ngày.
     - Trải nghiệm trên **date picker** (khóa chọn ngày hay cho chọn rồi báo lỗi) và phạm vi áp dụng đồng nhất theo **vai trò / mọi phòng / mọi luồng tạo lịch**.

- **Chỗ agent bỏ sót hoặc báo nhầm / chưa sát bối cảnh:**
  1. **Bỏ sót kiểm tra ngày sai định dạng / ngày không tồn tại ở phía máy chủ:** Agent chỉ nhắc thoáng cụm *"ngày không hợp lệ"* ở mục định dạng lời báo (ý 7), chưa đưa thành một trường hợp biên riêng cho API máy chủ (ví dụ gửi thẳng `2026-02-30` hoặc chuỗi sai `YYYY-MM-DD`).
  2. **Báo dư / hỏi các kịch bản không tồn tại trong hệ thống hiện tại:** Do chỉ đọc hai file tài liệu trong `ex04/docs/`, agent nêu các câu hỏi về **lịch kéo dài qua nửa đêm / nhiều ngày liên tiếp**, **chuỗi lịch lặp lại (recurring)**, và **phòng ở nhiều múi giờ khác nhau**. Trong bối cảnh hệ thống đặt phòng họp của dự án (mỗi lịch là một buổi đơn lẻ trong một ngày, cùng một văn phòng/múi giờ, chức năng đổi lịch chỉ đổi giờ trên cùng ngày), các câu hỏi này nằm ngoài bối cảnh thực tế — tuy nhiên vẫn nên ghi gọn vào mục *Không làm* để chốt dứt điểm.
  3. **Gắn nhãn hơi chặt ở dòng 8:** Hai mục `hạn mức theo người; duyệt ngoại lệ` nằm ở mục *Không làm* nhằm khoanh vùng phạm vi, không làm trái `team-answers.md`, nên giữ lại thay vì xóa.

---

## 3. Các điểm chưa có câu trả lời trong `team-answers.md` — Tự chốt và lý do

| STT | Tình huống chưa có câu trả lời | Quyết định tự chốt | Lý do |
|---|---|---|---|
| 1 | Cách xác định "hôm nay" và "14 ngày" (múi giờ, ngày lịch vs 14×24 giờ, cuối tuần/ngày lễ, giao ngày 23:59→00:00) | Lấy **"hôm nay" theo ngày lịch địa phương của máy chủ theo múi giờ Việt Nam (`Asia/Ho_Chi_Minh`, `UTC+7`)** tại thời điểm máy chủ nhận yêu cầu. Tính **14 ngày lịch liên tiếp** (gồm cả cuối tuần, ngày lễ), so sánh ở **mức ngày `YYYY-MM-DD`** (tính đến hết 23:59 ngày thứ 14, không tính theo `14 × 24 giờ`). | Chống người dùng chỉnh đồng hồ trình duyệt để lách giới hạn; tránh lỗi lệch lùi 1 ngày vào khung 00:00–06:59 sáng giờ VN nếu dùng UTC; khớp định dạng lưu `YYYY-MM-DD` của hệ thống và đúng tinh thần *"tính cả ngày thứ 14"*. |
| 2 | Đặt phòng cho **hôm nay** nhưng khung giờ đã trôi qua hoặc đang diễn ra trong ngày | Quy tắc giới hạn đặt trước **chỉ kiểm tra ở mức ngày** (`date < hôm nay` bị từ chối; `date == hôm nay` được phép). Việc chặn khung giờ đã qua trong ngày hôm nay **không nằm trong phạm vi spec này**. | Bám đúng quy tắc đã chốt (*"Hôm nay đặt được. Ngày đã qua thì không"*), tránh tự ý phình phạm vi và giữ kịch bản kiểm thử ngày hôm nay ổn định ở mọi thời điểm chạy test. |
| 3 | Thao tác **đổi giờ** và **hủy** đối với lịch đã đặt từ trước (đặc biệt là lịch > 14 ngày hoặc lịch ngày đã qua) | - **Hủy lịch** (kể cả lịch > 14 ngày): cho phép bình thường.<br>- **Đổi giờ** (không đổi ngày) cho lịch có ngày `>= hôm nay` (kể cả lịch đặt từ trước > 14 ngày đang được giữ nguyên): **cho phép** (vẫn kiểm giờ hợp lệ và không trùng phòng).<br>- **Đổi giờ** cho lịch thuộc **ngày đã qua (`< hôm nay`)**: **máy chủ từ chối** (HTTP 400).<br>- Không hỗ trợ đổi ngày trong phạm vi này (nếu sau này có đổi ngày thì ngày mới phải nằm trong `[hôm nay, hôm nay + 14 ngày]`). | Nhất quán với quyết định giữ nguyên lịch cũ > 14 ngày (người dùng vẫn điều chỉnh được khung giờ họp hợp lệ đã đặt trước hoặc hủy để trả phòng), đồng thời không để lọt lỗ hổng sửa lịch đã thuộc quá khứ. |
| 4 | Phạm vi áp dụng theo vai trò, loại phòng và kênh gọi API | Áp dụng **đồng nhất cho mọi người dùng và mọi phòng họp**, không có ngoại lệ theo vai trò; kiểm tra tại **máy chủ cho mọi yêu cầu tạo lịch (`POST /api/bookings`)**. Giữ `hạn mức theo người` và `duyệt ngoại lệ` trong mục **Không làm** cùng với `màn quản trị`. | Khớp với quyết định không có màn quản trị và không có cơ chế duyệt ngoại lệ; chặn ở tầng API máy chủ bảo đảm không kênh nào lách được quy tắc. |
| 5 | Mã HTTP, cấu trúc phản hồi, câu chữ & định dạng ngày trong lời báo lỗi, và xử lý chuỗi ngày sai định dạng | - Máy chủ trả **HTTP `400 Bad Request`** với JSON `{ "error": "<lời báo tiếng Việt>" }`.<br>- Định dạng ngày xa nhất trong lời báo: **`DD/MM/YYYY`** (hoặc `Thứ ..., DD/MM/YYYY`, có đủ năm để không nhầm khi vắt qua cuối tháng 12 sang tháng 1 năm sau).<br>- Lời báo chuẩn:<br>  + Quá 14 ngày: `"Chỉ được đặt phòng xa nhất đến ngày DD/MM/YYYY (tối đa 14 ngày kể từ hôm nay)."`<br>  + Ngày đã qua: `"Không thể đặt phòng cho ngày đã qua."`<br>  + Sai định dạng / ngày không tồn tại (vd `2026-02-30`): `"Ngày đặt phòng không hợp lệ."`<br>  + Đổi giờ lịch ngày đã qua: `"Không thể đổi giờ cho lịch thuộc ngày đã qua."` | Đồng bộ quy ước phản hồi lỗi của hệ thống (`400` cho đầu vào không hợp lệ, `409` cho trùng giờ); ghi rõ năm `DD/MM/YYYY` loại bỏ nhập nhằng khi chuyển năm; kiểm định dạng ngày ở máy chủ ngăn lỗi runtime hoặc lọt ngày ảo; tạo đầu ra cụ thể để viết tiêu chí nghiệm thu khách quan. |
| 6 | Trải nghiệm trên màn Đặt phòng (date picker) | Hiển thị dòng gợi ý cố định cạnh ô chọn ngày (`"Chỉ đặt được từ hôm nay đến tối đa 14 ngày tới."`), **không gắn `min`/`max` chặn cứng theo đồng hồ trình duyệt**, luôn gửi yêu cầu tới máy chủ khi bấm Đặt phòng và **hiển thị nguyên văn lời báo lỗi tiếng Việt trả về từ máy chủ**. *(Ban đầu cân nhắc đặt gợi ý `min`/`max`, nhưng sau khi rà soát bản sửa lần 1 của `Spec Editor` đã chốt bỏ để tránh xung đột với thông báo mặc định của trình duyệt và sai lệch đồng hồ máy khách.)* | Bảo đảm người dùng luôn thấy đúng lời báo tiếng Việt ghi rõ ngày xa nhất còn đặt được từ máy chủ (không bị tooltip mặc định của trình duyệt che mất) và không bị khóa nhầm ngày hợp lệ khi đồng hồ trình duyệt lệch giờ với máy chủ. |
| 7 | Lịch kéo dài qua nửa đêm / nhiều ngày và lịch lặp lại định kỳ | **Ngoài phạm vi (Không làm)**: mỗi lịch chỉ là một buổi đơn lẻ trong một ngày (`date`, `startTime < endTime`). | Phù hợp với mô hình hệ thống đặt phòng họp hiện tại, tránh mở rộng spec sang các tính năng không tồn tại. |

---

## 4. Rà soát phần thay đổi sau khi giao agent sửa spec

### 4.1. Quá trình kiểm tra 2 vòng sau khi giao `Spec Editor`
- **Vòng 1 (sau khi `Spec Editor` sửa lần đầu):**
  - Đọc toàn bộ 78 dòng bản mới, chạy `git diff --no-index` với bản gốc, kiểm tra danh sách tệp (xác nhận chỉ sửa duy nhất `ex04/docs/specs/booking-window.md`, không viết code) và chạy quét tự động các từ khóa nước đôi (`nếu muốn`, `có thể`, `hoặc`, `phù hợp`, `hợp lý`, `tùy`, `nên`, `một tháng`) → **0 kết quả**.
  - **Phát hiện 2 điểm cần chỉnh lại:**
    1. Agent tự siết quyết định về date picker thành **bắt buộc gắn `min`/`max`** theo đồng hồ trình duyệt, gây hai rủi ro xung đột: (a) trình duyệt chặn gửi form bằng tooltip mặc định thay vì hiển thị lời báo tiếng Việt ghi rõ ngày xa nhất từ máy chủ; (b) đồng hồ trình duyệt lệch ngày sẽ khóa nhầm ngày hợp lệ.
    2. Agent tự viết dài thêm câu gốc ở mục `## Vấn đề` dù câu gốc không có lỗi.
- **Vòng 2 (sau khi yêu cầu `Spec Editor` chỉnh đúng 2 điểm trên):**
  - Đọc lại toàn bộ **77 dòng** bản cuối của `ex04/docs/specs/booking-window.md`, chạy lại `git diff --no-index` và quét lại từ khóa bỏ ngỏ → **0 kết quả**.
  - Mục `## Vấn đề` trở về nguyên văn câu gốc; mục 4 của `## Hành vi`, dòng 13 mục `## Phạm vi`, dòng 57 mục `## Trường hợp biên` và Tiêu chí 10 đã đồng bộ hoàn toàn (dùng dòng gợi ý cố định cạnh ô chọn ngày, không gắn `min`/`max` chặn cứng theo đồng hồ trình duyệt, luôn gửi yêu cầu để máy chủ quyết định và trả nguyên văn lỗi tiếng Việt).

### 4.2. Bảng kiểm đối chiếu cuối cùng với 6 điều đã chốt trong `ex04/docs/team-answers.md`

| STT | Điều đã chốt (`team-answers.md`) | Vị trí trong spec sau khi sửa (`booking-window.md`) | Kết quả kiểm |
|---|---|---|---|
| 1 | Được đặt xa nhất 14 ngày kể từ hôm nay, **tính cả** ngày thứ 14 | Phạm vi (dòng 8), Hành vi (dòng 25, 28, 30–31), Trường hợp biên (dòng 54), Tiêu chí 2 & 3 (dòng 66–67) | Đạt |
| 2 | Hôm nay đặt được. Ngày đã qua thì không | Phạm vi (dòng 8–9), Hành vi (dòng 27, 29, 39–40), Trường hợp biên (dòng 55), Tiêu chí 1 & 4 (dòng 65, 68) | Đạt |
| 3 | Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày | Phạm vi (dòng 12), Hành vi (dòng 46–47), Trường hợp biên (dòng 59–61), Tiêu chí 7 & 8 (dòng 71–75) | Đạt |
| 4 | Máy chủ phải từ chối, không chỉ chặn trên màn hình | Phạm vi (dòng 10, 13), Hành vi (dòng 34–35, 51), Trường hợp biên (dòng 57–58), Tiêu chí 3, 4, 5, 10 (dòng 67–69, 77) | Đạt |
| 5 | Lời báo ghi rõ ngày xa nhất còn đặt được | Phạm vi (dòng 11), Hành vi (dòng 36–38), Trường hợp biên (dòng 54, 56), Tiêu chí 3 (dòng 67) | Đạt |
| 6 | Không làm màn quản trị | Phạm vi / Không làm (dòng 15), Tiêu chí 9 (dòng 76); đã xóa hẳn dòng tự thêm *"Nếu muốn, thêm màn quản trị..."* | Đạt |
| 7 | Không còn từ ngữ bỏ ngỏ / nước đôi và không viết code | Quét 8 từ khóa mơ hồ = 0 kết quả; chỉ sửa duy nhất `ex04/docs/specs/booking-window.md` | Đạt |
