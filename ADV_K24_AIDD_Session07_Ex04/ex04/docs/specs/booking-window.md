# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ trước cả quý rồi không dùng.

## Phạm vi
- **Làm:**
  - Chỉ cho phép đặt phòng mới trong phạm vi từ **hôm nay** đến hết **ngày thứ 14 kể từ hôm nay**, **tính cả ngày thứ 14** (`hôm nay <= ngày đặt <= hôm nay + 14 ngày`).
  - Từ chối đặt phòng cho **ngày đã qua** (`ngày đặt < hôm nay`) và cho dữ liệu ngày sai định dạng, bị bỏ trống, không tồn tại trên lịch.
  - Kiểm tra và từ chối bắt buộc tại **máy chủ** cho mọi yêu cầu tạo lịch (`POST /api/bookings`), áp dụng đồng nhất cho mọi người dùng và mọi phòng họp.
  - Trả về HTTP `400 Bad Request` kèm lời báo tiếng Việt cụ thể; khi vượt quá 14 ngày, lời báo **ghi rõ ngày xa nhất còn đặt được** theo định dạng `DD/MM/YYYY`.
  - Giữ nguyên toàn bộ lịch đã đặt từ trước, kể cả lịch có ngày xa hơn `hôm nay + 14 ngày`, đồng thời quy định rõ thao tác hủy lịch và đổi giờ trên lịch cũ.
  - Hiển thị dòng gợi ý cố định cạnh ô chọn ngày trên màn Đặt phòng (`"Chỉ đặt được từ hôm nay đến tối đa 14 ngày tới."`, không gắn `min`/`max` chặn cứng theo đồng hồ trình duyệt), luôn gửi yêu cầu tới máy chủ khi bấm Đặt phòng và hiển thị nguyên văn lời báo lỗi tiếng Việt trả về từ máy chủ.
- **Không làm:**
  - Màn quản trị (bao gồm chức năng cấu hình và thay đổi số ngày giới hạn; số ngày cố định là 14).
  - Hạn mức đặt phòng theo người dùng.
  - Duyệt ngoại lệ và miễn áp dụng giới hạn theo vai trò.
  - Chặn khung giờ đã trôi qua trong cùng ngày hôm nay.
  - Đổi ngày cho lịch đã đặt sẵn (hệ thống chỉ hỗ trợ đổi giờ trên cùng một ngày).
  - Lịch kéo dài qua nửa đêm, lịch nhiều ngày liên tiếp và lịch lặp lại định kỳ (mỗi lịch chỉ là một buổi đơn lẻ trong một ngày với `date`, `startTime < endTime`).

## Hành vi
1. **Mốc thời gian và phạm vi đặt trước hợp lệ:**
   - Mốc **"hôm nay"** lấy theo ngày lịch địa phương của máy chủ theo múi giờ Việt Nam (`Asia/Ho_Chi_Minh`, `UTC+7`) tại thời điểm máy chủ tiếp nhận yêu cầu; không dựa vào đồng hồ trình duyệt của người dùng.
   - Phạm vi 14 ngày tính theo **14 ngày lịch liên tiếp** (bao gồm cả cuối tuần và ngày lễ), so sánh ở **mức ngày `YYYY-MM-DD`** (tính đến hết 23:59 của ngày thứ 14, không tính theo `14 × 24 giờ`).
   - Điều kiện ngày hợp lệ khi tạo lịch mới:
     - **Hôm nay** (`ngày đặt == hôm nay`): đặt được.
     - **Từ ngày mai đến hết ngày thứ 14** (`hôm nay + 1 <= ngày đặt <= hôm nay + 14 ngày`, **tính cả ngày thứ 14**): đặt được.
     - **Ngày đã qua** (`ngày đặt < hôm nay`): bị từ chối.
     - **Ngày vượt giới hạn** (`ngày đặt >= hôm nay + 15 ngày`): bị từ chối.
   - *Ví dụ:* Khi hôm nay (giờ Việt Nam) là `01/05/2026` (`2026-05-01`), các ngày đặt được là từ `2026-05-01` đến hết `2026-05-15`; ngày `2026-04-30` và từ `2026-05-16` trở đi đều bị từ chối.

2. **Kiểm tra bắt buộc tại máy chủ và phản hồi lỗi:**
   - Máy chủ bắt buộc kiểm tra điều kiện ngày cho mọi yêu cầu tạo lịch (`POST /api/bookings`), áp dụng đồng nhất cho mọi người dùng, mọi phòng họp và mọi kênh gọi API, thực hiện trước khi kiểm tra trùng giờ (`409`) và lưu bản ghi.
   - Khi vi phạm điều kiện ngày, máy chủ không lưu và không thay đổi dữ liệu, đồng thời trả về **HTTP `400 Bad Request`** với thân JSON `{ "error": "<lời báo>" }`:
     - **Ngày đặt vượt quá 14 ngày** (`ngày đặt > hôm nay + 14 ngày`):
       `"Chỉ được đặt phòng xa nhất đến ngày DD/MM/YYYY (tối đa 14 ngày kể từ hôm nay)."`
       *(trong đó `DD/MM/YYYY` là ngày `hôm nay + 14 ngày` theo giờ Việt Nam, ghi đủ 2 chữ số ngày, 2 chữ số tháng, 4 chữ số năm).*
     - **Ngày đặt là ngày đã qua** (`ngày đặt < hôm nay`):
       `"Không thể đặt phòng cho ngày đã qua."`
     - **Ngày sai định dạng `YYYY-MM-DD`, bị bỏ trống, sai kiểu dữ liệu, không tồn tại trên lịch** (ví dụ `2026-02-30`):
       `"Ngày đặt phòng không hợp lệ."`
     - **Đổi giờ cho lịch thuộc ngày đã qua** (`ngày của lịch < hôm nay`):
       `"Không thể đổi giờ cho lịch thuộc ngày đã qua."`

3. **Lịch đã đặt từ trước:**
   - Toàn bộ lịch đã tạo trước khi áp dụng quy tắc này đều được **giữ nguyên**, không bị hủy tự động, kể cả lịch có ngày xa hơn `hôm nay + 14 ngày`.

4. **Màn Đặt phòng:**
   - Hiển thị dòng gợi ý cố định cạnh ô chọn ngày: `"Chỉ đặt được từ hôm nay đến tối đa 14 ngày tới."`.
   - Ô chọn ngày không gắn thuộc tính `min`/`max` chặn cứng theo đồng hồ trình duyệt; khi người dùng bấm Đặt phòng, màn Đặt phòng luôn gửi yêu cầu tới máy chủ để kiểm tra và hiển thị nguyên văn nội dung trường `error` tiếng Việt trả về từ máy chủ khi yêu cầu bị từ chối.

## Trường hợp biên
- **Ngày biên thứ 14 và ngày thứ 15:** Tính cả ngày thứ 14 (`hôm nay + 14 ngày` được phép đặt đến hết 23:59 giờ Việt Nam). Từ ngày thứ 15 (`hôm nay + 15 ngày`) trở đi, máy chủ từ chối với HTTP `400` và ghi rõ ngày thứ 14 theo định dạng `DD/MM/YYYY` trong lời báo.
- **Đặt cho ngày hôm nay với khung giờ đã trôi qua:** Quy tắc chỉ kiểm tra ở mức ngày (`YYYY-MM-DD`). Yêu cầu đặt phòng cho ngày hôm nay luôn vượt qua bước kiểm tra giới hạn ngày, kể cả khi giờ bắt đầu nhỏ hơn giờ hiện tại trong ngày.
- **Vắt qua cuối tháng và cuối năm:** Khi `hôm nay + 14 ngày` sang tháng kế tiếp (ví dụ hôm nay `20/02/2026` → ngày xa nhất `06/03/2026`) và sang năm kế tiếp (ví dụ hôm nay `25/12/2026` → ngày xa nhất `08/01/2027`), lời báo phải hiển thị chính xác ngày dương lịch với đủ 4 chữ số năm `DD/MM/YYYY`.
- **Khung `00:00–06:59` sáng giờ Việt Nam, giao ngày `23:59 → 00:00` và sai lệch đồng hồ trình duyệt:** Máy chủ luôn lấy mốc "hôm nay" theo múi giờ `Asia/Ho_Chi_Minh` (`UTC+7`) tại thời điểm nhận yêu cầu. Trong khung `00:00–06:59` sáng giờ Việt Nam, mốc "hôm nay" không bị lùi 1 ngày theo UTC. Khi người dùng mở màn Đặt phòng lúc `23:59` nhưng gửi yêu cầu sau `00:00`, máy chủ áp dụng mốc ngày mới; khi thiết bị người dùng chỉnh sai đồng hồ hệ thống, màn Đặt phòng không khóa nhầm ô chọn ngày theo đồng hồ trình duyệt mà vẫn gửi yêu cầu để máy chủ quyết định theo giờ máy chủ.
- **Gọi thẳng API máy chủ và dữ liệu ngày không hợp lệ:** Mọi yêu cầu gửi trực tiếp tới `POST /api/bookings` bỏ qua màn Đặt phòng với ngày quá 14 ngày, ngày đã qua, chuỗi sai định dạng `YYYY-MM-DD`, bị bỏ trống, sai kiểu dữ liệu, ngày không tồn tại trên lịch (`2026-02-30`, `2026-13-01`) đều bị máy chủ từ chối bằng HTTP `400` và không tạo bản ghi.
- **Hủy và đổi giờ lịch đã đặt từ trước:**
  - Hủy lịch đã đặt từ trước (kể cả lịch có ngày xa hơn `hôm nay + 14 ngày`) được phép thực hiện bình thường.
  - Đổi giờ (không đổi ngày) cho lịch đã đặt từ trước có `ngày >= hôm nay` (kể cả lịch có `ngày > hôm nay + 14 ngày` đang được giữ nguyên) được phép thực hiện, vẫn áp dụng đầy đủ kiểm tra khung giờ hợp lệ (`startTime < endTime`) và không trùng phòng (`409`).
  - Đổi giờ cho lịch thuộc ngày đã qua (`ngày < hôm nay`) bị máy chủ từ chối bằng HTTP `400` với thông điệp `"Không thể đổi giờ cho lịch thuộc ngày đã qua."`.

## Tiêu chí nghiệm thu
1. **Đặt ngày hôm nay thành công:** Đặt phòng với `date = hôm nay` (theo `Asia/Ho_Chi_Minh`) qua màn Đặt phòng và qua `POST /api/bookings` đều tạo lịch thành công và lưu bản ghi, kể cả khi giờ bắt đầu đã trôi qua trong ngày hôm nay.
2. **Đặt đúng ngày thứ 14 thành công:** Đặt phòng với `date = hôm nay + 14 ngày` (tính theo 14 ngày lịch liên tiếp, gồm cuối tuần và ngày lễ) tạo lịch thành công và lưu bản ghi.
3. **Đặt từ ngày thứ 15 trở đi bị từ chối và ghi rõ ngày xa nhất:** Đặt phòng với `date = hôm nay + 15 ngày` (và các ngày xa hơn) bị máy chủ từ chối với HTTP `400`, không lưu bản ghi, trả về `{ "error": "Chỉ được đặt phòng xa nhất đến ngày DD/MM/YYYY (tối đa 14 ngày kể từ hôm nay)." }` có đúng ngày `hôm nay + 14 ngày` theo định dạng `DD/MM/YYYY` (gồm cả ca vắt qua cuối tháng và cuối năm); màn Đặt phòng hiển thị nguyên văn lời báo này khi nhận phản hồi lỗi từ máy chủ.
4. **Đặt ngày đã qua bị từ chối:** Đặt phòng với `date = hôm nay - 1 ngày` (và các ngày cũ hơn) bị máy chủ từ chối với HTTP `400`, không lưu bản ghi, trả về `{ "error": "Không thể đặt phòng cho ngày đã qua." }`; màn Đặt phòng hiển thị nguyên văn lời báo này khi nhận phản hồi lỗi từ máy chủ.
5. **Chặn bắt buộc tại máy chủ khi gọi API trực tiếp:** Gửi trực tiếp `POST /api/bookings` không qua màn Đặt phòng (kể cả khi trình duyệt chỉnh sai đồng hồ) với ngày quá 14 ngày, ngày đã qua, chuỗi sai định dạng `YYYY-MM-DD`, bị bỏ trống, và ngày không tồn tại (`2026-02-30`) đều bị máy chủ từ chối bằng HTTP `400`, không tạo bản ghi; các ca ngày sai định dạng, bị bỏ trống và không tồn tại trả về `{ "error": "Ngày đặt phòng không hợp lệ." }`.
6. **Tính đúng mốc ngày theo múi giờ Việt Nam (`Asia/Ho_Chi_Minh`):** Trong khung `00:00–06:59` sáng giờ Việt Nam và ngay sau mốc giao ngày `00:00`, máy chủ tính đúng `hôm nay` và `hôm nay + 14 ngày` theo `UTC+7`, không bị lệch lùi 1 ngày theo UTC.
7. **Giữ nguyên lịch đã đặt từ trước vượt 14 ngày:** Các lịch đã tồn tại trong hệ thống có ngày xa hơn `hôm nay + 14 ngày` vẫn còn nguyên sau khi áp dụng quy tắc, không bị xóa và không bị hủy tự động.
8. **Hủy và đổi giờ lịch cũ đúng quy tắc:**
   - Hủy một lịch đã đặt từ trước có `ngày > hôm nay + 14 ngày` thực hiện thành công.
   - Đổi giờ (giữ nguyên ngày) một lịch có `ngày >= hôm nay` (gồm cả lịch cũ có `ngày > hôm nay + 14 ngày`) sang khung giờ hợp lệ không trùng phòng thực hiện thành công.
   - Đổi giờ một lịch thuộc ngày đã qua (`ngày < hôm nay`) bị máy chủ từ chối với HTTP `400`, dữ liệu lịch không thay đổi, trả về `{ "error": "Không thể đổi giờ cho lịch thuộc ngày đã qua." }`.
9. **Áp dụng đồng nhất và không có màn quản trị:** Giới hạn 14 ngày áp dụng giống nhau cho mọi người dùng và mọi phòng họp; hệ thống không có màn quản trị, không có giao diện và không có API để cấu hình thay đổi số ngày giới hạn.
10. **Hiển thị gợi ý và gửi yêu cầu trên màn Đặt phòng:** Cạnh ô chọn ngày trên màn Đặt phòng hiển thị đúng dòng gợi ý cố định `"Chỉ đặt được từ hôm nay đến tối đa 14 ngày tới."` và ô chọn ngày không gắn `min`/`max` chặn cứng theo đồng hồ trình duyệt; khi bấm Đặt phòng với ngày quá 14 ngày và ngày đã qua (kể cả khi đồng hồ trình duyệt bị lệch), form vẫn gửi yêu cầu tới máy chủ và hiển thị nguyên văn lời báo lỗi tiếng Việt trả về từ máy chủ, không bị thông báo mặc định của trình duyệt che mất.
