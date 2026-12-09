# Nhật ký cập nhật · Ca bệnh an toàn

Ghi lại các thay đổi của ứng dụng theo từng phiên bản, mới nhất ở trên.
Mỗi lần cập nhật, hai file `Code.gs` và `Index.html` trong thư mục Drive của dự án được thay bằng bản giống hệt nhánh `main`.
Phiên bản đang chạy hiện ở chân trang ứng dụng.

> Cách cập nhật bản Google Sheet:
> - Chỉ đổi **Index.html**: không cần làm gì. Web app tự đọc bản mới nhất trong thư mục Drive; đóng hẳn tab rồi mở lại link `/exec`.
> - Có đổi **Code.gs**: dán lại Code.gs vào Apps Script (Tiện ích mở rộng › Apps Script), Lưu, rồi Triển khai › Quản lý bản triển khai › Phiên bản mới.

---

## 0.3.1 · 09/12/2026

Chỉ đổi Index.html.

**Sửa lỗi**
- Khung báo lỗi màu đỏ không còn hiện cảnh báo vô hại "ResizeObserver loop completed with undelivered notifications".
- Trình chỉnh ảnh và ô ký tên không còn gây vòng lặp đổi kích thước trên điện thoại.
- Trang Giới thiệu, mục miễn trừ trách nhiệm và chân trang cùng ghi phiên bản 0.3.1 (trước đó trang Giới thiệu còn ghi 0.2).

**Đã kiểm tra trên điện thoại** (giả lập iPhone 13 và Pixel 7): trang chủ, hộp điều khoản, trang Giới thiệu mở được, không tràn ngang, không có lỗi JavaScript.

## 0.3 · 08/12/2026

Đổi cả Code.gs và Index.html.

**Tính năng mới**
- **Bước 3 · Ảnh ghép 2 khung:** chọn nhãn "Ảnh ghép 2 khung" (trái | phải hoặc trên / dưới) để tách một tấm có sẵn ảnh trước và sau thành 2 ảnh có nhãn Trước và Sau. Tự tìm khe giữa 2 khung, kéo để chỉnh, có ô đảo thứ tự.
- **Bước 5 · Nhận định và lời dặn:** Claude gợi ý 2–4 nhận định (kèm dấu hiệu làm căn cứ và so với chẩn đoán của bác sĩ) và 3–6 lời dặn. Mặc định không ô nào được tick; chỉ ý bác sĩ tick mới vào bài. Có nút đưa lời dặn đã tick lên thẻ. Đổi lựa chọn sau khi duyệt thì phải duyệt lại.
- **Bước 5 · Văn phong bác sĩ:** dán hoặc tải tệp `.txt` các bài cũ của bác sĩ. Claude viết thêm một bản "Văn phong bác sĩ", học giọng văn mà không chép nội dung. Cảnh báo khi bài cũ còn tên, ngày, mã bệnh nhân.
- **Tab VanPhong trong Sheet:** bài cũ được lưu lên Sheet theo tên bác sĩ, dùng chung trên mọi máy.
- **Trang Giới thiệu:** mục đích, 6 bước, nguyên tắc, nơi lưu dữ liệu, công nghệ. Mở từ trang chủ, chân trang, hoặc ngay trong hộp điều khoản.
- **Code.gs tự đọc Index.html** trong thư mục Drive chứa Sheet. Chỉ cần dán Code.gs một lần.
- **Mở link `/exec` lần đầu** tự tạo các tab và mã bí mật.
- **Chân trang ghi phiên bản** và nơi đang chạy (bản xem thử hay Google Sheet).

**Sửa lỗi**
- Hộp điều khoản che nút Giới thiệu ở trang chủ.
- Hộp điều khoản đè mất hộp nhập mã bí mật, khiến bản Sheet không kết nối được ở lần đầu. Các hộp thoại giờ hiện lần lượt.
- Trình duyệt chặn bộ nhớ trong khung của Google không còn làm app treo lúc khởi động (chờ tối đa 4 giây rồi chạy tiếp).
- Lỗi JavaScript hiện thành khung đỏ ở cuối màn hình để dễ báo lỗi.

## 0.2 · 08/12/2026

- Bước 3: tự dò chữ trên ảnh ngay trên máy (tesseract.js), tự che dòng giống tên, ngày, mã số; thêm mũi tên, khoanh vùng, nhãn chữ, cắt ảnh.
- Thẻ tóm tắt kiểu poster, không logo; 3 khổ 4:5, 1:1, 9:16; tải JPG hoặc PNG.
- Dòng "Nội dung được xác nhận bởi bác sĩ chuyên khoa có chuyên môn" kèm ngày duyệt.
- Trang pháp lý: miễn trừ trách nhiệm, căn cứ pháp lý Việt Nam, giấy phép mã nguồn mở; hộp điều khoản trước khi dùng.
- Giao diện màu Pantone Aqua Splash.

## 0.1 · 08/12/2026

- Web app 6 bước có khóa: tạo ca, đồng ý (tick và ký tay), ảnh ẩn danh trên máy, tóm tắt, Claude viết nháp, bác sĩ duyệt.
- Code.gs lưu vào Google Sheet và Drive, tách hai kho: hồ sơ đồng ý (có danh tính) và gói truyền thông (chỉ mã ca).
