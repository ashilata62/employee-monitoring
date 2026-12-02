# Database Schema — InsightPool (`prisma/schema.prisma`)

- **ORM:** Prisma Client (`@prisma/client` `^5.16.2`)
- **Database:** MySQL (`provider = "mysql"`, `url = env("DATABASE_URL")`)
- **Migrations:** `prisma/migrations/` is not present in the repository (`.gitignore` excludes it); schema synchronization uses `npx prisma db push` and `prisma/seed.js`.

---

## 1. Enums (10)

| Enum | Values |
|---|---|
| `Role` | `ADMIN`, `MANAGER`, `EMPLOYEE` |
| `ActivityType` | `ACTIVE`, `IDLE`, `MANUAL`, `SYSTEM`, `BREAK` |
| `ProductivityType` | `PRODUCTIVE`, `NEUTRAL`, `UNPRODUCTIVE` |
| `TaskStatus` | `BACKLOG`, `IN_OPERATIONS`, `QUALITY_ASSURANCE`, `FINALIZED` |
| `TaskPriority` | `LOW`, `MEDIUM`, `HIGH`, `CRITICAL` |
| `PayrollStatus` | `PAID`, `UNPAID` |
| `InvoiceStatus` | `DRAFT`, `SENT`, `PENDING`, `PAID`, `OVERDUE`, `CANCELLED` |
| `ComputerType` | `COMPANY`, `PERSONAL` |
| `EmployeeStatus` | `INVITED`, `ACTIVE`, `OFFLINE`, `IDLE`, `BREAK`, `DEACTIVATED`, `MERGED` |
| `TimesheetStatus` | `DRAFT`, `SUBMITTED`, `APPROVED`, `REJECTED` |

---

## 2. Models (48 Total)

### 2.1 Identity, Organization & Workforce
| Model | Table | Key Fields & Relations |
|---|---|---|
| `User` | `users` | `id`, `email` (unique), `password` (bcrypt), `role` (`Role`), `name`, `avatar`, `employeeId` (unique 1:1 -> `Employee`) |
| `Organization` | `organizations` | `id`, `legalName`, `workspaceId` (unique), `industry`, `organizationSize`, `timeZone`, `workStartTime`, `workEndTime`, `workDays`; parent of org-scoped tables |
| `Team` | `teams` | `id`, `name`, `description`, `color`, `organizationId` -> `Employee[]`, `ProductivityRule[]` |
| `Employee` | `employees` | `id`, `fullName`, `email` (unique), `role`, `location`, `latitude`, `longitude`, `computerType`, `status` (`EmployeeStatus`), `hourlyRate`, `payRateType`, `workMode`, `lastActiveAt`, `idleStartTime`, `totalIdleSeconds`, `teamId`, `organizationId`, `trackingSettingId` |
| `InvitationToken` | `invitation_tokens` | `id`, `email`, `token` (unique), `organizationId`, `role`, `expiresAt` |

### 2.2 Projects, Tasks & Time Mapping
| Model | Table | Key Fields & Relations |
|---|---|---|
| `Project` | `projects` | `id`, `name`, `description`, `billableRate`, `budget`, `organizationId` -> `ProjectAssignment[]`, `ProjectTimeLog[]`, `Task[]`, `time_mapping_rules[]` |
| `ProjectAssignment` | `project_assignments` | `projectId`, `employeeId` (`@@unique([projectId, employeeId])`) |
| `ProjectTimeLog` | `project_time_logs` | `projectId`, `employeeId`, `taskId`, `duration`, `type`, `startTime`, `endTime`, `loggedAt`, `windowTitle` |
| `Task` | `tasks` | `id`, `name`, `status` (`TaskStatus`), `priority` (`TaskPriority`), `dueDate`, `projectId`, `employeeId`, `organizationId` |
| `TaskTimeLog` | `task_time_logs` | `taskId`, `employeeId`, `organizationId`, `startTime`, `endTime`, `duration`, `isRunning`, `source` |
| `task_status_history` | `task_status_history` | `id`, `taskId`, `organizationId`, `fromStatus`, `toStatus`, `changedAt`, `durationSeconds` *(raw SQL queried for Cycle Time analytics; no Prisma FK relations)* |
| `time_mapping_rules` | `time_mapping_rules` | `id`, `name`, `pattern`, `projectId`, `taskId`, `priority`, `isActive`, `organizationId` |

### 2.3 Attendance, Timesheets & Time Off
| Model | Table | Key Fields & Relations |
|---|---|---|
| `Attendance` | `attendance` | `date`, `clockIn`, `clockOut`, `status`, `late`, `duration`, `employeeId`, `organizationId` |
| `ManualTime` | `manual_time_entries` | `startTime`, `endTime`, `timezone`, `type`, `duration`, `note`, `employeeId`, `organizationId` |
| `Shift` | `shifts` | `startTime`, `endTime`, `date`, `employeeId`, `organizationId` |
| `TimeOff` | `time_offs` | `startDate`, `endDate`, `type`, `timeOffType`, `timezone`, `note`, `singleDay`, `employeeId`, `organizationId` |
| `Timesheet` | `timesheets` | `organizationId`, `employeeId`, `weekStart`, `status` (`TimesheetStatus`), `submittedAt`, `totalMinutes`, `regularMinutes`, `overtimeMinutes`, `totalPay` (`@@unique([organizationId, employeeId, weekStart])`) |
| `TimesheetApproval` | `timesheet_approvals` | `timesheetId`, `approverId`, `approverName`, `decision`, `comment` |

### 2.4 Telemetry, Idle, Location & Media
| Model | Table | Key Fields & Relations |
|---|---|---|
| `ActivityLog` | `activity_logs` | `activityType`, `productivity`, `duration`, `timestamp`, `appWebsite`, `employeeId`, `taskId`, `organizationId` |
| `AppUsageLog` | `app_usage_logs` | `appName`, `domain`, `category`, `productivity`, `duration`, `timestamp`, `employeeId`, `organizationId` |
| `LiveActivity` | `live_activities` | `employeeId`, `organizationId`, `activeApp`, `activeWindow`, `keystrokes`, `mouseClicks`, `idleTime` |
| `IdleSession` | `idle_sessions` | `employeeId`, `organizationId`, `sessionId`, `activityStatus`, `lastActivityAt`, `idleStartTime`, `idleEndTime`, `idleDuration`, `notificationType`, `notificationSentAt`, `employeeResponse`, `employeeResponseAt`, `agentConnectionStatus`, `source` |
| `Agent` | `agents` | `employeeId` (unique 1:1), `deviceId` (unique), `status`, `systemInfo`, `lastSeen` |
| `Tracking` | `tracking_data` | `employeeId`, `screenshotUrl`, `videoUrl`, `activityStatus`, `location`, `source`, `timestamp` |
| `Screenshot` | `screenshots` | `imageUrl` (`LongText`), `productivity`, `blurred`, `deletedByEmployee`, `capturedAt`, `employeeId`, `organizationId` |
| `VideoRecording` | `video_recordings` | `employeeId`, `organizationId`, `fileUrl` (`LongText`), `sizeMb` |
| `LocationLog` | `location_logs` | `employeeId`, `organizationId`, `latitude`, `longitude`, `accuracy`, `source` |
| `WorkZone` | `work_zones` | `organizationId`, `name`, `type`, `latitude`, `longitude`, `radius` |
| `Location` | `locations` | `organizationId`, `name`, `type`, `address`, `latitude`, `longitude`, `threshold` |

### 2.5 Configuration, Productivity, Payroll, Goals & Compliance
| Model | Table | Key Fields & Relations |
|---|---|---|
| `ScreenshotSetting` | `screenshot_settings` | `organizationId` (unique), `randomShifts`, `excludeAdmin`, `globalBlur`, `frequency` |
| `TrackingSetting` | `tracking_settings` | `title`, `computerType`, `isDefault`, `visibility`, `screenshotsPerHour`, `allowAccessScreenshots`, `allowRemoveScreenshots`, `breakTime`, `allowOverBreak`, `allowNewBreaks`, `idleTime`, `trackingScenario`, `workingDays` (`LongText`), `trackTasks`, `allowAddTasks`, `permissions` (`LongText`), `organizationId` |
| `AdvancedTrackingSetting` | `advanced_tracking_settings` | `organizationId` (unique), `shiftThreshold`, `strictTime`, `inactivityPopups`, `identificationMode`, `showEngagement`, `useActiveDirectory`, `adEmail`, `adTeam`, `adTrackingSettings` |
| `ProductivityTag` | `productivity_tags` | `name`, `color`, `organizationId` -> `ProductivityRule[]` |
| `ProductivityRule` | `productivity_rules` | `appName`, `domain`, `productivity`, `category`, `tagId`, `organizationId`, `isBlocked`, `teamId` (`@@unique([organizationId, domain, teamId])`) |
| `PayrollRecord` | `payroll_records` | `totalHours`, `amount`, `status` (`PayrollStatus`), `employeeId` |
| `Invoice` | `invoices` | `invoiceNumber` (unique), `clientName`, `clientEmail`, `amount`, `currency`, `issueDate`, `dueDate`, `status` (`InvoiceStatus`), `notes`, `organizationId` |
| `ComplianceSetting` | `compliance_settings` | Org-scoped privacy/compliance configuration |
| `AuditLog` | `audit_logs` | Security & admin action audit trail |
| `AlertRule` | `alert_rules` | Configurable alert thresholds/triggers |
| `AlertSettings` | `alert_settings` | Alert delivery preferences |
| `AlertLog` | `alert_logs` | Triggered alert history |
| `Notification` | `notifications` | User/manager notification records |
| `EmailReport` | `email_reports` | Scheduled PDF report definitions |
| `ReportSetting` | `report_settings` | Organization report configuration |
| `Integration` | `integrations` | `@@unique([organizationId, integrationId])` external integration configs |
| `Goal` | `goals` | Organizational/team/employee goals |
| `GoalStakeholder` | `goal_stakeholders` | `@@unique([goalId, employeeId])` |
| `GoalActivity` | `goal_activities` | Activity/progress entries linked to `Goal` |
