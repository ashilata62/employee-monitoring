# Business Rules — InsightPool

All rules below are directly derived from implemented backend services, frontend stores, and desktop agent code.

## 1. Multi-Tenant & Role Scoping
- **Tenant Isolation:** Every request's `organizationId` is resolved from the database (`auth.middleware.js` / `combinedAuth`) with fallback `'default-org-id'`.
- **Deactivated Accounts:** Employees with `status === 'DEACTIVATED'` are rejected (`403 ACCOUNT_DEACTIVATED`) across REST (`auth.middleware.js`), Agent APIs (`combinedAuth`, `startTimer`), and Socket.IO disconnects.
- **Role Boundaries:**
  - `ADMIN`: Full org access (`employees`, `agents`, `payroll`, `compliance`, `settings`, `tasks` CRUD).
  - `MANAGER`: Team/non-admin operational scope (`dashboard/manager`, `timesheets` approvals, `tasks` CRUD, `reports`, `alerts`).
  - `EMPLOYEE`: Self-scoped data only (`/employee/*`, own attendance, own screenshots soft-delete, single-task timer).

## 2. Attendance, Auto-Clockout & Session Timers
- **Manual Clock-In Requirement:** Agent heartbeats (`onAgentPulse` in `attendanceSession.js`) only update `Agent.lastSeen` and `Employee.lastActiveAt` (no auto clock-in). Employees must manually click **Clock In** in the web portal; `tasks.service.js` (`startTimer`) requires an open `Attendance` record (`clockOut: null`) and blocks `BREAK` or `DEACTIVATED` employees.
- **Stale Session Auto-Clockout (`server.js`):** Every `60s`, `processAllStaleSessions()` checks for active sessions with 10+ minutes of inactivity/offline silence and closes open attendance.
- **Session Duration (`useLiveTime.js`):** Active work seconds equal `(now - clockIn) - totalBreakSeconds - totalIdleDeductionSeconds`, freezing while `isOnBreak` or `isIdlePaused`.
- **Agent Online Window (`AgentManagement.jsx`):** A registered desktop agent is considered online when `lastSeen` is within 10 minutes.

## 3. Idle Detection & Blacklist Violations
- **Desktop Agent (`agent-source/main.js`):**
  - Checks `powerMonitor.getSystemIdleTime()` every `5s`:
    - `>= 60s`: `PASSIVE`
    - `>= 120s`: `IDLE_WARNING` (OS notification + renderer warning)
    - `>= 180s` (configurable): `IDLE` (interactive prompt; employee responds `ACTIVE` or `BREAK` via `/api/agent/idle-response`)
  - **Blacklist Keywords (`3s` window check):** `youtube`, `netflix`, `twitch`, `tiktok`, `reddit`, `facebook`, `instagram`, `twitter`, `x.com`, `spotify`, `steam`, `torrent`, `dailymotion`, `vimeo` trigger violation screenshot capture with a `60s` per-window cooldown.
- **Web Tracker (`WebTrackerAgent.jsx`):**
  - Requires full monitor share (`displaySurface === 'monitor'`).
  - Triggers `IDLE_WARNING` at `2m` and blocking `IDLE` modal at `3m`, pausing the session timer until employee confirms working or break.

## 4. Task & Project Time Tracking
- **Single Active Task Timer (`useTaskStore`):**
  - Only one task timer may run at a time per employee.
  - Starting a task resumes from `priorSeconds = Math.max(0, storedDuration, backendDuration)` and sets `lastLoggedSeconds = priorSeconds` so `60s` heartbeats and `stopTask()` only log incremental `unloggedSeconds` to `activityService.logActivity`.
  - Backend `actualSeconds` (`tasks.service.js`) sums `timeLogsSec + activityLogsSec + projectTimeLogsSec` (real tracked work only; status-transition wait times in `task_status_history` are excluded from `actualSeconds` and reserved for Cycle Time analytics).
  - Finalizing a running task (`FINALIZED`) automatically stops its active timer.

## 5. Productivity & Privacy Rules
- **Productivity Classification:** `ProductivityRule` maps `appName`/`domain` to `PRODUCTIVE`, `NEUTRAL`, or `UNPRODUCTIVE`, supporting team-level overrides (`@@unique([organizationId, domain, teamId])`).
- **Live Screen Streaming:** View-only WebRTC peer-to-peer stream (`live:*` events); frames are **not** saved to disk or database.
- **Screenshot Privacy:** Supports organization-wide `globalBlur`, per-screenshot `blurred` toggle, and employee soft-delete (`deletedByEmployee`) vs. Admin/Manager hard delete.
