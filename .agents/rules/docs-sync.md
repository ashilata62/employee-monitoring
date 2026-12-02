---
trigger: model_decision
description: Apply when adding or changing API routes, Prisma models, roles, business rules, or agent events so docs/ stays synchronized.
---

# Documentation Sync Rule

Whenever modifying routes, database models, role permissions, timer/idle thresholds, or agent protocols, update the matching canonical file in `docs/`:
- Routes or Socket.IO events -> `docs/API.md`
- `prisma/schema.prisma` -> `docs/DATABASE.md`
- Role/timer/idle/privacy logic -> `docs/BUSINESS_RULES.md`
- Notable fixes or features -> `docs/CHANGELOG.md`
- Discovered defects or unverified areas -> `docs/KNOWN_ISSUES.md`
