# S07 Bài 04 — Spec còn bỏ ngỏ quyết định (`booking-window.md`)

Thư mục nộp bài **Session 07 — Bài 04** (chỉ duyệt spec, chốt quyết định và sửa spec; **không viết code**).

## Cấu trúc thư mục

- [ex04/docs/team-answers.md](./ex04/docs/team-answers.md): Tài liệu quy tắc nghiệp vụ đã chốt (giữ nguyên làm chuẩn đối chiếu).
- [ex04/docs/specs/booking-window.md](./ex04/docs/specs/booking-window.md): Bản spec **đã được rà soát, chốt toàn bộ điểm bỏ ngỏ và sửa hoàn chỉnh**.
- [spec-review.md](./spec-review.md): Báo cáo đầy đủ gồm:
  1. Bảng tự rà soát chỗ hở trước khi hỏi agent (10 nhóm mục).
  2. Kết quả nhờ agent duyệt ở hội thoại độc lập mới và phần đối chiếu (tìm thêm / bỏ sót / báo dư).
  3. 7 nhóm tình huống chưa có câu trả lời được tự chốt kèm lý do.
  4. Kết quả kiểm tra 2 vòng sau khi giao agent sửa spec và bảng kiểm 6/6 điều đã chốt.
- [ai-log.md](./ai-log.md): Nhật ký giao việc đầy đủ theo mẫu (gồm lời giao nguyên văn của 3 lần làm việc với agent, bảng quyết định đã chốt và chỗ agent làm lệch/tự đoán đã phát hiện & xử lý).
- `evidence/`: Ảnh minh chứng quá trình rà soát, đối chiếu hội thoại độc lập, diff thay đổi spec và bản spec sau khi sửa:
  - `01-spec-goc-va-team-answers.png`: Đối chiếu trực quan bản spec gốc còn lỗ hổng với 6 quy tắc trong `team-answers.md`.
  - `02-hoi-thoai-agent-duyet-spec.png`: Phiên agent duyệt độc lập ở hội thoại mới và bảng đối chiếu chỗ tìm thêm / bỏ sót.
  - `03-diff-thay-doi-spec.png`: Diff đầy đủ giữa bản spec gốc và bản spec sau khi sửa, kèm kiểm chứng 0 từ khóa bỏ ngỏ & không viết code.
  - `04-spec-sau-khi-sua.png`: Toàn văn bản spec cuối cùng đã chốt dứt khoát đủ 5 mục và 10 tiêu chí nghiệm thu.
