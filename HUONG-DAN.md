# Cài Nhắc Xem TV (Google TV / Android TV 8 trở lên)

## 1. Tạo file APK (làm trên máy tính)
Cách A, không cần cài gì:
1. Tạo một repository mới trên github.com.
2. Giải nén, tải TẤT CẢ file lên, gồm cả thư mục ẩn `.github`.
3. Mở tab Actions, đợi "Build APK" chạy xong, tải `NhacXemTV-apk`.

Cách B: mở thư mục bằng Android Studio, chọn Build > Build APK.

## 2. Cài lên TV
1. TV: Cài đặt > Hệ thống > Giới thiệu, bấm 7 lần vào "Số bản dựng".
2. Bật "Gỡ lỗi USB" (hoặc gỡ lỗi qua mạng) trong Tùy chọn nhà phát triển.
3. Máy tính cùng Wi-Fi, đã có adb:

       adb connect <IP-của-TV>
       adb install app-debug.apk
       adb shell appops set vn.nhacxemtv SYSTEM_ALERT_WINDOW allow

4. Mở app, đặt mã PIN, nhập lịch học, bấm "Lưu và bật".
5. Tắt gỡ lỗi sau khi cài xong.

## 3. Thử nhanh
Đặt giới hạn 3, khóa sau 1, nhắc mỗi 1. Sau 1 phút hiện lời nhắc, phút thứ 3 cảnh báo,
phút thứ 4 khóa. Thử xong đặt lại 120 / 5 / 60.
Số phút đã xem trong ngày vẫn được giữ khi thử.

## Giới hạn
- Trẻ vẫn có thể buộc dừng hoặc gỡ app trong Cài đặt. Nên khóa Cài đặt bằng hồ sơ trẻ em nếu TV có.
- Đổi ngày trên TV sẽ đặt lại bộ đếm.
- Một số hãng tự tắt app chạy nền hoặc không cho đè lên cổng HDMI: cần thử trên TV thật.
- Mỗi lần build trên GitHub có chữ ký khác, muốn cài bản mới phải gỡ bản cũ (mất cài đặt).
