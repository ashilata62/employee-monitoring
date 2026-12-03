# Product Requirements Document (PRD) — InsightPool

> **Audit Basis:** Strictly derived from verified code in `employee-monitoirng-backend/`, `employee-monitoring-frontend/`, and `agent-source/`.

## 1. Product Overview

InsightPool is a multi-tenant B2B Employee Monitoring, Time Tracking, and Workforce Productivity Intelligence platform. It combines a background desktop tracker (or browser-based Web Tracker fallback) with a real-time management portal for attendance, task execution, screenshot/live-screen oversight, payroll, and analytics.

## 2. User Personas & Roles

| Role | Scope & Access |
|---|---|
| **ADMIN** | Full organization access: dashboards, real-time insights, agents, employees, teams, screenshots & live screen, time/attendance & approvals, tasks/projects, all 6 reports, payroll/invoices, compliance, and all system/organization/privacy/billing settings. |
| **MANAGER** | Operational & team-scoped access: dashboards (`/api/dashboard/manager`), real-time insights, employees, teams, screenshots, time/attendance & approvals, tasks/projects, reports, alerts, and payroll view. Restricted from org-wide admin settings, compliance settings, agent device management (`/admin/agents`), and employee deletion. |
| **EMPLOYEE** | Self-scoped portal (`/employee/*`): personal dashboard, Web Tracker & clock-in/out/break banner, own attendance/timesheets/time-off, own activities, assigned tasks & single-task timer, projects, personal settings, and notifications. |
| **AGENT** *(System/Socket Role)* | Electron desktop client authenticated via `X-Agent-Auth` / Base64 agent token (`<employeeId>:<deviceId>`) for telemetry, screenshots, idle events, and WebRTC live screen streaming. |

## 3. Feature Matrix (Verified vs. Partial/Simulated vs. Planned)

### 3.1 Verified & Implemented End-to-End

1. **Authentication & Invitations**
   - JWT login/registration, admin registration, password reset, profile/password update, and token-based employee invitations (`/setup-password`, `/setup-agent`).
   - Account deactivation enforcement (`DEACTIVATED` blocked across REST, Socket.IO, and Agent APIs).
2. **Desktop Agent (`Insightful Agent` v1.0.3) & Device Management**
   - Device registration (`/api/agent/register`), device check, 60s heartbeat, auto-start on OS login (`--hidden`), NSIS installer/uninstaller registry cleanup (`build/installer.nsh`).
   - Active window detection (`3s`), idle detection (`60s` passive, `120s` warning, `180s` idle prompt), blacklist keyword violation capture (`60s` cooldown), routine screenshots (`60s`), and `/admin/agents` management + Activity & Window Breakdown drawer.
3. **Web Tracker Fallback (`WebTrackerAgent.jsx`)**
   - Browser-based entire-monitor `getDisplayMedia` capture for employees without the desktop agent: periodic screenshots, chunked WebM video recording (`5m`), browser inactivity modal, and WebRTC responder.
4. **Live Screen Streaming (WebRTC)**
   - View-only live screen streaming from Desktop Agent or Web Tracker to Admin/Manager in `ScreenshotMonitoring` (`Live Screen` tab) via Socket.IO signaling (`live:request` / `live:offer` / `live:answer` / `live:candidate` / `live:stop`) without saving live streams to disk.
5. **Real-Time Insights & Presence**
   - Live employee online/idle/break/offline cards, status filters, live socket updates, and 60s stale-session auto-clockout.
6. **Time, Attendance & Weekly Timesheets**
   - Clock-in/out, breaks, shift scheduling, manual time entries, time-off requests, weekly timesheet submission, Manager/Admin approval/reject/reopen queue, and CSV export.
7. **Tasks, Projects & Single-Task Timer**
   - 4-stage Kanban (`Backlog`, `In Operations`, `Quality Assurance`, `Finalized`), task CRUD (`ADMIN`/`MANAGER`), status transitions, Cycle Time analytics, and persistent single-task timer (`useTaskStore`) with `60s` incremental activity heartbeat and resume-from-accumulated-time.
8. **Productivity Rules, Alerts & Reports**
   - App/domain productivity rules (`PRODUCTIVE`, `NEUTRAL`, `UNPRODUCTIVE`) with team overrides, tags, and auto-labeling.
   - Alert rules & history (continuous idle, prohibited app), real-time manager toast/audio alerts, and scheduled PDF email reports (`node-cron` + `pdfkit` + `nodemailer`).
   - 6 Analytics Reports: Work Type, Schedule Adherence, Workload Distribution, Apps & Websites, Location Insights, and Process Mining (DFG discovery + JSON audit export).
9. **Compliance & Audit Logs**
   - Audit logging, compliance settings (`GDPR`/privacy blur modes), and Compliance Readiness assessment + evidence package endpoints.

### 3.2 Partial, Simulated, or Unwired Features

| Feature | Current State in Code |
|---|---|
| **Batch Payroll Execution** | `Payroll.jsx` (`handleRunPayroll`) simulates batch run client-side via `setTimeout` (`2000ms`) and a hardcoded `$142,500` toast; backend `/api/payroll/records` & `/summary` + CSV/Invoices work, but batch payroll run is not wired to a backend execution endpoint. |
| **Time Off / Leave Management** | Backend `TimeOff` model & `/api/attendance/time-off` endpoints exist, and `AddTimeOffModal.jsx` exists, but it is not rendered in `TimeAndAttendance.jsx` and has no employee self-apply or `PENDING`/`APPROVED`/`REJECTED` approval workflow yet. |
| **External Integrations (Jira, ClickUp, GitHub, GitLab)** | `src/modules/integrations/integrations.routes.js` & `connectors/*` exist in backend, and `src/pages/settings/integrations/*` exist in frontend, **but neither is mounted** in `src/routes/index.js` or `src/App.jsx`. (Separate `/api/webhooks/ingress/:provider` and `/api/payroll/integrations/*` are mounted.) |
| **API Tokens UI** | `src/pages/settings/ApiTokens.jsx` (`useApiTokenStore`) exists but is not routed in `App.jsx` and has no backend API token persistence module. |
| **Settings Discoverability** | ~15 routed `/admin/settings/*` pages (Tracking, Privacy, Security/SAML, Billing, Utilization, Alerts, User Management, Email Reports, Manual Time) exist in `App.jsx` but are not linked from the `Settings.jsx` hub (which only links 4 cards). |
| **Location Map Backdrop** | `LocationTracking.jsx` references a Mapbox static image URL with a `mock_token` placeholder string alongside Leaflet/Google Maps components. |

### 3.3 Planned / Unverified Requirements

- **SAML SSO IdP Integration:** `SamlWizard.jsx` (`useSecurityStore`) stores SAML config in `localStorage` only; no backend SAML IdP verification endpoint exists.
- **Billing & Subscription Checkout:** `Plans.jsx` and `AddOns.jsx` (`useBillingStore`) are frontend `localStorage`-backed UIs with no Stripe/payment gateway backend.
- **Automated Test Suite & Linting:** `tests/phase1.security.test.js` is empty (0 bytes), backend has no `npm test` runner, and frontend `eslint` is not installed.
