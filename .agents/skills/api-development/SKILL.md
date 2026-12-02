---
name: api-development
description: >-
  Create or modify Express 5 REST endpoints and Socket.IO events in employee-monitoirng-backend with RBAC and tenant isolation.
  Use when adding routes, controllers, services, Zod validation, or real-time socket handlers.
---

# API Development Workflow

1. **Follow Module Structure (`employee-monitoirng-backend/src/modules/<module>/`):**
   - Separate `<module>.routes.js`, `<module>.controller.js`, and `<module>.service.js`.
   - Mount new routers in `src/routes/index.js` (and ensure any public routes are intentional).
2. **Security & Validation:**
   - Apply `authMiddleware` and `roleMiddleware([...])`.
   - Scope all Prisma queries by `req.user.organizationId` and enforce `MANAGER`/`EMPLOYEE` boundaries in controllers/services.
   - Validate payloads with `zod` (handled by `error.middleware.js`) and pass unexpected errors to `next(err)`.
3. **Real-Time Events (`src/socket/server.js`):**
   - Emit to `org_${organizationId}`, `org_${organizationId}_managers`, or `employee_${employeeId}` as appropriate.
4. **Verify & Document:**
   - Run `node --check` on modified route/controller/service files and update `docs/API.md`.
