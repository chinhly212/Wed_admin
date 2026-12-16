# Kế hoạch chuyển ConTra Android sang Web

## Quy tắc giữ nguyên yêu cầu giao diện

- Dùng Liquid Glass xuyên suốt: nền tối có chiều sâu, lớp kính mờ, viền sáng nhẹ, đổ bóng mềm.
- Thanh điều hướng dưới nổi, bo góc, luôn dễ chạm trên màn hình điện thoại.
- Không có dùng thử 7 ngày/14 ngày, trang mở khóa hoặc cơ chế khóa toàn ứng dụng trong trải nghiệm web.
- Có đăng nhập và đăng ký; giữ phiên đăng nhập tự động trên trình duyệt.
- Mỗi trình duyệt chỉ duy trì một phiên tài khoản tại một thời điểm. Muốn ràng buộc một tài khoản cho một thiết bị trên nhiều trình duyệt cần đăng ký thiết bị và xác thực ở backend.
- Cài đặt hiển thị thông tin tài khoản hiện đăng nhập.
- Tên nhà phát triển hiển thị là chinhly.
- Liên kết cộng đồng dùng TikTok @tyty_99_4.
- Không tự ý loại bỏ các chức năng khác đã có trong ConTra.

## Chức năng được xác nhận trong mã Android phục hồi

1. Dịch màn hình: chụp vùng màn hình, OCR, lọc/ổn định nội dung, dịch bằng engine được chọn, hiển thị kết quả nổi; có chế độ OCR-only.
2. Engine dịch/OCR được liệt kê: Gemini API, Gemini Web, DeepSeek Web, Gemma offline, Groq API, Google ML Kit, Marian MT và OCR-only.
3. Phụ đề: service nền riêng, pipeline OCR và hậu xử lý.
4. VieNeu/TTS: quản lý model, tải/import/xóa model, TTS tiêu chuẩn và model cloning riêng.
5. Video: trình biên tập và tải video là các khu vực chức năng cần được giữ trong bản web.

Danh sách này là căn cứ port, không khẳng định mỗi engine hoặc model đã được triển khai thành công trên web.

## Trạng thái hiện tại

| Khu vực | Trạng thái |
|---|---|
| Liquid Glass + điều hướng nổi | Đã dựng khung web |
| Trang chủ | Đã dựng |
| Đăng nhập/đăng ký | Frontend đã nối điểm tích hợp Supabase; chờ cấu hình đúng backend |
| Tự duy trì phiên đăng nhập | Được Supabase Auth hỗ trợ sau khi cấu hình |
| Thông tin tài khoản trong Cài đặt | Đã dựng |
| TikTok / chinhly | Đã cập nhật |
| OCR / dịch | UI chọn ảnh và nhập văn bản; engine chưa port |
| Phụ đề | UI nhập/xuất SRT; pipeline xử lý chưa port |
| Biên tập video | Xem trước tệp cục bộ; cắt ghép/render chưa port |
| Tải video | UI nhập URL; backend tải chưa port |
| VieNeu / voice cloning | Chưa port; chỉ có Speech Synthesis cục bộ để nghe thử |

## Lộ trình port an toàn

### Giai đoạn 1 — nền tảng web
- Hoàn thiện responsive UI và điều hướng.
- Cấu hình Supabase Auth bằng URL + anon/publishable key.
- Kiểm tra đăng ký, xác minh email, đăng nhập, đăng xuất và khôi phục phiên.
- Thiết kế ràng buộc thiết bị ở backend; không tin device ID do client tự khai báo.

### Giai đoạn 2 — chức năng nội dung
- Port OCR và dịch ảnh trước, sau đó mới làm trải nghiệm chụp màn hình trực tiếp (trình duyệt bị giới hạn quyền chụp màn hình).
- Port pipeline phụ đề theo từng bước: nhận dạng, dịch, chỉnh sửa timeline và xuất SRT/VTT.
- Port video editor bằng Web APIs/WebCodecs hoặc backend render phù hợp, kiểm thử bộ nhớ trên điện thoại cấu hình thấp.
- Port tải video qua backend; không nhúng cookie, token nền tảng hoặc secret vào trình duyệt.

### Giai đoạn 3 — giọng nói và tối ưu
- Đánh giá khả năng chạy model TTS trong browser so với xử lý server.
- Port quản lý model và voice cloning theo cơ chế tải có kiểm soát.
- Kiểm thử quyền riêng tư, giới hạn kích thước tệp, tác vụ nền và hiệu năng di động.

## Bảo mật và dữ liệu

- Chỉ dùng Supabase anon/publishable key ở frontend, kết hợp RLS.
- Không đưa service-role key, SePay secret, admin token hoặc database password vào web.
- Tác vụ cần quyền cao phải đi qua Edge Function/server có xác thực.
- Không giả lập đăng nhập thành công khi backend chưa được cấu hình.
