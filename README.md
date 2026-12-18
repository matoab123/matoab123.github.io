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

Trang �ang ch?y t?i: https://matoab123.github.io/

C?p nh?t: s?a file, commit r?i ch?y `git push live main` (trang t? c?p nh?t sau kho?ng 1 ph�t). Kho ri�ng t� `origin` ch? �? l�u b?n sao.
