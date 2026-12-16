# ConTra Web — chuyển đổi ứng dụng sang nền tảng web

Repository này là dự án web-first của ConTra. Mã nguồn Android đã phục hồi được giữ lại để tra cứu và đối chiếu chức năng, không còn là đích build chính của dự án web.

## Bản web hiện tại

Mở thư mục [web/](web/) để xem ứng dụng:
- Giao diện Liquid Glass tối, responsive trên điện thoại và máy tính.
- Thanh điều hướng dưới dạng kính mờ, nổi và bo góc.
- Các khu vực: Trang chủ, Dịch màn hình, Phụ đề, Biên tập video, Tải video, Text to Speech và Cài đặt.
- Có giao diện đăng nhập/đăng ký Supabase Auth; cần cấu hình URL và anon key công khai trong `web/config.js` để bật xác thực thật.
- Thông tin nhà phát triển: `chinhly`; TikTok: `@tyty_99_4`.
- Không có luồng dùng thử 7/14 ngày, không có màn hình mở khóa hoặc cơ chế khóa toàn ứng dụng trong web UI.

## Tình trạng port chức năng

Giao diện web đã có khung và một số thao tác cục bộ. Không tuyên bố các engine Android đã được chuyển đổi hoàn chỉnh:
- OCR/dịch màn hình: đã có giao diện chọn ảnh và nhập văn bản; cần port OCR + dịch sang dịch vụ web.
- Phụ đề: đã có nhập văn bản và xuất tệp SRT; nhận dạng giọng nói, dịch và đồng bộ thời gian vẫn cần triển khai.
- Biên tập video: hiện có xem trước video cục bộ; cắt ghép/render cần engine web.
- Tải video: mới có giao diện nhập URL; cần backend xử lý tải.
- TTS: có thể nghe thử bằng Speech Synthesis của trình duyệt; VieNeu, tải model và voice cloning chưa port.
- Đăng nhập/đăng ký: tích hợp Supabase Auth ở frontend nhưng chưa bật cho đến khi cấu hình backend chính xác. Ràng buộc một thiết bị chỉ dùng một tài khoản cần thêm kiểm soát thiết bị ở server.

## Chạy và triển khai

- Mở `web/README.md` để xem cách cấu hình.
- Workflow triển khai: `.github/workflows/deploy-web.yml`.
- Cần bật GitHub Pages tại **Settings → Pages → Build and deployment → Source: GitHub Actions** trong repository này trước khi workflow có thể deploy.

## Mã nguồn Android được lưu giữ

- `recovered/vTranslate/java/`: Java decompile từ APK, không phải source Kotlin/Java gốc.
- `recovered/vTranslate/resources/`: manifest, resources, assets và Smali giải mã.
- `android-integration/`, `recovery/`, `docs/`: mã tích hợp và hồ sơ phục hồi/đối chiếu.
- `legacy-workflows/`: workflow Android cũ được lưu riêng để tham khảo; không tự chạy trong dự án web.

**Lưu ý:** mã Android phục hồi có giới hạn của APK decompile và không thể tự động đổi thành mã web bằng cách đổi ngôn ngữ. Mỗi chức năng cần được port, kiểm thử và kết nối backend riêng. Không đưa service-role key, mật khẩu database hoặc admin secret vào frontend.
