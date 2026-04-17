# Calendly Clone (Core)

This repo contains a MERN Calendly-style clone:

- `apps/api`: Express + MongoDB API
- `apps/web`: React web app (Vite)

## Prereqs

- Node.js 18+
- MongoDB (local) or MongoDB Atlas

## Quickstart

1) Configure API env

Copy `apps/api/.env.example` to `apps/api/.env` and set:

- `MONGODB_URI`
- `JWT_SECRET`
- `RESEND_API_KEY` (for real booking emails)
- `EMAIL_FROM` (sender email, e.g. `bookings@yourdomain.com`)

2) Install deps

```bash
npm install
cd apps/api && npm install
cd ../web && npm install
```

3) Run API + Web

```bash
npm run dev
```

## Ports

- API: `http://localhost:4000`
- Web: `http://localhost:5173`

