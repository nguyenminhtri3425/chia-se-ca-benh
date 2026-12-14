---
name: chia-se-ca-benh
description: Biến một ca bệnh (đã có đồng ý, ảnh đã ẩn danh) thành bài đăng giáo dục sức khỏe cho bệnh viện theo style của team marketing. Kiểm tra ca đủ điều kiện lên bài chưa, viết hook – bố cục – hình ảnh theo từng nền tảng, rồi tự phản biện và viết lại trước khi trình duyệt. Dùng khi người dùng gửi tư liệu ca bệnh (ảnh, chẩn đoán, điều trị, kết quả, lời bác sĩ) và muốn có bài fanpage, bài báo, kịch bản video ngắn.
---

# Chia sẻ ca bệnh · bảng tổng quan mô hình và quy trình viết bài

> Phiên bản 0.1 · 14/12/2026 · dự án **Chia sẻ ca bệnh** (repo `chia-se-ca-benh`). Không dùng chung với dự án quầy gọi món.

## 0. Bài học xác định vấn đề

Bản app 0.1–0.4.1 giả định **bác sĩ tự viết bài**. Góp ý của bác sĩ khi xem app: *"App không sai, mục đích dùng sai."*

| | Trước | Sau khi xác định lại |
|---|---|---|
| Người dùng chính | Bác sĩ | **Team marketing (MKT)** |
| Bác sĩ làm gì | Tự viết, tự đăng | Cung cấp tư liệu ca và **duyệt chuyên môn** |
| Việc khó nhất | Viết bài | Kiểm tra đủ điều kiện, viết cho thu hút, **tự phản biện** trước khi trình |
| Chạy bằng gì | Khóa API, nhiều người dùng | Tài khoản Claude của chính MKT |

Nguyên tắc rút ra: **xác định vấn đề và người dùng trước, rồi mới code.**

---

## 1. Bảng tổng quan các mô hình đã vay mượn

Cột "Trạng thái": **Có** = đã có trong app 0.4.1 · **Kế hoạch** = đưa vào bản làm lại cho MKT.

| # | Mô hình | Lĩnh vực gốc | Vay mượn ý gì | Dùng ở khâu | Trạng thái |
|---|---|---|---|---|---|
| 1 | Jobs To Be Done, hỏi "5 lần tại sao" | Thiết kế sản phẩm | Hỏi người dùng thật cần "thuê" công cụ làm việc gì; đào tới nguyên nhân gốc | Xác định vấn đề | Kế hoạch (bài học ở mục 0) |
| 2 | Definition of Ready | Agile / Scrum | Một ca chỉ được viết khi đủ điều kiện; thiếu gì phải nói rõ | Khâu 1 · Kiểm tra | Kế hoạch (app có khóa 6 bước gần giống) |
| 3 | Đồng ý có hiểu biết | Y đức, pháp lý Việt Nam (Luật BVDLCN 91/2025, NĐ 356/2025, Luật KBCB 15/2023, BLDS Điều 32) | Người bệnh tick từng phạm vi: loại ảnh, trước–sau, kênh, thời hạn, quyền rút lại; có chữ ký | Khâu 1 | Có |
| 4 | Ẩn danh hóa theo danh mục định danh | Bảo vệ dữ liệu y tế (kiểu danh mục 18 định danh của HIPAA Safe Harbor) | Che tên, ngày, mã hồ sơ, khuôn mặt, logo; tự dò chữ trên ảnh | Khâu 1 | Có |
| 5 | Kim tự tháp ngược + 5W1H | Báo chí | Sapo nêu ý chính; thân bài đủ ai, gì, khi nào, ở đâu, vì sao, thế nào | Khâu 2 · Viết | Có |
| 6 | Hành trình người bệnh | Kể chuyện (rút gọn từ "hành trình người hùng") | Vấn đề → bị bỏ sót → phát hiện → điều trị → kết quả → bài học | Khâu 2 | Có (khung 9 phần lấy từ bài mẫu của MKT) |
| 7 | Mẫu hook | Copywriting mạng xã hội | Khoảng trống tò mò, trước–sau, con số hoặc thời gian ("20 năm…"), nghịch lý ("không đau cổ mà bệnh ở cổ") | Khâu 2 · Tiêu đề, câu mở | Có 2 tiêu đề; Kế hoạch: 5 hook theo nền tảng |
| 8 | AIDA, PAS | Copywriting | Chú ý → Quan tâm → Mong muốn → Hành động; Vấn đề → Khuấy động → Giải pháp. **Bỏ phần "Hành động" kiểu bán hàng**, thay bằng "dấu hiệu nên đi khám" | Khâu 2 · Bài fanpage | Kế hoạch |
| 9 | Trích dẫn có nguồn | Báo chí | "BS.Hùng cho biết: “…”", "BS.Hùng khuyến cáo: “…”"; chỉ trích ý bác sĩ đã tick | Khâu 2 | Có |
| 10 | Few-shot (học từ bài mẫu) | Kỹ thuật prompt AI | Đưa 1–3 bài mẫu để AI học giọng văn, không chép nội dung | Khâu 2 | Có |
| 11 | Style guide / brand voice | Báo chí, thương hiệu | Bộ quy tắc văn phong chung của đơn vị (tab VanPhongChung) | Khâu 2 | Có (bản Sheet) |
| 12 | Before–after + 1 thông điệp mỗi ảnh | Thiết kế hình ảnh | Ghép trước–sau cạnh nhau; chữ to đọc được trên điện thoại; 3 khổ 4:5, 1:1, 9:16 | Khâu 2 · Hình ảnh | Có (thẻ tóm tắt); Kế hoạch: gợi ý ảnh bìa và chữ trên ảnh |
| 13 | Tự phê bình → sửa (self-critique / reflexion) | Kỹ thuật AI | AI viết nháp → tự chấm theo tiêu chí → chỉ lỗi → viết lại | Khâu 3 · Phản biện | Kế hoạch |
| 14 | Rubric chấm điểm | Giáo dục, đánh giá | Bảng tiêu chí 1–5 điểm; dưới ngưỡng thì phải sửa | Khâu 3 | Kế hoạch |
| 15 | Red team / người phản biện | An ninh, ra quyết định | AI đóng vai người đọc khó tính, pháp chế, bác sĩ để bắt lỗi | Khâu 3 | Kế hoạch |
| 16 | Human-in-the-loop | Thiết kế hệ thống AI | AI chỉ gợi ý; người tick chọn và chịu trách nhiệm | Mọi khâu | Có |
| 17 | Quy trình duyệt nhiều cấp | Vận hành bệnh viện | Lập bởi → BS → Trưởng khoa → MKT Manager → HCMO → GM | Khâu 4 · Trình duyệt | Kế hoạch: xuất phiếu trình duyệt |
| 18 | Đo trước–sau | Quản lý cải tiến | Đo thời gian ra bài và số vòng bị trả bài | Đánh giá | Kế hoạch |

> Đây là các mô hình phổ biến, được tham khảo **ý tưởng**, không chép nội dung của nguồn nào. Phần pháp lý cần **pháp chế bệnh viện** xác nhận lại theo quy định hiện hành.

---

## 2. Ghi chú theo nền tảng

Các con số dưới đây là **kinh nghiệm phổ biến để bắt đầu**, không phải số liệu đo được. Sau 1–2 tháng, hãy chỉnh lại theo số liệu thật của trang mình.

| Nền tảng | Định dạng | Hook | Độ dài gợi ý | Hình ảnh | Lưu ý |
|---|---|---|---|---|---|
| **Website / báo** | Bài báo: tiêu đề, sapo, tiêu đề phụ | Tiêu đề kiểu tò mò hoặc trước–sau | 600–900 chữ | 2–4 ảnh có chú thích | Đúng kiểu bài PR mẫu của MKT; trích lời BS |
| **Fanpage Facebook** | Bài kể chuyện ngắn | 1–2 dòng đầu phải đủ hấp dẫn trước chữ "Xem thêm" | 150–300 chữ, link về bài web | Thẻ 4:5 trước–sau | Hạn chế hashtag; không giá, không cam kết kết quả |
| **TikTok / Reels / Shorts** | Kịch bản video dọc | Câu đầu phải "giữ chân" ngay vài giây đầu | 30–60 giây, khoảng 80–150 chữ lời đọc | 9:16, chữ trong vùng an toàn, không che mặt người bệnh lộ | BS nói thì cần BS đồng ý xuất hiện |
| **YouTube** | Video giải thích dài hơn | Tiêu đề và ảnh bìa | 3–8 phút | Ảnh bìa 16:9 | Phần giáo dục kỹ hơn |
| **Zalo OA** | Tin ngắn kèm link | Câu đầu là lời khuyên cụ thể | 80–150 chữ | 1 ảnh vuông | Gửi người đã quan tâm; giọng nhắc nhở sức khỏe |

---

## 3. Quy trình khi dùng skill này

### Khâu 1 · Kiểm tra đủ điều kiện lên bài

Trả về bảng ✅ / ❌ / ⚠️ cho từng mục. **Có mục ❌ thì dừng**, không viết bài, và soạn sẵn tin nhắn hỏi bác sĩ những gì còn thiếu.

| Mục | Điều kiện đạt |
|---|---|
| Phiếu đồng ý | Có chữ ký người bệnh hoặc người đại diện; còn hạn; chưa rút lại |
| Phạm vi đồng ý | Cho phép đúng loại ảnh định dùng (chẩn đoán hình ảnh, ảnh lâm sàng, trước–sau) và đúng kênh định đăng |
| Ảnh trước | Có, đã che hết thông tin định danh |
| Ảnh sau | Có, cùng góc chụp hoặc tương đương ảnh trước, đã che |
| Dữ kiện chuyên môn | Có chẩn đoán, điều trị, kết quả, thời gian; do bác sĩ cung cấp |
| Lời bác sĩ | Có ít nhất 1 ý nhận định hoặc lời dặn bác sĩ đồng ý cho trích |
| Danh tính người bệnh | Bài không có tên, chữ cái tên, ngày cụ thể, địa chỉ, mã hồ sơ |
| Quảng cáo | Nếu có tên cơ sở, hotline, ưu đãi thì đánh dấu ⚠️ "cần xác nhận nội dung quảng cáo trước khi đăng" |

### Khâu 2 · Viết

1. Đề xuất **5 hook** theo các mẫu ở mục 1, dòng 7, rồi chọn 2 hook mạnh nhất làm tiêu đề.
2. Viết theo **nền tảng được yêu cầu** (mục 2). Mặc định là bài báo cho website.
3. Bố cục bài báo:
   - mở bài kể ca;
   - điểm đặc biệt hoặc vì sao dễ bị bỏ sót;
   - chẩn đoán và lời trích bác sĩ;
   - phần giáo dục có tiêu đề phụ;
   - điều trị và kết quả;
   - lời dặn của bác sĩ;
   - dấu hiệu nên đi khám.
4. **Kế hoạch hình ảnh:**
   - ảnh nào làm bìa;
   - cách ghép trước–sau;
   - chữ trên ảnh (tối đa 8 từ);
   - chú thích từng ảnh.
5. Theo **style của MKT**: quy tắc và bài mẫu do người dùng cung cấp. Có mâu thuẫn thì style của MKT thắng, trừ các quy tắc an toàn ở mục 4.

### Khâu 3 · Tự phản biện, rồi viết lại

Chấm bản nháp theo bảng dưới, mỗi tiêu chí 1–5 điểm, **có lý do cụ thể kèm câu trích từ bài**. Tiêu chí nào dưới 4 điểm thì phải sửa, rồi chấm lại tối đa 2 vòng.

| Tiêu chí | 5 điểm khi | Vai phản biện |
|---|---|---|
| Hook | Người lướt điện thoại dừng lại đọc; có tò mò hoặc tương phản rõ | Người đọc khó tính |
| Đúng dữ kiện | Mọi chi tiết y khoa đều có trong tư liệu bác sĩ đưa; không thêm, không phóng đại | Bác sĩ |
| An toàn danh tính | Không có thông tin nào nhận ra được người bệnh | Pháp chế |
| Không quảng cáo quá đà | Không "tốt nhất", "khỏi hẳn", "cam kết", giá, khuyến mãi; không lời khen cơ sở | Pháp chế |
| Giá trị giáo dục | Người đọc biết thêm triệu chứng, nguy cơ, khi nào cần đi khám | Người bệnh |
| Đúng style | Khớp quy tắc và bài mẫu của MKT | Trưởng nhóm MKT |
| Dễ đọc trên điện thoại | Câu ngắn, đoạn ngắn, có tiêu đề phụ | Người đọc |
| Hình ảnh | Ảnh bìa rõ thông điệp, trước–sau dễ so sánh | Designer |

> **Thay bảng này bằng lý do thật** mà bài của MKT từng bị trả (hỏi bác sĩ, trưởng khoa, manager). Đó mới là bộ chấm có giá trị.

### Khâu 4 · Kết quả trả về

1. Bảng kiểm tra đủ điều kiện (khâu 1).
2. 2 tiêu đề, sapo, bài viết hoàn chỉnh.
3. Kế hoạch hình ảnh.
4. Bảng chấm điểm vòng cuối, kèm những gì đã sửa so với bản nháp đầu.
5. Danh sách **cần bác sĩ xác nhận**: các câu trích, số liệu, thời gian.

---

## 4. Không bao giờ làm

- Không bịa chi tiết lâm sàng, tên, tuổi, địa danh, số liệu, nguồn y văn (DOI, PMID).
- Không chẩn đoán thay bác sĩ; nhận định chỉ là gợi ý để bác sĩ chọn.
- Không kê thuốc, liều dùng.
- Không đưa thông tin định danh người bệnh vào bài.
- Không viết khi khâu 1 còn mục ❌.
- Không dùng lời người bệnh nếu tư liệu không có và người bệnh chưa đồng ý cho trích.

---

## 5. Dùng skill này thế nào

- **Trên claude.ai:** dùng file `chia-se-ca-benh-skill.zip` (thư mục `chia-se-ca-benh` chứa `SKILL.md`), rồi tải lên ở phần Skills trong Cài đặt (tên mục có thể khác theo phiên bản). Sau đó trong chat, gửi tư liệu ca và nói "viết bài ca bệnh cho fanpage".
- **Trong app Ca bệnh an toàn:** các bảng ở mục 1–3 là bản thiết kế cho bản làm lại dành cho MKT.
- **Cập nhật:** khi đổi quy tắc, tăng số phiên bản ở đầu file và ghi vào `NHAT-KY-CAP-NHAT.md`.
