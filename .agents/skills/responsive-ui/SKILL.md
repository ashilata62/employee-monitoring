---
name: responsive-ui
description: >-
  Build or refine responsive Tailwind CSS and React components in employee-monitoring-frontend matching InsightPool's theme and role layouts.
  Use when updating pages, modals, drawers, tables, or mobile/tablet layouts in the web portal.
---

# Responsive UI Workflow

1. **Inspect Existing Design Tokens & Layouts:**
   - Review `employee-monitoring-frontend/src/layouts/DashboardLayout.jsx`, `Sidebar.jsx`, `Header.jsx`, and target page in `src/pages/`.
   - Preserve InsightPool's warm light/dark palette (`#FBF9F5`, `#EEE8DD`, `#30382B`, `#B9955B`, `dark:` classes) and `lucide-react` icons.
2. **Responsive Breakpoints:**
   - Design mobile-first (`grid-cols-1 sm:grid-cols-2 lg:grid-cols-4`), wrap wide tables in `overflow-x-auto`, and cap modal heights (`max-h-[90vh] overflow-y-auto`).
3. **Role-Safe Rendering:**
   - Gate admin/manager controls cleanly using `role` (`ADMIN`, `MANAGER`, `EMPLOYEE`) and `useAuthStore.hasAccess`.
4. **Verify:**
   - Confirm no broken imports or JSX syntax errors (`npm --prefix employee-monitoring-frontend run build` when supported).
