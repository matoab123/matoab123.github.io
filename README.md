# GMAT mỗi ngày

Web luyện GMAT Focus Edition (thuần HTML/JS, không cần build).

- `index.html`: toàn bộ giao diện, máy tính trên màn hình (Data Insights), chấm điểm.
- `de/index.json`: danh sách đề; `de/<ngày>.json`: từng đề.

## Chạy thử trên máy
Phải chạy qua một web server tĩnh (mở file trực tiếp sẽ bị chặn đọc JSON), ví dụ:

    npx serve .

rồi mở địa chỉ hiện ra.

## Làm thành app
Có thể bọc bằng Capacitor (Android/iOS), Electron hoặc Tauri (máy tính), hoặc PWA.


Trang đang chạy tại: https://matoab123.github.io/

Cập nhật: sửa file, commit rồi chạy `git push live main` (trang tự cập nhật sau khoảng 1 phút). Kho riêng tư `origin` chỉ để lưu bản sao.
