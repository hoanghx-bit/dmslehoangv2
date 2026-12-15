# DMS Lê Hoàng (PWA)

Gói gồm: `index.html`, `manifest.webmanifest`, `sw.js`, thư mục `icons/`, `.nojekyll`.

## Đưa lên GitHub Pages (bắt buộc dùng HTTPS)
1. Tạo repo mới, tải TOÀN BỘ nội dung thư mục này lên (giữ nguyên thư mục `icons`).
2. Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.
3. Mở `https://<tên-bạn>.github.io/<tên-repo>/` bằng Chrome (Android) → menu ⋮ → "Cài đặt ứng dụng".
   iPhone: Safari → Chia sẻ → "Thêm vào Màn hình chính".

## Tạo file APK
1. Vào https://www.pwabuilder.com, dán địa chỉ GitHub Pages ở bước trên, bấm Start.
2. Mục Android → Generate Package → để mặc định → tải file .zip về.
3. Trong zip có `.apk` (để cài thử) và `.aab` (để đăng Google Play), kèm file khóa ký `signing.keystore` + mật khẩu: HÃY SAO LƯU.
4. Chép `.apk` vào điện thoại, cho phép "Cài từ nguồn không xác định" rồi cài.
