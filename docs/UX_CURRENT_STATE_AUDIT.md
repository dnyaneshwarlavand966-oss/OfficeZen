# OfficeZen UX Audit — Current Main Branch

**Audited baseline:** main at 785c22318895efa12cca492e530350474d41db09  
**Scope:** Read-only review of current Compose screens, navigation and ViewModel operations.  
**No app source, database, Firebase, rules, or permissions changed by this audit.**

## Verified current structure

### Localization and tests
- `AppStrings.kt` states support for 22 Indian languages plus English, with Marathi translations already present. Navigation labels are localized but currently use generic terms such as Team, Documents and Reports; the redesign should add distinct localized labels for Attendance, People, Office Work and More without breaking existing language coverage.
- Existing Robolectric Compose test file: `OfficeZenNavigationAndThemeTest.kt`. It verifies responsive breakpoints, bottom-bar selection, expanded drawer subscription shortcut, and theme palettes. It is a suitable place to add new navigation destination and label tests.

### Navigation
- Four primary routes: Home, TeamPay, ChaiDocs, MoreAudit.
- Subscription is a separate shortcut.
- Responsive shell selects bottom bar / navigation rail / permanent drawer by available width.
- Small-phone bottom bar is rendered elsewhere in MainActivity; the navigation shell itself only wraps content in bottom-bar mode.

### Screen responsibilities and friction

| Screen | Verified responsibilities | UX concern |
|---|---|---|
| OnboardingScreen | Existing office selection, create office, join office; office name, owner, phone, GPS, geofence radius, working days, invite code, designation and phone | Too many setup concepts at once; coordinate fields are technical; create and join compete on one screen |
| DashboardScreen | Attendance selfie/camera/location, check-in/out, metrics, quick links to documents, pantry, team/pay, leave, reports, settings, language and workspace switch | Too many unrelated actions; dashboard is a launchpad to several other mixed screens |
| TeamPayScreen | Payroll month, totals, exports, staff creation/editing, role/salary, adjustments, payslip, PIN gate | Employee administration and finance/payroll are coupled; user must infer which controls are for which task |
| ChaiDocsScreen | Pantry tea/coffee one-tap logs, purchases, document add/scan, search, inward/outward filters, status | Two different work areas share one screen and tab control |
| MoreAuditScreen | Leave request/review, audit log, reports, office settings, language, theme, notifications, workspace switching, subscription, backup and sync | Operational tasks, reporting and configuration are grouped together |

### ViewModel operation inventory
Verified operations include:
- Office create/join/select/switch and office settings update.
- Local member add and role/salary update.
- Attendance check-in/check-out.
- Leave submit/review.
- Salary adjustment.
- Tea/coffee log, undo/delete, purchase.
- Document add and status update.
- Theme and regional locale configuration.
- Attendance sync trigger.

## Permission observations
- Dashboard's team-oriented summary uses Owner/Manager role checks.
- TeamPay derives owner and payroll-admin state from current role; payroll PIN gate is present.
- ChaiDocs purchase/admin affordances are restricted to Owner/Manager in the screen.
- MoreAudit differentiates Owner and Manager/Owner for settings, leave and audit-related controls.
- These UI checks must not be treated as server-side security. Do not widen permissions in the redesign.
- Existing accountant/PIN/server authorization caveat remains: device-local PIN is not a substitute for backend authorization.

## High-priority redesign work

1. Split the current mixed navigation into five clear destinations: Home, Attendance, People, Office Work, More.
2. Separate employee directory/management from payroll workflows without changing payroll logic.
3. Split Documents and Pantry into distinct modules under Office Work.
4. Move Leave to a clear People/Leave destination and keep review controls role-limited.
5. Separate Reports and Audit from Settings.
6. Replace coordinate entry in onboarding with a simple location action, while preserving current geofence values and validation; advanced settings should be optional.
7. Add consistent empty, loading, offline, pending-sync, error, success and access-restricted states.
8. Make labels role-aware and localization-ready; do not hardcode translated text in new shared navigation.

## Implementation blockers / checks before code migration
- Need inspect all MainActivity route wiring and localization model before introducing destinations; avoid orphaning existing callbacks.
- Need inspect existing navigation and UI test coverage and add route/role regression tests.
- Need inspect model/repository authorization before moving sensitive actions between screens.
- Need confirm all intended Work modules (expenses/tasks/assets/visitors/notices) actually exist before exposing them as working destinations.
- Need run the repository's actual Gradle test/build workflow before a PR is marked ready.

## Safe next implementation slice
Implement only a navigation and screen-shell foundation after route/localization/test inspection. Preserve existing screen composables and callbacks; migrate one feature at a time. Do not remove the old route until all of its actions have a tested destination. No Firebase or data-layer changes are needed for this UI work.
