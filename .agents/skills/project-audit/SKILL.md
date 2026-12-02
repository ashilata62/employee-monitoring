---
name: project-audit
description: >-
  Perform a read-only architecture, security, database, API, frontend, and desktop-agent audit of the InsightPool repository.
  Use when asked to audit the codebase, verify documentation accuracy, or inventory implemented vs. planned features.
---

# Project Audit Workflow

1. **Read Baseline Docs:** Review `AGENTS.md`, `docs/ARCHITECTURE.md`, and `docs/KNOWN_ISSUES.md`.
2. **Backend & Prisma Audit (`employee-monitoirng-backend/`):**
   - Inspect `prisma/schema.prisma`, `src/app.js`, `src/server.js`, `src/routes/index.js`, and `src/middlewares/`.
   - Verify all mounted routes in `src/modules/*/*.routes.js` enforce `authMiddleware` and `roleMiddleware` where appropriate, and check for unmounted route files.
3. **Frontend Audit (`employee-monitoring-frontend/`):**
   - Inspect `src/App.jsx`, `src/components/ProtectedRoute.jsx`, `src/store/`, `src/hooks/RealTimeContext.jsx`, and `src/services/`.
   - Identify orphaned pages, simulated handlers, and role-guard mismatches.
4. **Desktop Agent Audit (`agent-source/`):**
   - Inspect `package.json`, `main.js`, `preload.js`, `index.html`, `prebuild.js`, and `build/installer.nsh`.
5. **Report Strictly Verified Findings:** Separate **Verified**, **Partial/Simulated**, and **Planned/Unverified** items with exact file paths and line numbers. Never modify code during a read-only audit.
