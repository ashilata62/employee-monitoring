# AGENTS.md — InsightPool Workspace Instructions

This repository (`d:\kiaan\insightfull`) is a multi-package Employee Monitoring & Workforce Intelligence platform ("InsightPool"). Follow these rules strictly whenever inspecting or modifying code in this workspace.

## 1. Repository Layout

- `employee-monitoirng-backend/` *(note spelling: `monitoirng`)* — Node.js + Express 5 REST API, Socket.IO server, Prisma ORM (MySQL). Entry: `src/server.js`. Default port: `5000`.
- `employee-monitoring-frontend/` — React 18 + Vite 5 + Tailwind CSS + Zustand SPA. Entry: `src/main.jsx` / `src/App.jsx`. Default Vite port: `5173`.
- `agent-source/` — Electron 29 desktop tracker agent (`Insightful Agent`, `v1.0.3`, entry `main.js`) with native OS scripts (`scripts/`) and NSIS/macOS/Linux `electron-builder` packaging.
- `docs/` — Canonical project architecture, PRD, database, API, business rules, tasks, changelog, known issues, and handover docs.
- `PROJECT_DOCUMENTATION/` — Legacy reference specs and SQL dumps (prefer `docs/` for current verified state).

## 2. Hard Architectural & Security Rules

1. **Multi-Tenant Isolation:** Every database query in `employee-monitoirng-backend/src/modules/` MUST scope by `req.user.organizationId` (re-hydrated from DB in `auth.middleware.js`). Never trust `organizationId` from `req.body` or `req.query` over `req.user.organizationId`.
2. **RBAC Enforcement:**
   - Web roles: `ADMIN`, `MANAGER`, `EMPLOYEE` (`Role` enum in `prisma/schema.prisma`).
   - Backend routes must enforce `authMiddleware` + `roleMiddleware([...])` where privileged, and controllers must scope `MANAGER` (team/non-admin) and `EMPLOYEE` (self-only) data.
   - Frontend guards in `ProtectedRoute.jsx` (`/:rolePath/*`) and `RoleRoute` are UX-only; backend enforcement is mandatory.
3. **Deactivated Accounts:** `auth.middleware.js` and `agent.routes.js` (`combinedAuth`) block `Employee.status === 'DEACTIVATED'` with HTTP `403` (`ACCOUNT_DEACTIVATED`). Preserve this check on all auth paths.
4. **Prisma & Database:**
   - `prisma/migrations/` is not tracked (`prisma db push` workflow). Never run destructive DB resets or drop columns without explicit approval.
   - Do not invent mock/fallback metrics in backend services (e.g., never fabricate task `actualSeconds` from attendance hours or `task_status_history` wait times).
5. **Secrets & Environment:** Never read, print, commit, or hardcode `.env` secrets (`JWT_SECRET`, `DATABASE_URL`, `CLOUDINARY_*`, `SMTP_*`). Reference variable names only.
6. **Desktop Agent (`agent-source`):**
   - `prebuild.js` reads `API_PUBLIC_URL` from `../employee-monitoirng-backend/.env` to generate `server-config.json`.
   - WebRTC live screen signaling uses Socket.IO events `live:request`, `live:offer`, `live:answer`, `live:candidate`, `live:stop` (view-only, not recorded to disk).
   - Keep `build/installer.nsh` uninstaller cleanup (`HKCU\...\Run`, `StartupApproved\Run`) aligned with `app.setLoginItemSettings` in `main.js`.

## 3. Coding & Verification Standards

- **No Duplicate Logic / No Silent Fallbacks:** Reuse existing services (`apiClient.js`, `useAuthStore`, `useTaskStore`, `RealTimeContext.jsx`, `error.middleware.js`).
- **Verification Before Reporting Done:**
  - Backend syntax check: `node --check <modified-file.js>`
  - Frontend build check: `npm --prefix employee-monitoring-frontend run build` (note: `@swc/core` native binding may require running outside restricted sandboxes on Windows).
  - Note: Backend `npm test` and frontend `npm run lint` are currently unconfigured (`eslint` not installed; `tests/phase1.security.test.js` is empty). State exact checks actually run.
- **Documentation Sync:** When modifying routes, Prisma models, roles, or agent IPC/socket events, update the corresponding file in `docs/` (`API.md`, `DATABASE.md`, `BUSINESS_RULES.md`, `CHANGELOG.md`).

## 4. Mandatory Development Lifecycle & Documentation Sync

Every bug fix, feature implementation, refactoring task, and security remediation MUST follow this workflow.

### A. Before Starting Development
1. Read AGENTS.md and relevant documentation from docs/.
2. Inspect the actual implementation before assuming a bug exists.
3. Identify the root cause using code-level evidence.
4. Identify affected frontend, backend, database, APIs, and Electron components.
5. Check existing Git changes and avoid overwriting another developer's work.
6. Prepare a short implementation and testing plan for complex changes.

### B. During Development
1. Modify only files required for the assigned task.
2. Preserve existing working functionality.
3. Reuse existing services, hooks, stores, and shared components.
4. Never introduce mock metrics or fabricated fallback data.
5. Never silently change business logic or permissions.
6. Do not perform destructive database operations without explicit approval.

### C. Mandatory Documentation Maintenance

After implementation, update only the documentation affected by the actual changes.

- docs/TASKS.md: Record the task, status, and verification result.
- docs/CHANGELOG.md: Record implemented changes and relevant date.
- docs/KNOWN_ISSUES.md: Record newly verified issues or mark resolved issues appropriately.
- docs/PRD.md: Update only when product requirements or expected functionality change.
- docs/ARCHITECTURE.md: Update when architecture, component responsibilities, or data flow changes.
- docs/DATABASE.md: Update when database models, fields, relationships, or database behavior changes.
- docs/API.md: Update when API endpoints, request/response contracts, or API behavior changes.
- docs/BUSINESS_RULES.md: Update when business rules, attendance calculations, roles, permissions, or status definitions change.
- docs/HANDOVER.md: Update when remaining tasks, known limitations, or developer handover information changes.
- README.md: Update when setup, installation, configuration, or project usage instructions change.

Do not update unrelated documents merely to create activity.

If a document does not require an update, leave it unchanged and mention why in the final report.

### D. Verification Before Completion

1. Run relevant syntax checks and build checks.
2. Run relevant API, database, and integration tests where available.
3. Verify affected user roles and organization isolation.
4. Perform regression testing for related existing functionality.
5. Report checks that could not be executed.
6. Never claim a test passed without actually running it.

### E. Mandatory Final Report

Every completed development task must report:

1. Original problem.
2. Verified root cause.
3. Implementation details.
4. Files modified.
5. Documentation files updated.
6. Tests actually executed and their results.
7. Existing functionality checked for regression.
8. Remaining issues and risks.
9. Database or deployment actions required.
10. Git commit recommendation.

### F. Important Restrictions

- Documentation must reflect actual implementation, not assumptions.
- Never mark planned features as implemented.
- Never mark unverified issues as confirmed bugs.
- Preserve historical changelog entries.
- Never modify AGENTS.md or workspace rules unnecessarily.
- Documentation updates do not count as implementation or bug fixes.
- Do not commit or push changes without explicit authorization.