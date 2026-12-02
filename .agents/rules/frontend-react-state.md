---
trigger: glob
globs:
  - employee-monitoring-frontend/**
---

# Frontend React, Routing & State Rules

1. **API & Auth:** Use `apiClient` (`src/services/apiClient.js`) and service modules in `src/services/`. Never bypass `ProtectedRoute` or `RoleRoute` in `src/App.jsx`.
2. **Task Timer Integrity:** All task timer starts/stops go through `useTaskStore` (`src/store/taskStore.js`, persisted as `dsp-task-timer-v2`). Keep `accumulatedElapsedSeconds` and `lastLoggedSeconds` aligned so heartbeats and `stopTask` never double-count.
3. **KPI Math:** In `TasksProjects.jsx` (`derivedStats`), never add live `timer.seconds` on top of `task.actualSeconds` when `timer.seconds` already includes prior accumulated time; use `Math.max(...)`.
4. **Live Screen WebRTC:** Keep `LiveScreenTab` / `WebTrackerAgent` view-only (`live:request`, `live:offer`, `live:answer`, `live:candidate`, `live:stop`) without saving live streams to disk.
5. **Build Note:** `npm run lint` is currently unconfigured (`eslint` missing). Verify changes with `npm --prefix employee-monitoring-frontend run build` when native bindings are available.
