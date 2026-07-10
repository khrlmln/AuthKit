# AuthKit — Production-Ready MERN Authentication System

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-Express-339933?logo=node.js&logoColor=green" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=blue" />
  <img src="https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=green" />
  <img src="https://img.shields.io/badge/TailwindCSS-v4-38BDF8?logo=tailwindcss&logoColor=blue" />
  <img src="https://img.shields.io/badge/JWT-Authentication-black?logo=jsonwebtokens" />
  <img src="https://img.shields.io/badge/License-MIT-blue.svg" />
</p>

A modern, production-inspired **full-stack authentication platform** built with the **MERN Stack**. The project demonstrates scalable architecture, secure authentication, robust backend security, modern React development, and deployment-ready best practices.

Designed as a portfolio-quality project that reflects how authentication systems are implemented in real-world applications.

---

## 🌐 Live Demo

| Application | URL                                    |
| ----------- | -------------------------------------- |
| Frontend    | **https://authapp.milankharel.com.np** |
| Backend API | **https://authapi.milankharel.com.np** |

---

# ✨ Features

## 🔐 Authentication

- User Registration
- Secure Login
- Logout
- JWT Authentication
- Access & Refresh Tokens
- Refresh Token Rotation
- Persistent Login
- Protected Routes

---

## 📧 Email Features

- Email Verification
- Verification Link
- Resend Verification Email
- Welcome Email
- Forgot Password
- Password Reset

---

## 🛡 Security

- Password Hashing (bcrypt)
- JWT Authentication
- Refresh Token Hashing
- Email Verification Token Hashing
- Password Reset Token Hashing
- Helmet Security Headers
- CORS Configuration
- HTTP-only Cookies
- Route Protection
- Request Validation
- Bot & Rate Limiting (Arcjet)

---

## ⚙ Backend Features

- Layered Architecture
- Controllers
- Services
- Models
- Routes
- Validation Layer
- Centralized Error Handling
- Async Error Wrapper
- Custom AppError Class
- Environment-based Configuration

---

## 🎨 Frontend Features

- React 19
- Vite
- Tailwind CSS v4
- Modern UI Components
- Responsive Design
- Dark Mode
- Axios API Layer
- Automatic Token Refresh
- Route Guards
- Authentication Context
- Loading States
- Error Handling

---

# 🏗 Tech Stack

## Frontend

- React 19
- Vite
- Tailwind CSS v4
- React Router
- Axios
- Context API

## Backend

- Node.js
- Express.js
- MongoDB
- Mongoose
- Joi
- JWT
- bcrypt
- Resend

## Security

- Helmet
- CORS
- Arcjet
- Cookie Parser

---

# 📁 Project Structure

```text
authkit/
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── docs/
│   │   ├── middlewares/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── utils/
│   │   ├── validators/
│   │   └── app.js
│   │
│   ├── server.js
│   └── README.md
│
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   ├── contexts/
│   │   ├── pages/
│   │   ├── lib/
│   │
│   └── README.md
│
└── README.md
```

---

# 🔄 Authentication Flow

```text
Register
     │
     ▼
Email Verification
     │
     ▼
Login
     │
     ▼
Access Token + Refresh Token
     │
     ▼
Protected Routes
     │
     ▼
Automatic Token Refresh
     │
     ▼
Logout
```

---

# 🚀 Getting Started

## 1. Clone the repository

```bash
git clone https://github.com/khrlmln/authkit.git

cd authkit
```

---

## 2. Install dependencies

### Backend

```bash
cd backend
npm install
```

### Frontend

```bash
cd ../frontend
npm install
```

---

## 3. Configure Environment Variables

### Backend (`backend/.env`)

```env
PORT=5000

MONGODB_URI=

JWT_ACCESS_SECRET=
JWT_REFRESH_SECRET=

CLIENT_URL=http://localhost:5173
APP_URL=http://localhost:5173

RESEND_API_KEY=
EMAIL_FROM=
```

---

### Frontend (`frontend/.env`)

```env
VITE_API_URL=http://localhost:5000
```

---

## 4. Start Development Servers

### Backend

```bash
cd backend

npm run dev
```

---

### Frontend

```bash
cd frontend

npm run dev
```

---

## Local URLs

Frontend

```
http://localhost:5173
```

Backend

```
http://localhost:5000
```

---

# 📚 Documentation

- **Backend Documentation:** `backend/README.md`
- **Frontend Documentation:** `frontend/README.md`

Each directory contains detailed documentation covering architecture, setup instructions, project structure, and implementation details.

---

# 🎯 Learning Objectives

This project demonstrates:

- Production-ready MERN architecture
- JWT Authentication
- Refresh Token Rotation
- Email Verification
- Password Reset Flow
- Secure Cookie Authentication
- Modern React Patterns
- Protected Routing
- API Integration
- Error Handling
- Validation
- Deployment Best Practices

---

# 👨‍💻 Author

**Milan Kharel**

- Website: https://milankharel.com.np
- GitHub: https://github.com/khrlmln
- LinkedIn: https://linkedin.com/in/khrlmln

---

# ⭐ Support

If you found this project helpful, consider giving it a ⭐ on GitHub.
