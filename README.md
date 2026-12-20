<p align="center">
  <img src="assets/icon.png" width="120" height="120" alt="YouTube Touch Icon" />
</p>

<h1 align="center">YouTube Touch — Kênh phát hành chính thức (Windows 11 & Android)</h1>

<p align="center">
  Trang phân phối các bản cài đặt chính thức của <strong>YouTube Touch</strong> dành cho <strong>Windows 11</strong> và <strong>Android</strong> — ứng dụng xem YouTube giao diện gọn nhẹ, tối ưu màn hình cảm ứng, an toàn cho trẻ em và tích hợp tự động cập nhật.
</p>

> **Trang web chính thức:** [https://youtube-touch.vercel.app](https://youtube-touch.vercel.app)  
> **Tải bản cài đặt mới nhất tại mục [Releases](https://github.com/khuongnv/youtube-touch-kiosk-releases/releases/latest)**

---

## Tải về & Cài đặt

| Nền tảng | Định dạng file | Hướng dẫn cài đặt nhanh |
| :--- | :--- | :--- |
| **Windows 11 (x64)** | `*-setup.exe` hoặc `*.msi` | Tải file từ mục **Releases** và chạy cài đặt như phần mềm Windows thông thường. |
| **Android (arm64)** | `*.apk` | Tải file `.apk` về máy, mở file để cài đặt (cấp quyền **Cài đặt ứng dụng không xác định** nếu Android yêu cầu). |

---

## Trang web chính thức

Bên cạnh kho phát hành trên GitHub, **YouTube Touch** có trang web công khai tại **[https://youtube-touch.vercel.app](https://youtube-touch.vercel.app)** với đầy đủ thông tin, mô phỏng tương tác và tài liệu hướng dẫn:

- **Giới thiệu & giải pháp Kiosk:** Trình bày tổng quan các vấn đề thường gặp khi mở YouTube cho trẻ trên trình duyệt và cách YouTube Touch xử lý (chặn quảng cáo 2 lớp & loại bỏ Shorts, khóa chạm toàn màn hình Kiosk, tách biệt lịch sử cục bộ không cần đăng nhập Google, giao diện cảm ứng nút lớn).
- **Mô phỏng giao diện tương tác trực tiếp:** Dùng thử giao diện Kiosk ngay trên trình duyệt mà không cần cài đặt — trải nghiệm thao tác nhấn giữ nút bánh răng (**`⚙`**) 0.6 giây, đổi vị trí thanh menu dưới (Ghim giữa / Gom trái / Gom phải tự thu gọn), thay đổi bố cục lưới (`4×3` – `7×4`), thử lọc độ tuổi, Toàn màn hình Kiosk, Phóng to video và Khóa màn hình trẻ em.
- **Hướng dẫn sử dụng trực quan:** Tích hợp video hướng dẫn, hình ảnh thực tế của ứng dụng, lộ trình thiết lập 4 bước và bảng tóm tắt thao tác nhanh / phím tắt Windows (Cheat Sheet).
- **Trung tâm tải xuống & kiểm tra SHA256:** Lọc nhanh các phiên bản phát hành theo nền tảng (Windows / Android), tải trực tiếp bộ cài từ GitHub Releases kèm ghi chú phát hành (Changelog), mã **SHA256 Checksum** và lệnh kiểm tra toàn vẹn (`certutil` / `sha256sum`).

---

## Tính năng nổi bật

### Dùng chung trên cả Windows & Android
- **Giao diện sạch sẽ, dễ chạm:** Loại bỏ bình luận và các nút thừa dễ bấm nhầm; trình phát tách riêng phần danh sách video liên quan.
- **Lọc nội dung & Giới hạn độ tuổi:** Tùy chọn mốc tuổi (`3+`, `13+`, `18+` hoặc `Tắt`) và lọc tiêu đề ngoài hệ chữ Latin/tiếng Việt.
- **Trang chủ & Lịch sử thông minh:** Trang chủ ưu tiên các video được xem nhiều nhất; tab Lịch sử sắp xếp theo thời gian xem gần nhất và cho phép xóa từng video.
- **Cài đặt bảo vệ trẻ em (`⚙`):** Nhấn giữ nút bánh răng (**`⚙`**) khoảng **0.6 giây** để mở bảng Cài đặt (Chặn quảng cáo, Tự động bỏ qua, Giới hạn độ tuổi, Trượt để khóa màn hình và Trượt để thoát ứng dụng).
- **Tự động cập nhật:** Ứng dụng tự kiểm tra phiên bản mới từ trang Releases này khi khởi động (hoặc kiểm tra thủ công trong mục Cài đặt).

### Phiên bản Windows 11
- Chạy toàn màn hình cấp hệ thống (che Taskbar, ẩn thanh tiêu đề), chống chụm/vuốt thoát trang trên màn hình cảm ứng.
- Tùy chỉnh bố cục lưới video (`4×3` đến `7×4`) và vị trí thanh điều hướng dưới đáy.
- **Phím tắt cho người lớn:**
  - `Ctrl + Shift + F`: Bật / tắt chế độ toàn màn hình.
  - `Ctrl + Shift + L`: Bật / tắt nhanh khóa màn hình trẻ em.
  - `Ctrl + Shift + Q`: Thoát ứng dụng ngay lập tức.
- **Khuyến nghị Windows 11:** Vào **Settings > Bluetooth & devices > Touch** và tắt **Three- and four-finger touch gestures** để trẻ không vô tình thu nhỏ cửa sổ khi chạm nhiều ngón tay.

### Phiên bản Android
- Thiết kế màn hình dọc tối ưu cho điện thoại với **Sidebar** gọn gàng, ô tìm kiếm kèm lịch sử từ khóa và mục Hướng dẫn sử dụng tích hợp sẵn.
- Hỗ trợ tùy chọn phát âm thanh nền và tự tải/cài đặt bản cập nhật `.apk` mới ngay trong ứng dụng.

---

## Lưu ý

- Ứng dụng phục vụ mục đích **cá nhân, phi thương mại**, không liên kết hay đại diện cho **Google LLC / YouTube**.
