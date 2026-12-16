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


## 7. Bằng chứng bổ sung từ lần truy vết tiếp theo (2026-12-16)

### 7.1. Điều khiển dịch màn hình nổi

Các enum phục hồi trong `p113ha` xác nhận các trạng thái và lệnh sau:

- Trạng thái bubble: `IDLE`, `SELECTING_CROP`, `SELECTING_REALTIME`, `RUNNING_REALTIME` (`EnumC3560a`).
- Lệnh bubble: `CLOSE`, `FULLSCREEN`, `CROP`, `PLAY`, `EXECUTE_CROP`, `EXECUTE_REALTIME`, `TOGGLE_PAUSE`, `STOP_REALTIME`, `TRIGGER_MICTS`, `TOGGLE_TTS`, `TOGGLE_SUBTITLE` (`EnumC3568e`).
- Trạng thái tác vụ dịch: `IDLE`, `SELECTING`, `TRANSLATING` (`EnumC3580k`).

Đây là bằng chứng về luồng điều khiển cần được giữ trong Web; chưa đủ để khẳng định toàn bộ nội dung màn hình hoặc từng hành vi đã được giải mã.

### 7.2. OCR

Interface `core/ocr/OcrEngine` xác nhận hợp đồng engine gồm: `init(Context)`, `recognize(Bitmap)`, `recognizeToBlocks(Bitmap)`, `release()`, `resetSession()`, `setFilterRatio(float)`, `finalizeCalibration()`, `isCalibrated()`. Web parity cần giữ các khái niệm phiên OCR, nhận dạng block, hiệu chỉnh vùng/lọc và giải phóng engine; không được thay bằng OCR khác rồi tuyên bố tương đương.

### 7.3. Phụ đề nền

`SubtitleForegroundService` là service Android riêng, sử dụng `OcrEngine`, chạy tác vụ nền/coroutine và quản lý thông báo foreground. Vì vậy giao diện phụ đề web chỉ có import/chỉnh SRT hoặc Whisper không phải bản port của luồng phụ đề gốc. Cần truy vết đầy đủ tham số Intent, xử lý frame/OCR, hậu xử lý, định dạng lưu và notification action trước khi triển khai tương đương.

### 7.4. VieNeu và voice cloning

`VieNeuModelManager` xác nhận hai gói model riêng:

- TTS chính: `vieneu_v3_turbo_int8.zip`, yêu cầu các file ONNX, `vieneu_v3_heads.npz`, `voices_v3_turbo.json`.
- Voice cloning: `vieneu_v3_turbo_cloning.zip`, yêu cầu `speaker_encoder.onnx`, `moss_audio_tokenizer_encode.onnx`, `moss_audio_tokenizer_encode.data`.
- Có các thao tác kiểm tra tải, tải model kèm callback tiến độ, import ZIP, xóa model và kiểm tra riêng gói cloning.

Web không được thay phần này bằng SpeechSynthesis của trình duyệt và coi là parity. Cần port runtime/model tương thích hoặc cung cấp backend chạy đúng model; nếu chưa làm được phải đánh dấu chưa tương đương.

### 7.5. Việc chưa được phép kết luận

- Chưa giải mã xong Compose root lambda được gọi từ `MainActivity`; các symbol bị obfuscate.
- Chưa có danh sách đầy đủ route/screen và quan hệ ViewModel → use case → repository.
- Các enum bubble trên chỉ xác nhận trạng thái/lệnh, không phải sơ đồ UI hoàn chỉnh.
- Không thay đổi giao diện/logic web trong lần truy vết này; đây là cập nhật căn cứ kỹ thuật để tránh tiếp tục xây sai chức năng.


## 8. Truy vết sâu thêm: Bubble, Paddle OCR và danh mục giọng (2026-12-16)

### 8.1. BubbleService / chia sẻ màn hình Android

Mã `overlay/BubbleService` xác nhận service nhận action `ACTION_PROJECTION_GRANTED`, lấy `MediaProjection` từ `MediaProjectionManager`, tạo `ImageReader` và `VirtualDisplay` tên `ScreenCapture`, sau đó chạy foreground service. Đây là pipeline capture màn hình thực của Android, không phải chỉ một nút nổi trang trí. Bản Web cần thay bằng luồng người dùng chủ động cấp quyền chia sẻ màn hình/tab qua Screen Capture API; trình duyệt không thể tự chụp màn hình liên tục trong nền như Android.

### 8.2. PaddleOcrEngine

Mã `PaddleOcrEngine` có trạng thái `currentFilterRatio`, trạng thái hiệu chỉnh và các luồng riêng `recognize` / `recognizeToBlocks`. `setFilterRatio` cập nhật tỷ lệ lọc; khi reset session, tỷ lệ được đưa về mặc định 0.7. Điều này củng cố yêu cầu phải port pipeline Paddle OCR và hiệu chỉnh vùng, không thể coi Tesseract.js là tương đương.

### 8.3. VieNeuVoiceCatalog

Danh mục giọng có giọng mặc định `Ngọc Huyền`, fallback voice cụ thể theo vùng/giới tính/phong cách, hỗ trợ nạp giọng người dùng từ `user_voices_v3_turbo.json`, liệt kê giọng clone và xóa giọng clone. Có hành động chọn audio để clone giọng. Bản Web phải giữ danh mục, lựa chọn, lưu trữ và xóa giọng clone cùng runtime tương ứng; danh sách giọng của SpeechSynthesis không thay thế được.

### 8.4. Hạng mục parity cần có test riêng

- Bubble: xin quyền chia sẻ màn hình → nhận frame → crop/realtime → pause/resume/stop → đóng bubble.
- OCR: khởi tạo engine → nhận dạng text và block → chỉnh filter ratio/calibration → reset/release.
- VieNeu: kiểm tra model → tải/import/xóa model → tải riêng cloning model → liệt kê/chọn/clone/xóa voice.

Chưa có thay đổi chức năng ở frontend trong lượt này; các bằng chứng trên được ghi vào hồ sơ parity để việc chuyển đổi sau đó bám đúng hợp đồng Android.


## 9. MainActivity, Manifest và giới hạn truy vết Compose (2026-12-16)

### 9.1. Entry point Android đã xác minh

- Package: `com.tieuhongtuyen.vtranslate`.
- Launcher Activity: `com.tieuhongtuyen.vtranslate.MainActivity`, khóa dọc màn hình, dùng `adjustResize`.
- MainActivity khởi tạo Compose bằng `setContent` qua lambda `p113ha.C3564c(this, 7)`.
- Mã phục hồi Java hiện có import symbol này nhưng cây Java không có file `C3564c.java`; do đó chưa thể đọc nội dung composable root trực tiếp từ Java đã phục hồi. Cần dò lớp tương ứng trong smali/dex hoặc metadata Compose trước khi khẳng định danh sách route.

### 9.2. Các capability/permission từ AndroidManifest

Manifest khai báo các capability quan trọng:

- `SYSTEM_ALERT_WINDOW`: cửa sổ/bubble nổi.
- `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PROJECTION`, `FOREGROUND_SERVICE_DATA_SYNC`, `FOREGROUND_SERVICE_SPECIAL_USE`, `FOREGROUND_SERVICE_MEDIA_PROCESSING`: tác vụ nền tương ứng.
- `READ_MEDIA_VIDEO` và quyền lưu trữ đời Android cũ: truy cập media.
- `RECORD_AUDIO`: thu âm.
- `POST_NOTIFICATIONS`: thông báo.
- `INTERNET`, `ACCESS_NETWORK_STATE`, `WAKE_LOCK`.
- Tích hợp ML Kit Text Recognition, Language ID, Translation; Firebase Analytics, Remote Config, App Check và Realtime Database; đồng thời khai báo Google TTS và app MiCTS trong queries.

### 9.3. Hai luồng Android riêng biệt đã xác nhận

- `BubbleService`: chia sẻ/chụp màn hình qua MediaProjection, ImageReader và VirtualDisplay; không đồng nhất với một overlay UI thông thường.
- `SubtitleForegroundService`: service foreground riêng với subtype `Subtitle OCR extraction`; cần giữ rõ luồng trích xuất OCR phụ đề nền.

### 9.4. Giới hạn và bước cần làm trước khi port root UI

Hiện chưa đủ bằng chứng để dựng lại toàn bộ màn hình từ MainActivity vì lambda Compose root chưa được giải mã. Không được tự suy ra Home, tab hoặc route chỉ từ tên các module. Việc tiếp theo phải trích xuất/đọc smali của lớp `p113ha.C3564c` (hoặc lớp synthetic tương ứng) và lần theo các composable được gọi; sau đó lập bảng route → state holder/ViewModel → use case/repository → chức năng. Cho tới khi có bảng đó, Web vẫn chưa đạt parity và không nên tuyên bố hoàn thành.


## 10. Truy vết Compose root qua Smali (2026-12-16)

### 10.1. Đã giải được lớp root bị thiếu trong Java

- `MainActivity.smali` cho thấy Compose lambda không phải file Java `p113ha/C3564c.java`; symbol đã bị R8 đổi tên. Lớp thực tế được gọi là `ha/c` với nhánh constructor index 7.
- Nhánh này thu thập 8 luồng trạng thái từ `w8/m` (ViewModel) rồi chuyển vào composable `la/p`.
- `la/p` gọi `o6/fb.a(...)` để dựng content chính. Đây là chuỗi gọi thực tế: `MainActivity → ha/c → la/p → o6/fb`.

### 10.2. Trạng thái gắn với MainActivity/ViewModel

Kotlin metadata của MainActivity xác nhận các trạng thái: `isActivated`, `isAppKilled`, `trialDaysLeft`, `isBetaWelcomeShown`, `isNetworkTimeout`, `memberCode`, `updateInfo`, `downloadState`.

ViewModel `w8/m` nhận các dependency `licenseManager`, `dataRepository`, `appUpdateChecker`, `appUpdateDownloader`; ngoài ra giữ các state flow và Firebase Remote Config. Điều này xác nhận bản Android gốc có logic license/trial, dữ liệu và cập nhật ứng dụng. Theo yêu cầu đã chốt cho bản ConTra Web, phần trial/khóa app/unlock screen phải được loại bỏ; các phần dữ liệu và cập nhật cần được đối chiếu/thiết kế tương đương phù hợp Web, không được bỏ qua âm thầm.

### 10.3. Các dấu vết tính năng trong composable gốc

Trong root content đã xác minh các key remote config `tiktok_support_link`, `video_editor`, `text_to_audio`, `sassy_assistant`. Root còn truyền `memberCode`, trạng thái beta welcome, thông tin cập nhật và download state xuống composable chính. Các key này là bằng chứng về những vùng chức năng/cấu hình cần truy tiếp, chưa đủ để kết luận đầy đủ danh sách tab hoặc luồng tính năng.

### 10.4. Bảng parity hiện tại (không suy đoán)

| Hạng mục Android | Bằng chứng | Tình trạng Web cần đạt |
|---|---|---|
| Entry point + trạng thái app | MainActivity metadata và `w8/m` | Chưa xác minh parity |
| Content root / điều hướng | `ha/c → la/p → o6/fb` | Chưa lập được toàn bộ route |
| Mã thành viên | `memberCode` truyền vào root | Cần kiểm tra luồng hiển thị và lưu |
| Cập nhật app | `updateInfo`, `downloadState`, checker/downloader | Cần ánh xạ sang cập nhật Web/PWA phù hợp |
| Trial/license gate | `isActivated`, `trialDaysLeft`, licenseManager | Chủ động loại bỏ theo yêu cầu ConTra Web |
| Video editor / text-to-audio / assistant | Remote-config keys | Cần lần theo composable và xử lý thực tế; chưa xác nhận parity |
| Bubble / screen capture / OCR phụ đề | Các service và OCR contract ở mục trước | Cần port từng luồng; browser có giới hạn quyền nền |
| VieNeu TTS và voice cloning | Model manager/catalog/engine ở mục trước | Chưa xác minh parity |

### 10.5. Bước truy tiếp

Tiếp tục phân rã `o6/fb` và các composable được gọi từ nó để lấy danh sách tab/route thật; lần theo navigation graph và các screen-specific state holder. Không chỉnh giao diện Web dựa trên các key cấu hình đơn lẻ và không xem các module Tesseract/MyMemory/Whisper đã thêm trước đó là bằng chứng parity.


## 11. Truy vết ViewModel chức năng và luồng bubble (2026-12-16)

### 11.1. ViewModel chức năng chính `la/q3`

Constructor của `la/q3` xác nhận nhóm dependency thực tế sau (đây là bằng chứng tầng xử lý, không phải suy đoán từ tên tab):

- Dịch thuật và dữ liệu: `translationRepository`, `dataRepository`, `dataStoreManager`, `localLLMManager`, `geminiSyncService`, `deepSeekCookieStore`.
- Phụ đề: `txtToSrtConverter`, `subtitleMerger`, cùng luồng dịch lại các dòng còn thiếu và chuẩn hóa dấu câu.
- Biên tập video: `renderManager`, `VideoEditorViewModel`; xử lý video qua URI/cache, hỗ trợ đầu vào MP4, 3GP, WebM, MKV và MOV. State/model có overlay logo, overlay chữ, âm thanh, hiệu ứng âm thanh, timeline và xuất render.
- Giọng đọc: System TTS, Piper offline, Kokoro offline, VieNeu v3 Turbo offline, VieNeu Nano offline, Edge TTS, TikTok TTS, CapCut TTS và các TTS hệ thống theo thiết bị.
- Quản lý giọng: `piperModelManager`, `kokoroModelManager`, `vieneuModelManager`, `vieneuVoiceCatalog`, `vieneuVoiceCloner`, `vieneuNanoModelManager`, `vieneuNanoVoiceCatalog`.
- Công cụ hỗ trợ: `readingSpeedOptimizer`, `cjkReviewPhase`, `fontManager`, `licenseManager`.

Các chuỗi xử lý trong ViewModel còn xác nhận các thao tác: chọn/nhập video, copy URI vào cache, quản lý logo/chữ trên video, chọn audio clone, áp dụng audio filters, dịch batch phụ đề, retry dòng bị sót và xuất nội dung phụ đề. Đây là những luồng cần port thực chất, không thể thay bằng một nút giao diện trống.

### 11.2. Bubble dịch màn hình thời gian thực

- `ha/o0` được khởi tạo với `captureManager`, `translationRepository`, `dataRepository`; quản lý OCR engine, OCR blocks và service bubble.
- Xử lý ảnh theo frame, gọi `recognizeToBlocks`, lọc CJK noise, reset/release OCR session; sau đó đưa văn bản qua hàng đợi dịch.
- Có dấu vết engine `MLKIT` và `MARIAN_MT`, cache/prefs vị trí/kích thước bubble và tùy chọn TTS.
- `ha/w0` giữ các luồng `sharedBlocks`, `engineFlow`, `isTtsEnabledFlow`, `isSubtitleVisibleFlow`.

### 11.3. Các UI component đã thấy trực tiếp

- `ha/v0` chứa UI chỉnh sửa/thêm quy tắc phát âm Piper và các trạng thái khởi động công cụ bóc tách/khởi tạo mô hình OCR.
- `la/p` truy xuất remote config `tiktok_support_link`, hiển thị khu vực quản lý quy tắc phát âm Piper.
- `n6/t9` là UI license/trial cũ, có thông báo yêu cầu kích hoạt và hết hạn dùng thử; bản Web theo yêu cầu phải bỏ toàn bộ gate này.

### 11.4. Parity matrix cập nhật

| Nhóm tính năng gốc | Bằng chứng nguồn | Việc Web cần làm |
|---|---|---|
| Dịch văn bản / engine | ViewModel `la/q3`, translationRepository, local LLM, Gemini/DeepSeek | Port lựa chọn engine, cấu hình, request/response và lỗi |
| Bubble dịch màn hình | `ha/o0`, `ha/w0`, CaptureManager, OCR blocks | Dùng Screen Capture API do người dùng cấp quyền; giữ pipeline OCR → lọc → dịch → TTS |
| Dịch phụ đề / SRT | txtToSrtConverter, subtitleMerger, retry missing lines | Port nhập/xuất SRT, ghép và dịch lại dòng lỗi |
| Video editor | VideoEditorViewModel, renderManager, overlay/audio/timeline | Port timeline, layer, filter và render; kiểm tra codec/browser support |
| TTS và model | Piper/Kokoro/VieNeu/Edge/TikTok/CapCut/System TTS | Ánh xạ từng engine khả thi trên Web, không giả lập engine offline bằng giọng khác |
| Clone giọng | VieNeuVoiceCloner + catalog/model manager | Port upload/clone/catalog khi model và backend phù hợp; nếu không tương thích browser phải nêu rõ |
| Font / phát âm | fontManager, Piper pronunciation rules | Port quản lý font và CRUD pronunciation rules |
| Trial/license | `n6/t9`, `licenseManager` | Loại bỏ theo yêu cầu ConTra Web |

### 11.5. Phạm vi còn thiếu

Các class Compose đã bị R8 làm rối tên và chưa đủ symbol rõ nghĩa để liệt kê chính xác mọi destination/tab. Bảng trên xác nhận nhóm chức năng và backend/state holder; chưa phải bằng chứng rằng từng màn hình Web đã được port. Cần tiếp tục truy các composable được gọi từ `la/q3`, các navigation destinations và screen entry points, sau đó mới bắt đầu sửa frontend theo thứ tự từng chức năng.


## 12. Xác minh thanh điều hướng chính Android (2026-12-16)

### 12.1. Đã xác minh chính xác 3 mục điều hướng dưới

Smali `ya/i` khởi tạo danh sách `BottomNavItem` gồm đúng 3 mục, theo thứ tự:

1. `HOME` → route `home` → icon `Filled.Home`.
2. `EDITOR` → route `video_editor` → icon `Filled.VideoLibrary`.
3. `CONFIG` → route `settings` → icon `Filled.Settings`.

Các route được khai báo trong `ya/g`; model item nằm trong `ya/d` (screen, icon, label). Đây là bằng chứng trực tiếp từ danh sách item được tạo bằng `filled-new-array`, không phải suy luận từ tên file.

### 12.2. Navigation host

Composable `o6/gb.a(navController, ...)` nhận NavController và đọc danh sách `ya/i.a`; đây là phần điều hướng gắn với 3 mục trên. `o6/tc` cung cấp icon thư viện video cho mục EDITOR. Root `o6/fb` truyền trạng thái tài khoản, memberCode, beta welcome, remote-config flags và update state vào lớp nội dung.

### 12.3. Hệ quả trực tiếp cho Web parity

- Web phải có 3 mục điều hướng chính tương ứng HOME / EDITOR / CONFIG, giữ đúng thứ tự và route tương ứng.
- Không tự thêm tab độc lập chỉ vì thấy một ViewModel hoặc service trong mã nguồn. Bubble dịch màn hình, OCR, phụ đề, TTS và các công cụ khác cần được đặt đúng nơi sau khi truy vết nội dung Home/Editor/Settings; chưa có bằng chứng rằng chúng là mục bottom-nav riêng.
- Yêu cầu giao diện mới của người dùng áp dụng cho Web: thanh điều hướng lơ lửng, bo góc và phong cách Liquid Glass. Đây là thay đổi trình bày; không thay đổi danh sách chức năng gốc.

### 12.4. Những phần chưa xác định

Ba route đã xác minh, nhưng chưa truy ngược được toàn bộ destination composables và nội dung từng trang Home, Editor, Config. Cần tiếp tục đọc NavHost và các destination lambda được gắn với route; sau đó lập checklist chi tiết theo từng trang trước khi chỉnh frontend.


## 13. Truy vết NavHost và nội dung các destination (2026-12-16)

### 13.1. Đã tìm được NavHost thực tế

Smali `la/r0.smali` chứa lambda `$this$NavHost` và đăng ký trực tiếp các route bằng `Ln6/y9.c`. Đây là bằng chứng gắn route với composable, không còn chỉ suy ra từ BottomNavItem.

| Route | Composable đích | Nội dung đã xác minh |
|---|---|---|
| `home` | `n6/r8.a` | Trang chủ; có thẻ Trình biên tập Video, Dịch màn hình, Tải Video, Text To Speech, Trợ lý vTranslate, Cộng đồng và Quản lý thành viên. |
| `video_editor` | `l6/l.a` | Trình biên tập video; có luồng chọn video/tạo dự án, xuất video, lớp nội dung và điều khiển xử lý. |
| `settings` | `n6/g9.b` (qua `ya/e`) | Cài đặt engine dịch: Gemini API/Web, DeepSeek Web, Groq API; trạng thái kết nối/thiết lập. |
| `screen_translation_settings` | `n6/j8.g` | Cấu hình dịch realtime, OCR, ngôn ngữ nguồn/đích, engine ML Kit/MarianMT/Groq/Only OCR, TTS và API key. |
| `member_management` | `o6/ja.a` | Quản lý thành viên; bảng tổng user, USER PRO, dùng thử và các thao tác quản trị liên quan. |
| `video_download` | `o6/cg.c` | Tải video đa nền tảng; trạng thái tải, danh sách file đã tải, tải từng video/tải tất cả, chất lượng và MP4. |
| `text_to_audio` | `n6/z9.a` | Text To Speech; Piper, VieNeu, VieNeu Nano, Kokoro, model/voice, voice cloning và xuất âm thanh. |
| `sassy_assistant` | `o6/rb.b` | Trợ lý vTranslate; giao diện hội thoại, trạng thái lắng nghe/hỏi trợ lý, yêu cầu cấu hình API. |

### 13.2. Cách ánh xạ destination được kiểm chứng

- `la/r0` đăng ký lần lượt các route và tạo `ya/b(navController, index)` cho Home, Video Editor, Screen Translation Settings, Member Management, Video Download, Text To Audio; route Settings dùng composable riêng `ya/f`.
- Bảng packed-switch trong `ya/b` ánh xạ index sang các composable nêu trên. Nhánh mặc định gọi `o6/rb.b`, tương ứng route `sassy_assistant`.
- `ya/c` xử lý chọn mục bottom-nav và gọi NavController navigate tới route tương ứng.

### 13.3. Quy tắc port sang Web

- Giữ đúng ba mục điều hướng chính HOME / EDITOR / CONFIG; các route phụ phải được mở từ đúng trang/chức năng gốc, không biến thành tab mới.
- Home phải là trang tổng hợp lối vào các công cụ, không thay thế bằng dashboard giả hoặc thêm module không có trong app.
- Editor là destination riêng; không gộp toàn bộ tính năng tải video/TTS vào trang Editor.
- Settings gốc chứa cài đặt engine dịch; các cấu hình OCR/realtime thuộc route `screen_translation_settings`. Cần tiếp tục truy vết đường mở route phụ và toàn bộ thao tác trong từng màn trước khi triển khai.
- Những thay đổi người dùng yêu cầu (bỏ trial/app lock, thêm đăng nhập/đăng ký; chỉ thay UI Web sang Liquid Glass) là yêu cầu sản phẩm bổ sung, không phải chức năng gốc được tìm thấy trong APK.

### 13.4. Trạng thái

Đã xác định được 8 route và composable đích. Chưa hoàn tất kiểm kê mọi điều khiển, trạng thái, API và thao tác con của từng màn; chưa chỉnh sửa `web/index.html` trong commit này. Không được tuyên bố parity hoàn tất cho tới khi checklist chức năng và kiểm thử từng luồng đạt.

## 14. Truy vết sâu màn hình Video Editor (2026-12-16)

### 14.1. Cấu trúc composable và state

- Destination video_editor gọi l6/l.a, một composable lớn (hơn 18.000 dòng Smali sau phục hồi).
- Composable lấy nhiều StateFlow trực tiếp từ la/q3 — ViewModel chức năng chính — và tạo callback/lambda riêng cho từng vùng giao diện. State được truyền vào nhiều component con như la/a2, la/s1, la/g1, la/t0, la/e0, la/o0.
- Tên lớp và method đã bị R8 obfuscate, vì vậy không thể gán tên nghiệp vụ chính xác cho mọi component chỉ từ tên symbol. Phần dưới chỉ ghi hành vi có chuỗi UI hoặc lời gọi ViewModel làm bằng chứng.

### 14.2. Các luồng giao diện xác nhận trực tiếp

| Luồng | Dấu vết UI/Smali | Kết luận an toàn |
|---|---|---|
| Tạo dự án | Hộp thoại “Tạo dự án mới?”, nút “Tạo mới” và “Hủy” | Có xác nhận tạo dự án mới; cần giữ luồng xác nhận/hủy. |
| Chọn video và chuẩn bị dự án | Component con có nhãn “Video”; ViewModel có hàm nhận URI, copy URI vào cache và chuẩn bị media | Có luồng đưa video vào dự án; chưa xác định đầy đủ mọi loại nguồn nhập. |
| Chất lượng xuất | Component la/g1 hiển thị 4K, 2K, 1080P, 720P, 480P và nút “Xuất” | Có chọn độ phân giải trước khi xuất. |
| Cảnh báo độ phân giải | Hộp thoại “Cảnh báo độ phân giải” và nút “Đã hiểu” | Có cảnh báo trong luồng xuất khi độ phân giải cần lưu ý. |
| Video dài | Hộp thoại “CẢNH BÁO VIDEO DÀI”, nút “Vẫn tiếp tục” và “Hủy” | Có xác nhận riêng cho video dài. |
| Tiến trình xuất | Trạng thái “Đang xuất video...” | Có trạng thái xử lý xuất; cần phản ánh tiến trình/kết quả, không chỉ nút giả. |
| Tiến trình tải/chuẩn bị | Trạng thái “Đang tải video...” | Có trạng thái tải/chuẩn bị media trong editor; chưa kết luận đây là downloader đa nền tảng. |
| Điều chỉnh layer | Nhãn “Độ mờ”, “Cỡ chữ”, “Kích thước” và đơn vị px | Có nhóm điều chỉnh thuộc tính hiển thị/layer; chưa đủ căn cứ khẳng định toàn bộ thuộc tính/range. |
| Dọn tài nguyên | Trạng thái “Đang dọn dẹp tài nguyên...” | Có bước cleanup tài nguyên sau thao tác. |
| TTS trong editor | Các lựa chọn VieNeu-TTS, VieNeu-TTS-Nano, Kokoro TTS, Piper TTS; trạng thái tải model clone, trích xuất giọng clone, chuẩn bị giọng đọc thử | Editor có luồng giọng đọc/model và clone voice; không thay bằng SpeechSynthesis rồi gọi là tương đương. |
| Dịch AI trong editor | Trạng thái “Đang dịch AI...” và thao tác “Dừng dịch” | Có tác vụ dịch AI có thể dừng; cần port trạng thái chạy/dừng và lỗi. |
| Google TTS | Hộp thoại “Thiếu Google TTS”, nút “Cài đặt” và “Đóng” | Có kiểm tra phụ thuộc Google TTS và đường dẫn cài đặt khi thiếu. |

### 14.3. Lời gọi ViewModel liên quan

Các component Editor gọi nhiều API state/action trên la/q3. Trong số lời gọi đã xác nhận:

- H(Uri) nhận URI media.
- m1(Uri) xử lý URI được chọn trong luồng trích xuất phụ đề.
- n1(Context, Uri, boolean) và s1(Context, Uri, long) là entry xử lý media theo context/URI; cần đọc thân hàm riêng trước khi gán ý nghĩa chi tiết.
- o1(int) cập nhật giá trị lựa chọn dạng số; chưa gán nhãn nghiệp vụ do symbol bị obfuscate.
- y1(long) cập nhật giá trị dạng long; cần truy vết call site đầy đủ trước khi xác định là timeline position hay duration.
- Q1(float, float) cập nhật cặp giá trị float; chưa kết luận đó là scale/position cụ thể.
- S1(...) và O1(...) nhận nhiều tham số số và chuỗi, cho thấy có cấu hình render/layer phức hợp; cần ánh xạ từng tham số từ call site trước khi port.
- I(Set, boolean, int) và u1(Set, boolean, continuation) thao tác trên tập lựa chọn; chưa xác định đầy đủ ý nghĩa từ chữ ký đơn lẻ.

ViewModel la/q3 cũng có helper liên quan media như copy URI vào cache, lấy danh sách/chuẩn hóa dữ liệu subtitle, retry/merge và xuất file. Cần đối chiếu contract này với component con trước khi triển khai lại.

### 14.4. Những gì chưa được phép tuyên bố

- Chưa giải mã xong ý nghĩa tất cả 65 method helper trong l6/l và toàn bộ callback class.
- Chưa lập bản đồ đầy đủ giữa từng control timeline/layer/audio và từng method la/q3.
- Chưa xác minh codec, giới hạn thời lượng, thông số render, định dạng xuất thực tế ở từng thiết bị.
- Chưa chứng minh Web editor hiện tại có timeline, layer, audio, overlay, TTS và render tương đương. Các nút hoặc công cụ trim/merge độc lập không thay thế được editor gốc.

### 14.5. Checklist port Editor bắt buộc

1. Chọn video → đọc metadata → tạo/mở project → giữ URI/cache và trạng thái project.
2. Dựng timeline và các layer; kiểm tra thêm/sửa/xóa/chọn layer.
3. Port overlay chữ/logo và các điều khiển opacity, cỡ chữ, kích thước; xác minh đơn vị/range từ source.
4. Port audio/âm thanh hiệu ứng và thao tác đồng bộ timeline sau khi truy vết component tương ứng.
5. Port dịch AI và trạng thái dừng/lỗi.
6. Port từng TTS engine/model được app hỗ trợ và luồng clone voice.
7. Chọn độ phân giải → hiển thị cảnh báo phù hợp → xuất → báo tiến trình/kết quả → cleanup.
8. Kiểm thử output trên trình duyệt và so sánh với Android; ghi rõ khác biệt do codec/quyền/API browser.

Lượt này chỉ cập nhật hồ sơ kiểm kê kỹ thuật; chưa sửa frontend Web. Không xem việc có các nhãn/điều khiển nêu trên là bằng chứng chức năng Web đã tương đương.

## 15. Xác minh thêm dữ liệu project, overlay, audio và engine trong Editor (2026-12-16)

### 15.1. Nạp video và cache

- ViewModel có log rõ tên lớp VideoEditorViewModel và hàm nạp video loadVideo; nhận Context, URI và cờ bypassWarning.
- Hàm copyUriToCache đọc MIME type và DISPLAY_NAME từ ContentResolver, nhận dạng MP4, 3GP, WebM, MKV và MOV; tạo file cache tạm imported_video_... và kiểm tra file sau khi copy.
- Có thao tác dọn các file cache video cũ. Do đó Web cần xử lý quyền chọn file, MIME/đuôi file, metadata, cache tạm, lỗi đọc và dọn dẹp; không chỉ giữ URL blob tạm rồi mất project khi tải lại trang.

### 15.2. Dữ liệu overlay được serialize

Các chuỗi key đọc trực tiếp từ ViewModel cho thấy dữ liệu layer/project có cấu trúc:

- Text overlay: id, text, startTimeMs, endTimeMs, left, top, right, bottom, canvasWidth, canvasHeight, opacity, fontPath, fontName, textColorHex, fontSizeScale, outlineColorHex, outlineWidthDp, backgroundColorHex, backgroundOpacity, isTitle.
- Logo/image overlay: id, imagePath, startTimeMs, endTimeMs, left, top, right, bottom, canvasWidth, canvasHeight, opacity, blurRadius.
- Audio track: id, name, filePath, startTimeMs, endTimeMs, audioStartOffsetMs, volume, fadeInMs, fadeOutMs.

Đây là bằng chứng về các thuộc tính dữ liệu cần giữ khi lưu/nạp project. Không được bỏ các mốc thời gian hoặc canvas coordinates khi chuyển sang schema Web. Cần xác minh thêm thứ tự layer, đơn vị tọa độ và quy tắc tương thích version trước khi chốt schema.

### 15.3. Cập nhật vị trí overlay

- Hàm updateTextOverlayPosition log id, coordinates, canvas dimensions, opacity, text, textColor và fontSizeScale.
- Hàm updateLogoOverlayPosition log id, coordinates, canvas dimensions và opacity.
- Điều này xác nhận overlay có thể được chỉnh vị trí/kích thước tương đối theo canvas và opacity; không chỉ là hình/chữ tĩnh dán lên video.

### 15.4. Audio effects

ViewModel có hàm applyAudioFilters với các tham số effect, normalizer, compressor và srcPath. Các chuỗi filter được tìm thấy gồm:
- Chipmunk/Monster: thay đổi sample rate và atempo.
- Telephone: bandpass.
- Robot: apulsator và chorus.
- Echo: aecho.
- Chuẩn hóa âm lượng: dynaudnorm.
- Compressor: acompressor.

Đây là pipeline hiệu ứng âm thanh thực tế; Web cần tái tạo bằng Web Audio API hoặc renderer tương thích và kiểm tra output, không chỉ cung cấp thanh volume.

### 15.5. Engine dịch và xử lý subtitle

ViewModel có các engine được gọi tên trực tiếp: Gemini Web, DeepSeek Web, Gemini API. Có luồng batch translation, tối ưu tốc độ đọc bản dịch cho TTS, kiểm tra dòng còn thiếu, tự động quét/dịch lại, và chuẩn hóa dấu câu. Các chuỗi log ghi nhận số dòng dịch thành công/thất bại và số dòng còn sót.

### 15.6. Engine TTS và cấu hình

Các engine được đăng ký trong ViewModel gồm System TTS, Huawei TTS, vivo TTS, Samsung TTS, Xiaomi TTS, Google TTS, Piper Offline, Kokoro Offline Vi, VieNeu Turbo Offline, VieNeu Nano Offline, Edge TTS Online, TikTok TTS Online và CapCut TTS Online. TikTok TTS đọc session ID từ cấu hình; CapCut và TikTok là luồng online riêng, không phải engine offline.

### 15.7. Tác động tới Web parity

- Project Web cần lưu được video source/cache reference, overlay text/image, audio track và mốc timeline.
- Cần test export video cùng overlay, audio effect, độ phân giải và thời lượng; chỉ có trim/merge chưa đủ.
- Cần phân biệt rõ engine dịch/TTS theo tên và loại online/offline; không tự động fallback sang engine khác mà không báo người dùng.
- Chưa xác minh được browser có thể chạy các model offline nguyên bản. Những engine/model chưa chạy được trong browser phải được đánh dấu chưa tương đương hoặc cần backend phù hợp.

## 16. Truy vết destination Tải Video Đa Nền Tảng (2026-12-16)

### 16.1. Entry và dữ liệu giao diện

- Route video_download được gắn với composable o6/cg.c.
- Composable nhận các dữ liệu/callback có tên rõ trong Smali: downloadStatus, downloadedFileUris, onDownloadClick, onDownloadAllClick; một component con còn nhận onDownload.
- UI có tiêu đề “Tải Video Đa Nền Tảng” và dòng ghi nguồn dịch vụ “Dịch vụ được cung cấp bởi ...”; tên provider đầy đủ cần truy tiếp từ phần cấu hình/remote endpoint, không suy đoán từ nhãn GenDownload.

### 16.2. Trạng thái và thông tin tải

Các chuỗi UI được xác nhận:

- “Bắt đầu tải...”
- “Đang chuẩn bị...”
- “Đang tải:”
- “Tải:”
- “Dung lượng:”
- “Lỗi”
- “xong”
- “thành công”
- Có hiển thị phần trăm, kích thước MB, nhãn chất lượng “Chất lượng thường” và định dạng MP4.

Như vậy màn này có nhiều trạng thái tiến trình và dung lượng, không chỉ một nút tải. Web cần giữ trạng thái theo từng tác vụ, tiến trình, kết quả lỗi/thành công, chất lượng/định dạng và danh sách file đã tải.

### 16.3. Tải từng mục và tải tất cả

Tên callback onDownloadClick và onDownloadAllClick được truyền vào composable. Đây là bằng chứng trực tiếp về hai hành động riêng: tải từng mục và tải tất cả. downloadedFileUris là dữ liệu danh sách URI file đã tải; cần giữ khả năng truy cập/mở file sau khi tải.

### 16.4. Những gì chưa xác minh

- Chưa xác định danh sách nền tảng được hỗ trợ từ màn này.
- Chưa đọc hết model dữ liệu và repository xử lý URL, chất lượng, tiến trình, retry và lỗi.
- Chưa xác minh provider/backend thực tế, xác thực, quota hoặc chính sách lưu trữ.
- Chưa có bằng chứng web hiện tại dùng cùng API/provider hay output tương đương.

### 16.5. Checklist parity cho Web

1. Nhận URL đầu vào và xác thực URL/nguồn hợp lệ.
2. Lấy danh sách lựa chọn chất lượng/định dạng từ cùng backend gốc.
3. Hỗ trợ tải từng mục và tải tất cả.
4. Hiển thị trạng thái bắt đầu, chuẩn bị, đang tải, phần trăm, dung lượng, lỗi và thành công.
5. Giữ danh sách file đã tải và hành động mở/lưu file trên thiết bị.
6. Kiểm thử nhiều tác vụ đồng thời/tuần tự theo hành vi gốc sau khi đọc repository; không tự tạo danh sách nền tảng hoặc endpoint.

Lượt này chỉ ghi nhận contract UI đã tìm thấy; chưa thay đổi frontend hoặc backend tải video.

## 17. Backend tải video GenDownload — xác minh từ request và model (2026-12-16)

### 17.1. Service và API gốc

ViewModel màn tải video `ka/i` được khởi tạo với:
- `ga/g`: repository HTTP, dùng OkHttpClient và Kotlin serialization.
- `a9/h`: VideoDownloaderHelper để tải file về thiết bị.
- `fa/s2`: DataStoreManager.

Repository `ga/g` gọi trực tiếp host `https://gendownload.com`:
- `POST https://gendownload.com/api/extract`: body JSON chỉ chứa `url` (được tạo sau bước chuẩn hóa URL).
- `POST https://gendownload.com/api/channel`: body JSON gồm `url`, `limit` và `filter: "all"`.
- Hai request đặt User-Agent kiểu Chrome desktop, Referer `https://gendownload.com/`, Origin `https://gendownload.com`, Accept `application/json, text/plain, */*`, Content-Type JSON.
- Response HTTP không thành công được đọc trường `error` nếu có; nếu không thì trả lỗi máy chủ kèm HTTP status. Response thành công được parse bằng Kotlin serialization.

### 17.2. Chuẩn hóa URL

- `ka/i.e(String)` tìm URL HTTP/HTTPS trong chuỗi đầu vào bằng regex.
- Repository `ga/g` gọi helper chuẩn hóa/kiểm tra URL trước khi gửi request.
- `ga/f` có xử lý các short-link/domain gồm fb.watch, t.co, b23.tv, vt.tiktok.com, v.douyin.com và youtu.be; thực hiện kiểm tra/chuyển hướng HTTP HEAD/GET để lấy URL phù hợp.
- Khi response extract trả format URL dạng đường dẫn tương đối, app ghép với origin `https://gendownload.com`; URL đã có http/https được giữ nguyên.

### 17.3. Schema response đã xác minh qua serializer

**VideoExtractResponse** có các field JSON:
- `title`
- `thumbnail`
- `duration`
- `source`
- `author`
- `views`
- `likes`
- `isChannel`
- `formats`

**VideoFormat** có:
- `label`
- `type`
- `ext`
- `filesize`
- `url`

**ChannelResponse** có:
- `source`
- `count`
- `items`

**ChannelItem** có:
- `url`
- `title`
- `thumbnail`

Các field trên được xác nhận từ Kotlin serialization descriptors trong Smali, không phải phỏng đoán từ nhãn UI.

### 17.4. Luồng channel và playlist

- Khi lỗi trích xuất có liên quan channel/playlist hoặc URL có dạng `/channel/`, `/playlist`, hoặc chứa `@`, ViewModel chuyển sang luồng lấy danh sách channel.
- Request channel dùng `limit=50` ở call site đã truy vết và `filter=all`.
- UI hỗ trợ callback tải từng mục và tải tất cả.
- Khi trích xuất thành công video thông thường, app chọn một format có type `audio` để tải; nếu không có thì chọn format đầu tiên. Tên file lấy từ title, làm sạch ký tự không hợp lệ, giới hạn độ dài và ghép timestamp cùng extension.

### 17.5. Tải file và xử lý sau tải

- `a9/h.e(url, fileName)` trả Flow cho luồng tải file; UI nhận trạng thái qua StateFlow/Flow và hiển thị phần trăm/dung lượng/trạng thái.
- VideoDownloaderHelper dùng thư mục tạm `download_temp`, kiểm tra metadata trước và sau remux.
- Có lệnh FFmpeg remux với `-c copy -movflags +faststart`; nếu remux không thành công thì giữ file gốc.
- Sau tải, app quét MediaScanner và có xử lý URI/path Android để hiển thị hoặc lưu file.

### 17.6. Giới hạn khi port sang Web

- Đây là API bên thứ ba GenDownload, không phải backend riêng của Contra.
- Android gửi header Origin/Referer/User-Agent qua OkHttp. Trình duyệt không cho JavaScript tự đặt một số header như Origin/Referer/User-Agent; request còn phụ thuộc CORS của máy chủ. Vì vậy không được chép nguyên request vào frontend rồi tuyên bố sẽ chạy trên Pages.
- Cần kiểm tra CORS thực tế và điều khoản/quyền sử dụng service. Nếu browser bị chặn, cần một proxy/backend do dự án kiểm soát, giữ nguyên schema và không lộ secret; không được tự dựng API giả.
- Download file lớn trên browser cần xử lý giới hạn bộ nhớ, streaming, quyền lưu file và khác biệt remux/codec. Web không có Android MediaScanner hoặc quyền lưu file nền.
- Chưa kiểm thử request trực tiếp tới service trong môi trường trình duyệt và chưa xác nhận API còn hoạt động ổn định tại thời điểm port.

### 17.7. Contract triển khai tương thích

1. URL input → chuẩn hóa/redirect short-link.
2. Gọi extract → parse metadata + formats.
3. Nếu là channel/playlist → gọi channel với limit 50/filter all → danh sách thumbnail/title/url.
4. Cho tải từng video hoặc tải tất cả; chọn format theo đúng logic Android, đồng thời hiển thị format người dùng chọn nếu UI gốc cho phép.
5. Tải file theo stream/progress → đặt tên an toàn → lưu xuống thiết bị → giữ trạng thái từng tác vụ.
6. Xử lý lỗi HTTP/API, CORS, URL format tương đối, remux và file gốc fallback.
7. Chỉ đánh dấu parity khi test được trên trình duyệt thật và so sánh output với Android.

Lượt này chỉ xác minh contract backend từ mã Android và cập nhật audit; chưa thay đổi frontend Web, chưa gọi API bên thứ ba và chưa xác nhận CORS/runtime.

## 18. Đối chiếu contract Android với Web hiện tại (2026-12-16)

Đã đọc trực tiếp `web/index.html`, `web/config.js` và `web/README.md`.

### Hiện trạng downloader Web

- Home có tile mở màn hình `download`.
- Màn hình hiện chỉ có input URL, dropdown nền tảng và nút “Kiểm tra liên kết”.
- Nút chỉ gọi `showNotice(...)` thông báo chưa kết nối máy chủ tải video.
- Chưa có extract API, channel API, metadata, thumbnail, danh sách format, lựa chọn chất lượng, tải từng mục/tải tất cả, progress theo tác vụ hoặc danh sách file đã tải.
- README cũng tự xác nhận downloader hiện mới là giao diện; chưa có server-side downloader.

### Khoảng cách với Android

| Contract Android | Web hiện tại |
|---|---|
| Chuẩn hóa short-link | Chưa có |
| POST /api/extract | Chưa có |
| Metadata title/thumbnail/duration/source/author/views/likes | Chưa có |
| Danh sách formats (label/type/ext/filesize/url) | Chưa có |
| Channel/playlist API, limit 50, filter all | Chưa có |
| Tải từng video và tải tất cả | Chưa có |
| Progress, dung lượng, lỗi/thành công theo tác vụ | Chưa có |
| Download file + safe filename + lưu thiết bị | Chưa có |
| Remux faststart, fallback file gốc | Chưa có |

### Quyết định kỹ thuật

Không nối thẳng frontend bằng một đoạn fetch chưa kiểm thử. Android dùng OkHttp và tự đặt Origin/Referer/User-Agent; browser không thể giả lập đầy đủ các header này, và chính sách CORS của GenDownload quyết định browser có được phép đọc response hay không. Cần một endpoint proxy cùng origin do dự án kiểm soát, hoặc xác minh rõ CORS cho phép gọi trực tiếp. Không được đưa khóa bí mật vào `web/config.js`.

### Bước triển khai tiếp theo

1. Xác định runtime backend sẵn có của dự án (hiện workflow là GitHub Pages static deploy; chưa thấy API server/function trong cây file dự án).
2. Chọn backend/proxy có thể deploy độc lập và quản lý được, không phụ thuộc máy người dùng.
3. Port đúng request/response contract ở mục 17.
4. Nối UI hiện có với các trạng thái thực, sau đó kiểm thử extract, channel, download một/tất cả, lỗi và file lưu trên Android Chrome.
5. Nếu chưa có backend deploy được, giữ thông báo rõ ràng thay vì tạo nút giả hoặc giả lập kết quả.

Không có frontend/backend runtime nào được sửa trong lượt này; đây là đối chiếu có căn cứ giữa source Android và Web hiện tại.

## 19. Truy vết màn hình Text To Speech và model/voice (2026-12-16)

### 19.1. UI và lựa chọn engine

Destination Text To Speech dùng composable `n6/z9.a`. UI có các vùng:
- Chọn engine (nhãn “ENGINE”).
- Chọn ngôn ngữ (“NGÔN NGỮ”).
- Chọn giọng đọc (“GIỌNG ĐỌC”).
- Chọn/tải gói model, cập nhật gói giọng.
- Nghe thử, quản lý file audio và xóa audio.
- Quản lý voice clone, chọn audio đầu vào và xóa voice clone.

Các engine đăng ký trong ViewModel `la/q3`:
- System TTS.
- Huawei TTS, vivo TTS, Samsung TTS, Xiaomi TTS, Google TTS.
- Piper TTS (Offline).
- Kokoro TTS (Offline Vi).
- VieNeu-TTS-v3-Turbo (Offline).
- VieNeu-TTS-v3-Nano (Offline).
- Edge TTS (Online).
- TikTok TTS (Online).
- CapCut TTS (Online).

Lưu ý: engine hệ thống phụ thuộc engine được cài trên Android; không đồng nhất với các model ONNX riêng. TikTok và CapCut có luồng online riêng. TikTok yêu cầu session ID/cookie cấu hình; nếu thiếu, app hiển thị lỗi hướng dẫn cài đặt. CapCut có giá trị voice mặc định trong code khi trường voice trống.

### 19.2. VieNeu Turbo model contract

- Model manager tải `https://huggingface.co/datasets/hongtuyen/vTranslate/resolve/main/vieneu_v3_turbo_int8.zip`.
- Gói model chính được giải nén vào thư mục `vieneu_models`.
- Các file cần có bao gồm `vieneu_v3_heads.npz`, `voices_v3_turbo.json`, `vieneu_prefill.onnx`, `vieneu_decode_step.onnx`, `vieneu_acoustic_cached.onnx`, `moss_audio_tokenizer_decode_full.onnx`, `moss_audio_tokenizer_encode.onnx`, `moss_audio_tokenizer_encode.data`, `speaker_encoder.onnx`.
- Có luồng download, progress callback, import từ ZIP, unzip, kiểm tra đủ file, kiểm tra model đã tải và xóa model.
- Engine VieNeuTtsEngine dùng ONNX Runtime, có CPU session và NNAPI fallback trên Android; có initialize/release, synthesizeToWav và ghi WAV ra file.

### 19.3. Voice catalog và voice cloning

- Catalog đọc `voices_v3_turbo.json`, có default voice và danh sách display voice names.
- Voice người dùng được lưu trong `user_voices_v3_turbo.json`; hỗ trợ load, save, get voice và delete cloned voice.
- Cloner nhận URI audio từ thiết bị, đọc WAV PCM mono/stereo, trích speaker embedding và acoustic codes bằng ONNX Runtime, sau đó lưu voice vào catalog.
- UI có các trạng thái tải model clone, trích xuất voice clone, chuẩn bị giọng thử; hỗ trợ xác nhận xóa audio/voice.
- Model cloning được tải riêng từ Hugging Face: `vieneu_v3_turbo_cloning.zip`.

### 19.4. VieNeu Nano

UI có luồng riêng tải/cập nhật gói VieNeu-TTS-v3-Nano. Chuỗi mô tả trong app nêu 11 giọng đọc tiếng Việt 24 kHz, dung lượng khoảng 250 MB; Turbo nêu 23 giọng 48 kHz Hi-Fi, khoảng 147 MB. Đây là mô tả package trong UI gốc, không phải phép đo tải thực tế hiện tại.

### 19.5. Tạo audio và điều khiển

- ViewModel có lựa chọn engine, voice, hai tham số float được truyền vào setter `F1(engine, voice, ...)`, cùng action chọn voice.
- Action tạo audio có nhánh xử lý riêng cho TikTok, CapCut, Piper, Kokoro, VieNeu Nano và VieNeu Turbo; output có file WAV và trạng thái tiến trình.
- TikTok đọc session ID từ cấu hình; thiếu session ID sẽ dừng tác vụ và báo cần cấu hình.
- UI quản lý audio đã tạo, xác nhận xóa và quản lý danh sách voice clone.

### 19.6. Subtitle pipeline — bằng chứng đã có

ViewModel `la/q3` được inject `txtToSrtConverter` và `subtitleMerger`; ngoài ra có các thao tác retry dòng dịch lỗi, chuẩn hóa dấu câu, kiểm tra dòng còn thiếu và batch translate. Có tối ưu tốc độ đọc bản dịch cho TTS. Chưa truy ra đầy đủ implementation của converter/merger từ bản phục hồi nên chưa ghi các định dạng đầu vào/đầu ra nâng cao ngoài những gì UI/source đã chứng minh.

### 19.7. So sánh Web hiện tại

Màn `voice` trong `web/index.html` chỉ có textarea, danh sách voice có sẵn từ browser `speechSynthesis`, nút nghe thử và dừng. Nó không có:
- engine selector tương ứng 11 nhóm engine Android;
- lựa chọn language/voice theo catalog ứng dụng;
- quản lý/tải/import/xóa model;
- VieNeu Turbo/Nano ONNX runtime;
- Piper/Kokoro model managers;
- voice cloning từ audio và quản lý cloned voices;
- TikTok/CapCut/Edge online engine;
- tham số đọc/giọng và file audio library với tiến trình tạo;
- kiểm soát lỗi cấu hình riêng cho từng engine.

Web hiện tại vì thế chỉ là TTS browser fallback, chưa phải port TTS Android.

### 19.8. Kết luận triển khai Web

1. Tách TTS engine adapter theo đúng nhóm: browser/system, online provider và model offline.
2. Không tải tự động gói 147–250 MB; chỉ tải khi người dùng chọn engine/model và đồng ý.
3. Kiểm tra khả năng chạy ONNX Runtime Web/WASM/WebGPU và model compatibility trước khi cam kết port Turbo/Nano; không thể bê nguyên Android NNAPI implementation vào browser.
4. Voice cloning cần pipeline audio preprocessing + speaker embedding + acoustic codes + persistent catalog; không thể mô phỏng bằng cách đổi tên browser voice.
5. Online TikTok/CapCut/Edge cần endpoint/service tương ứng, xác thực và CORS; không để session/cookie bí mật trong JavaScript frontend.
6. UI cần hiển thị rõ engine unavailable, model missing, download progress, initialize, synthesizing, ready, error và cancel.
7. Xuất audio thực tế và quản lý file tải về; so sánh WAV/format/voice với Android.
8. Giữ SpeechSynthesis như engine fallback có nhãn rõ, không dùng làm bằng chứng parity.

Lượt này cập nhật kiểm kê TTS/subtitle; chưa sửa frontend hoặc tải model lớn.

## 20. Đồng bộ cấu trúc bottom navigation Web với Android (2026-12-16)

Đã sửa `web/index.html`:
- Bottom navigation Web trước đó có 5 mục: Home, Dịch, Phụ đề, Video, Cài đặt.
- Android gốc có đúng 3 mục chính theo thứ tự: HOME, EDITOR, CONFIG.
- Web hiện có 3 mục chính: Trang chủ, Biên tập, Cài đặt.
- Các màn Dịch màn hình, Phụ đề, Tải video và Text To Speech vẫn truy cập từ các tile trên Trang chủ; khi mở các màn phụ này, trạng thái active của bottom navigation vẫn nằm ở Trang chủ.
- Màn Biên tập và Cài đặt giữ tab riêng.

Phạm vi sửa chỉ ở Web; không sửa giao diện Android gốc. Đây là đồng bộ cấu trúc điều hướng, không có nghĩa nội dung chức năng Editor đã đạt parity. Chưa chạy kiểm thử trình duyệt/Pages trong lượt này.


## 19. Text To Speech (TTS), model packages and voice cloning — verified source contract

Source files inspected:
- `resources/smali/n6/z9.smali` — Android TTS screen and user-facing model/voice actions.
- `java/sources/com/tieuhongtuyen/vtranslate/core/tts/vieneu/VieNeuModelManager.java`
- `java/sources/com/tieuhongtuyen/vtranslate/core/tts/vieneu/VieNeuVoiceCatalog.java`
- `java/sources/com/tieuhongtuyen/vtranslate/core/tts/vieneu/VieNeuVoice.java`
- `java/sources/com/tieuhongtuyen/vtranslate/core/tts/vieneu/clone/VieNeuVoiceCloner.java`

### Android TTS engines visible in the app
The TTS screen exposes at least these engine choices:
- VieNeu-TTS
- VieNeu-TTS-Nano
- Kokoro TTS
- Piper TTS

The wider editor/TTS integration also has system/device voices and online engines (Edge TTS, TikTok TTS and CapCut TTS) as previously recorded in section 15. These are distinct execution paths; a Web Speech API voice is not a substitute for the offline engines.

### VieNeu Turbo package
- Default package URL: `https://huggingface.co/datasets/hongtuyen/vTranslate/resolve/main/vieneu_v3_turbo_int8.zip`
- Package filename: `vieneu_v3_turbo_int8.zip`
- Required files validated by Android: `vieneu_prefill.onnx`, `vieneu_decode_step.onnx`, `vieneu_acoustic_cached.onnx`, `moss_audio_tokenizer_decode_full.onnx`, `vieneu_v3_heads.npz`, `voices_v3_turbo.json`.
- Screen copy states 23 Vietnamese voices, 48 kHz Hi-Fi, approximately 147 MB.
- Model manager downloads asynchronously with progress callback, imports from a user-selected ZIP, checks required files, exposes local file paths, and can delete the model directory.

### VieNeu Nano package
- Screen copy states 11 Vietnamese voices, 24 kHz, approximately 250 MB.
- The screen offers update/download actions for the Nano offline package.
- Exact Nano archive URL and required-file list were not confirmed in the inspected source excerpt; do not reuse Turbo's URL for Nano.

### Voice cloning
- Separate cloning archive: `https://huggingface.co/datasets/hongtuyen/vTranslate/resolve/main/vieneu_v3_turbo_cloning.zip`.
- Required cloning files: `speaker_encoder.onnx`, `moss_audio_tokenizer_encode.onnx`, `moss_audio_tokenizer_encode.data`.
- Clone implementation uses ONNX Runtime, extracts speaker embeddings and acoustic reference codes from an audio file, then stores the resulting voice in the voice catalog.
- Maximum source audio duration enforced by the cloner: 10 seconds.
- Voice catalog supports listing, lookup by name/display name, save cloned voice, delete cloned voice, clear and default voice selection. Default voice is `Ngọc Huyền`; built-in fallback catalog contains 23 named Vietnamese voices.
- Android UI includes explicit model download, progress, selecting an audio file, clone extraction progress, and delete confirmations for cloned voices.

### Web parity gap
Current `web/index.html` TTS screen only uses `speechSynthesis` and the browser's available voices. It does not expose engine selection, model download/import/delete, model readiness, progress, offline inference, the Vietnamese voice catalog, clone-model download, audio-file cloning, cloned-voice management, or audio export matching Android.
A browser port would require a compatible inference runtime (likely ONNX Runtime Web/WASM or WebGPU), model asset hosting and a memory/device compatibility strategy. The Android implementation's app-private file storage and native ONNX runtime cannot be called directly from a static GitHub Pages page. Downloading 147–250 MB (plus cloning assets) should be explicit opt-in, not automatic, especially on mobile data/low-storage devices.

## 20. Subtitle generation service — verified source contract and Web gap

Source inspected: `java/sources/com/tieuhongtuyen/vtranslate/core/subtitle/SubtitleForegroundService.java`.

- Android runs subtitle processing in a foreground service, with persistent notification/progress updates and a completion broadcast (`com.tieuhongtuyen.vtranslate.SUBTITLE_DONE`).
- The service uses the app's `OcrEngine` and coroutine-based processing. Its source contains stages for subtitle filtering/post-processing, including a Gemma 4 offline path using the local file `gemma4_4b_v09_obfus_fix_all_modalities_thinking.litertlm`, and emits progress messages such as filtering with Gemma4.
- The service writes generated output to a file in the app's external Downloads directory and signals completion to the app.
- This is not equivalent to merely importing/editing an SRT/VTT file in a browser. Browser background execution, persistent notifications, app-owned downloads and native OCR/LLM model execution differ materially.
- Exact full subtitle pipeline, model download/availability path, translation-engine selection and every retry/merge behavior remain incompletely traced; no claims of exact parity are made.

### Current Web comparison
- Web subtitle screen supports selecting a video, importing SRT/VTT, editing cue timing/text, previewing styled captions, and exporting SRT/VTT.
- It also contains a Whisper Tiny browser-ASR interface, but this is a different implementation from the Android foreground OCR/subtitle service and its Gemma4 post-processing.
- Therefore the current Web implementation is a partial substitute, not a 1:1 port of the Android subtitle workflow.


## 21. Screen translation, OCR engines and translation configuration — verified

Source files inspected:
- `resources/smali/n6/j8.smali` — Screen Translation Settings UI.
- `resources/smali/n6/g9.smali` — main translation engine settings.
- `java/sources/com/tieuhongtuyen/vtranslate/core/ocr/OcrEngine.java`
- `java/sources/com/tieuhongtuyen/vtranslate/core/ocr/PaddleOcrEngine.java`
- `resources/smali/la/q3.smali` — ViewModel dependencies and translation engine references.

### Screen Translation Settings
The screen translation configuration stores/selects source and target language and has four OCR/translation modes:
- `MARIAN_MT` — MarianMT (Offline).
- `MLKIT` — Google ML Kit (Offline).
- `GROQ` — Groq AI (Online).
- `ONLY_OCR` — OCR only, no translation.

The UI explicitly blocks enabling MarianMT until its data package is downloaded, blocks ML Kit until its language data is downloaded, and blocks Groq until an API key is entered. This means offline language packages and the online API key are prerequisites, not decorative settings.

The same settings screen includes realtime configuration and OCR calibration/filter controls. TTS can be selected as a separate tool for translated text. API-key input and engine selection are part of the actual Android workflow.

### OCR engine contract
The Android `OcrEngine` interface exposes:
- `init(Context)`
- `recognize(Bitmap)`
- `recognizeToBlocks(Bitmap)`
- `release()`
- `resetSession()`
- `setFilterRatio(float)`
- `finalizeCalibration()`
- `isCalibrated()`

The Paddle implementation uses NCNN and has OCR box/score thresholds, minimum-area filtering, horizontal-distance grouping, calibration samples (30), calibrated height and a filter ratio. It can return structured `OcrBlock` items, not only a single flat text string. A generic browser OCR text result does not reproduce this block/layout and calibration contract.

### Translation engines in general Settings
The general translation settings UI exposes:
- Gemini Web — with a Google login action.
- Gemini API — with an API key.
- DeepSeek Web — with a DeepSeek login action.
- Groq API — with an API key.

The ViewModel separately references `geminiSyncService` and `deepSeekCookieStore`, confirming that Web-login sessions are separate from API-key providers. A static browser app must not collect or expose provider session cookies/API secrets in client code. A secure Web implementation needs a server-side proxy or per-user credential storage with explicit authorization; no secret should be committed into GitHub Pages source.

### Current Web implementation comparison
Current `web/index.html` uses:
- Tesseract.js OCR on a selected static image, with language codes and progress.
- MyMemory's public translation endpoint, requiring a manually selected source language; it chunks text and reports quota/errors.
- Browser file selection and editable source/translated text.

It does not implement:
- Android realtime screen capture / floating bubble workflow.
- OCR block geometry and Paddle NCNN calibration/filter behavior.
- MarianMT and ML Kit offline model download/readiness/translation.
- Groq AI mode and the screen translation engine's API-key validation.
- Gemini Web/API, DeepSeek Web and Groq API configuration/login parity.
- Android language-pair catalog and complete settings persistence.

The Web implementation is therefore a static-image OCR + public translation fallback, not a port of Android screen translation. The browser Screen Capture API can only work after explicit user permission and while the browser session is active; it cannot reproduce Android's always-on overlay bubble or foreground service exactly.

### Porting constraints / next implementation boundary
1. Keep the Android workflow concepts: source/target language, OCR engine, translation engine, realtime mode, calibration/filter, optional TTS.
2. Implement Web realtime only through explicit browser screen-sharing permission and visible active-session controls; explain that closing/suspending the page stops capture.
3. Do not label Tesseract.js as Paddle/ML Kit/MarianMT. Each engine must be separately implemented and identified.
4. Do not put Groq/Gemini API keys, DeepSeek/Google session cookies, or privileged credentials in static JS. Use a protected backend/proxy if those engines are to work.
5. Offline translation/OCR models need opt-in downloads, progress, cache management, and device memory checks. No large model should download automatically.
6. Do not claim parity until realtime capture, structured OCR, engine selection, language configuration, TTS handoff, and persistence have been implemented and tested.


## 22. Video Editor — project, timeline, overlays, audio and export contract (2026-12-16)

Sources inspected:
- `resources/smali/l6/l.smali` — main Video Editor Compose screen (large obfuscated composable).
- `resources/smali/la/q3.smali` — shared ViewModel and editor actions/state.
- `resources/smali/la/a2.smali`, `la/s1.smali`, `la/g1.smali`, `la/t0.smali`, `la/e0.smali`, `la/o0.smali` — editor UI callbacks, state and action wrappers.
- Existing ViewModel call-site analysis and media helpers recorded in sections 14–15.

### Verified editor workflow and project data

- The editor starts from video selection/import; the selected Android content URI is copied into app cache as an imported video file. MIME/display name are read, and accepted container extensions include MP4, 3GP, WebM, MKV and MOV.
- The UI has a create-new-project confirmation with create/cancel actions, video preview/editor state, export action, and progress/preparation/cleanup states.
- Export quality choices observed: 4K, 2K, 1080P, 720P and 480P. The UI can warn about resolution and long-video constraints before export.
- The ViewModel coordinates video rendering through a render manager and exposes editor state/actions. The recovered class names are obfuscated; callback wrappers alone do not establish every control's meaning, so unverified callback-to-button mappings are intentionally not guessed.
- Text overlay project fields observed: id, text, startTimeMs, endTimeMs, left, top, right, bottom, canvasWidth, canvasHeight, opacity, fontPath, fontName, textColorHex, fontSizeScale, outlineColorHex, outlineWidthDp, backgroundColorHex, backgroundOpacity and isTitle.
- Image/logo overlay fields observed: id, imagePath, startTimeMs, endTimeMs, left, top, right, bottom, canvasWidth, canvasHeight, opacity and blurRadius.
- Audio track fields observed: id, name, filePath, startTimeMs, endTimeMs, audioStartOffsetMs, volume, fadeInMs and fadeOutMs.
- Overlay position update actions change coordinates and opacity. This confirms a time-based layer model rather than a single flattened text/logo burn-in control.

### Audio processing and integrated tools

- Audio filters already identified in the ViewModel/helper analysis include chipmunk/monster pitch processing (sample-rate/atempo), telephone band-pass, robot (apulsator/chorus), echo (aecho), normalization (dynaudnorm) and compression (acompressor).
- The editor integrates subtitle translation, batch processing, stop translation, missing-line scan/retry and punctuation normalization.
- Editor TTS integrations include system/device voices, Piper Offline, Kokoro Offline Vietnamese, VieNeu Turbo Offline, VieNeu Nano Offline, Edge TTS Online, TikTok TTS Online and CapCut TTS Online. TikTok path requires a configured session ID; it must not be exposed as a public frontend secret.
- The editor also exposes font selection/management and image/logo overlays. The exact full font catalog, all filter parameter ranges, codec matrix and every timeline gesture have not yet been confirmed.

### Current Web comparison and actual gap

The existing Web editor is not a faithful implementation of this project model. A UI that only selects a video, shows a preview or exports a basic file is not parity. The Web port must preserve, at minimum:
1. Project lifecycle and selected source video.
2. Multi-layer timeline with text, image/logo and audio tracks, each with start/end times.
3. Overlay positioning, scaling/opacity, font styling, outline/background and blur.
4. Audio track offset, volume and fade-in/fade-out.
5. The actual audio effects and translation/TTS workflows, not inert controls.
6. Quality selection, render progress, cancellation/error handling and a playable exported result.

### Platform and implementation constraints

- Android uses app-private cache, native media APIs and an FFmpegKit integration. A static GitHub Pages page cannot call those Android APIs or access arbitrary local paths.
- Browser implementation needs a real media pipeline (for example, a browser-compatible FFmpeg/WASM build or WebCodecs where supported), browser file handles/object URLs, and explicit memory/storage checks. This is not a drop-in reuse of the Android renderer.
- High-resolution/long-video exports can exhaust mobile browser memory; the Web app must validate source dimensions/duration, show compatibility limits, and avoid promising 4K/2K until tested on target devices.
- Browser backgrounding/closing may interrupt processing; progress and cancellation must reflect actual worker/render state, not simulated percentages.
- No complete render command/codec settings or end-to-end exported file was validated in this audit. Do not claim identical output quality or feature parity yet.

### Implementation order

1. Rebuild the project data model and save/restore project state.
2. Implement a real preview plus timeline and editable text/image/audio tracks.
3. Add audio track timing/volume/fades and verified effects.
4. Connect subtitle translation and the same TTS engine adapters used by the standalone TTS screen.
5. Implement real render/export with capability checks and progress.
6. Compare output against Android using the same input clip and settings before declaring 1:1 parity.

This section records verified source contracts and known unknowns. It does not claim that the current Web editor has been upgraded or that export parity has been achieved.
