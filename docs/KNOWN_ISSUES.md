# Known Issues & Gaps — InsightPool

All items below are directly verified from source inspection (no speculative issues).

## 1. Security & Backend Gaps
1. **Permissive CORS & Missing Security Middleware (`employee-monitoirng-backend/src/app.js`):**
   - `cors({ origin: true, credentials: true })` reflects any `Origin` header.
   - `helmet` and rate limiting (`express-rate-limit`) are not installed/configured.
2. **Fallback `JWT_SECRET` (`src/config/env.js`):** Defaults to `'supersecretkey'` if `process.env.JWT_SECRET` is unset.
3. **Unauthenticated Public Agent Ingestion Routes (`src/modules/agent/agent.routes.js`):** `POST /api/agent/heartbeat`, `/activity`, `/idle-activity`, `/idle-response` do not use `combinedAuth` middleware (rely on `deviceId` / `employeeId` lookup in service).
4. **Unmounted Integrations Module (`src/modules/integrations/integrations.routes.js`):** Exists with Jira/ClickUp/GitHub/GitLab connectors but is not mounted in `src/routes/index.js`.

## 2. Frontend Gaps & Simulated UIs
1. **Simulated Batch Payroll (`src/pages/Payroll.jsx`):** `handleRunPayroll` uses a `2000ms` `setTimeout` and displays a hardcoded `$142,500` toast rather than invoking a backend batch-payroll API.
2. **Orphaned / Unrouted Pages (`src/pages/`):**
   - `temp.jsx` (broken JSX fragment), `AgentRequired.jsx`, `TimeTracking.jsx`, `ApiTokens.jsx`, and `settings/integrations/*` are not routed in `App.jsx`.
3. **Unreachable Settings Subpages (`src/pages/Settings.jsx`):** Only 4 cards are shown in the Settings hub while ~15 `settings/*` routes exist in `App.jsx`.
4. **Unused `PublicRoute` (`src/App.jsx`):** Imported from `ProtectedRoute.jsx` but not wrapping `/login`, `/setup-password`, or `/setup-agent`.
5. **Commented Compliance Nav (`src/components/Sidebar.jsx`):** `Compliance` sidebar link is commented out even though routes are active in `App.jsx`.
6. **Mapbox Placeholder (`src/pages/LocationTracking.jsx`):** Contains a static Mapbox URL using `mock_token`.
7. **Unwired Time-Off / Leave Modal (`src/pages/TimeAndAttendance.jsx`):** `AddTimeOffModal.jsx` is imported and state is declared, but the button and modal are not rendered in JSX; `TimeOff` model has no `PENDING`/`APPROVED`/`REJECTED` approval workflow yet.

## 3. Desktop Agent (`agent-source/`) Gaps
1. **Tray Idle Status Property Bug (`agent-source/main.js`):** `updateTrayMenu()` reads `idleState.isIdle`, which is undefined (`idleState` tracks `currentStatus`).
2. **Dead IPC Channels (`main.js` / `preload.js` / `index.html`):** Renderer listens for `status-updated` and `invite-loaded`, which `main.js` never emits; `request-location` and `check-screen-permission` return stubbed success/`true`.
3. **No Offline Telemetry Queue:** Failed HTTP telemetry calls (`sendHeartbeat`, `sendActivityLog`) log warnings without persistent retry queuing.
4. **Localhost Ignored by `prebuild.js`:** `agent-source/prebuild.js` ignores `API_PUBLIC_URL` containing `localhost` and writes the Railway production URL to `server-config.json`, so local `.exe` builds report to Railway unless `API_URL` is overridden.

## 4. Testing & Tooling Gaps
1. **Empty Security Test File:** `employee-monitoirng-backend/tests/phase1.security.test.js` is `0` bytes; backend `package.json` has no `test` script or test runner.
2. **Broken Frontend Lint Script:** `employee-monitoring-frontend/package.json` defines `"lint": "eslint ..."`, but `eslint` and `.eslintrc*`/`eslint.config.*` are missing.
3. **No `.env.example` Files & No `prisma/migrations/`:** Environment templates are absent and schema sync relies on `prisma db push`.
4. **Directory Typo:** Backend folder is named `employee-monitoirng-backend` (referenced in `package.json`, `Procfile`, `prebuild.js`).
