# InsightPool — Employee Monitoring & Workforce Intelligence Platform

Multi-tenant workforce monitoring, attendance, task tracking, and productivity analytics platform consisting of an Express/Prisma/Socket.IO backend, a React/Vite web portal, and an Electron desktop agent.

> **Workspace Note:** The backend directory is spelled `employee-monitoirng-backend` in this repository. Do not rename it without updating root `package.json` and `Procfile`.

---

## Repository Structure

```text
insightfull/
├── employee-monitoirng-backend/   # Node.js, Express 5, Prisma (MySQL), Socket.IO API
├── employee-monitoring-frontend/  # React 18, Vite 5, Tailwind CSS, Zustand SPA
├── agent-source/                  # Electron 29 desktop tracker ("Insightful Agent" v1.0.3)
├── docs/                          # Verified architecture, PRD, DB, API, rules & handover docs
├── .agents/                       # Antigravity workspace rules & reusable workflow skills
├── PROJECT_DOCUMENTATION/         # Historical specs, SQL dump & audit reports
├── AGENTS.md                      # Root AI agent workspace instructions
├── Procfile                       # Railway/Heroku web process: cd employee-monitoirng-backend && npm start
└── package.json                   # Root npm workspace scripts
```

---

## Verified Core Capabilities

- **Desktop Monitoring Agent (`agent-source/`, v1.0.3):**
  - Windows/macOS/Linux Electron tray app with single-instance lock and OS login auto-start (`--hidden`).
  - Active window/app detection every 3s via native scripts (`scripts/get-active-window.ps1`, `.swift`/`.js`, `.sh`).
  - Idle monitoring every 5s (`60s` Passive, `120s` Warning, `180s` Idle prompt) and blacklist keyword violation capture.
  - Periodic screenshot capture/upload (`60s` interval) and WebRTC live screen streaming (`live:request` / `live:offer` / `live:answer` / `live:candidate`).
- **Backend API & Real-Time Engine (`employee-monitoirng-backend/`):**
  - 48 Prisma models & 10 enums on MySQL (`prisma/schema.prisma`).
  - JWT auth (`authMiddleware`), RBAC (`ADMIN`, `MANAGER`, `EMPLOYEE`), and DB-rehydrated user/org/role context.
  - Socket.IO real-time rooms (`org_<id>`, `org_<id>_managers`, `employee_<id>`) for live status, activities, screenshots, idle alerts, and WebRTC signaling.
  - Stale session auto-clockout scheduler (`60s` interval, 10+ min silence), PDF email report scheduler, and data cleanup service.
- **Web Portal (`employee-monitoring-frontend/`):**
  - Role-scoped portals (`/admin/*`, `/manager/*`, `/employee/*`) with `ProtectedRoute` and `DashboardLayout`.
  - Dashboards, Real-Time Insights, Monitoring Agents (with Activity & Window Breakdown drawer), Screenshots + Live Screen WebRTC tab, Time & Attendance (Timesheets + Approvals), Kanban Tasks & single-task timer (`useTaskStore`), 6 Analytics Reports (including Process Mining), Payroll/Invoices, Compliance, and Settings.

---

## Prerequisites

- **Node.js** v18+ (v20+ recommended)
- **MySQL** 8.0+
- **npm**

---

## Local Development Setup

### 1. Backend (`employee-monitoirng-backend`)

```bash
cd employee-monitoirng-backend
npm install
# Configure .env with DATABASE_URL, JWT_SECRET, PORT (default 5000), FRONTEND_URL,
# and optional CLOUDINARY_* / SMTP_* / JIRA_* / CLICKUP_* variables (see docs/HANDOVER.md)
npx prisma generate
npx prisma db push
npm run dev
```

Health check: `GET http://localhost:5000/api/health`

### 2. Frontend (`employee-monitoring-frontend`)

```bash
cd employee-monitoring-frontend
npm install
# Configure .env with VITE_API_URL=http://localhost:5000/api
npm run dev
```

Default Vite dev URL: `http://localhost:5173` (or next available port such as `5174`).

### 3. Desktop Agent (`agent-source`)

```bash
cd agent-source
npm install
npm start          # Development run
npm run build:win  # Runs prebuild.js + electron-builder --win (NSIS + portable)
```

### Root Workspace Scripts

From `d:\kiaan\insightfull`:
- `npm run dev:backend` — starts backend (`npm --prefix employee-monitoirng-backend start`)
- `npm run dev:frontend` — starts frontend Vite dev server
- `npm run build` — runs `prisma generate` in backend

---

## Documentation Index

| Document | Purpose |
|---|---|
| [`docs/PRD.md`](./docs/PRD.md) | Product scope, personas, verified vs. partial/planned features |
| [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) | System topology, Socket.IO, WebRTC signaling, sync & deployment |
| [`docs/DATABASE.md`](./docs/DATABASE.md) | Verified Prisma MySQL schema (47 models, 10 enums, relations) |
| [`docs/API.md`](./docs/API.md) | Complete mounted REST endpoints, RBAC & Socket.IO events |
| [`docs/BUSINESS_RULES.md`](./docs/BUSINESS_RULES.md) | Attendance, idle thresholds, timers, productivity & privacy rules |
| [`docs/TASKS.md`](./docs/TASKS.md) | Active backlog, technical debt & verification tasks |
| [`docs/CHANGELOG.md`](./docs/CHANGELOG.md) | Verified git history & recent architectural fixes |
| [`docs/KNOWN_ISSUES.md`](./docs/KNOWN_ISSUES.md) | Verified bugs, security gaps, orphaned pages & tooling gaps |
| [`docs/HANDOVER.md`](./docs/HANDOVER.md) | Environment variables, deployment topology, build & onboarding guide |
