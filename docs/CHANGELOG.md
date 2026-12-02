# Changelog — InsightPool

Entries reflect verified repository changes and recent commits.

## Unreleased (Current Working Tree)
- **Tasks & Timers (`taskStore.js`, `TasksProjects.jsx`, `tasks.service.js`):**
  - Updated `useTaskStore` (`dsp-task-timer-v2`) so restarting a stopped task resumes from accumulated elapsed seconds without double-counting heartbeats or `taskDurations`.
  - Removed fake `empWorkSecs` attendance fallback and `historySec` (`task_status_history`) wait-time from `tasks.service.js` `actualSeconds` calculation.
  - Fixed `Billable Resources` KPI double-counting in `TasksProjects.jsx` (`Math.max(fromTask, fromTimer, fromStore)`).
  - Enabled `ADMIN` Edit, Delete, and Move buttons on `TasksProjects.jsx` Kanban cards.
  - Changed `Estimated Hours` `<input type="number">` `step` from `0.5` to `any` in Create/Edit Task modals.
- **Agent, Live Screen & Monitoring:**
  - Replaced Video Recordings tab with view-only WebRTC `Live Screen` streaming in `ScreenshotMonitoring.jsx`, `agent-source/`, and `WebTrackerAgent.jsx`.
  - Added Activity & Window Breakdown slide-over drawer in `AgentManagement.jsx`.
  - Fixed Windows auto-start (`--hidden`) and NSIS uninstaller registry cleanup (`agent-source/build/installer.nsh`).
- **Workspace & Docs:**
  - Added `AGENTS.md`, `docs/*`, `.agents/rules/*`, and `.agents/skills/*`.

## Recent Git History (`main`)
- `7fa8055` (2026-11-26): Agent/app updates (`fkehs`).
- `b3cbd95` (2026-11-26): Activity & productivity calculation updates (`activity-productivity`).
- `26183bf` / `b24aab8` (2026-11-26): Electron `.exe` build & live backend configuration (`exe`, `backend live`).
- `e2a965b` (2026-11-20): Fixed timesheet approval workflow, unlock control, and dynamic inactivity alerts.
- `ef66f8f` (2026-11-20): Added manual time entries support.
