# Các bước cho việc lớn của chị Linh

Mỗi bước: một thay đổi, một lệnh kiểm tra (đặt trong cặp dấu `), một kết quả mong đợi. Bước giữ nguyên kết quả làm trước. Trong bảng, dấu | của lệnh viết là \|, ví dụ `node src/app.js 2026-12-11 \| diff ban_luu.txt -`.

| Bước | Thay đổi | Lệnh kiểm tra | Kết quả mong đợi |
|---|---|---|---|
| 1 | Đổi trường `owner` thành `assignee` trong `src/tasks.js` và `src/report.js`; giữ nguyên dữ liệu và kết quả báo cáo. | `npm test` ; `node src/app.js 2026-12-11 \| diff ban_luu.txt -` ; `node src/app.js 2026-12-11 Nam` | `npm test` 4/4; báo cáo chung giống `ban_luu.txt`; báo cáo riêng của Nam không đổi. |
| 2 | Thêm `Ánh` vào `team` trong `src/team.js`. | `npm test` ; `node src/app.js 2026-12-11` | `npm test` 4/4; báo cáo chung có thêm `- Ánh: 0` sau `- An: 1`, các phần còn lại như bước 1. |
| 3 | Thêm mục `Việc chưa giao:` ở cuối `weeklyReport` trong `src/report.js`, liệt kê việc chưa xong và chưa có `assignee`. | `npm test` ; `node src/app.js 2026-12-11` ; `node src/app.js 2026-12-11 Nam` | `npm test` 4/4; báo cáo chung kết thúc bằng `Việc chưa giao:` và `- Cập nhật thư viện · 10/12`; báo cáo riêng của Nam không đổi. |
