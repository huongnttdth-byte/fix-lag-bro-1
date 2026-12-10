# FF Xi Măng Pro – Booster & GFX 2.0.0

Ứng dụng Android độc lập, không liên kết với Garena. Kotlin + Java + XML; Android 11–15, không yêu cầu Root. Bản 2.0 thay hồ sơ gợi ý bằng lệnh Game Mode thật qua Shizuku UserService (ADB shell). Không ghi tệp game, không ép texture/shader, không tắt hiệu ứng chiến đấu, không thay đổi độ phân giải màn hình toàn hệ thống.

## Xuất APK bằng GitHub Actions (3 bước)

1. Giải nén ZIP, tạo repository trống trên GitHub, đưa toàn bộ nội dung dự án lên nhánh main hoặc master. Phải có `app/`, `build.gradle`, `settings.gradle`, `.github/workflows/build_apk.yml` ở thư mục gốc. Không chỉ tải ZIP lên. Git CLI: `git init -b main`, `git add .`, `git commit -m "FF GFX v2"`, `git remote add origin URL_REPO`, `git push -u origin main`.
2. Mở Actions → Build FF Xi Mang Pro APK. Workflow tự chạy khi push hoặc nhấn Run workflow. Đợi job báo thành công; nếu lỗi, đọc log build/lint. CI dùng JDK 17, SDK 35, Gradle 8.9, assembleDebug/lintDebug và xác minh chữ ký APK.
3. Mở lượt chạy thành công → Artifacts → FF-Xi-Mang-Pro-APK, tải về, giải nén `FF-Xi-Mang-Pro-debug.apk` và cài trên điện thoại. APK debug được ký tự động, có thể cần gỡ bản cũ nếu khóa ký khác (mất dữ liệu cục bộ, xuất log trước). Nếu Actions bị vô hiệu, bật trong Settings của repo.

## GFX thực thi

- Chọn một trong 3 game đã cài: `com.garena.ffvn`, `com.dts.freefireth`, `com.dts.freefiremax`. Không quét package ngoài danh sách.
- Khởi động Shizuku chính thức bằng Wireless debugging và cấp quyền trong app. Đóng game trước khi áp dụng, vì Game Mode có thể làm game khởi động lại hoặc cần mở lại game để thấy hiệu lực.
- Nút Xi Măng Nhẹ chọn 75%/60 FPS rồi thực thi; Siêu Xi Măng chọn 50%/90 FPS rồi thực thi. Có thể tự chọn 40%, 50%, 75% và 60/90 FPS, nhấn ÁP DỤNG. Các tên nút không đồng nghĩa sửa texture.
- Android 13 AOSP: `cmd game set --mode 2 --downscale 0.5 --fps 90 PACKAGE`, sau đó `cmd game mode performance PACKAGE`; đọc cấu hình bằng `cmd game list PACKAGE`. Game phải hỗ trợ Performance. Firmware khác có thể dùng cú pháp khác hoặc từ chối.
- Android 14/15 AOSP: `cmd game set --downscale 0.5 --fps 90 PACKAGE`, sau đó `cmd game mode custom PACKAGE`; đọc lại bằng `cmd game list-modes PACKAGE` và `cmd game list-configs PACKAGE`. Không dùng `--mode performance` trên các bản này vì trình phân tích có thể yêu cầu số hoặc dùng Custom mặc định.
- Android 12: chỉ nút Performance/Standard; không có override GFX trong app. Android 11: chỉ tính năng không dùng Game Mode. Không tự động sửa device_config, platform_compat hoặc hệ thống khác để vượt trường hợp không hỗ trợ.
- Mọi lệnh chạy trong Java UserService có danh sách package và giá trị cố định, dùng ProcessBuilder, timeout 8 giây/lệnh, ghi stdout/stderr và exit code. Không có shell tùy ý. Log OK chỉ có nghĩa các lệnh thay đổi trả thành công, không phải đo thực tế. Đọc lại cấu hình để tự đối chiếu giá trị và mode. Nếu bước đọc lại thất bại, log ghi rõ. Nếu một lệnh thất bại, có thể đã thay đổi một phần; nhấn hoàn tác, kiểm tra lại.
- App lưu bản chụp văn bản trước lần áp dụng đầu tiên thành công truy vấn và log lần gần nhất riêng từng package. Có nút xuất qua SAF. Không phải bản sao tệp game và không thể dùng để khôi phục chính xác trạng thái OEM. Nút hoàn tác trên 13 gọi `cmd game reset --mode performance PACKAGE` rồi Standard; trên 14/15 yêu cầu Standard, `cmd game set --downscale disable --fps 0 PACKAGE`, rồi Standard. Một số firmware 14 cũ có thể từ chối fps 0; kiểm tra log, Standard vẫn được yêu cầu. Đây là reset/neutralize cấu hình hệ thống tương ứng, không phải khôi phục chính xác mọi override có sẵn. Nên xuất log trước khi thay đổi.
- Tùy chọn tự áp dụng khi mở game chạy lệnh thật trước khi gửi intent khởi chạy; nếu lỗi, không tự mở. Trên Android 12 chỉ yêu cầu Performance. Nếu muốn khởi chạy bình thường, bỏ chọn tùy chọn này.

## Booster, DND, overlay

Duy trì quét 3 game, RAM khả dụng (ActivityManager), nhiệt độ pin và Hz màn hình. FPS game không đo được bằng mã này, hiển thị N/A. Không force-stop ứng dụng khác. Nút quản lý ứng dụng mở Settings. DND ưu tiên dùng quyền Notification Policy; ngoại lệ theo thiết lập hệ thống. Android 15 có quy tắc DND theo ứng dụng. Khôi phục DND khi dừng phiên; nếu tiến trình bị dừng đột ngột, mở lại app và nhấn khôi phục DND.

Overlay cần quyền hiển thị trên ứng dụng khác, usage access và thông báo (Android 13+). Nút FF có thể kéo và mở bảng telemetry khi game đã chọn ở tiền cảnh, tùy giới hạn OEM. Dừng qua thông báo hoặc màn hình chính. Tự dừng sau khoảng 2 phút không nhận diện game ở tiền cảnh. Không cam kết được phép dùng overlay trong mọi game.

## Giới hạn quan trọng

Game Mode can thiệp backbuffer cấp Android, không phải render scale 3D riêng của Unity. HUD có thể bị ảnh hưởng. Không làm bề mặt phẳng thực sự, không xóa hiệu ứng khói hoặc bóng. FPS throttling chỉ giới hạn khung hình; không mở khóa 90 FPS nếu game/thiết bị không hỗ trợ. Giảm tải GPU có thể giúp FPS ổn định nhưng không bảo đảm. Android/OEM/game có thể bỏ qua override. Không bảo đảm tránh mọi quy định anti-cheat; Garena có thể xử lý công cụ không được phép. Không cung cấp tệp config game giả, vì chưa có định dạng/đường dẫn cấu hình thật được xác minh. SAF trên Android 11+ hạn chế Android/data; Shizuku không bảo đảm quyền ghi trên mọi thiết bị. Không có chức năng ghi đè dữ liệu Free Fire.

## Mã nguồn và kiểm thử

- `GameModeService.java`, `IGameMode.aidl`, `ShizukuBridge.kt`: thực thi lệnh hệ thống thật qua IPC.
- `MainActivity.kt`, `activity_main.xml`: giao diện và điều phối. `Games.kt`: nhận diện package. `Dnd.kt`, `Telemetry.kt`, `OverlayService.kt`: tính năng hệ thống.
- `.github/workflows/build_apk.yml`: build APK debug. Cục bộ cần Android SDK 35, JDK 17, Gradle 8.9; chạy `gradle :app:assembleDebug :app:lintDebug`.
- Kiểm thử thật: từ chối quyền Shizuku, chọn game chưa cài, chạy đọc cấu hình, áp dụng 50%/90, đối chiếu log, mở lại game, kiểm tra hiển thị/FPS bằng công cụ hệ thống đáng tin cậy, hoàn tác và đọc lại. Kiểm tra cả Android 13 và 14/15; Android 11/12 phải báo giới hạn phù hợp. Kiểm tra DND, overlay và export SAF.
- Trạng thái: kiểm tra tĩnh XML, workflow, ID, ZIP; chưa build/cài trên máy Android thật do môi trường thiếu Android SDK/Gradle. Không có APK đã biên dịch hoặc chứng nhận tương thích.

## Tham khảo

- https://developer.android.com/games/optimize/adpf/gamemode/gamemode-interventions
- https://developer.android.com/games/optimize/adpf/gamemode/fps-throttling
- https://github.com/aosp-mirror/platform_frameworks_base/blob/android-13.0.0_r1/services/core/java/com/android/server/app/GameManagerShellCommand.java
- https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android15-release/services/core/java/com/android/server/app/GameManagerShellCommand.java
- https://github.com/RikkaApps/Shizuku-API
- https://ffsupport.garena.com/hc/en-us/articles/4412913831194-Anti-Hack-FAQ
