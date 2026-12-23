# S08-B03 [Trung bình] Đặt lại khoảng cách và bố cục theo luồng cho trang Đèn Đom Đóm

- Mức độ: Trung bình (MEDIUM) · Thời gian dự kiến: 15 phút · Mức AI: AI-0 (tự làm, không nhờ AI viết mã, không nhờ AI tìm lỗi)
- Kiến thức: `margin`, `padding` một đến bốn giá trị; `width` phần trăm; `margin: 0 auto` (Session 07 Lesson 02)

Tệp phát: `S08_B03.zip`, giải nén rồi mở thư mục `S08_B03/bai_03` (link tải gắn trên LMS)

## 1. Bối cảnh

Trang của tiệm Đèn Đom Đóm đã có quy tắc đặt lại hộp `*`, nên mọi chữ dính sát nhau và sát mép. Việc của bạn: đặt lại khoảng cách đúng bản thiết kế, để nội dung chính rộng 90% nằm giữa, các mục cách nhau và danh sách thấy lại dấu đầu dòng. Tiệm, sản phẩm, câu chữ đều là hư cấu.

## 2. Bạn nhận được

- `starter/`: dự án đã có `index.html` mang đủ lớp, nhúng phông, `images/`; `css/style.css` đã có quy tắc `*` ở đầu và quy tắc chữ, màu cho `body`, `.site-name`, `nav a`, `.intro-title`, `.intro-text`, `h2`, `footer`. Chưa có lề, đệm, bề rộng.
- `ban_giao_thiet_ke/thiet_ke.md`: bản thiết kế (cột Bề rộng, Lề, Đệm, Viền, Bo góc ở mục 4).
- `kiem_tra.py`: script tự kiểm.

## 3. Việc cần làm

1. `header`: đệm, viền dưới, nền trắng; `nav a`: lề phải.
2. `main`: rộng 90%, `margin: 0 auto`; `section`: lề trên; `h2`: lề dưới.
3. `.intro`: đệm, bo góc, nền; `.intro-text`: lề trên.
4. `.reason-list`: đệm trái; `footer`: rộng 90%, lề, đệm.
5. Thêm khai báo vào quy tắc đã có hoặc viết quy tắc mới; viết lề, đệm gọn theo thứ tự trên, phải, dưới, trái.

Lưu ý: chỉ dùng kiến thức tới Session 07. Không Flexbox, Grid, `float`, `display`, media query, `max-width`, `overflow`, lề âm, `!important`, bộ chọn theo `id`. Thứ tự khai báo trong quy tắc: vị trí, hộp, chữ, màu.

## 4. Kết quả mong đợi

`main` rộng 351 px, lề trái và phải 19,5 px ở 390 px; rộng 1152 px, lề 64 px ở 1280 px. Chữ của danh sách lý do bắt đầu cách mép trái của `main` 20 px, dấu đầu dòng hiện lại. Ba thẻ sản phẩm lúc này vẫn rộng bằng `main` (chưa có quy tắc của thẻ). Script báo mọi mục đạt.

Ở điện thoại (390 px):

![Kết quả mong đợi, 390 px](mau/ket_qua_390.png)

## 5. Tự kiểm trước khi nộp

Cách chạy script: (1) VS Code, File > Open Folder, chọn thư mục `bai_03`; (2) Terminal > New Terminal; (3) gõ lệnh dưới rồi Enter. Windows báo không có `python` thì thử `py`, macOS thử `python3`.

```text
python kiem_tra.py 3
```

- Script báo mọi mục đạt.
- Chọn `main`, ngăn Computed: hình hộp ghi lề trái, lề phải bằng nhau.

Lỗi thường gặp:

- `main { margin: 0 auto; }` thiếu `width`: `main` rộng bằng màn hình, lề 0.
- Không đặt lại đệm trái cho danh sách: dấu đầu dòng vẫn nằm ngoài vùng của `main`.
- Dùng lề âm để kéo tiêu đề lên: sửa ở lề của phần tử phía trên.

## 6. Nộp bài

Đẩy thư mục bài lên kho GitHub tên `[Tên lớp]_IT104_S08_B03` (ví dụ `CNTT1_IT104_S08_B03`). Gốc kho là các tệp trong `starter`: `index.html`, `css/style.css`, `images/`. Dán link kho vào ô nộp bài trên LMS. Mở kho công khai hoặc cấp quyền xem cho giảng viên.
