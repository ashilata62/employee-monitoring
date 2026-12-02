---
trigger: glob
globs:
  - employee-monitoirng-backend/**
---

# Backend, RBAC & Prisma Rules

1. **Auth & Tenant Context:** Use `authMiddleware` (`src/middlewares/auth.middleware.js`) on protected routes and `roleMiddleware(['ADMIN', ...])` for privileged routes. Use `req.user.organizationId` and `req.user.role` (re-hydrated from DB), never raw `req.body.organizationId`.
2. **Agent Routes:** Keep `combinedAuth` or explicit device/employee validation in `src/modules/agent/agent.routes.js`; block `Employee.status === 'DEACTIVATED'`.
3. **Prisma Workflow:** `prisma/migrations/` is not used; changes to `prisma/schema.prisma` require `npx prisma generate` and explicit user approval before `npx prisma db push`.
4. **Task & Activity Math:** `tasks.service.js` `actualSeconds` must sum only real logged work (`timeLogsSec + activityLogsSec + projectTimeLogsSec`). Keep `task_status_history` strictly for `getCycleTimeAnalytics`.
5. **Verification:** Run `node --check <file.js>` on every modified backend JS file.
