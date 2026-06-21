# HireReady — Frontend

The frontend for HireReady, built with **React 19**, **Vite 7**, and **TailwindCSS 4**.

## Tech Stack

- **React 19** + **Vite 7** — Fast development and production builds
- **TailwindCSS 4** — Utility-first styling via `@tailwindcss/vite`
- **Redux Toolkit** — Global state management
- **React Router v7** — Client-side routing with protected routes
- **Framer Motion** — Page transitions and micro-animations
- **PDF.js** — Extract text from uploaded PDF resumes
- **Axios** — API communication with the backend
- **Lucide React** — Modern icon set

## Scripts

```bash
npm run dev      # Start Vite dev server on http://localhost:5173
npm run build    # Create production build in /dist
npm run preview  # Preview the production build locally
npm run lint     # Run ESLint checks
```

## Pages

| Route | Page | Auth Required |
|-------|------|:---:|
| `/` | Landing Page | ❌ |
| `/auth` | Login / Register | ❌ |
| `/verifyemail` | Email OTP Verification | ❌ |
| `/home` | Dashboard | ✅ |
| `/home/checkresumescore` | Resume Analysis Tool | ✅ |
| `/home/allresume` | Past Analyses | ✅ |
| `/home/tranding-jobs` | Trending Jobs | ✅ |
