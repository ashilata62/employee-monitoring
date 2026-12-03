# System Architecture — InsightPool

## 1. High-Level Topology

```text
+-----------------------------------+       HTTPS REST + Socket.IO        +--------------------------------------+
|  Desktop Agent (agent-source)     | ----------------------------------> |  Backend (employee-monitoirng-backend)|
|  Electron 29 + Native OS Scripts  | <---------------------------------- |  Node.js + Express 5 + Socket.IO     |
|  (Win32 PS1 / macOS Swift / Linux)|       WebRTC Signaling (live:*)     |  Cron Schedulers + Multer/Cloudinary |
+-----------------------------------+                                     +--------------------------------------+
                  ^                                                                     |          ^
                  | WebRTC P2P Media (STUN)                                             | Prisma   | REST + Socket.IO
                  v                                                                     v          |
+-----------------------------------+                                     +--------------------------------------+
|  Web Portal (monitoring-frontend) |                                     |           MySQL 8.0+ Database        |
|  React 18 + Vite 5 + Zustand      |                                     |      48 Models / 10 Enums            |
+-----------------------------------+                                     +--------------------------------------+
```

## 2. Subsystems

### 2.1 Backend (`employee-monitoirng-backend/`)
- **Entry (`src/server.js`) & App (`src/app.js`):** Express 5 HTTP server on `PORT` (default `5000`), `10mb` JSON/URL-encoded body limits, permissive `cors({ origin: true, credentials: true })`, static serving for `/uploads` and `/agent`, and `/api` router (`src/routes/index.js`).
- **Authentication & RBAC (`src/middlewares/`):**
  - `auth.middleware.js`: Verifies HS256 JWT (`7d` expiry), rejects `DEACTIVATED` employees (`403 ACCOUNT_DEACTIVATED`), and re-hydrates `employeeId`, `organizationId`, `teamId`, and `role` directly from Prisma `employees` on every request.
  - `role.middleware.js`: Enforces route-level role allowlists (`ADMIN`, `MANAGER`, `EMPLOYEE`).
  - `agent.routes.js` (`combinedAuth`): Accepts either JWT or Base64 agent token (`<employeeId>:<deviceId>`) containing `INSIGHTFUL`.
- **Background Schedulers (`src/server.js`):**
  - `cleanupService.init()`: Scheduled retention/cleanup.
  - `reportScheduler.init()`: `node-cron` + `pdfkit` + `nodemailer` scheduled email reports.
  - Stale session monitor (`60s` `setInterval`): Calls `processAllStaleSessions()` to auto-clock-out employees inactive/offline for 10+ minutes.

### 2.2 Real-Time & WebRTC Signaling (`src/socket/server.js`)
- **Handshake:** Authenticates via JWT or Base64 `INSIGHTFUL` agent token.
- **Rooms:**
  - `employee_<employeeId>` — targeted events (`employee:notification`, `live:*` signaling).
  - `org_<organizationId>` — organization-wide updates (`employee:status`, `activity:update`, `screenshot:new`, `task:update`, `project:update`, `team:update`, `attendance:update`, `goal:update`, `goal:new`).
  - `org_<organizationId>_managers` — `ADMIN` and `MANAGER` only (`alert:new`, `screenshot:violation`, `admin:idle_alert`, `employee:idle_resumed`).
- **WebRTC Live Screen Flow (View-Only, Zero Disk Persistence):**
  1. Admin/Manager emits `live:request` `{ targetEmployeeId }` (`ADMIN`/`MANAGER` checked on server).
  2. Server forwards `live:request` `{ requesterId }` to `employee_<targetEmployeeId>`.
  3. Electron Agent (`desktopCapturer` @ `10 fps`, `700 kbps` maxBitrate, `contentHint: 'detail'`) or `WebTrackerAgent` (`getDisplayMedia`) captures screen, creates `RTCPeerConnection` (`stun:stun.l.google.com:19302`), and emits `live:offer` with ICE candidate buffering.
  4. Admin/Manager responds with `live:answer` and both exchange `live:candidate` ICE candidates.
  5. Ending or closing emits `live:stop` to tear down peer connections and tracks.

### 2.3 Frontend (`employee-monitoring-frontend/`)
- **Routing (`src/App.jsx`, `src/components/ProtectedRoute.jsx`):**
  - Public: `/login`, `/setup-password`, `/setup-agent`.
  - Role-prefixed dashboard (`/:rolePath/*`, where `rolePath` must match `admin | manager | employee`) wrapped in `DashboardLayout` (`Sidebar`, `Header`, `LocationTracker`, `ScreenRecordingBanner`).
- **State & Sync (`src/store/`, `src/hooks/RealTimeContext.jsx`):**
  - `useAuthStore` (`ems-auth-storage`), `useTaskStore` (`dsp-task-timer-v2`), and domain/settings stores.
  - `RealTimeContext.jsx` maintains a singleton `socket.io-client` (`useSocket.js`) plus fallback polling (`15s` for employees/logs/tasks/notifications/alerts; `30s` for teams/projects/goals).
  - `apiClient.js` injects `Authorization: Bearer <token>`, handles `401` redirects to `/login`, and surfaces API errors via `toastManager`.

### 2.4 Desktop Agent (`agent-source/`)
- **Main Process (`main.js`):** Manages `BrowserWindow`, single-instance lock, system tray, `app.setLoginItemSettings` auto-start (`--hidden`), `powerMonitor` lock/suspend/idle events, and `axios` telemetry.
- **IPC Bridge (`preload.js`):** Exposes `window.electronAPI`, `window.electron`, and `window.agentAPI` safely via `contextBridge`.
- **Native Window Detection (`utils/fetchActiveWindow.js`):** Dispatches to `scripts/get-active-window.ps1` (Windows Win32), `scripts/get-active-window-mac.swift` / `.js` (macOS), or `scripts/get-active-window-linux.sh` (Linux X11/Wayland).
- **Packaging (`package.json`, `prebuild.js`, `build/installer.nsh`):** `prebuild.js` bakes `API_PUBLIC_URL` into `server-config.json`; `electron-builder` builds NSIS/portable `.exe` (`Insightful Agent 1.0.3`) and publishes copies to `public/agent/` in backend and frontend.

## 3. Deployment Topology (Verified Configs)
- **Backend:** Root `Procfile` (`web: cd employee-monitoirng-backend && npm start`), targeted at Railway (`https://insight-pool-production.up.railway.app` referenced in `agent-source/server-config.json` and frontend `.env` comments).
- **Frontend:** Static SPA build (`vite build` -> `dist/`) with `public/_redirects` (`/* /index.html 200`) for Netlify SPA routing.
- **Database:** External MySQL 8.0+ via `DATABASE_URL`.
