# Tu Tiên Pixel 2D (Godot 4.3)

Game tu tiên pixel 2D thế giới mở cho Android, đồ họa pixel vẽ bằng code (không cần file ảnh).
- 7 chức nghiệp (Kiếm/Phàm/Quỷ/Độc/Đan/Cung/Hợp Hoan tu), nam/nữ, mỗi nghề có kỹ năng riêng
- 9 cảnh giới x 9 tầng (81 cấp), độ kiếp ở tầng 9, 54 loại quái có hình khác nhau
- Thôn khởi đầu (NPC bán đan, nhiệm vụ, tông môn) + 3 chương, 24 tông môn
- 4 loại linh thạch, 5 phẩm giai pháp bảo (tỉ lệ rơi theo cấp quái và sinh lực người chơi)
- Tự nhặt đồ, tự đánh (auto farm), cài đặt đồ họa Thấp/Vừa/Cao, cần điều khiển ảo, lưu game tự động

## Build APK bằng GitHub (chỉ cần điện thoại)
1. Tạo repo mới trên GitHub.
2. Add file > Create new file, tên `.github/workflows/build.yml`, dán nội dung file build.yml.
3. Add file > Upload files, tải lên `game.zip` (giữ nguyên, không giải nén).
4. Chờ tab Actions chạy xong (khoảng 5-10 phút), rồi vào Releases tải `TuTienPixel.apk` và cài.
