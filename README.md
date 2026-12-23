<div align="center">

# Musify

### Full-stack music streaming platform

Stream tracks, discover artists, organize your library, and manage music collections with a Spotify-inspired MERN application.

[![Node.js](https://img.shields.io/badge/Node.js-22-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Express](https://img.shields.io/badge/Express-5-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

<br>

<img src="https://github.com/user-attachments/assets/9d8373ab-6eb9-41b9-bb60-f0f20ff4d04f" alt="Musify dashboard preview" width="700">

</div>

## Table of Contents

- [Highlights](#highlights)
- [Screenshots](#screenshots)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Project Structure](#project-structure)
- [API Overview](#api-overview)
- [Development Scripts](#development-scripts)
- [Docker](#docker)
- [Contributing](#contributing)

## Highlights

- **Authentication:** JWT access and refresh tokens, email verification, password recovery, and role-based access for users, artists, and admins.
- **Music library:** Upload songs and albums, add custom cover images, create playlists, like tracks, and follow artists.
- **Continuous playback:** Global player with queue, shuffle, repeat, seeking, volume, lyrics, equalizer presets, and sleep timer.
- **Discovery:** Search and genre filters, trending charts, new releases, top-liked songs, iTunes previews, and a followed-artist feed.
- **Social features:** Song comments, notifications, listening history, artist following, and share options.
- **Admin tools:** Manage users and songs and review platform statistics.
- **Modern interface:** Responsive Spotify-inspired layout with dark and light themes, loading states, and keyboard-friendly navigation.

## Screenshots

<div align="center">

<img src="https://github.com/user-attachments/assets/9d8373ab-6eb9-41b9-bb60-f0f20ff4d04f" alt="Musify dashboard view" width="700">

<br><br>

<img src="https://github.com/user-attachments/assets/aa91a808-b88a-4b5b-af81-dc20f7e85827" alt="Musify player and library view" width="700">

</div>

## Tech Stack

| Area | Technologies |
|---|---|
| Frontend | React 19, Vite 8, React Router 7, Tailwind CSS 4 |
| State and data | Redux Toolkit, RTK Query |
| Forms and validation | React Hook Form, Zod |
| Audio and interaction | Howler.js, dnd-kit, Lucide React |
| Backend | Node.js, Express 5, JWT, bcryptjs |
| Database | MongoDB, Mongoose 9 |
| Storage and integrations | Cloudinary, Nodemailer, iTunes Search API |
| Validation and security | JOI, express-rate-limit, CORS |
| Deployment | Docker, Docker Compose, Nginx |

## Getting Started

### Prerequisites

- Node.js 22 or later
- npm
- MongoDB local instance or MongoDB Atlas
- Cloudinary account for audio and image uploads
- SMTP credentials for verification and password-reset emails

### Option 1: Docker Compose

From the repository root:

```bash
cp .env.example .env
docker compose up --build
```

Open:

- Frontend: http://localhost:3000
- Backend: http://localhost:5000
- API health check: http://localhost:5000/

Docker Compose starts MongoDB, the Express API, and the Nginx-hosted frontend. MongoDB data is stored in the `mongo-data` volume.

> The default JWT secrets in `docker-compose.yml` are for local development only. Set strong, unique secrets in `.env` before deploying.

### Option 2: Run locally

Create both environment files:

```bash
# macOS/Linux
cp Music-backend/server/.env.example Music-backend/server/.env
cp Music-frontend/.env.example Music-frontend/.env

# Windows PowerShell
Copy-Item Music-backend/server/.env.example Music-backend/server/.env
Copy-Item Music-frontend/.env.example Music-frontend/.env
```

Start MongoDB locally, replace the example JWT secrets, then run the backend:

```bash
cd Music-backend
npm install
npm run dev
```

In a second terminal, start the frontend:

```bash
cd Music-frontend
npm install
npm run dev
```

The Vite frontend uses `http://localhost:5000/api` by default.

## Environment Variables

### Backend: `Music-backend/server/.env`

| Variable | Required | Description |
|---|---|---|
| `PORT` | Yes | Backend port; defaults to `5000` |
| `NODE_ENV` | Yes | Usually `development` or `production` |
| `MONGO_URI` | Yes | MongoDB connection string |
| `JWT_SECRET` | Yes | Secret for access tokens |
| `JWT_REFRESH_SECRET` | Yes | Secret for refresh tokens |
| `JWT_EXPIRES_IN` | No | Access-token lifetime, for example `15m` |
| `JWT_REFRESH_EXPIRES_IN` | No | Refresh-token lifetime, for example `30d` |
| `CLOUDINARY_CLOUD_NAME` | For uploads | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | For uploads | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | For uploads | Cloudinary API secret |
| `EMAIL_HOST` | For email | SMTP host |
| `EMAIL_PORT` | For email | SMTP port, commonly `587` |
| `EMAIL_USER` | For email | SMTP username |
| `EMAIL_PASS` | For email | SMTP password or app password |
| `EMAIL_FROM` | For email | Sender name and address |

Example:

```env
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb://127.0.0.1:27017/Music

JWT_SECRET=replace-with-a-long-random-secret
JWT_EXPIRES_IN=15m
JWT_REFRESH_SECRET=replace-with-another-long-random-secret
JWT_REFRESH_EXPIRES_IN=30d

CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=
EMAIL_PASS=
EMAIL_FROM=Musify <noreply@example.com>
```

### Frontend: `Music-frontend/.env`

```env
VITE_API_URL=http://localhost:5000/api
```

## Project Structure

```text
Musify/
├── docker-compose.yml
├── .env.example
├── Music-backend/
│   └── server/
│       ├── config/          # Database and Cloudinary configuration
│       ├── controllers/     # Request and business logic
│       ├── middleware/      # Authentication, uploads, validation, limiting
│       ├── models/          # Mongoose models
│       ├── routes/          # Express route definitions
│       ├── validations/     # JOI schemas
│       ├── utils/           # Shared helpers and email delivery
│       ├── .env.example
│       └── server.js
└── Music-frontend/
    ├── src/
    │   ├── api/             # RTK Query API slices
    │   ├── app/             # Redux store
    │   ├── components/      # Layout, player, cards, forms, and UI
    │   ├── context/         # Theme provider
    │   ├── features/        # Auth and player state
    │   ├── hooks/           # Reusable React hooks
    │   ├── pages/           # Route-level pages
    │   └── utils/           # Formatting and token helpers
    ├── .env.example
    └── package.json
```

## API Overview

The Express API is mounted under `/api`:

| Resource | Base route | Purpose |
|---|---|---|
| Authentication | `/api/auth` | Register, login, refresh, verify, and recover passwords |
| Songs | `/api/songs` | Browse, stream, upload, like, and manage tracks |
| Albums | `/api/albums` | Album creation and retrieval |
| Playlists | `/api/playlists` | Playlist CRUD and song management |
| Users | `/api/users` | Profiles, following, and user activity |
| Comments | `/api/comments` | Song comments and comment reactions |
| Notifications | `/api/notifications` | User notification feeds |
| History | `/api/history` | Listening history |
| Charts | `/api/charts` | Trending and ranking data |
| Admin | `/api/admin` | User, song, and platform administration |
| External | `/api/external` | iTunes preview integration |

The server health endpoint is:

```http
GET /
```

## Development Scripts

### Backend

```bash
npm run dev    # Start with Node watch mode
npm start      # Start normally
```

### Frontend

```bash
npm run dev    # Start Vite development server
npm run build  # Create a production build
npm run preview
npm run lint
```

## Docker

Build and start all services:

```bash
docker compose up --build
```

Stop the services:

```bash
docker compose down
```

Remove the MongoDB volume and its persisted data:

```bash
docker compose down -v
```

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Make your changes and run the available lint/build checks.
4. Commit with a clear message and open a pull request.

Please do not commit `.env` files or credentials. Use the provided `.env.example` files for configuration templates.

<div align="center">

Built with music, MongoDB, and React.

</div>
