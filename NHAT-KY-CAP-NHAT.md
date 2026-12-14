# Nhật ký cập nhật · Ca bệnh an toàn

Ghi lại các thay đổi của ứng dụng theo từng phiên bản, mới nhất ở trên.
Mỗi lần cập nhật, hai file `Code.gs` và `Index.html` trong thư mục Drive của dự án được thay bằng bản giống hệt nhánh `main`.
Phiên bản đang chạy hiện ở chân trang ứng dụng.

> Cách cập nhật bản Google Sheet:
> - Chỉ đổi **Index.html**: không cần làm gì. Web app tự đọc bản mới nhất trong thư mục Drive; đóng hẳn tab rồi mở lại link `/exec`.
> - Có đổi **Code.gs**: dán lại Code.gs vào Apps Script (Tiện ích mở rộng › Apps Script), Lưu, rồi Triển khai › Quản lý bản triển khai › Phiên bản mới.

## Ghi nhớ dự án (đọc trước khi làm tiếp)

Phần này để lần sau trò chuyện khỏi nhầm với dự án khác.

**Dự án này là "Chia sẻ ca bệnh" (Ca bệnh an toàn).** Nó hoàn toàn tách biệt với dự án **quầy gọi món**: khác repo GitHub, khác thư mục Drive. Không sửa chéo, không lưu file của dự án này sang dự án kia.

| Thứ | Ở đâu |
|---|---|
| Repo GitHub | `nguyenminhtri3425/chia-se-ca-benh` (công khai). Nhánh chính `main`; nhánh làm việc `claude/nhan-dinh-ai`, gộp vào `main` sau mỗi lần sửa. |
| Bản xem thử trên điện thoại | https://nguyenminhtri3425.github.io/chia-se-ca-benh/ (GitHub Pages, từ `main`) |
| Thư mục Drive | https://drive.google.com/drive/folders/1qV92HwKXdmzVmxhfZVFYWxas0KdqF0Li |
| Trong thư mục Drive có **đúng 3 file** | Sheet "Ca bệnh an toàn – Dữ liệu", `Code.gs`, `Index.html` |
| Bản dùng thật | Link `/exec` của Apps Script gắn với Sheet trên (không ghi link ở đây vì repo công khai). |

**Quy tắc khi cập nhật**
- Sửa xong thì đẩy lên GitHub (`main`) trước.
- Sau đó tải `index.html` lên Drive thành `Index.html`, rồi **xóa ngay bản cũ**, để thư mục luôn chỉ có 1 `Index.html` và 1 `Code.gs`.
- Nếu đổi `Code.gs`: tải lên Drive như trên, bạn dán lại vào Apps Script rồi tạo **Phiên bản mới** khi triển khai.
- Mỗi lần cập nhật đều ghi vào nhật ký này và tăng số phiên bản ở chân trang và trang Giới thiệu.
- Chỉ thử nghiệm bằng **dữ liệu giả**. Sheet nằm trên Gmail cá nhân, không chia sẻ.
- Không đưa mã bí mật (MA_BI_MAT), link `/exec` hay thông tin bệnh nhân lên GitHub.

**Việc còn dở**
- **Ưu tiên:** làm lại app cho người dùng là MKT, theo `skill/viet-bai-ca-benh/SKILL.md`, sau khi chốt vấn đề với bác sĩ.
- Link `/exec` trên Google Sheet: bấm "Tạo ca mới" và "Giới thiệu" không phản hồi (Chrome và Edge). Bản xem thử thì chạy bình thường.
- Đang chờ bạn gửi:
  - danh sách file trong Apps Script;
  - nhật ký chạy `caiDat`;
  - có thấy menu "Ca bệnh an toàn" trong Sheet không;
  - chân trang ghi phiên bản nào, có khung lỗi đỏ không.
- Khi chạy được: kiểm tra Sheet có dữ liệu, có tab VanPhong, có thư mục ChuKy và AnhAnDanh.
- Muốn MR T viết bài trên bản Google Sheet: cần đặt khóa Claude API (xem bảng ở mục 0.3.2).
- Muốn bác sĩ dùng chung bằng tài khoản của bạn: dùng link `/exec` + khóa Claude API của bạn + tab VanPhongChung (mục 0.4.1). Bản demo claude.ai luôn chạy bằng tài khoản của người mở.
- Bản 0.4 đổi Code.gs: cần dán lại Code.gs vào Apps Script và tạo Phiên bản mới thì bài duyệt mới lưu được vào Drive.
- Trên Drive, ngoài 3 tệp chính, app tự tạo các thư mục con ChuKy, AnhAnDanh, BaiDaDuyet. Đó là dữ liệu của app, không phải tệp thừa.

---

## Tài liệu · 14/12/2026 · Xác định lại vấn đề và SKILL.md

Không đổi app.

- Bác sĩ góp ý: *"App không sai, mục đích dùng sai."* Người dùng chính là **team marketing**, không phải bác sĩ. Bác sĩ chỉ cung cấp tư liệu và duyệt chuyên môn.
- Thêm `skill/viet-bai-ca-benh/SKILL.md`, gồm:
  - bảng tổng quan 18 mô hình đã tham khảo (nguồn gốc, ý vay mượn, khâu dùng, đã có hay kế hoạch);
  - ghi chú theo nền tảng (web/báo, Facebook, TikTok/Reels, YouTube, Zalo OA);
  - quy trình 4 khâu: kiểm tra đủ điều kiện → viết → tự phản biện (rubric 8 tiêu chí) → kết quả.
- File viết theo định dạng skill của Claude: nén thư mục rồi tải lên claude.ai để dùng trực tiếp.
- Bước tiếp theo: cafe với bác sĩ để lấy **lý do bài từng bị trả**, thay vào rubric; rồi mới làm lại app cho MKT.

## 0.4.1 · 11/12/2026

**Đổi cả Code.gs và Index.html.** Phải dán lại Code.gs vào Apps Script rồi tạo Phiên bản mới.

**Văn phong chung của đơn vị** (bản Google Sheet)
- Tab mới **VanPhongChung** trong Sheet, do người quản trị sửa. Bác sĩ không sửa được từ app.
- Mỗi dòng có cột Loai = "Quy tắc" hoặc "Bài mẫu":
  - "Quy tắc": một quy tắc mỗi dòng. App tạo sẵn 7 quy tắc kiểu báo chí; sửa, xóa hay thêm tùy ý.
  - "Bài mẫu": dán cả bài vào cột NoiDung, sau khi bỏ tên người bệnh, ngày và bảng duyệt. Dùng tối đa 3 bài, mỗi bài 3.000 ký tự.
- Mọi bài MR T viết qua Sheet đều theo quy chuẩn này. Code.gs tự chèn quy chuẩn vào mỗi lần gọi, chạy trên máy chủ Apps Script bằng khóa API của đơn vị.
- Nếu quy chuẩn mâu thuẫn với văn phong riêng của bác sĩ thì theo quy chuẩn.
- Ô "Gửi cho MR T" ở bước 5 hiện dòng "Áp dụng văn phong chung của đơn vị (n quy tắc, m bài mẫu)".

**Mô hình dùng:** bác sĩ mở link `/exec` và nhập mã bí mật, không cần tài khoản Claude. MR T chạy bằng khóa API của người quản trị, theo văn phong chung.

## 0.4 · 11/12/2026

**Đổi cả Code.gs và Index.html.** Muốn lưu bài vào Drive trên bản Google Sheet thì phải dán lại Code.gs vào Apps Script, rồi Triển khai › Quản lý bản triển khai › Phiên bản mới.

**Bước 2 · Đồng ý**
- Bỏ ô tick riêng "Đồng ý cho AI xử lý ảnh".
- Thay vào đó, mục "Mục đích" (bắt buộc) ghi thêm: bài viết được soạn với sự hỗ trợ của công cụ AI, chỉ dùng ảnh đã che thông tin.

**Bước 5 · MR T viết bài kiểu báo chí**
- Một bài báo hoàn chỉnh, thay cho 3 bản ngắn trước đây:
  - 2 phương án tiêu đề (nút "Dùng tiêu đề này" để đổi);
  - sapo;
  - thân bài 600–900 chữ: mở bài kể ca, điểm đặc biệt, chẩn đoán, phần giáo dục có tiêu đề phụ, điều trị, kết quả, dấu hiệu nên đi khám.
- Không biểu tượng cảm xúc, không hashtag, không tên bệnh viện, máy móc, hotline.
- Nhận định và lời dặn bác sĩ tick được chèn vào giữa bài thành lời trích:
  - BS.Hùng cho biết: “…”
  - BS.Hùng khuyến cáo: “…”
- Tên rút gọn lấy từ ô "Bác sĩ phụ trách" ở bước 1. Ví dụ: "BS.CKII Nguyễn Quốc Hùng" → "BS.Hùng".
- Có bài cũ của bác sĩ thì viết thêm bản "Văn phong bác sĩ", cùng khung bài báo.

**Lưu bài để học văn phong**
- Bấm "Duyệt bài" ở bước 6 là bài tự lưu vào thư viện văn phong của bác sĩ đó. Duyệt lại thì ghi đè, không trùng.
- Bản Google Sheet lưu thêm:
  - tệp `.txt` vào Drive: `BaiDaDuyet/<Tên bác sĩ>/<Mã ca>.txt`;
  - một dòng trong tab VanPhong.
- Thư viện giữ tối đa 30 bài mỗi bác sĩ (trước là 12). MR T dùng 3 bài mới nhất.
- Nút **"Xuất tất cả bài (.txt)"** tải toàn bộ bài của một bác sĩ thành một tệp, để tổng hợp văn phong.

## 0.3.3 · 11/12/2026

Chỉ đổi Index.html.

- Đổi tên trợ lý AI trong giao diện từ "Claude" thành **MR T**. Đổi ở thanh bước, tiêu đề bước 5, các nút, thông báo, trang Giới thiệu và trang pháp lý.
- Vẫn ghi rõ MR T chạy trên mô hình Claude của Anthropic: trang Giới thiệu, mục Công nghệ, mục Quyền riêng tư và bảng giấy phép.
- Giữ nguyên tên kỹ thuật: menu "Đặt khóa Claude API" trong Sheet, "khóa Claude API", "claude.ai".
- Không đổi Code.gs nên không cần dán lại. Lỗi trả về từ Sheet vẫn có thể ghi chữ "Claude".
- Cách dùng đã chọn: viết bài bằng bản demo trên claude.ai (không cần khóa API).

## 0.3.2 · 09/12/2026

Chỉ đổi Index.html.

**Claude ở bước 5 chạy ở đâu**

| Bản | Claude có viết không |
|---|---|
| Demo trên claude.ai | Có, dùng Claude của tài khoản claude.ai. |
| Google Sheet (`/exec`) | Có, **sau khi** đặt khóa Claude API: menu Ca bệnh an toàn › Đặt khóa Claude API. Tốn phí API theo lượt dùng. |
| GitHub Pages | Không. Chỉ có “Tự soạn từ tóm tắt”. |

**Sửa**
- Bấm “Nhờ Claude xử lý” ở bản không có Claude giờ báo rõ lý do và cách bật, thay cho câu chung chung “Claude chưa sẵn sàng”.

## 0.3.1 · 09/12/2026 (bổ sung tài liệu)

- Thêm `README.md` giới thiệu dự án trên GitHub.
- Bật GitHub Pages: bản xem thử mở được trên điện thoại qua link ở trên. Nút "Tự dò chữ trên ảnh" không chạy trên bản này, vì thư viện dò chữ không lưu trên GitHub.
- Thêm phần "Ghi nhớ dự án" vào nhật ký này.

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
