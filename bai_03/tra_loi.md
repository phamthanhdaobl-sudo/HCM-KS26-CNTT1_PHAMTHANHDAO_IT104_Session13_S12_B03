# BÀI LÀM S12-B03 – GÓC PHÍM CHUỘT

## Thông tin sinh viên

- Họ và tên: Phạm Thành Đạo
- Lớp: HCM-KS26-CNTT1
- Môn học: IT104 – Phát triển giao diện web
- Bài thực hành: S12-B03 – Phần đầu trang xếp dọc và vùng chạm 44 px
- Ngày thực hiện: 29/12/2026

## 1. Mục tiêu

Hoàn thiện phần đầu trang theo khung điện thoại (quy tắc gốc, mobile-first): logo, thanh điều hướng và liên kết Giỏ hàng được xếp thành ba khối theo chiều dọc. Bốn liên kết menu và liên kết Giỏ hàng có vùng chạm cao tối thiểu 44 px.

## 2. Thông số thiết kế đầy đủ của khung điện thoại

| Thành phần | Bộ chọn | Bố cục | Hộp và khoảng cách | Chữ và màu |
|---|---|---|---|---|
| Ảnh | `img` | Không đặt Flexbox | `max-width: 100%`; `height: auto` | Giữ nguyên kiểu chữ mặc định của ảnh |
| Phần đầu trang | `.site-header` | `display: flex`; `flex-direction: column`; `gap: 12px` | `padding: 12px 16px`; `border-bottom: 1px solid #d6dce5` | `background-color: #ffffff` |
| Danh sách menu | `.main-nav ul` | `display: flex`; `flex-direction: column`; `gap: 4px` | `margin: 0`; `padding: 0`; `list-style: none` | Giữ kiểu chữ kế thừa |
| Liên kết menu | `.main-nav a` | `display: block` | `padding: 10px 12px`; `border-radius: 8px` | `font-weight: 700`; `text-decoration: none`; `color: #1d4ed8`; `background-color: #e8eefc` |
| Giỏ hàng | `.cart-link` | `display: block` | `padding: 10px 16px`; `border-radius: 8px` | `font-weight: 700`; `text-align: center`; `text-decoration: none`; `color: #1b2230`; `background-color: #ffb020` |
| Nội dung chính | `main` | Không đặt Flexbox trong quy tắc gốc | `padding: 16px` | Giữ kiểu chữ và màu kế thừa |
| Khung lọc | `.filter-panel` | `display: none` | `padding: 16px`; `border: 1px solid #d6dce5`; `border-radius: 12px` | `background-color: #ffffff` |
| Lưới sản phẩm | `.product-grid` | `display: flex`; `flex-wrap: wrap`; `gap: 16px` | Không đặt padding, margin hoặc kích thước cố định cho lưới | Giữ kiểu chữ và màu kế thừa |
| Thẻ sản phẩm | `.product-card` | `flex: 1 1 100%` | `padding: 12px`; `border: 1px solid #d6dce5`; `border-radius: 12px` | `background-color: #ffffff` |
| Nút Thêm vào giỏ | `.add-link` | `display: block` | `padding: 10px 16px`; `border-radius: 8px` | `font-weight: 700`; `text-align: center`; `text-decoration: none`; `color: #ffffff`; `background-color: #1d4ed8` |

## 3. Các quy tắc CSS triển khai trong bài S12-B03

Các quy tắc dưới đây được đặt ở cuối `starter/css/style.css`, bên ngoài mọi khối `@media` để áp dụng làm bố cục gốc cho điện thoại.

### 3.1. Phần đầu trang – `.site-header`

- Bật Flexbox bằng `display: flex`.
- Xếp các phần tử con theo chiều dọc bằng `flex-direction: column`.
- Tạo khoảng cách 12 px giữa logo, menu và Giỏ hàng bằng `gap: 12px`.
- Đặt đệm trên dưới 12 px và trái phải 16 px bằng `padding: 12px 16px`.
- Tạo viền dưới 1 px, nét liền, màu `#d6dce5`.
- Đặt nền trắng `#ffffff`.

### 3.2. Danh sách menu – `.main-nav ul`

- Bật Flexbox bằng `display: flex`.
- Xếp bốn mục menu theo chiều dọc bằng `flex-direction: column`.
- Tạo khoảng cách 4 px giữa các mục bằng `gap: 4px`.
- Xóa lề mặc định bằng `margin: 0`.
- Xóa đệm mặc định bằng `padding: 0`.
- Bỏ dấu đầu dòng bằng `list-style: none`.

### 3.3. Liên kết menu – `.main-nav a`

- Đổi liên kết từ phần tử nội tuyến thành phần tử khối bằng `display: block` để vùng bấm nhận đủ đệm trên và dưới.
- Đặt đệm trên dưới 10 px, trái phải 12 px bằng `padding: 10px 12px`.
- Bo góc 8 px bằng `border-radius: 8px`.
- Dùng chữ đậm 700 bằng `font-weight: 700`.
- Bỏ gạch chân bằng `text-decoration: none`.
- Dùng chữ xanh điện `#1d4ed8` trên nền xanh nhạt `#e8eefc`.

### 3.4. Liên kết Giỏ hàng – `.cart-link`

- Đặt liên kết ở dạng khối bằng `display: block`.
- Đặt đệm trên dưới 10 px, trái phải 16 px bằng `padding: 10px 16px`.
- Bo góc 8 px bằng `border-radius: 8px`.
- Dùng chữ đậm 700 bằng `font-weight: 700`.
- Căn giữa chữ bằng `text-align: center`.
- Bỏ gạch chân bằng `text-decoration: none`.
- Dùng chữ chính `#1b2230` trên nền cam `#ffb020`.

## 4. Tính toán vùng chạm

Cỡ chữ thân trang là `1rem = 16px`; `line-height: 1.6` nên chiều cao dòng là:

`16 × 1.6 = 25.6px`

Liên kết menu có đệm trên và dưới 10 px:

`10 + 25.6 + 10 = 45.6px`

Liên kết Giỏ hàng cũng có đệm trên và dưới 10 px:

`10 + 25.6 + 10 = 45.6px`

Kết quả: vùng chạm của mỗi liên kết menu và liên kết Giỏ hàng cao 45,6 px, lớn hơn mức tối thiểu 44 px.

## 5. Kết quả bố cục mong đợi ở khung nhìn 390 px

1. Phần đầu trang là hộp Flexbox xếp dọc.
2. Logo, thanh menu và Giỏ hàng nằm thành ba khối theo thứ tự từ trên xuống.
3. Bốn liên kết menu nằm thành bốn hàng riêng biệt.
4. Mỗi liên kết menu hiển thị dạng khối và chiếm bề ngang khả dụng của vùng menu.
5. Mỗi liên kết menu cao 45,6 px.
6. Liên kết Giỏ hàng cao 45,6 px.
7. Khoảng cách giữa ba khối đầu trang là 12 px; khoảng cách giữa các mục menu là 4 px.
8. Phần đầu trang có chiều cao xấp xỉ 321 px theo kết quả mẫu của đề bài.
9. Không đặt `width` hoặc `position` cho các khối thuộc phần đầu trang.

## 6. Kiểm tra trước khi nộp

- Tệp CSS được bổ sung ở cuối tệp, không sửa bộ nhận diện và quy tắc ảnh có sẵn.
- Bốn bộ chọn được triển khai: `.site-header`, `.main-nav ul`, `.main-nav a`, `.cart-link`.
- Các quy tắc là quy tắc gốc, nằm ngoài `@media`.
- Không khai báo `width` hoặc `position` cho các khối phần đầu trang.
- Lệnh tự kiểm cho phần 2: `python3 kiem_tra.py 2`.
- Kiểm tra HTML: mở `starter/index.html` bằng W3C Nu HTML Checker ở chế độ tải tệp lên.
- Kiểm tra CSS: mở `starter/css/style.css` bằng W3C CSS Validation Service ở chế độ tải tệp lên.
- Kiểm tra trực quan: bật chế độ thiết bị 390 px, chọn một liên kết menu trong Elements và xác nhận kích thước vùng bấm; trang không xuất hiện thanh cuộn ngang.

## 7. Tệp đã cập nhật

- `starter/css/style.css`: bổ sung bốn quy tắc CSS cho phần đầu trang và vùng chạm.
- `starter/index.html`: giữ nguyên nội dung và cấu trúc được phát.
- `starter/images/`: giữ nguyên tám ảnh sản phẩm được phát.
