# ConTra Android → Web: kiểm kê đối chiếu nguồn

Ngày kiểm kê: 2026-12-16  
Nguồn: `recovered/vTranslate` trên nhánh `main` của repo này. Đây là mã phục hồi từ APK, không phải source Kotlin gốc.

## 1. Quy mô và cấu trúc nguồn đã xác nhận

- Git tree: 28.515 mục (bao gồm thư mục và file).
- Java JADX: 9.723 file.
- Smali: 13.426 file.
- Package Android: `com.tieuhongtuyen.vtranslate`.
- Manifest: versionCode 75, versionName 8.0, minSdk 26, targetSdk 34.
- Activity launcher: `com.tieuhongtuyen.vtranslate.MainActivity`.
- MainActivity dựng giao diện bằng Jetpack Compose thông qua một composition lambda; mã JADX đã obfuscate nhiều symbol và không phải dự án Gradle có thể build trực tiếp.

## 2. Thành phần app được xác nhận từ AndroidManifest

| Thành phần | Tên trong manifest | Ý nghĩa đã xác nhận |
|---|---|---|
| Activity chính | `MainActivity` | Điểm vào ứng dụng, giao diện Compose |
| Activity quyền chụp | `overlay.CapturePermissionActivity` | Luồng xin quyền MediaProjection |
| Dịch vụ nổi | `overlay.BubbleService` | Dịch vụ nền hiển thị bubble và chụp màn hình |
| Dịch vụ phụ đề | `core.subtitle.SubtitleForegroundService` | Dịch vụ nền trích xuất OCR phụ đề |
| FileProvider | `com.tieuhongtuyen.vtranslate.provider` | Chia sẻ file qua URI có cấp quyền |

Quyền đáng chú ý: SYSTEM_ALERT_WINDOW, FOREGROUND_SERVICE_MEDIA_PROJECTION, READ_MEDIA_VIDEO, INTERNET, RECORD_AUDIO, POST_NOTIFICATIONS, WAKE_LOCK.

## 3. Các module ứng dụng xác nhận từ source Java

| Module | Bằng chứng trong source | Hành vi có thể xác nhận |
|---|---|---|
| OCR | `core/ocr/OcrEngine`, `PaddleOcrEngine`, `PaddleOcrNcnn`, `OcrBlock`, `OcrResult` | Khởi tạo engine, nhận dạng bitmap, trả text hoặc block, hiệu chỉnh filter ratio, reset/release session |
| Dịch màn hình nổi | `overlay/BubbleService` và các lớp repository/Compose obfuscated | Bubble service dùng MediaProjection, VirtualDisplay, ImageReader và ImageView; có pipeline repository được inject |
| Phụ đề | `core/subtitle/SubtitleForegroundService` | Foreground service, dùng OcrEngine; xử lý nền và ghi file kết quả |
| VieNeu TTS | `core/tts/vieneu/VieNeuModelManager`, tokenizer, phonemizer, voice catalog, voice cloner | Tải/import/xóa model, kiểm tra model, có model TTS và cloning riêng |
| Gemini/network | `data/network/GeminiWebClient` | Có client mạng Gemini; cần đọc thêm luồng gọi và cấu hình để xác định đầy đủ chức năng |
| Cơ sở dữ liệu | `data/p044db/AppDatabase` | Có Room database; cần kiểm kê entity/DAO trước khi port dữ liệu |
| Bảo mật/remote config | `core/security/string/ObfuscatedStrings`, MainActivity | Có endpoint Firebase và node được mã hóa; MainActivity có integrity/certificate check và trạng thái trial/member trong metadata |

## 4. Chức năng web hiện tại chưa đạt 1:1

Trang `web/index.html` đang là một bản dựng giao diện độc lập. Các chức năng OCR, dịch, subtitle, video trim/merge và Whisper được thêm sau đó không chứng minh tương đương với pipeline Android.

Các khoảng trống đã xác nhận:
- OCR web hiện không dùng Paddle OCR NCNN/engine Android.
- Dịch web hiện dùng MyMemory; chưa port các engine Android.
- Subtitle web hiện nhập/chỉnh/xuất SRT/VTT và Whisper; chưa port service OCR subtitle của Android.
- Video trim/merge là các thao tác MediaRecorder riêng; chưa đối chiếu chức năng video gốc.
- SpeechSynthesis/Whisper trên web không tương đương VieNeu TTS và voice cloning.
- BubbleService/MediaProjection Android không thể sao chép nguyên xi trong trình duyệt. Cần thiết kế tương đương web phù hợp quyền browser (ví dụ người dùng chủ động chia sẻ màn hình/tab), và ghi rõ giới hạn.
- Chưa có bản đồ màn hình Compose đầy đủ vì entry composition và nhiều symbol được obfuscate; cần lần theo lambda/navigation/repository và strings/assets từ Smali/JADX trước khi kết luận danh sách màn hình.

## 5. Quy tắc port từ đây

1. Không thêm module giả hoặc thay backend/engine bằng dịch vụ khác mà không ghi rõ khác biệt.
2. Với mỗi chức năng, xác định Android entry point → ViewModel/use case/repository → engine/service → dữ liệu và output.
3. Tạo bảng parity gồm: màn hình Android, hành động, quyền, dữ liệu, engine gốc, tương đương web, giới hạn web, test.
4. Giữ nguyên logic và tính năng gốc tối đa. Chỉ áp dụng thay đổi sản phẩm người dùng đã yêu cầu: Liquid Glass, thanh điều hướng nổi, đăng nhập/đăng ký, bỏ trial và app-lock.
5. Không tuyên bố 1:1 cho tới khi từng luồng có test đối chiếu.

## 6. Trạng thái kiểm kê

Đã xác nhận manifest, MainActivity, các lớp OCR, dịch vụ bubble, dịch vụ subtitle, VieNeu model manager, lớp network Gemini và database entry point. Chưa hoàn thành: giải mã đầy đủ Compose navigation/screen graph, ViewModel/use case, toàn bộ Room entities/DAO, các luồng engine dịch, cấu hình endpoint và toàn bộ asset UI.
