<div align="center">

# 🎵 Musify

### A full-stack music streaming platform inspired by Spotify

Built with the **MERN stack** — stream music, upload tracks, build playlists, and discover new artists.

<br/>

![Node.js](https://img.shields.io/badge/Node.js-v24-339933?style=for-the-badge&logo=node.js&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?style=for-the-badge&logo=express&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Redux](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=for-the-badge&logo=redux&logoColor=white)

<br/>

<img width="700" alt="Musify dashboard view 1" src="https://github.com/user-attachments/assets/9d8373ab-6eb9-41b9-bb60-f0f20ff4d04f" />

<br/><br/>

<img width="700" alt="Musify dashboard view 2" src="https://github.com/user-attachments/assets/aa91a808-b88a-4b5b-af81-dc20f7e85827" />

</div>

---

## ✨ Features

### 🔐 Auth & Roles
- JWT-based login with access + refresh tokens
- Email verification & password reset via Nodemailer
- Role-based access control — **user**, **artist**, **admin**

### 🎧 Music & Streaming
- Upload songs with audio + cover image (stored on Cloudinary)
- Byte-range audio streaming for seamless playback
- Album and playlist management
- Like/unlike songs, follow/unfollow artists
- Real-time play count tracking

### 🔍 Search & Discovery
- Search by song title, artist, or genre
- Genre filter chips
- iTunes Store integration (30-second previews)
- Trending charts, top liked, and new releases
- Activity feed from followed artists

### 🎛️ Player
- Global bottom player bar — play, pause, next, previous
- Queue management with drag-to-reorder
- Shuffle & repeat modes
- Seek bar, volume control
- 10-band equalizer with presets
- Sleep timer (5–60 minutes)
- Lyrics display panel

### 📚 Library
- Personal playlists with custom cover images
- Liked songs collection
- Listening history with clear option
- Add songs to playlists from any song card

### 💬 Social
- Comment on songs
- Like songs, follow artists
- Real-time notifications (likes, comments, follows)
- Share songs via link, WhatsApp, or Twitter

### 🛠️ Admin Dashboard
- User management — change roles, delete accounts
- Song management — remove any track
- Platform stats — users, songs, albums, total plays

### 🎨 UI / UX
- Dark / light theme toggle
- Spotify-inspired responsive layout with sidebar
- Skeleton loading states
- Smooth transitions and hover effects
- Back / forward navigation arrows

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| **Runtime** | Node.js + Express 5 |
| **Database** | MongoDB Atlas + Mongoose 9 |
| **Auth** | JWT (access + refresh) + bcryptjs |
| **File Storage** | Cloudinary (audio + images) |
| **Validation** | JOI |
| **Rate Limiting** | express-rate-limit |
| **Email** | Nodemailer |
| **Frontend** | React 18 + Vite |
| **Routing** | React Router v6 |
| **Styling** | Tailwind CSS v4 |
| **State** | Redux Toolkit + RTK Query |
| **Audio** | Howler.js |
| **Forms** | React Hook Form + Zod |
| **Icons** | Lucide React |

---

## 📁 Project Structure

```
Musify/
│
├── Music-backend/
│   └── server/
│       ├── config/             # db.js, cloudinary.js
│       ├── middleware/         # auth, upload, validate, rateLimiter
│       ├── models/             # User, Song, Album, Playlist, Comment,
│       │                       # Notification, History, RefreshToken
│       ├── controllers/        # auth, song, album, playlist, user,
│       │                       # comment, notification, admin, history,
│       │                       # charts, external
│       ├── routes/             # all route files
│       ├── validations/        # JOI schemas per resource
│       ├── utils/              # asyncHandler.js, sendEmail.js
│       ├── .env
│       └── server.js
│
└── Music-frontend/
    └── src/
        ├── app/                # Redux store
        ├── api/                # RTK Query API slices
        ├── features/           # authSlice, playerSlice
        ├── context/            # ThemeContext
        ├── components/
        │   ├── layout/         # Layout, Sidebar, Navbar
        │   ├── player/         # Player, Controls, ProgressBar,
        │   │                   # Volume, Queue, SleepTimer, Equalizer
        │   ├── lyrics/         # LyricsPanel
        │   ├── cards/          # SongCard, AlbumCard, PlaylistCard
        │   ├── comments/       # CommentSection
        │   ├── ui/             # Button, Input, Modal, Spinner,
        │   │                   # CreatePlaylist, AddToPlaylist, Share
        │   └── guards/         # PrivateRoute, ArtistRoute, AdminRoute
        ├── pages/              # Home, Search, Library, Album, Playlist,
        │                       # Artist, Upload, Login, Register,
        │                       # ForgotPassword, ResetPassword,
        │                       # VerifyEmail, Feed, Charts, Admin/*
        ├── hooks/              # usePlayer.js, useAuthRecovery.js
        ├── utils/              # formatTime.js, tokenStorage.js
        ├── App.jsx
        ├── main.jsx
        └── index.css
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js v18+
- MongoDB Atlas account (or local MongoDB)
- Cloudinary account
- Gmail app password (for Nodemailer)

You can run the full stack with Docker Compose (Docker Desktop or Docker Engine with
the Compose plugin required):

```bash
docker compose up --build
```

Open `http://localhost:3000`; the API health endpoint is at
`http://localhost:5000/`. Compose starts MongoDB and waits for it to be healthy
before starting the API. Its default JWT secrets are for local development only.
For local customization, copy `.env.example` to `.env` in the repository root.
Use strong secrets and a production-ready configuration before deploying.
Cloudinary credentials are needed for uploads, and SMTP credentials are needed
for verification and password-reset emails.

### Run without Docker

Install and start MongoDB locally, then copy the example env files:

```powershell
Copy-Item Music-backend\server\.env.example Music-backend\server\.env
Copy-Item Music-frontend\.env.example Music-frontend\.env
```

Replace both JWT secrets in `Music-backend\server\.env` with long random values.
Cloudinary and SMTP values can remain empty unless you need those integrations.

### Backend

```bash
cd Music-backend
npm install
npm start
```

### Frontend

```bash
cd Music-frontend
npm install
npm run dev
```

---

## ⚙️ Environment Variables

### Backend — `server/.env`

```env
PORT=5000
NODE_ENV=development

# MongoDB
MONGO_URI=mongodb+srv://<user>:<password>@cluster0.xxxxx.mongodb.net/Music?retryWrites=true&w=majority

# JWT
JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=15m
JWT_REFRESH_SECRET=your_refresh_secret
JWT_REFRESH_EXPIRES_IN=30d

# Cloudinary
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Email
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_gmail@gmail.com
EMAIL_PASS=your_app_password
EMAIL_FROM=Musify <your_gmail@gmail.com>
```

### Frontend — `.env`

```env
VITE_API_URL=http://localhost:5000/api
```

---

## 🐳 Docker Setup

### Dockerfile (backend)

```dockerfile
FROM node:24-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install
COPY . .

EXPOSE 5000
CMD ["npm", "start"]
```

### `.dockerignore`

```
node_modules
.env
.git
*.log
```

### `docker-compose.yml`

```yaml
services:
  backend:
    build: .
    container_name: musify-backend
    env_file:
      - .env
    ports:
      - "5000:5000"
    restart: unless-stopped
```

> MongoDB runs on Atlas — no local mongo container needed.

---

## 🗺️ API Overview

The backend exposes **28 REST endpoints** across these resource groups:

| Group | Base Route |
|---|---|
| Auth | `/api/auth` |
| Songs | `/api/songs` |
| Albums | `/api/albums` |
| Playlists | `/api/playlists` |
| Users | `/api/users` |
| Comments | `/api/comments` |
| Notifications | `/api/notifications` |
| History | `/api/history` |
| Charts | `/api/charts` |
| Admin | `/api/admin` |
| External (iTunes) | `/api/external` |

---

## 🏗️ Build Order

1. Backend API (28 endpoints) with JWT auth and Cloudinary uploads
2. JOI validation, rate limiting, email (password reset + verification)
3. Comments, notifications, activity feed, admin dashboard
4. Song streaming (byte-range), iTunes integration, charts
5. Frontend with Vite + React + Tailwind + Redux Toolkit
6. Dark / light theme, Spotify-like UI
7. Audio player — Howler.js, queue, equalizer, sleep timer
8. Search with genre filter, library with liked songs + history
9. Share modal, download, collaborative playlist structure

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<div align="center">
  Made with ❤️ — Musify
</div>
