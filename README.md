# Ca bệnh an toàn

Ứng dụng web cho bác sĩ chia sẻ ca bệnh lên mạng xã hội cho mục đích **giáo dục sức khỏe**: có đồng ý của người bệnh, ảnh đã ẩn danh, nội dung do bác sĩ duyệt.

- **Xem thử trên điện thoại hoặc máy tính:** https://nguyenminhtri3425.github.io/chia-se-ca-benh/
  - Bản xem thử chỉ lưu dữ liệu trong trình duyệt của máy đang dùng, không gửi lên đâu cả.
- **Bản dùng thật:** chạy trên Google Sheet bằng Apps Script. Xem [Hướng dẫn cài đặt](HUONG-DAN-CAI-DAT.md).
- **Skill viết bài ca bệnh (bảng tổng quan mô hình, quy trình tự phản biện):** [skill/viet-bai-ca-benh/SKILL.md](skill/viet-bai-ca-benh/SKILL.md)
- **Phiên bản hiện tại:** 0.4.1 · 11/12/2026. Xem [Nhật ký cập nhật](NHAT-KY-CAP-NHAT.md).

![Thẻ tóm tắt mẫu](the-mau.png)

## 6 bước, bước trước xong mới mở bước sau

1. **Tạo ca:** mã ca, chuyên khoa, bác sĩ phụ trách.
2. **Đồng ý:** người bệnh tự tick từng mục và ký tay trên máy.
3. **Ảnh và ẩn danh:**
   - Che thông tin ngay trên máy; có thể tự dò chữ trên ảnh.
   - Thêm mũi tên, khoanh vùng, cắt ảnh.
   - Tách ảnh ghép 2 khung thành Trước và Sau.
4. **Tóm tắt:** bệnh sử, chẩn đoán, điều trị, kết quả.
5. **MR T viết nháp** (trợ lý AI chạy trên Claude của Anthropic):
   - MR T gợi ý nhận định và lời dặn; chỉ ý bác sĩ tick mới được dùng.
   - Có thể viết theo văn phong các bài cũ của bác sĩ.
6. **Bác sĩ duyệt:** xuất bài viết và thẻ tóm tắt (4:5, 1:1, 9:16).

## Cấu trúc thư mục

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Toàn bộ ứng dụng trong một file HTML. Trên Google Sheet, file này tên là `Index.html` trong thư mục Drive. |
| `apps-script/Code.gs` | Mã Apps Script. Lưu vào Google Sheet và Drive, tách hai kho: hồ sơ đồng ý (có danh tính) và gói truyền thông (chỉ mã ca). |
| `HUONG-DAN-CAI-DAT.md` | Cài lên Google Sheet từng bước. |
| `NHAT-KY-CAP-NHAT.md` | Các thay đổi qua từng phiên bản. |
| `THIRD-PARTY-NOTICES.md` | Giấy phép thư viện mã nguồn mở (tesseract.js và các thư viện khác). |
| `tess/lay-thu-vien.sh` | Tải thư viện dò chữ về thư mục `tess/` (không lưu trên GitHub). |

## Nguyên tắc

- Ảnh được ẩn danh **trên máy** trước khi lưu hay gửi đi.
- Claude chỉ nhận ảnh đã ẩn danh, và chỉ khi người bệnh cho phép.
- Claude không chẩn đoán. Bác sĩ duyệt và chịu trách nhiệm toàn bộ nội dung.
- Chỉ thử nghiệm bằng **dữ liệu giả**. Không đưa thông tin bệnh nhân thật lên GitHub.

## Lưu ý

Đây là công cụ hỗ trợ truyền thông, không thay thế ý kiến chuyên môn. Xem trang **Pháp lý** trong ứng dụng để biết miễn trừ trách nhiệm và căn cứ pháp lý (Luật BVDLCN 91/2025, NĐ 356/2025, Luật KBCB 15/2023, BLDS Điều 32).
