# Developer Handover Guide — InsightPool

## 1. Environment Variables (Names Only)

No `.env.example` files exist in the repository; configure `.env` files manually before starting services.

### Backend (`employee-monitoirng-backend/.env`)
- **Core:** `PORT` (default `5000`), `NODE_ENV`, `DATABASE_URL` (`mysql://user:pass@host:3306/db`), `JWT_SECRET`, `FRONTEND_URL`, `API_PUBLIC_URL`, `API_URL`
- **Alternative DB vars referenced:** `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`, `DB_NAME`
- **Media Storage (optional; falls back to local `public/uploads`):** `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`
- **Email / Scheduled Reports (optional):** `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_SECURE`, `EMAIL_USER`, `EMAIL_PASS`, `EMAIL_FROM`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM`, `ADMIN_ALERT_EMAIL`
- **External Integrations (optional):** `JIRA_HOST`, `JIRA_EMAIL`, `JIRA_API_TOKEN`, `JIRA_PROJECT_KEY`, `JIRA_WEBHOOK_SECRET`, `CLICKUP_API_TOKEN`, `CLICKUP_LIST_ID`, `CLICKUP_TEAM_ID`, `CLICKUP_WEBHOOK_SECRET`

### Frontend (`employee-monitoring-frontend/.env`)
- `VITE_API_URL` (e.g., `http://localhost:5000/api` for local dev, or Railway backend `/api` URL for production)

### Desktop Agent (`agent-source/`)
- `API_URL` (optional env override; otherwise `prebuild.js` writes `API_PUBLIC_URL` from `../employee-monitoirng-backend/.env` into `server-config.json`).

---

## 2. Build & Run Commands

| Target | Command | Notes |
|---|---|---|
| Backend Dev | `npm --prefix employee-monitoirng-backend run dev` | Uses `nodemon src/server.js` |
| Backend Prod | `npm --prefix employee-monitoirng-backend start` | Runs `prisma generate && node src/server.js` |
| DB Sync | `cd employee-monitoirng-backend && npx prisma db push` | No `prisma/migrations/` folder in repo |
| Frontend Dev | `npm --prefix employee-monitoring-frontend run dev` | Starts Vite dev server (`5173`) |
| Frontend Build | `npm --prefix employee-monitoring-frontend run build` | Outputs static SPA + `_redirects` to `dist/` |
| Agent Dev | `npm --prefix agent-source start` | Launches Electron (`main.js`) |
| Agent Win Build | `npm --prefix agent-source run build:win` | Runs `prebuild.js` + `electron-builder --win`; `npm run publish-latest` copies `.exe` to `public/agent/` |

---

## 3. Deployment Checklist
1. **Database:** Provision MySQL 8.0+, set `DATABASE_URL`, run `npx prisma db push` (and `node prisma/seed.js` if initial org/admin seed is needed).
2. **Backend (Railway / Procfile):** Root `Procfile` runs `web: cd employee-monitoirng-backend && npm start`. Set `JWT_SECRET` (strong random secret), `FRONTEND_URL`, `API_PUBLIC_URL`, and `DATABASE_URL`.
3. **Frontend (Netlify / Static Host):** Set `VITE_API_URL` to `<backend-url>/api`, run `npm run build`, deploy `dist/` (includes `public/_redirects` for SPA routing).
4. **Desktop Agent:** Run `npm --prefix agent-source run build:win` after backend `API_PUBLIC_URL` is configured, then `npm --prefix agent-source run publish-latest` so `/api/agent/download` serves the updated installer.
