# API Reference — InsightPool

Base URL: `/api` (mounted in `employee-monitoirng-backend/src/app.js` via `src/routes/index.js`).  
Root health & download redirects: `GET /api/health`, `GET /setup-agent`, `/download-agent`, `/download` -> `/api/agent/download`.

## Authentication & Authorization
- **JWT (`authMiddleware`):** `Authorization: Bearer <token>`. Verifies HS256 JWT, blocks `Employee.status === 'DEACTIVATED'` (`403 ACCOUNT_DEACTIVATED`), and re-hydrates `employeeId`, `organizationId`, `teamId`, and `role` from DB.
- **RBAC (`roleMiddleware([...])`):** `ADMIN`, `MANAGER`, `EMPLOYEE`.
- **Agent (`combinedAuth`):** Accepts JWT or Base64 token containing `INSIGHTFUL` (`<employeeId>:<deviceId>`).

---

## Mounted REST Endpoints

### 1. Auth & Invitations (`/api/auth`)
- `POST /register`, `POST /register-admin`, `POST /login`, `POST /forgot-password` — Public
- `POST /invitations/complete`, `GET /invitations/validate/:token` — Public
- `POST /logout`, `GET /me`, `PUT /profile`, `PUT /change-password` — `authMiddleware`
- `POST /invitations/send` — `authMiddleware` (`ADMIN` checked in controller)

### 2. Organization, Teams & Employees
- `/api/organization`: `GET /` (`auth`), `POST /`, `PUT /:id` (`ADMIN`)
- `/api/teams`: `GET /` (`auth`), `POST /`, `DELETE /:id` (`ADMIN`), `PUT /:id` (`ADMIN`, `MANAGER`)
- `/api/employees`: `GET /`, `GET /:id` (`auth`), `POST /`, `POST /invite`, `PUT /:id` (`ADMIN`, `MANAGER`), `DELETE /:id` (`ADMIN`)

### 3. Activity, Monitoring, Screenshots & Videos
- `/api/activity` & `/api/activities` *(alias)*: `POST /log`, `GET /employee/:employeeId`, `GET /team/:teamId`, `GET /team/:teamId/summary`, `GET /employee/:employeeId/summary`, `GET /timeline` (`auth`, controller-scoped); `GET /organization` (`ADMIN`, `MANAGER`); `GET /summary` (`ADMIN`, `MANAGER`, `EMPLOYEE`)
- `/api/monitoring`: `GET /online`, `GET /live-feed`, `GET /employee/:id` (`auth`)
- `/api/screenshots`: `POST /` (multer `image`), `GET /`, `GET /employee/:employeeId`, `PATCH /:id/blur`, `DELETE /:id`, `POST /bulk-delete`, `GET /playback/:employeeId` (`auth`; `bulk-delete` & hard `DELETE` enforced for `ADMIN`/`MANAGER`, `EMPLOYEE` soft-deletes own)
- `/api/screenshots/settings`: `GET /` (`auth`), `PATCH /` (`ADMIN`, `MANAGER`)
- `/api/videos`: `POST /` (multer `video`, 500MB), `GET /`, `DELETE /:id` (`auth`, controller-scoped)

### 4. Desktop Agent (`/api/agent`)
- **Public:** `GET /download`, `GET /version`, `GET /health`, `POST /register`, `GET /check-device/:deviceId`, `POST /heartbeat`, `POST /activity`, `POST /idle-activity`, `POST /idle-response`
- **Combined Auth (`combinedAuth`):** `GET /idle-sessions/:employeeId`, `GET /activity-summary/:employeeId` (`?range=today|7d`, returns `appBreakdown` & `windowBreakdown`), `POST /stop-tracking`, `GET /status`, `GET /status/:employeeId`, `GET /projects`
- **Admin/Manager (`authMiddleware` + `roleMiddleware(['ADMIN','MANAGER'])`):** `GET /list`, `PATCH /status/:id`, `PATCH /:id`, `DELETE /:id`

### 5. Attendance, Timesheets, Projects & Tasks
- `/api/attendance`: `POST /clock-in`, `POST /clock-out`, `GET /timesheets`, `POST /manual-time`, `GET /manual-time`, `GET /shifts`, `POST /shifts`, `GET /time-off`, `POST /time-off`, `POST /start-break`, `POST /end-break` (`auth`)
- `/api/timesheets`: `GET /week`, `POST /submit`, `GET /approvals/queue`, `POST /:id/approve`, `POST /:id/reject`, `POST /:id/reopen`, `POST /bulk-approve`, `GET /export-csv` (`auth`; controller enforces `ADMIN`/`MANAGER` on approvals & export)
- `/api/projects`: `GET /`, `POST /log-time` (`auth`); `POST /`, `POST /assign`, `PUT /:id`, `DELETE /:id` (`ADMIN`, `MANAGER`)
- `/api/tasks`: `GET /timer/active`, `POST /timer/start`, `POST /timer/stop`, `POST /:id/timer/start`, `POST /:id/timer/stop`, `GET /:id/time-logs`, `GET /`, `GET /board`, `GET /analytics/cycle-time`, `PATCH /:id/status` (`auth`); `POST /`, `PATCH /:id`, `DELETE /:id` (`ADMIN`, `MANAGER`)

### 6. Analytics, Productivity, Reports, Payroll, Compliance & Alerts
- `/api/analytics`: `GET /dashboard`, `GET /timeline`, `GET /top-employees`, `GET /top-teams`, `GET /category-breakdown` (`auth`)
- `/api/process-mining`: `GET /discovery`, `GET /export` (`auth`)
- `/api/productivity`: `GET /apps`, `GET /tags`, `GET /rules` (`auth`); `POST /tags`, `PUT /tags/:id`, `DELETE /tags/:id`, `POST /rules`, `POST /auto-label` (`ADMIN`, `MANAGER`)
- `/api/reports`: `GET /` (`auth`)
- `/api/email-reports`: `POST /`, `GET /`, `PUT /:id`, `DELETE /:id`, `POST /:id/trigger` (`ADMIN`, `MANAGER`)
- `/api/dashboard`: `GET /admin` (`ADMIN`), `GET /manager` (`ADMIN`, `MANAGER`), `GET /me` (`auth`)
- `/api/payroll`: `GET /summary`, `GET /records`, `GET /integrations/status`, `GET /integrations/:provider/status`, `POST /integrations/:provider/config`, `POST /integrations/:provider/test`, `POST /integrations/:provider/sync`, `GET /invoices`, `POST /invoices` (`ADMIN`, `MANAGER`)
- `/api/location`: `POST /track` (`auth`); `GET /live`, `GET /employee/:id`, `GET /:employeeId` (`ADMIN`, `MANAGER`)
- `/api/compliance`: `GET /settings`, `GET /audit-logs` (`ADMIN`, `MANAGER`); `POST /settings` (`ADMIN`)
- `/api/compliance-readiness`: `GET /assessment`, `GET /evidence-package` (`auth`)
- `/api/alerts`: `GET /history`, `GET /rules` (`auth`); `DELETE /history/delete-all`, `DELETE /history/:id`, `DELETE /history`, `PATCH /dismiss-all`, `PATCH /:id/dismiss`, `POST /rules`, `PUT /rules/:id`, `DELETE /rules/:id`, `GET /settings`, `PUT /settings` (`ADMIN`, `MANAGER`)
- `/api/tracking`: `POST /upload`, `GET /history/:employeeId`, `GET /profiles`, `GET /advanced` (`auth`); `POST /profiles`, `PUT /profiles/:id`, `DELETE /profiles/:id`, `PUT /advanced` (`ADMIN`, `MANAGER`)
- `/api/goals`: `POST /`, `GET /`, `PUT /:id`, `DELETE /:id`, `POST /:id/activities` (`auth`)
- `/api/notifications`: `GET /`, `POST /`, `PATCH /mark-all-read`, `DELETE /delete-all`, `PATCH /:id/read`, `DELETE /:id` (`auth`)
- `/api/webhooks`: `POST /ingress/:provider` (Public signature/token check), `GET /logs`, `GET /config` (`auth`)

> **Unmounted Module:** `src/modules/integrations/integrations.routes.js` exists in the codebase but is **not mounted** in `src/routes/index.js`.

---

## Socket.IO Events (`src/socket/server.js`)

- **Client -> Server:** `employee:status_override`, `employee:activity`, `employee:screenshot`, `live:request` (`ADMIN`/`MANAGER`), `live:stop` (`ADMIN`/`MANAGER`), `live:answer` (`ADMIN`/`MANAGER`), `live:offer`, `live:candidate`, `admin:notify_employee` (`ADMIN`/`MANAGER`).
- **Server -> Client:** `employee:status`, `activity:update`, `screenshot:new`, `screenshot:violation`, `task:update`, `project:update`, `team:update`, `attendance:update`, `goal:update`, `goal:new`, `alert:new`, `notification:new`, `employee:notification`, `admin:idle_alert`, `employee:idle_resumed`, `live:request`, `live:offer`, `live:answer`, `live:candidate`, `live:stop`.
