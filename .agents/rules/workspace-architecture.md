---
trigger: always_on
---

# Workspace Architecture & Integrity Rules

1. **Verified Facts Only:** Never invent endpoints, Prisma models, or UI flows. Verify against `employee-monitoirng-backend/`, `employee-monitoring-frontend/`, `agent-source/`, and `docs/`.
2. **Backend Directory Spelling:** Keep `employee-monitoirng-backend/` unchanged unless explicitly refactoring `package.json`, `Procfile`, and `agent-source/prebuild.js` together.
3. **Multi-Tenant & Role Security:** Never bypass `authMiddleware`, `roleMiddleware`, or `DEACTIVATED` employee checks. Always scope tenant data by `req.user.organizationId` from DB.
4. **No Secrets Exposure:** Never read, print, or commit `.env` values (`JWT_SECRET`, `DATABASE_URL`, `CLOUDINARY_*`, `SMTP_*`).
5. **No Fake Metrics:** Never fabricate work hours, attendance fallbacks, or status-wait durations into task `actualSeconds` or KPI totals.
