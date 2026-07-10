# AuthKit - Frontend

A complete React frontend for the MERN authentication backend. Built with **React 19**, **Vite**, **TailwindCSS v4**, and shadcn.

---

## Features

| Feature                   | Route                    |
| ------------------------- | ------------------------ |
| Register                  | `/register`              |
| Login                     | `/login`                 |
| Email verification        | `/verify-email?token=`   |
| Resend verification email | `/resend-verification`   |
| Forgot password           | `/forgot-password`       |
| Reset password            | `/reset-password?token=` |
| Dashboard (profile)       | `/dashboard`             |
| Change password           | `/change-password`       |

- 🔄 **Silent token refresh** — access tokens (15 min) are refreshed automatically using stored refresh tokens (30 days)
- 🌙 **Dark mode** — respects system preference, persisted to `localStorage`
- 🛡️ **Route guards** — protected routes redirect unauthenticated users to `/login`
- 📱 **Responsive** — works on all screen sizes

---

## Project Structure

```
src/
├── api/
│   ├── axios.js
│   └── auth.js
├── components/
│   ├── layout/
│   │   └── AuthLayout.jsx
│   ├── ui/
│   │   ├── Button.jsx
│   │   ├── Input.jsx
│   │   └── index.jsx
│   ├── ProtectedRoute.jsx
│   ├── PublicRoute.jsx
│   └── ThemeToggle.jsx
├── contexts/
│   └── AuthContext.jsx
├── lib/
│   └── utils.js
└── pages/
    ├── Login.jsx
    ├── Register.jsx
    ├── VerifyEmail.jsx
    ├── ResendVerification.jsx
    ├── ForgotPassword.jsx
    ├── ResetPassword.jsx
    ├── Dashboard.jsx
    ├── ChangePassword.jsx
    └── NotFound.jsx
```

---

## Authentication Flow

### Token storage

Token stored in `localStorage` and `cookies`:

- `accessToken` — short-lived JWT (15 min)
- `refreshToken` — long lived (30 days)

### Automatic refresh

When any authenticated request returns `401`, the axios interceptor:

1. Calls `POST /api/v1/auth/refresh-token` with the stored refresh token
2. Stores the new token
3. Retries the original request
4. If refresh fails, clears tokens and fires `auth:logout` event → user is redirected to login

### Protected routes

`<ProtectedRoute>` reads `isAuthenticated` from `AuthContext`. While auth state is loading (checking `localStorage` token on first render), a spinner is shown. Once resolved, unauthenticated users are redirected to `/login` with the intended path saved in `location.state.from`.

---
