Mã nhóm: C2SE.03
Tên đề tài: NIOM&CE

Họ tên thành viên:
- Phạm Đức Hoàng Vũ
- Võ Thị Hà Vy
- Phạm Thục Anh
- Trần Thị Thanh Giang
- Ngô Nguyễn Thùy Linh

Họ và tên mentor:
- Lê Duy Linh

Tools cần có:
- Node.js (v16+)
- npm hoặc yarn
- Git
- Vite (frontend - cài qua package.json)
- Expo CLI (cho mobile app) — `npm install -g expo-cli`
- Android Studio / Xcode (để chạy emulator, tuỳ hệ điều hành)
- Cơ sở dữ liệu (nếu backend dùng): PostgreSQL hoặc SQL Server
- Trình duyệt hiện đại (Chrome, Edge)
- VS Code (khuyến nghị)

Cách cài đặt và chạy chương trình:
1) Lấy mã nguồn:
   `git clone <repo-url>`
   `cd <repo-folder>`

2) Backend (my-node-app):
   `cd my-node-app`
   `npm install`
   - Tạo file cấu hình môi trường `.env` (port, DB connection string,...)
   - Chạy migration nếu cần: `node scripts/runMigrations.js`
   - Khởi động server: `npm start` hoặc `node src/index.js`

3) Frontend Web (my-app):
   `cd my-app`
   `npm install`
   `npm run dev` (hoặc `npm start` nếu project dùng script đó)
   - Mở trình duyệt theo địa chỉ terminal hiển thị (thường `http://localhost:5173` với Vite)

4) Mobile App (MyNailApp - Expo):
   `cd MyNailApp`
   `npm install`
   `expo start`
   - Dùng Expo Go (quét QR) hoặc chạy trên emulator (Android Studio / iOS Simulator)

5) Flow chạy từ web tới app:
   - Bật Backend trước (đảm bảo API server đang chạy và có thể truy cập).
   - Bật Frontend Web, kiểm tra chức năng trên trình duyệt.
   - Bật Mobile App (Expo). Đảm bảo cấu hình API trong mobile trỏ đến backend (sử dụng địa chỉ IP LAN thay vì `localhost` khi test trên thiết bị thật).
   - Kiểm tra đồng bộ dữ liệu: tạo/đăng nhập người dùng trên web và quan sát app lấy được dữ liệu từ cùng backend.

Lưu ý nhanh:
- Nếu dùng thiết bị thật để test mobile, đổi `localhost` thành IP máy chạy server (ví dụ `192.168.x.x`) trong cấu hình app.
- Kiểm tra ports (backend, Vite) không bị trùng.
- Đọc file README hoặc `package.json` trong từng thư mục để biết script cụ thể nếu khác tên.

Liên hệ nhóm nếu cần hướng dẫn chi tiết từng bước hoặc cấu hình môi trường cụ thể.
