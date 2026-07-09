# 🔐 JWT Authentication Demo (React + Node.js)

A simple full-stack JWT (JSON Web Token) Authentication application built using **React**, **Node.js**, and **Express**. This project demonstrates user registration, login, JWT generation, and access to protected routes.

---

## 📌 Features

- ✅ User Registration
- ✅ User Login
- ✅ JWT Authentication
- ✅ Protected API Route
- ✅ Logout Functionality
- ✅ Responsive React UI
- ✅ Error Handling
- ✅ Simple and Easy to Understand Code

---

## 🛠️ Tech Stack

### Frontend
- React
- Vite
- CSS3
- Fetch API

### Backend
- Node.js
- Express.js
- JWT (jsonwebtoken)
- bcryptjs
- CORS

---

## 📁 Project Structure

```
project-folder/
│
├── backend/
│   ├── index.js
│   ├── package.json
│   └── ...
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   └── main.jsx
│   ├── package.json
│   └── ...
│
└── README.md
```

---

## 🚀 Getting Started

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/yourusername/jwt-auth-demo.git
```

```bash
cd jwt-auth-demo
```

---

## 📦 Backend Setup

Move into backend folder

```bash
cd backend
```

Install dependencies

```bash
npm install
```

Start the backend server

```bash
node index.js
```

Server runs on

```
http://localhost:5000
```

---

## 💻 Frontend Setup

Open another terminal

```bash
cd frontend
```

Install dependencies

```bash
npm install
```

Run React application

```bash
npm run dev
```

Frontend runs on

```
http://localhost:5173
```

---

## 🔗 API Endpoints

### Register

**POST**

```
/register
```

Request

```json
{
    "username":"john",
    "password":"123456"
}
```

Response

```json
{
    "message":"User registered successfully"
}
```

---

### Login

**POST**

```
/login
```

Request

```json
{
    "username":"john",
    "password":"123456"
}
```

Response

```json
{
    "token":"JWT_TOKEN"
}
```

---

### Protected Route

**GET**

```
/profile
```

Headers

```
Authorization: Bearer JWT_TOKEN
```

Response

```json
{
    "message":"Protected profile data"
}
```

---

## 🔒 Authentication Flow

1. User creates an account.
2. User logs in using username and password.
3. Server validates credentials.
4. Server generates a JWT token.
5. Frontend stores the token.
6. Token is sent inside the Authorization header.
7. Protected routes verify the token before sending data.

---

## 🖥️ User Interface

### Logged Out

- Register Account
- Login
- Error Messages
- Success Messages

### Logged In

- JWT Token Preview
- Access Protected Route
- Logout Button

---

## 📷 Screenshots

Add screenshots here after uploading images.

Example:

```
screenshots/
    login.png
    register.png
    dashboard.png
```

---

## ⚙️ Environment

Backend

```
PORT=5000
JWT_SECRET=your_secret_key
```

---

## 📚 Dependencies

### Frontend

- React
- Vite

### Backend

- express
- cors
- jsonwebtoken
- bcryptjs

---

## 📖 Learning Objectives

This project demonstrates:

- React Forms
- React useState
- Fetch API
- Express Routing
- JWT Authentication
- Middleware
- Password Hashing
- REST API Development

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a new branch.

```
git checkout -b feature-name
```

3. Commit changes.

```
git commit -m "Added new feature"
```

4. Push branch.

```
git push origin feature-name
```

5. Open a Pull Request.

---

## ⭐ Future Improvements

- MongoDB Database
- SQLite Support
- MySQL Support
- Refresh Tokens
- User Roles
- Profile Update
- Forgot Password
- Email Verification
- Dark Mode
- Remember Me
- Dashboard UI

---

## 👨‍💻 Author

**Vinayak Karaguppi**

GitHub:
https://github.com/yourusername

LinkedIn:
https://linkedin.com/in/yourprofile

---

## 📄 License

This project is licensed under the MIT License.

---

## ⭐ If you found this project useful

Please give the repository a ⭐ on GitHub.

Happy Coding! 🚀
