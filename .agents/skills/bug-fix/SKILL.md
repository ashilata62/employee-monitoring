---
name: bug-fix
description: >-
  Diagnose and fix defects in InsightPool backend, frontend, or desktop agent without introducing regressions or double-counting.
  Use when investigating runtime errors, UI mismatches, timer/KPI bugs, or broken API/socket flows.
---

# Bug Fix Workflow

1. **Reproduce & Trace Root Cause:**
   - Locate involved files across `employee-monitoirng-backend/`, `employee-monitoring-frontend/`, and `agent-source/`.
   - Check Socket.IO events (`src/socket/server.js`, `RealTimeContext.jsx`), Zustand persistence (`taskStore.js`, `authStore.js`), and Prisma queries before editing.
2. **Check Side Effects:**
   - Ensure tenant scoping (`req.user.organizationId`), RBAC (`ADMIN`/`MANAGER`/`EMPLOYEE`), and `DEACTIVATED` guards remain intact.
   - For time/KPI fixes, verify `useTaskStore` (`lastLoggedSeconds`, `accumulatedElapsedSeconds`), `tasks.service.js` (`actualSeconds`), and `TasksProjects.jsx` (`derivedStats`) stay consistent.
3. **Apply Minimal Fix:** Edit only the affected files; preserve existing comments and patterns.
4. **Verify:**
   - Run `node --check <modified.js>` on backend/agent JS files.
   - Run `npm --prefix employee-monitoring-frontend run build` for frontend changes when native bindings are available.
   - Update `docs/CHANGELOG.md` and `docs/KNOWN_ISSUES.md` if applicable.
