---
name: code-review
description: >-
  Review diffs and pull requests across InsightPool for security, RBAC, multi-tenancy, timer/metric accuracy, and code quality.
  Use when asked to review changes before merging or deploying.
---

# Code Review Workflow

1. **Security & Multi-Tenancy Check:**
   - Verify every new/modified backend endpoint uses `authMiddleware` + `roleMiddleware` (unless intentionally public) and filters by `req.user.organizationId`.
   - Verify `DEACTIVATED` employee checks and no hardcoded secrets or `.env` leaks.
2. **Logic & State Integrity:**
   - Check for duplicated logic, silent mock fallbacks, timer double-counting (`useTaskStore` / `TasksProjects.jsx`), or mismatched Socket.IO event names (`live:*`).
3. **Cross-Layer Consistency:**
   - Confirm backend response shapes match `employee-monitoring-frontend/src/services/` and `agent-source/main.js` expectations.
4. **Report Actionable Findings:** Categorize issues by severity (`Critical`, `High`, `Medium`, `Low`) with exact file paths and line numbers.
