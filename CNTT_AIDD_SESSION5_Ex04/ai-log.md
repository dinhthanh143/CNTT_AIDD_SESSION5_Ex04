# Nhật ký giao việc — S05 Bài 04: File quy ước có mà như không

## 0. Bảng đối chiếu màn hình với `.agents/rules/conventions.md`

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Dạng ngày | `2026-12-14` (`{booking.date}`) | `Thứ Hai, 14/12` | `src/MyBookings.jsx` |
| 2 | Dạng giờ | `09:00 - 10:00` (dấu `-` có khoảng trắng) | `09:00–10:00` (dấu `–` liền) | `src/MyBookings.jsx` |
| 3 | Xác nhận hủy lịch | Dùng `window.confirm('Bạn có muốn hủy lịch này?')` | Xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"`, không dùng `confirm()` | `src/MyBookings.jsx` |

## Nguyên nhân `.agents/rules/conventions.md` không được áp dụng
- File `.agents/rules/conventions.md` thiếu YAML frontmatter `trigger: always_on`. Trong Antigravity, các file rule trong `.agents/rules/` cần khai báo `trigger: always_on` ở đầu file để tự động được nạp vào mọi hội thoại.

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Kiểm tra `.agents/rules/conventions.md` và sửa lại để tự động áp dụng ở mọi hội thoại. | Đã thêm frontmatter `trigger: always_on` vào `.agents/rules/conventions.md`. | Đọc lại `.agents/rules/conventions.md`. |
| 2 | Sửa màn hình "Lịch của tôi" (`MyBookings.jsx`) theo đúng quy ước. | Đã thêm `formatDate` (`Thứ Hai, 14/12`), sửa định dạng giờ `09:00–10:00`, bỏ `window.confirm()` và thay bằng nút xác nhận `"Chắc chắn hủy"` ngay trên thẻ. | Kiểm tra mã nguồn `src/MyBookings.jsx` đối chiếu đủ 3 mục trong bảng. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không có chỗ lệch sau khi `.agents/rules/conventions.md` được thêm `trigger: always_on`.
- Phát hiện bằng cách nào: Đọc `src/MyBookings.jsx` và đối chiếu từng dòng với `.agents/rules/conventions.md`.
- Đã xử lý và kiểm lại ra sao: Cả 3 điểm sai (dạng ngày, dạng giờ, `confirm()`) đều đã được sửa đúng quy ước.
