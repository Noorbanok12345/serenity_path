# SerenityPath — Rehabilitation & Recovery Platform

SerenityPath is a small, responsive recovery-routine tracker. Users can create an account, record daily activities, review/edit/delete their own logs, and request AI-generated encouragement and general habit suggestions.

> **Safety:** SerenityPath is an educational project, not a medical service. AI output is not diagnosis, treatment, or exercise advice. Users should follow their clinician's plan and contact a healthcare professional about medical concerns.

## Problem, audience, solution
- **Problem:** People following rehabilitation routines may find it difficult to stay consistent and see their day-to-day progress.
- **Who it helps:** People tracking clinician-approved recovery routines and supportive family members.
- **Solution:** A secure web app for recording activities and viewing supportive, non-clinical AI guidance.

## Features
- Signup/login with bcryptjs password hashing and signed JWTs.
- Authenticated profile read/update/delete.
- Full CRUD for recovery logs, scoped to the signed-in owner.
- Input validation and clear JSON errors.
- One AI endpoint using Cloudflare Workers AI.
- Responsive React interface with six screens: Home, Signup, Login, Dashboard, Recovery Tracker, AI Guidance.

## Stack
- MongoDB Atlas (two collections: `users`, `recoveryLogs`)
- Hono on Cloudflare Workers
- React + Vite + React Router
- Cloudflare Workers AI (`@cf/meta/llama-3.1-8b-instruct`)
- bcryptjs, Hono JWT helpers, Axios, Lucide React

## Live links
- Frontend: add your deployed URL here
- Backend: add your `*.workers.dev` URL here

## Repository layout
- `client/` React frontend
- `server/` Hono Worker backend
- `screenshots/` add screenshots before submission

## Run locally

### Requirements
Node.js LTS, npm, a MongoDB Atlas cluster, and Cloudflare account access for AI/deployment.

### Backend
```bash
cd server
npm install
cp .dev.vars.example .dev.vars
# Fill in MONGODB_URI and JWT_SECRET in .dev.vars (never commit it)
npm run dev
```
Set `MONGODB_URI` to your Atlas connection string and `JWT_SECRET` to a long random secret. For local AI, use `wrangler dev`; Workers AI binding is configured in `wrangler.toml`.

### Frontend
```bash
cd client
npm install
cp .env.example .env
# Set VITE_API_URL=http://localhost:8787
npm run dev
```
Open the Vite URL shown in the terminal.

## Environment variables
Backend secrets (Cloudflare secrets in production; `.dev.vars` locally):
- `MONGODB_URI`
- `JWT_SECRET`

Frontend:
- `VITE_API_URL` — backend base URL, e.g. `http://localhost:8787`

Only variable names belong in example files. Never commit real secrets.

## API overview
- `GET /api/health` — health check
- `POST /api/auth/signup` — create account
- `POST /api/auth/login` — authenticate and return JWT
- `GET /api/users/me` — get own profile
- `PUT /api/users/me` — update own profile
- `DELETE /api/users/me` — delete own account and recovery logs
- `POST /api/recovery` — create log
- `GET /api/recovery` — list own logs
- `GET /api/recovery/:id` — get own log
- `PUT /api/recovery/:id` — update own log
- `DELETE /api/recovery/:id` — delete own log
- `POST /api/ai/generate` — generate supportive guidance

All protected routes require `Authorization: Bearer <token>`. Recovery records are always filtered by authenticated `userId`.

## Database collections
1. `users`: name, normalized email, passwordHash, createdAt, updatedAt.
2. `recoveryLogs`: userId, activity, durationMinutes, mood, progress, date, createdAt, updatedAt.

## AI feature
The user enters a short description of their completed routine and current motivation challenge. The Worker sends a constrained prompt to Workers AI and returns supportive, general habit-building guidance. The model is instructed not to diagnose, prescribe treatment, or recommend changing a clinician's plan. Empty and overly long input is rejected before the model call.

## Deployment

### Backend — Cloudflare Workers
1. From `server/`, run `npm install`.
2. Ensure `wrangler.toml` has your unique Worker name if desired.
3. Add secrets:
   ```bash
   npx wrangler secret put MONGODB_URI
   npx wrangler secret put JWT_SECRET
   ```
4. Deploy:
   ```bash
   npx wrangler deploy
   ```
5. Test `https://YOUR-WORKER.YOUR-SUBDOMAIN.workers.dev/api/health`.

### Frontend — Vercel or Cloudflare Pages
- Root directory: `client`
- Build command: `npm run build`
- Output directory: `dist`
- Environment variable: `VITE_API_URL=https://YOUR-WORKER.YOUR-SUBDOMAIN.workers.dev`
- Redeploy after setting the variable.

Update `ALLOWED_ORIGINS` in `server/wrangler.toml` to include the exact deployed frontend origin (comma-separated, no trailing slash), then redeploy the Worker.

## Testing checklist
- [ ] Signup and login
- [ ] Passwords stored as hashes
- [ ] Profile read/update/delete
- [ ] Recovery log create/read/update/delete
- [ ] User A cannot access User B's logs
- [ ] Empty/invalid inputs show clear errors
- [ ] AI guidance works and handles invalid input
- [ ] Both deployed URLs work
- [ ] Mobile layout tested
- [ ] Screenshots added
- [ ] No secrets committed

## Viva quick notes
- **JWT:** a signed token the server verifies on protected requests.
- **bcryptjs:** hashes passwords; the original password is not stored.
- **CRUD:** Create, Read, Update, Delete.
- **Hono:** lightweight web framework used to define API routes on Workers.
- **MongoDB:** document database storing users and recovery logs.
- **Workers AI:** model inference called by one backend route.
- **Deployment:** frontend static build on Vercel/Pages; backend Worker with secrets configured in Cloudflare.

## Screenshots
Add genuine screenshots of your running app to `screenshots/` and embed them here before submission.
