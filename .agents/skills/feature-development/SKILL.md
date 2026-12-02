---
name: feature-development
description: >-
  Design and implement new end-to-end features across InsightPool backend, MySQL/Prisma, React frontend, and Electron agent.
  Use when adding new modules, dashboards, workflows, or extending existing capabilities.
---

# Feature Development Workflow

1. **Align with Architecture & Roles:**
   - Review `docs/PRD.md`, `docs/BUSINESS_RULES.md`, and `docs/API.md`.
   - Define exact access rules for `ADMIN`, `MANAGER`, `EMPLOYEE`, and `AGENT`.
2. **Backend First (`employee-monitoirng-backend/`):**
   - Update `prisma/schema.prisma` if new models/fields are required (`npx prisma generate`).
   - Add service, controller, and routes under `src/modules/<feature>/` and mount in `src/routes/index.js`.
   - Enforce `authMiddleware`, `roleMiddleware`, and `req.user.organizationId` scoping.
3. **Frontend Integration (`employee-monitoring-frontend/`):**
   - Add service methods in `src/services/` using `apiClient.js`.
   - Add Zustand store or `RealTimeContext` hooks, wire routes in `src/App.jsx` with `ProtectedRoute`/`RoleRoute`, and update `Sidebar.jsx` if needed.
4. **Verify & Document:**
   - Run `node --check` on backend files and `vite build` on frontend.
   - Update `docs/API.md`, `docs/DATABASE.md`, `docs/BUSINESS_RULES.md`, and `docs/CHANGELOG.md`.
