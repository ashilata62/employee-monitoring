# AGENTS.md — InsightPool Workspace Instructions

This repository (`d:\kiaan\insightfull`) is a multi-package Employee Monitoring & Workforce Intelligence platform ("InsightPool"). Follow these rules strictly whenever inspecting or modifying code in this workspace.

## 1. Repository Layout

- `employee-monitoirng-backend/` *(note spelling: `monitoirng`)* — Node.js + Express 5 REST API, Socket.IO server, Prisma ORM (MySQL). Entry: `src/server.js`. Default port: `5000`.
- `employee-monitoring-frontend/` — React 18 + Vite 5 + Tailwind CSS + Zustand SPA. Entry: `src/main.jsx` / `src/App.jsx`. Default Vite port: `5173`.
- `agent-source/` — Electron 29 desktop tracker agent (`Insightful Agent`, `v1.0.3`, entry `main.js`) with native OS scripts (`scripts/`) and NSIS/macOS/Linux `electron-builder` packaging.
- `docs/` — Canonical project architecture, PRD, database, API, business rules, tasks, changelog, known issues, and handover docs.
- `PROJECT_DOCUMENTATION/` — Legacy reference specs and SQL dumps (prefer `docs/` for current verified state).

## 2. Hard Architectural & Security Rules

1. **Multi-Tenant Isolation:** Every database query in `employee-monitoirng-backend/src/modules/` MUST scope by `req.user.organizationId` (re-hydrated from DB in `auth.middleware.js`). Never trust `organizationId` from `req.body` or `req.query` over `req.user.organizationId`.
2. **RBAC Enforcement:**
   - Web roles: `ADMIN`, `MANAGER`, `EMPLOYEE` (`Role` enum in `prisma/schema.prisma`).
   - Backend routes must enforce `authMiddleware` + `roleMiddleware([...])` where privileged, and controllers must scope `MANAGER` (team/non-admin) and `EMPLOYEE` (self-only) data.
   - Frontend guards in `ProtectedRoute.jsx` (`/:rolePath/*`) and `RoleRoute` are UX-only; backend enforcement is mandatory.
3. **Deactivated Accounts:** `auth.middleware.js` and `agent.routes.js` (`combinedAuth`) block `Employee.status === 'DEACTIVATED'` with HTTP `403` (`ACCOUNT_DEACTIVATED`). Preserve this check on all auth paths.
4. **Prisma & Database:**
   - `prisma/migrations/` is not tracked (`prisma db push` workflow). Never run destructive DB resets or drop columns without explicit approval.
   - Do not invent mock/fallback metrics in backend services (e.g., never fabricate task `actualSeconds` from attendance hours or `task_status_history` wait times).
5. **Secrets & Environment:** Never read, print, commit, or hardcode `.env` secrets (`JWT_SECRET`, `DATABASE_URL`, `CLOUDINARY_*`, `SMTP_*`). Reference variable names only.
6. **Desktop Agent (`agent-source`):**
   - `prebuild.js` reads `API_PUBLIC_URL` from `../employee-monitoirng-backend/.env` to generate `server-config.json`.
   - WebRTC live screen signaling uses Socket.IO events `live:request`, `live:offer`, `live:answer`, `live:candidate`, `live:stop` (view-only, not recorded to disk).
   - Keep `build/installer.nsh` uninstaller cleanup (`HKCU\...\Run`, `StartupApproved\Run`) aligned with `app.setLoginItemSettings` in `main.js`.

## 3. Coding & Verification Standards

- **No Duplicate Logic / No Silent Fallbacks:** Reuse existing services (`apiClient.js`, `useAuthStore`, `useTaskStore`, `RealTimeContext.jsx`, `error.middleware.js`).
- **Verification Before Reporting Done:**
  - Backend syntax check: `node --check <modified-file.js>`
  - Frontend build check: `npm --prefix employee-monitoring-frontend run build` (note: `@swc/core` native binding may require running outside restricted sandboxes on Windows).
  - Note: Backend `npm test` and frontend `npm run lint` are currently unconfigured (`eslint` not installed; `tests/phase1.security.test.js` is empty). State exact checks actually run.
- **Documentation Sync:** When modifying routes, Prisma models, roles, or agent IPC/socket events, update the corresponding file in `docs/` (`API.md`, `DATABASE.md`, `BUSINESS_RULES.md`, `CHANGELOG.md`).
