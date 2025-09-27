# local_passport_website

Một ứng dụng web demo đầy đủ được xây dựng bằng **Node.js**, **Express**, **EJS templates**, và **Passport.js (Local Strategy)**.  
Dự án này minh họa **xác thực dựa trên session** với MongoDB, bao gồm giao diện người dùng đầy đủ cho đăng ký, đăng nhập và quản lý hồ sơ người dùng.

---

## 1️⃣ Tổng quan
- **Express + EJS**: Mô hình MVC, render view phía server cho các trang Đăng ký, Đăng nhập và Hồ sơ.
- **Passport.js Local Strategy**: Xử lý xác thực với username/password.
- **express-session**: Lưu thông tin session; session ID được lưu trong cookie `connect.sid`.
- **MongoDB + Mongoose**: Lưu người dùng và dữ liệu session. Mật khẩu được băm bằng **bcrypt** trước khi lưu.
- Trang được bảo vệ: `/profile` chỉ có thể truy cập sau khi đăng nhập thành công.

Cấu trúc thư mục:
```
local_passport_website/
├─ app.js
├─ package.json
├─ package-lock.json
├─ config/
│   └─ passport.js
├─ models/
│   └─ User.js
├─ routes/
│   └─ auth.js
└─ views/
    ├─ register.ejs
    ├─ login.ejs
    └─ profile.ejs
```
Thành phần chính:
- `app.js` – file server chính; cấu hình MongoDB, session, Passport và mount routes.
- `config/passport.js` – Passport local strategy và logic serialize/deserialize.
- `models/User.js` – Schema Mongoose với bcrypt để băm mật khẩu.
- `routes/auth.js` – Routes cho đăng ký/đăng nhập/hồ sơ/đăng xuất.
- `views/` – Template EJS cho các trang giao diện.

---

## 2️⃣ Yêu cầu
- Node.js **v18+**
- MongoDB chạy cục bộ (mặc định: `mongodb://127.0.0.1:27017/passportAuth`)

Dependencies (từ package.json):
- express, ejs, express-session, mongoose
- passport, passport-local
- bcryptjs

---

## 3️⃣ Cài đặt & Khởi chạy
Clone hoặc copy dự án và cài đặt dependencies:
```bash
npm install

npm install connect-mongo
```

Khởi động MongoDB cục bộ:
```bash
mongod
```

Chạy server:
```bash
npm start
# hoặc
node app.js
```
Server sẽ khởi động tại: **http://localhost:3000**

---

## 4️⃣ Các bước kiểm thử

Ứng dụng được thiết kế chủ yếu cho **kiểm thử trên trình duyệt** sử dụng các form EJS.

### 4.1 Đăng ký
1. Truy cập: `http://localhost:3000/register`
2. Nhập **username** và **password** mới, gửi form.
3. Nếu thành công, bạn sẽ được chuyển hướng đến **/login**.
<img width="524" height="319" alt="image" src="https://github.com/user-attachments/assets/c7c95f6a-2b89-473b-a6be-393778bfc9fc" />

<img width="459" height="315" alt="image" src="https://github.com/user-attachments/assets/5853a0c2-de2c-4db1-be10-97b7a6db054f" />

Kiểm tra DB (tuỳ chọn):
```bash
mongosh
use passportAuth
db.users.find().pretty()
```
Bạn sẽ thấy user mới được tạo với mật khẩu đã được **băm**.
<img width="1407" height="456" alt="image" src="https://github.com/user-attachments/assets/43d023b5-0549-468d-8012-8136927061a0" />

### 4.2 Đăng nhập
1. Truy cập: `http://localhost:3000/login`
2. Nhập username và password đã đăng ký.
3. Nếu đúng, bạn sẽ được chuyển đến **/profile**.
<img width="459" height="329" alt="image" src="https://github.com/user-attachments/assets/2fdc8266-6129-45ab-a30d-fd02e1667cff" />

<img width="492" height="252" alt="image" src="https://github.com/user-attachments/assets/daa97804-de57-4ddb-ab5a-c128ff1f6b6c" />

Tại thời điểm này:
- Một session được tạo và lưu (collection: `sessions` nếu sử dụng connect-mongo).
<img width="1379" height="458" alt="image" src="https://github.com/user-attachments/assets/c196dcc2-26be-41fc-89c1-d6f76f95d434" />
- Cookie `connect.sid` được gửi tới trình duyệt.

### 4.3 Hồ sơ (Trang bảo vệ)
1. Truy cập: `http://localhost:3000/profile`
2. Trang hiển thị: `Welcome <username>` nếu đã đăng nhập.
<img width="559" height="271" alt="image" src="https://github.com/user-attachments/assets/a06a557b-f9cc-4d8e-acf3-42b24a857b2f" />
3. Nếu bạn **chưa đăng nhập** hoặc session hết hạn, bạn sẽ bị chuyển hướng trở lại **/login**.

### 4.4 Đăng xuất
1. Nhấn **Logout** tại trang profile hoặc truy cập `http://localhost:3000/logout`.
2. Thao tác này sẽ xoá cookie session và kết thúc session.
3. Truy cập `/profile` sau khi logout sẽ chuyển hướng về `/login`.

---

## 5️⃣ Kiểm thử bằng Postman (tuỳ chọn)

Mặc dù ứng dụng chủ yếu dành cho giao diện web, bạn cũng có thể kiểm thử API bằng Postman:

- **POST /register**
  - Body: `x-www-form-urlencoded` hoặc JSON `{ "username": "tenban", "password": "matkhau" }`
  - Tạo một user mới.
  <img width="1084" height="590" alt="image" src="https://github.com/user-attachments/assets/4b5e500a-62de-4b35-a02a-3987e625f029" />

  <img width="1391" height="588" alt="image" src="https://github.com/user-attachments/assets/ac53f408-3e87-41d5-a6ca-93b9acfcfec8" />

- **POST /login**
  - Body: `x-www-form-urlencoded` `{ "username": "tenban", "password": "matkhau" }`
  - Khởi tạo session và thiết lập cookie `connect.sid`.
  <img width="1077" height="636" alt="image" src="https://github.com/user-attachments/assets/9bb15a52-6925-4a4a-8bb0-2b7678ee33d7" />

  <img width="1407" height="580" alt="image" src="https://github.com/user-attachments/assets/40bcd908-ed20-4d61-88cc-44f8212d3099" />

- **GET /profile**
  - Yêu cầu phải gửi cookie `connect.sid`.
  <img width="1088" height="662" alt="image" src="https://github.com/user-attachments/assets/4887f89f-e797-45aa-ba72-66acdcd3f3d5" />

- **GET /logout**
  - Huỷ session và xoá cookie.
<img width="1093" height="762" alt="image" src="https://github.com/user-attachments/assets/5307773d-ac3f-4068-8438-175c06cb9a61" />

⚠️ Đảm bảo bật **Retain session cookies** trong cài đặt Postman để tự động đính kèm cookie trong các request tiếp theo.

---

## 6️⃣ Xử lý sự cố

| Vấn đề | Nguyên nhân | Giải pháp |
|-------|-------------|-----------|
| `E11000 duplicate key error` | Đăng ký với username đã tồn tại | Chọn một username khác |
| Luôn bị chuyển hướng đến `/login` dù đã đăng nhập | Cookie `connect.sid` không được lưu | Đảm bảo Postman/browser gửi cookie; kiểm tra cấu hình session |
| Lỗi kết nối MongoDB | MongoDB chưa chạy hoặc URI sai | Khởi động MongoDB, kiểm tra URI trong `app.js` |
| Sai mật khẩu | Password nhập sai | Reset mật khẩu hoặc kiểm tra lại bcrypt |

---

## 7️⃣ Ghi chú bảo mật cho Production
- Thay đổi session secret trong `app.js` (hiện là `"mysecret"`) thành chuỗi ngẫu nhiên, bảo mật.
- Sử dụng HTTPS và thiết lập `cookie: { secure: true, sameSite: 'lax' }` cùng với `app.set('trust proxy', 1)` khi deploy sau proxy.
- Lưu các thông tin nhạy cảm (DB URI, session secret) trong biến môi trường, nạp bằng dotenv.
- Cân nhắc thêm rate limiting hoặc CSRF protection khi triển khai production.

---

## 8️⃣ License
ISC
