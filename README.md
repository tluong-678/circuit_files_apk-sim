sorry, this is Vietnamese language
APK created in wflow

# LogicCraft Android

Ứng dụng mô phỏng mạch logic kéo thả (WebView đóng gói từ `app/src/main/assets/index.html`).

## Tự động build APK bằng GitHub Actions

1. Khởi tạo Git và đẩy lên GitHub:
   ```bash
   git init
   git add .
   git commit -m "Initial LogicCraft Android project"
   git branch -M main
   git remote add origin <URL_REPO_GITHUB_CUA_BAN>
   git push -u origin main
   ```
2. Vào tab **Actions** trên GitHub, chọn workflow **Build Android APK**.
3. Sau khi chạy xong (~1–2 phút), tải file APK trong mục **Artifacts** (`LogicCraft-debug-apk`).
