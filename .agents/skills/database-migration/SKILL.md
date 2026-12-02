---
name: database-migration
description: >-
  Safely evolve the MySQL Prisma schema in employee-monitoirng-backend/prisma/schema.prisma.
  Use when adding models, enums, indexes, or relations to the database layer.
---

# Database Migration Workflow

1. **Inspect Schema & Current Workflow:**
   - Read `employee-monitoirng-backend/prisma/schema.prisma` and `docs/DATABASE.md`.
   - Note: This repository uses `prisma db push` (no `prisma/migrations/` folder is tracked).
2. **Design Changes Safely:**
   - Include `organizationId` and `@index` / `@@unique` constraints for multi-tenant models.
   - Avoid destructive column drops or renames without an explicit backup/migration plan and user confirmation.
3. **Generate & Sync:**
   - Run `npx --prefix employee-monitoirng-backend prisma validate` and `npx --prefix employee-monitoirng-backend prisma generate`.
   - Only run `npx prisma db push` against a target database with explicit user approval.
4. **Update Documentation:** Update `docs/DATABASE.md` with new/changed models, enums, and relations.
