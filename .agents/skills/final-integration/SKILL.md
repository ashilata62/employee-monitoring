---
name: final-integration
description: >-
  Verify cross-package integration and deployment readiness across backend, frontend, database, and desktop agent before shipping.
  Use when preparing a release, Railway/Netlify deployment, or building a new Insightful Agent installer.
---

# Final Integration Workflow

1. **Environment & Config Parity (`docs/HANDOVER.md`):**
   - Confirm backend `.env` has `DATABASE_URL`, strong `JWT_SECRET`, `FRONTEND_URL`, `API_PUBLIC_URL`, and required `CLOUDINARY_*` / `SMTP_*` vars.
   - Confirm frontend `.env` has `VITE_API_URL` pointing to the target backend `/api` URL and `public/_redirects` is present.
2. **Database & Backend Readiness:**
   - Run `npx prisma generate` (and `npx prisma db push` if schema changed).
   - Verify `GET /api/health` responds `200` and Socket.IO connects without CORS errors.
3. **Desktop Agent Packaging (`agent-source/`):**
   - Run `npm --prefix agent-source run build:win` (`prebuild.js` bakes `API_PUBLIC_URL` into `server-config.json`).
   - Run `npm --prefix agent-source run publish-latest` so `public/agent/` serves the latest `.exe` via `/api/agent/download`.
4. **Update Release Docs:** Update `docs/CHANGELOG.md` and `docs/TASKS.md` with release notes and remaining follow-ups.
