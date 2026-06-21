# 📄 HireReady — AI-Powered Resume Analyzer

> **Land your dream job with an AI-optimized resume.**

HireReady is a full-stack web application that uses **Google Gemini AI** to analyze your resume against job descriptions, providing an instant match score, missing keyword analysis, and actionable improvement suggestions — completely **free**.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🤖 **AI Resume Scoring** | Upload your resume and get a match score (0–100) against any job description using Gemini 2.5 Flash |
| 🔍 **Missing Skills Detection** | Identifies keywords and skills that recruiters are looking for but are missing from your resume |
| 💡 **Smart Suggestions** | Receive concise, AI-generated improvement tips to boost your resume's impact |
| 📊 **Resume History** | View all your past resume analyses in one place (up to 3 free analyses per account) |
| 📈 **Trending Jobs** | Browse AI-curated trending job roles to stay ahead of the market |
| 🔐 **Secure Authentication** | JWT-based login system with email OTP verification |
| 📧 **Email Verification** | Nodemailer-powered OTP flow to verify user accounts |
| 📱 **Responsive Design** | Fully responsive UI built with TailwindCSS v4 and Framer Motion animations |

---

## 🛠️ Tech Stack

### Frontend
- **React 19** — UI library
- **Vite 7** — Build tool & dev server
- **TailwindCSS 4** — Utility-first styling
- **Redux Toolkit** — State management
- **React Router v7** — Client-side routing
- **Framer Motion** — Smooth animations
- **Lucide React** — Icon library
- **PDF.js** — Client-side PDF text extraction
- **Axios** — HTTP client

### Backend
- **Node.js + Express 5** — Server framework
- **MongoDB + Mongoose** — Database & ODM
- **Google Gemini AI** (`@google/genai`) — AI-powered resume analysis
- **JWT** (`jsonwebtoken`) — Authentication tokens
- **bcrypt** — Password hashing
- **Nodemailer** — Email OTP delivery
- **cookie-parser** — Secure cookie handling

---

## 📁 Project Structure

```
HireReady/
├── backend/
│   ├── config/            # Database name config
│   ├── controllers/       # Route handlers (user, resume)
│   ├── database/          # MongoDB connection setup
│   ├── middleware/         # JWT auth middleware
│   ├── models/            # Mongoose schemas (User, ResumeAnalysis, Interview)
│   ├── routes/            # API route definitions
│   ├── utils/             # Gemini AI integration, OTP email, trending jobs
│   ├── app.js             # Express app configuration
│   └── server.js          # Server entry point
│
├── frontend/
│   ├── public/            # Static assets
│   └── src/
│       ├── assets/        # Images & media
│       ├── components/    # Reusable UI components (Navbar, Footer, About, etc.)
│       ├── pages/         # Route pages (Landing, Auth, Home, Resume Score, etc.)
│       ├── redux/         # Redux store & slices
│       ├── utils/         # Route guards (ProtectedRoute)
│       ├── App.jsx        # Root component with routing
│       └── main.jsx       # App entry point
│
├── .env                   # Environment variables (not committed)
├── .gitignore
├── package.json           # Root package.json (backend dependencies + scripts)
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** v18 or higher
- **MongoDB** running locally or a MongoDB Atlas URI
- **Gemini API Key** from [Google AI Studio](https://aistudio.google.com/apikey)
- **Gmail App Password** for email OTP (optional for local dev)

### 1. Clone the Repository

```bash
git clone https://github.com/amangupta0041/HireReady.git
cd HireReady
```

### 2. Configure Environment Variables

Create a `.env` file in the root directory:

```env
PORT=4000
MONGODB_URI=mongodb://127.0.0.1:27017/hireready
ACESS_TOKEN_SECRET=your_jwt_secret_here
ACESS_TOKEN_EXPIRY=7d
GEMINI_API_KEY=your_gemini_api_key_here
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
MY_EMAIL=your_email@gmail.com
MY_PASSWORD=your_gmail_app_password
FRONTEND_URL=http://localhost:5173
```

> **Note:** To generate a Gmail App Password, enable 2-Step Verification on your Google account and create an App Password at [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords).

### 3. Install Dependencies

```bash
# Install backend dependencies
npm install

# Install frontend dependencies
npm install --prefix frontend
```

### 4. Run the Application

**Development mode (backend + frontend separately):**

```bash
# Terminal 1 — Start backend
npm run dev

# Terminal 2 — Start frontend
cd frontend && npm run dev
```

**Production build:**

```bash
npm run build
npm start
```

The backend runs on `http://localhost:4000` and the frontend dev server on `http://localhost:5173`.

---

## 🔗 API Endpoints

### Authentication

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/register` | Register a new user |
| `POST` | `/api/v1/otpverification` | Verify email with OTP |
| `POST` | `/api/v1/login` | Login and receive JWT |
| `GET`  | `/api/v1/logout` | Logout and clear cookie |
| `GET`  | `/api/v1/trendingjob` | Get AI-curated trending jobs |

### Resume Analysis

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/getresumescore` | Analyze resume against a job description |
| `GET`  | `/api/v1/getallpreviousresponse` | Fetch all past resume analyses |

> All resume endpoints require authentication via JWT cookie.

---

## 📸 Screenshots

<!-- Add screenshots of your application here -->
<!-- ![Landing Page](./screenshots/landing.png) -->
<!-- ![Resume Analysis](./screenshots/analysis.png) -->

---

## 🤝 Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📜 License

This project is licensed under the **ISC License**.

---

## 👤 Author

**Aman Gupta**

- GitHub: [@amangupta0041](https://github.com/amangupta0041)
- LinkedIn: [Aman Kumar G](https://www.linkedin.com/in/aman-kumar-g-6440a3272/)

---

<p align="center">
  Made with ❤️ by Aman Gupta
</p>
