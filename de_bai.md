## S4. Trang chợ phiên làng gốm

- Mức: Sáng tạo (nâng cao, bắt buộc khi được giao)
- Mức AI: AI-0
- Kiến thức: cả bốn lesson của buổi

**Bối cảnh.** Làng gốm Đất Nung họp chợ phiên sáng Chủ nhật đầu tháng. Ban quản lý chợ muốn trang giới thiệu mang màu đất nung và men lam của làng, giá từng gian hàng dễ thấy, chữ đẹp mà khách ở xa mở bằng điện thoại vẫn nhanh. Trang hiện chỉ có nội dung, chưa có kiểu nào.

**Giao diện tham khảo.** Một cách làm đạt yêu cầu, bạn không cần làm giống; chép lại thiết kế trong ảnh không được tính là bài của bạn. Thanh trên cùng của ảnh là tên tab.

Ở điện thoại (390 px):

![Giao diện tham khảo S4, 390 px](mau/tham_khao_390.png)

Ở máy tính (1280 px):

![Giao diện tham khảo S4, 1280 px](mau/tham_khao_1280.png)

**Yêu cầu.** Tự thiết kế giao diện chữ và màu cho `starter/index.html` (nội dung giữ nguyên, được thêm `class`). Trước khi viết mã, ghi thiết kế vào `thiet_ke.md`. Ràng buộc tối thiểu:

- Google Fonts: tối đa hai họ có chữ tiếng Việt, chỉ nhúng độ đậm dùng, thẻ `link` trước dòng nối CSS; mọi `font-family` có dự phòng và họ chung.
- Ít nhất bốn màu ghi HEX; mọi chữ đạt tương phản từ 4,5 : 1; liên kết trong bài vẫn nhận ra được.
- Ít nhất hai lớp tự đặt theo vai trò, một nhóm bộ chọn, một bộ chọn hậu duệ; không id, không `!important`, không nội tuyến.

Tệp phát: `S4.zip` (link sẽ gắn trên LMS).

**Đầu vào.** `starter/index.html`, `starter/css/style.css`.

**Đầu ra.** Hai tệp đã sửa và `thiet_ke.md` gồm: bảng màu (vai trò, HEX, tỷ lệ đo được); bảng chữ (phần tử, họ, độ đậm, cỡ); bảng quy tắc (bộ chọn, phần tử khớp); bảng tự kiểm ít nhất 5 dòng, mỗi dòng ghi công cụ và kết quả thật. Số tệp phông đo được không bằng số độ đậm (Google chia mỗi phông thành nhiều tệp theo bảng chữ): ghi số bạn đo, không chép ví dụ. Ví dụ một dòng tự kiểm:

| Điều cần kiểm | Công cụ | Kết quả |
|---|---|---|
| Không độ đậm nào thiếu tệp phông | Network (lọc Font), Rendered Fonts của giá | 2 họ, 9 tệp phông; giá vẽ bằng phông web đã nhúng độ đậm 600 |

**Cách chấm.** Theo mục Tiêu chí chấm của bài trên trang bài tập (100 điểm: thiết kế trước khi viết mã 20, ràng buộc tối thiểu của đề 30, chọn đúng theo ý nghĩa 25, chuẩn và hiển thị 15, quy ước mã và nộp bài 10); giảng viên chạy thêm bộ kiểm không công bố.
