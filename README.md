# token_auth (LAB: Security in NodeJS)

## How to run
```bash
npm install
node app.js
```
⚠️ MongoDB phải chạy trước (local hoặc docker).

---

## Endpoints & Test with POSTMAN

### Register
POST `/api/auth/register`  
Body JSON:
```json
{ "username": "bob", "email": "bob@example.com", "password": "123456" }
```
![register](public/results/register.png)

---

### Login
POST `/api/auth/login`  
Body JSON:
```json
{ "email": "bob@example.com", "password": "123456" }
```
Response: `{ "token": "..." }`  
![login](public/results/login.png)

---

### Profile (without token)
GET `/api/auth/profile`  
Expected: `{ "error": "Access denied" }`  
![profile_no_token](public/results/profile_no_token.png)

---

### Profile (with token)
GET `/api/auth/profile`  
Header:
```
Authorization: Bearer <token>
```
Ví dụ:
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```
Response: thông tin user  
![profile](public/results/profile.png)

---

## Token Expiration
Trong `auth.js`:
```js
const token = jwt.sign({ id: user._id }, 'secretKey', { expiresIn: '10s' });
```
Sau 10 giây, token hết hạn → gọi `/api/auth/profile` sẽ trả về `{ "error": "Invalid token" }`.

---

## Commit & push lên GitHub
```bash
git init
git add .
git commit -m "Token auth lab"
git remote add origin https://github.com/ngoc-gif/token_auth
git branch -M main
git push -u origin main
```