# Changelog — InsightPool

Entries reflect verified repository changes and recent commits.

## Unreleased (Current Working Tree — 2026-12-03)
- **Manual Clock-In Enforcement (`attendanceSession.js`):**
  - Removed automatic `attendanceService.clockIn` from `onAgentPulse` so installing or running the Desktop Agent updates `lastSeen` without auto-clocking the employee in.
- **WebRTC Live Screen Optimization (`agent-source/index.html`, `ScreenshotMonitoring.jsx`):**
  - Fixed 15-second WebRTC reconnect loop in `LiveScreenTab` and `LiveStreamModal` by keying `useEffect` on `selectedEmployeeId` / `targetEmployeeId` instead of employee object references.
  - Added ICE candidate buffering (`pendingCandidates` + `remoteDescSet`) and `oniceconnectionstatechange` handling on both Desktop Agent and Web Portal.
  - Tuned Desktop Agent live capture to `10 fps`, `track.contentHint = 'detail'`, and `maxBitrate: 700 kbps` via `RTCRtpSender.setParameters()`.
- **Screenshots Pagination (`ScreenshotMonitoring.jsx`):**
  - Added separate `loadingMore` state and `id` deduplication so clicking **Load More** appends screenshots without unmounting the grid or jumping scroll to the top.
- **Readable Validation Toasts (`errorHandler.js`):**
  - Updated `getErrorMessage()` to parse JSON-encoded Zod validation error arrays into clean human-readable messages.

## 2026-12-02 (Committed on `main`)
- **Employee Activity & Window Breakdown (`agent.controller.js`, `agentService.js`, `EmployeeProfile.jsx`):**
  - Extended `GET /api/agent/activity-summary/:employeeId` with `?range=today|7d`, fixed `LiveActivity` query (`createdAt`, `activeApp`, `activeWindow`), and added `windowBreakdown`.
  - Added **Window & Application Activity Breakdown** card with `Today` / `Last 7 Days` toggle to `EmployeeProfile.jsx`.
- **Web Tracker Smart Fallback (`WorkSessionBanner.jsx`):**
  - Polls `GET /api/agent/status/:employeeId` (`skipToast: true`) every `30s`; displays `Desktop Agent Active` and hides `Start Tracker` when Desktop Agent is online, showing `Start Tracker` only as a fallback when offline.
- **Real-Time Insights & Presence Stability (`employees.service.js`, `socket/server.js`, `RealTimeContext.jsx`, `RealTimeInsights.jsx`):**
  - Added `isPresentToday` derived from today's attendance records so `Present Today` reflects daily attendance rather than only currently online staff.
  - Prevented false `OFFLINE` flashes on socket `disconnect` when another socket is active or an attendance session remains open, and aligned `syncEmployees` with authoritative backend status.
- **Tasks & Timers (`taskStore.js`, `TasksProjects.jsx`, `tasks.service.js`):**
  - Resumed task timer from accumulated seconds without double-counting; removed fake attendance fallback and `historySec` wait-time inflation from `actualSeconds`; fixed `Billable Resources` double-counting; enabled `ADMIN` Edit/Delete/Move actions; changed `Estimated Hours` input `step` to `any`.
- **Agent, Live Screen & Docs:**
  - Replaced Video Recordings tab with view-only WebRTC `Live Screen` streaming; added Activity & Window Breakdown drawer in `AgentManagement.jsx`; configured Windows auto-start (`--hidden`) and NSIS uninstaller registry cleanup; added `AGENTS.md`, `docs/*`, `.agents/rules/*`, and `.agents/skills/*`.

## Earlier Git History (`main`)
- `a4d7c39` / `ba7be1a` (2026-12-03): Recent `main` merge & updates.
- `7fa8055` / `b3cbd95` / `26183bf` (2026-11-26): Agent/app updates, activity-productivity calculations, Electron `.exe` build & live backend configuration.
- `e2a965b` (2026-11-20): Fixed timesheet approval workflow, unlock control, and dynamic inactivity alerts.
- `ef66f8f` (2026-11-20): Added manual time entries support.
