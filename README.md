# JustUs (`justus.in`)

> **"Two people. One private space."**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)](https://justus.netlify.app/)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://expressjs.com/)
[![Socket.IO](https://img.shields.io/badge/Socket.IO-Real--Time-010101?style=for-the-badge&logo=socketdotio)](https://socket.io/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)

A full-stack, real-time private digital space built for couples—featuring encrypted session authentication, live messaging, shared media memories, synchronized music and watch-together rooms, interactive couple games, special date reminders, and AI-powered date night suggestions.

Live frontend: **[justus.netlify.app](https://justus.netlify.app/)**

---

## Key Features

- **Private Couple Pairing & Onboarding:** Connect two accounts into a shared private `Connection` space with profile customization.
- **Real-Time Chat & Notifications:** Low-latency messaging and live event notifications powered by **Socket.IO** with JWT socket handshake authentication.
- **Memories & Folder Organization:** Upload, organize, and stream photos, audio, and video memories with folder management and HTTP Range streaming support (backed by Cloudinary or AWS S3 in production).
- **Synchronized Music & Watch Rooms:** Authoritative server-side room state (`roomMusicState`, `roomVideoState`) keeping playback synchronized between partners in real time.
- **Interactive Games & Special Dates:** Built-in couple games (`GameSession`) and milestone/anniversary date tracking (`SpecialDate`).
- **AI Date Night Planner:** Generates personalized date ideas by mood, budget, and location type using the **Google Gemini API** (with curated fallback ideas when unconfigured).
- **Production Hardening:** Helmet security headers, rate limiting, `express-validator` input validation, `bcryptjs` hashing, OTP email verification via Nodemailer, and optional Google OAuth 2.0 login.

---

## Architecture

```mermaid
flowchart LR
    FE[React 18 + Vite + Tailwind CSS] <-->|REST API + JWT| BE[Node.js + Express Backend]
    FE <-->|WebSocket Sync| SIO[Socket.IO Server]
    BE --> DB[(MongoDB / Mongoose)]
    BE --> MEDIA[(Cloudinary / AWS S3)]
    BE --> GEM[Google Gemini API]
    BE --> MAIL[SMTP / Nodemailer]
```

```text
justus-couples/
├── frontend/
│   ├── src/
│   │   ├── components/      # Landing sections, navigation, route guards
│   │   ├── contexts/        # AuthContext
│   │   ├── pages/           # Chat, Dashboard, DateNight, Dates, Games, Memories, Music, Watch, Profile, Settings
│   │   ├── services/        # API & Auth client wrappers
│   │   └── styles/
│   └── package.json
├── backend/
│   ├── src/
│   │   ├── controllers/     # ai, auth, chat, dates, games, memories, notifications, space, users
│   │   ├── middleware/      # JWT & auth guards
│   │   ├── models/          # Mongoose schemas (User, Connection, ChatMessage, Memory, MemoryFolder, GameSession, Notification, Otp, SpecialDate)
│   │   ├── routes/          # 10 REST API route modules
│   │   ├── index.js         # Express + Helmet + CORS + MongoDB / MongoMemoryServer bootstrap
│   │   └── socket.js        # Authenticated Socket.IO handlers & synced room states
│   ├── test_production_security.js
│   ├── verify_master.js
│   └── .env.example
├── DEPLOYMENT.md            # Production deployment guide (Netlify, Render/Railway, MongoDB Atlas, Cloudinary)
└── netlify.toml             # Frontend SPA build & redirect config
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 18, Vite 5, Tailwind CSS 3, Framer Motion, React Router v6, Lucide Icons, Socket.IO Client |
| **Backend** | Node.js, Express 4, Socket.IO 4, Mongoose 7, MongoDB Memory Server (dev fallback) |
| **Security & Auth** | JWT (`jsonwebtoken`), `bcryptjs`, Google OAuth 2.0 (`google-auth-library`), `helmet`, `express-rate-limit`, `express-validator` |
| **Media, Email & AI** | Multer, Cloudinary / AWS S3, Nodemailer, Google Gemini API |

---

## Local Setup

### Prerequisites
- Node.js 18+
- MongoDB Atlas URI (or local MongoDB; in development, `mongodb-memory-server` is available as fallback)

### 1. Clone the Repository

```bash
git clone https://github.com/Manoj3626/justus-couples.git
cd justus-couples
```

### 2. Start the Backend

```bash
cd backend
npm install
cp .env.example .env
# Update JWT_SECRET and any optional service keys in .env
npm run dev
```

### 3. Start the Frontend

```bash
cd ../frontend
npm install
npm run dev
```

For production environment setup (MongoDB Atlas, Cloudinary/S3, Gmail SMTP, Netlify, and Render/Railway), see [`DEPLOYMENT.md`](./DEPLOYMENT.md).
