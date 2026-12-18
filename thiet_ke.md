# Thiết kế giao diện - Chợ phiên làng gốm Đất Nung

## Ý tưởng

Giao diện lấy cảm hứng từ vải phủ bàn chợ, tranh men lam và tem giá gốm. Nền `#FFF9F0` tạo cảm giác giấy gói; tiêu đề màu nâu đất nung `#8A321F`; các nhãn giá dùng xanh men lam `#145DA0` để dễ quét bằng mắt. Nav và footer dùng nền kem, nổi nhẹ bằng đường kẻ gạch/lam.

## Bảng màu

| Vai trò | HEX | Tỷ lệ đo được |
|---|---|---|
| Nền trang | `#FFF9F0` | Nền sáng dùng làm nền |
| Nền nội dung | `#FFFFFF` | Nền sáng dùng làm nền |
| Tiêu đề, chữ chính | `#8A321F` | 7.72:1 trên `#FFF9F0` |
| Chữ nội dung | `#312C28` | 11.82:1 trên `#FFF9F0` |
| Liên kết và giá | `#145DA0` | 6.60:1 trên `#FFFFFF` |
| Liên kết khi rê chuột | `#0B3F70` | 10.10:1 trên `#FFFFFF` |
| Viền trang trí | `#D8C3A5` | Đường kẻ trang trí, không dùng làm chữ |

## Bảng chữ

| Phần tử | Họ | Độ đậm | Cỡ |
|---|---|---|---|
| `header`, nav, đoạn văn, danh sách, footer | Noto Sans | 400 | 16-18 px |
| Liên kết nav | Noto Sans | 700 | 15-16 px |
| Giá gian hàng | Noto Sans | 700 | 17-19 px |
| `h1`, `h2`, tên gian, tên thương hiệu header | Merriweather | 700 | 30-54 px / 24-32 px |

## Bảng quy tắc

| Bộ chọn | Phần tử khớp |
|---|---|
| `.masthead` | Phần header tên làng |
| `.main-nav a` | Liên kết điều hướng trong nav |
| `.main-content` | Khung nội dung chính |
| `.market-section` | Ba section trang chợ |
| `.stall-card` | Mỗi article gian hàng |
| `.price-line` | Ba dòng giá |
| `.market-grid` | Nhóm ba article gian hàng |
| `main > h1` | Tiêu đề h1 trực tiếp trong main |
| `.market-section h2` | Tiêu đề h2 trong section |
| `.stall-card p` | Đoạn văn hậu duệ trong article |

## Tự kiểm

| Điều cần kiểm | Công cụ | Kết quả |
|---|---|---|
| Độ tương phản chữ chính | Công thức HEX tính bằng Python | `#8A321F` trên `#FFF9F0`: 7.72:1 |
| Độ tương phản chữ nội dung | Công thức HEX tính bằng Python | `#312C28` trên `#FFF9F0`: 11.82:1 |
| Độ tương phản liên kết và giá | Công thức HEX tính bằng Python | `#145DA0` trên `#FFFFFF`: 6.60:1 |
| Hai họ phông Google, chỉ độ đậm dùng | DevTools Network (bộ lọc Font) sau khi chạy trang | Cần ghi kết quả số tệp thực tế sau lần kiểm |
| Hiển thị mobile | DevTools Responsive 390 px | Cần xác nhận không tràn ngang |
| Hiển thị desktop | DevTools Responsive 1280 px | Cần xác nhận bố cục cân đối |
