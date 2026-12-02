---
name: regression-testing
description: >-
  Run and verify syntax, build, API, and end-to-end regression checks across InsightPool subsystems.
  Use before release, after multi-file bug fixes, or when validating critical user flows.
---

# Regression Testing Workflow

1. **Pre-Check Tooling State:**
   - Note that `employee-monitoirng-backend/tests/phase1.security.test.js` is currently empty and `eslint` is not installed in `employee-monitoring-frontend/`. Do not report unconfigured checks as passing.
2. **Static & Build Checks:**
   - Backend/Agent JS syntax: `node --check <file.js>` on changed files.
   - Prisma schema validity: `cd employee-monitoirng-backend && npx prisma validate`.
   - Frontend production bundle: `npm --prefix employee-monitoring-frontend run build`.
3. **Critical Flow Verification Checklist:**
   - Auth login/logout & `DEACTIVATED` account rejection (`403 ACCOUNT_DEACTIVATED`).
   - Role isolation (`ADMIN`, `MANAGER`, `EMPLOYEE`) on routes and dashboards.
   - Task timer Start/Stop/Resume (`useTaskStore`) and `Billable Resources` accuracy.
   - Agent heartbeat, idle thresholds, screenshot upload, and WebRTC `live:request` -> `live:offer` -> `live:answer` flow.
4. **Report Exact Scope:** State every command executed, pass/fail result, and any skipped checks due to environment limits.
