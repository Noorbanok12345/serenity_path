# SerenityPath — Recovery Routine Tracker

Responsive student project for tracking clinician-approved recovery routines. Features account signup/login, secure personal activity logs, CRUD, and AI-generated supportive habit encouragement.

**Safety:** This is not a medical service. It does not diagnose or prescribe. Follow your healthcare professional's plan.

## Stack
React + Vite frontend; Hono on Cloudflare Workers; MongoDB Atlas; bcrypt password hashing; JWT; Workers AI.

## Local setup
Backend: `cd server && npm install && cp .dev.vars.example .dev.vars && npm run dev`. Add your Atlas connection string and a strong JWT secret to the local .dev.vars file; never commit it.
Frontend: `cd client && npm install && cp .env.example .env && npm run dev`. Set `VITE_API_URL=http://localhost:8787`.

## Deploy backend
Create MongoDB Atlas database, then from server folder use `npx wrangler login`, `npx wrangler secret put MONGODB_URI`, `npx wrangler secret put JWT_SECRET`, `npx wrangler deploy`. Configure allowed frontend origin in Worker vars. AI binding is configured in wrangler.toml.

## Deploy frontend
Import repository in Vercel/Cloudflare Pages. Root directory `client`, build `npm run build`, output `dist`, environment `VITE_API_URL=https://YOUR-WORKER.workers.dev`.

## AI Recovery Guide

The signed-in dashboard includes an AI Recovery Guide powered by Cloudflare Workers AI. Patients can ask for simple explanations of rehabilitation terms, general recovery concepts, routine tracking, and supportive encouragement. Suggested questions make it easy to get started, and recent messages are included for follow-up questions during the current page session.

**Safety boundaries:** The guide is educational and supportive only. It does not diagnose, prescribe medicines, recommend exercises, or change a clinician's care plan. Patients should contact their healthcare professional about symptoms or personal treatment decisions; urgent concerns require local emergency services.

The backend route `POST /api/ai/generate` requires a valid JWT and the `AI` Workers AI binding configured in `server/wrangler.toml`. See [Cloudflare Workers AI bindings](https://developers.cloudflare.com/workers-ai/configuration/bindings/).

## API
GET /api/health; POST /api/auth/signup; POST /api/auth/login; GET/PUT/DELETE /api/users/me; POST/GET /api/recovery; GET/PUT/DELETE /api/recovery/:id; POST /api/ai/generate. Protected routes require Bearer JWT. Logs are filtered by authenticated user ID.

## Environment
Secrets: MONGODB_URI, JWT_SECRET (Cloudflare secret/local .dev.vars). Vars: MONGODB_DB, ALLOWED_ORIGINS. Frontend: VITE_API_URL. Keep secrets out of GitHub.
