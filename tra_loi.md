# Trả lời bài S05-P1: Đoán màu chữ trên bảng tin nhà sinh hoạt cộng đồng

## 1 & 2. Bảng dự đoán màu chữ, độ ưu tiên và kết quả đo trên DevTools

| Phần chữ | Dự đoán màu | Quy tắc thắng, điểm (nội tuyến, id, lớp, thẻ) | Đo được | Đúng/Sai |
|---|---|---|---|---|
| 1. Liên kết "Lịch tuần này" | `#1d4e89` | `nav a`, (0, 0, 0, 2) | `rgb(29, 78, 137)` | Đúng |
| 2. Tên nhà sinh hoạt | `#1d4e89` | `p`, (0, 0, 0, 1) | `rgb(29, 78, 137)` | Đúng |
| 3. "Bảng tin tuần 50" | `#7a3b00` | `h1, h2, a` (nhánh `h1`), (0, 0, 0, 1) | `rgb(122, 59, 0)` | Đúng |
| 4. "Thứ Ba..." | `#2f5d34` | `section p`, (0, 0, 0, 2) | `rgb(47, 93, 52)` | Đúng |
| 5. "Thứ Năm..." | `#a1341b` | `.note`, (0, 0, 1, 0) | `rgb(161, 52, 27)` | Đúng |
| 6. "Chủ nhật cắt điện..." | `#6a1b9a` | `#cat-dien`, (0, 1, 0, 0) | `rgb(106, 27, 154)` | Đúng |
| 7. chữ "sơ đồ lối vào" | `#7a3b00` | `h1, h2, a` (nhánh `a`), (0, 0, 0, 1) | `rgb(122, 59, 0)` | Đúng |
| 8. "Liên hệ trực ban..." | `#4a4a4a` | `style="color: #4a4a4a;"` (nội tuyến), (1, 0, 0, 0) | `rgb(74, 74, 74)` | Đúng |
| 9. phần chữ còn lại của đoạn có "sơ đồ lối vào" | `#2f5d34` | `section p`, (0, 0, 0, 2) | `rgb(47, 93, 52)` | Đúng |

> **Ghi chú:**
> - Các mã HEX chuyển sang RGB tương ứng: `#1d4e89` = `rgb(29, 78, 137)`, `#7a3b00` = `rgb(122, 59, 0)`, `#2f5d34` = `rgb(47, 93, 52)`, `#a1341b` = `rgb(161, 52, 27)`, `#6a1b9a` = `rgb(106, 27, 154)`, `#4a4a4a` = `rgb(74, 74, 74)`.
> - Chữ `"sơ đồ lối vào"` (mục 7) là thẻ `<a>` nằm trong `<section><p>`, không lấy màu xanh lá của `section p` vì đã có quy tắc `a` khớp trực tiếp với độ ưu tiên `(0, 0, 0, 1)`.

---

## 3. Khai báo bị trình duyệt bỏ qua

- **Vị trí:** Dòng khai báo `color: #1f4e7;` bên trong quy tắc `h1 { ... }` ở cuối tệp `css/style.css` (dòng 33).
- **Lý do:** Mã màu HEX `#1f4e7` **không hợp lệ** vì chỉ có **5 ký tự** thập lục phân sau dấu `#` (chuẩn CSS chỉ chấp nhận mã HEX 3, 4, 6 hoặc 8 ký tự). Do đó trình duyệt bỏ qua hoàn toàn khai báo này và quay lại dùng quy tắc hợp lệ đứng trước đó là `h1, h2, a { color: #7a3b00; }`.
- **Hiển thị trong ngăn Styles (DevTools):** Khai báo `color: #1f4e7;` bị **gạch ngang** và có **biểu tượng cảnh báo màu vàng (hình tam giác có dấu chấm than)** ở bên cạnh; khi di chuột vào sẽ hiện thông báo *`Invalid property value`*.

---

## 4. Cách sửa ít dòng nhất để mọi `.note` đều có màu `#a1341b` (không dùng `!important`)

Hiện tại có 2 thẻ mang lớp `note` bị ghi đè màu:
1. `<p class="note" id="cat-dien">` bị ghi đè bởi quy tắc `#cat-dien` trong `css/style.css`.
2. `<p class="note" style="color: #4a4a4a;">` trong `<footer>` bị ghi đè bởi CSS nội tuyến.

**Cách sửa ít dòng nhất (chỉ sửa/xóa 2 chỗ):**
1. Trong `css/style.css`: Xóa dòng `color: #6a1b9a;` (hoặc xóa cả khối `#cat-dien { color: #6a1b9a; }`).
2. Trong `bang-tin.html`: Xóa thuộc tính `style="color: #4a4a4a;"` trên thẻ `<p class="note">` trong `<footer>` để còn lại `<p class="note">Liên hệ trực ban: phòng 1, tầng trệt.</p>`.

**Vì sao đổi thứ tự các quy tắc trong tệp CSS là không đủ?**
- Trong CSS, thứ tự xuất hiện (quy tắc viết sau ghi đè quy tắc viết trước) chỉ có tác dụng khi hai quy tắc có **cùng điểm độ ưu tiên (specificity)**.
- Bộ chọn lớp `.note` có độ ưu tiên là `(0, 0, 1, 0)`, thấp hơn cả bộ chọn ID `#cat-dien` có điểm `(0, 1, 0, 0)` và CSS nội tuyến `style="..."` có điểm `(1, 0, 0, 0)`. Vì vậy dù có di chuyển `.note` xuống cuối cùng trong `css/style.css`, nó vẫn luôn thua `#cat-dien` và kiểu nội tuyến.
```[cite: 1, 2, 3]

---

Khi nộp bài, em nhớ kiểm tra lại mã màu trong DevTools một lượt cho khớp với máy của mình, rồi đóng gói đúng tên thư mục `[Tên lớp]_IT104_Session05_P1` theo hướng dẫn nhé!