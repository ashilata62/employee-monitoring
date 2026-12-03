# Project Tasks & Technical Backlog — InsightPool

## Recently Completed (Verified)
- [x] **WebRTC Live Screen Optimization & Screenshots Load More Fix:** Fixed 15s reconnect loop (`selectedEmployeeId`), added ICE candidate buffering, tuned agent stream (`10 fps`, `700 kbps`, `contentHint: 'detail'`), and fixed `Load More` scroll jump in `ScreenshotMonitoring.jsx`.
- [x] **Readable Validation Toasts:** Parsed JSON-encoded Zod error arrays in `errorHandler.js`.
- [x] **Employee Window Breakdown & Smart Web Tracker Fallback:** Added `?range=today|7d` + `windowBreakdown` to `EmployeeProfile.jsx` / `agent.controller.js`, and hid `Start Tracker` in `WorkSessionBanner.jsx` when Desktop Agent is online.
- [x] **Real-Time Insights Presence & Daily Attendance:** Added `isPresentToday` (`employees.service.js`) and fixed socket disconnect vs. polling flip-flop (`socket/server.js`, `RealTimeContext.jsx`).
- [x] **Task Timer Resume & Real Time Calculation:** Fixed `useTaskStore` (`taskStore.js`) to resume from accumulated seconds without double-counting, removed fake `40%` attendance fallback and `historySec` wait-time inflation from `tasks.service.js`, and fixed `Billable Resources` double-counting in `TasksProjects.jsx`.
- [x] **Admin Task Management & Input Validation:** Enabled `ADMIN` Edit/Delete/Move actions and fixed `Estimated Hours` HTML5 step validation (`step="any"`) in `TasksProjects.jsx`.
- [x] **WebRTC Live Screen Tab:** Replaced static video playback tab with live view-only WebRTC streaming in `ScreenshotMonitoring.jsx` + `agent-source/main.js` + `WebTrackerAgent.jsx`.
- [x] **Desktop Agent Auto-Start & NSIS Cleanup:** Configured Windows login auto-start (`--hidden`) and `build/installer.nsh` uninstaller registry cleanup.
- [x] **Agent Activity & Window Breakdown Drawer:** Added slide-over telemetry drawer in `AgentManagement.jsx`.

## Active Engineering Backlog
- [ ] **Leave Application & Approval Workflow (`TimeOff`):** Add `status` (`PENDING`/`APPROVED`/`REJECTED`) and reviewer fields to `TimeOff` in `prisma/schema.prisma`, employee self-apply UI + Admin/Manager approval queue in `TimeAndAttendance.jsx`, and `On Leave` status in Attendance Matrix / Schedule Adherence.
- [ ] **Automated Testing Setup:** Implement `tests/phase1.security.test.js` (currently 0 bytes), add a test runner (`vitest` / `jest`) to backend and frontend `package.json`, and configure CI checks.
- [ ] **Frontend Linting:** Install `eslint` + `eslint-plugin-react` + config in `employee-monitoring-frontend/` so `npm run lint` executes cleanly.
- [ ] **Wire Batch Payroll Execution:** Replace simulated `setTimeout` + hardcoded `$142,500` toast in `Payroll.jsx` (`handleRunPayroll`) with a real backend payroll generation endpoint.
- [ ] **Employee Task Completion UX:** Decide whether `EMPLOYEE` should have a "Move to QA" / "Mark Complete" button on `TasksProjects.jsx` cards (backend `PATCH /api/tasks/:id/status` already permits it).
- [ ] **Settings Hub & Orphaned Pages Cleanup:** Link routed settings pages (`Tracking`, `Privacy`, `Security`, `Billing`, `Utilization`, `Alerts`, `User Management`, `Email Reports`, `Manual Time`) from `Settings.jsx`, and either wire or remove orphaned pages (`temp.jsx`, `AgentRequired.jsx`, `TimeTracking.jsx`, `ApiTokens.jsx`, `settings/integrations/*`).
- [ ] **Mount or Archive `integrations.routes.js`:** Either mount `src/modules/integrations/integrations.routes.js` in `src/routes/index.js` with full UI wiring or archive unused connector code.
- [ ] **Security Hardening:** Add `helmet`, `express-rate-limit` (especially on `/api/auth/login` and public `/api/agent/*`), tighten `cors({ origin: true })` to allowlisted origins, and enforce `JWT_SECRET` in production without fallback `'supersecretkey'`.
- [ ] **Agent Bug Fixes:** Fix `idleState.isIdle` vs `idleState.currentStatus` mismatch in `agent-source/main.js` `updateTrayMenu()`, and remove/wire dead IPC listeners (`status-updated`, `invite-loaded`).
