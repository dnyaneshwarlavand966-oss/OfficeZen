# OfficeZen UX Redesign Blueprint

**Status:** Design baseline / safe-branch work  
**Platform:** Android (Kotlin + Jetpack Compose)  
**Primary language:** Marathi initially; localization-ready for Indian languages  
**Visual direction:** Premium iOS-inspired blue and white  
**Principle:** Make common office tasks obvious without removing existing capabilities.

## 1. Product goal

OfficeZen should let a first-time, non-technical office owner understand what to do next within a few seconds. The app must use familiar labels, show only role-relevant actions, keep advanced controls out of everyday flows, and explain errors in plain language.

This redesign is navigation and workflow simplification, not a feature-removal project. Existing data, business rules, offline storage, sync behavior, authentication, permissions, and Firebase configuration must be preserved unless separately reviewed and approved.

## 2. Proposed primary navigation

Use five clear destinations, with role-aware visibility and labels:

1. **मुख्यपृष्ठ (Home):** Today's summary, pending items, quick actions, sync state.
2. **हजेरी (Attendance):** Check-in/out, attendance history, team attendance for authorized roles.
3. **कर्मचारी (People):** Staff list, employee details, invitations/roles, leave requests; payroll appears here only for authorized roles as a clearly separate section.
4. **कार्यालय काम (Work):** Grouped work tools: Documents, Expenses, Tasks, Assets, Visitors, Pantry (Tea/Coffee), Notices.
5. **अधिक (More):** Reports, Audit Log, Office settings, language/appearance, backup/sync help, subscription, office switching.

Do not create a new bottom-bar item for every feature. Use simple section pages with clear cards and descriptive subtitles. Keep a visible page title and one primary action per page.

## 3. Role-based experience

### Owner / Boss
- Home: office-wide snapshot, pending approvals, today's attendance, key shortcuts.
- People: all employees, invitations, role management, employee details.
- Payroll: owner-only changes and sensitive actions remain gated by the existing authorization model.
- More: office configuration, reports, audit, subscription, backup and sync.

### Manager
- Home: team attendance and pending operational work.
- People: only the staff and actions permitted by existing permissions.
- Leave: review only where currently authorized.
- No new access to payroll, owner settings, or audit data.

### Accountant
- Home: finance/payroll summary limited to assigned/authorized scope.
- People: employee information needed for payroll only.
- Payroll: keep current PIN gate and existing authorization checks; device PIN must not be represented as server authorization.
- No new access to office administration or unrelated employee controls.

### Employee
- Home: personal attendance status, next action, leave status and notices.
- Attendance: own check-in/out and own history.
- People: own profile only, if supported by current data/permissions.
- Work: only assigned or explicitly available employee tools.
- Hide management-only actions rather than showing disabled or confusing controls.

**Important:** UI visibility is not a security boundary. Existing repository/backend permission checks remain authoritative. Do not expand roles or Firestore rules in this UX change.

## 4. Screen structure and workflows

### Home
- Greeting and selected office name.
- One prominent "आजची हजेरी" card with the next valid action.
- Small summary cards: Present, Absent, Pending approvals (only where role allows).
- "लवकर करा" shortcuts limited to 3–4 most common permitted actions.
- "लक्ष द्या" list for unsynced work, pending leave, or required setup.
- Move detailed reports and settings off the dashboard.

### Attendance
- Primary action: check in or check out, with a clear explanation before camera/location permission.
- Selfie/location requirements must remain exactly as currently enforced.
- Show actual recorded time and understandable status labels.
- Team view and filters only for authorized roles.
- Offline indicator and queued-sync state must be visible, with plain-language explanation.
- Never imply a record synced until sync confirms success.

### People
- Searchable employee list with name, role and simple status.
- "कर्मचारी जोडा" as the primary owner/authorized action.
- Employee details separated into Profile, Attendance, Leave and Pay sections according to existing permissions.
- Payroll is not mixed into the employee directory list itself.

### Payroll
- Separate, focused screen/section reached from People or Home when authorized.
- Month selector, payroll summary, employee rows and one clear action at a time.
- Editing salary/adjustments and generating payslips remain distinct actions.
- Retain current PIN and authorization checks; explain lockout and permission errors clearly.
- Do not claim accountant server-side permission is fully active if backend rules do not support it.

### Office Work
- A simple grid/list of grouped modules: Documents, Expenses, Tasks, Assets, Visitors, Pantry, Notices.
- Each module gets a consistent list → detail → add/edit flow.
- Documents: separate inward/outward filters; status and scan actions are contextual.
- Pantry: show today's quick log and rate clearly; avoid exposing purchase configuration on the everyday quick-log path.
- Do not show empty modules as implemented unless the code confirms the capability.

### More
- Reports and audit log separated from settings.
- Settings grouped as: Office profile, Work schedule & attendance, Language & region, Appearance, Data & sync, Subscription.
- Advanced settings are collapsed and explained in ordinary language.
- Office switching is clearly labeled and must not accidentally create a new office.

### Onboarding / Create or Join Office
Replace the technical-looking single form with a guided, short flow:
1. Create or join an office.
2. Enter only essential details (office name and owner/contact details as currently required).
3. Confirm and enter the app.
- GPS should use a clear "Use current location" action where permitted; do not ask users to type latitude/longitude.
- Geofence radius, shift rules, work days and other advanced settings belong in optional "Advanced settings" after setup.
- Joining an office should clearly explain what the invite code does and what access will be granted.
- Preserve validation and required fields from the current data model.

## 5. Design system

- Primary blue: #1546D8
- Deep blue: #0B2A9C
- Pale blue surface: #E6EEFF
- Soft background: #F6F8FC
- Cards: white with subtle border and restrained elevation
- Typography: Noto Sans Devanagari for Marathi; use system fallback for other scripts.
- Spacing: 8 dp base rhythm; 16 dp standard card padding; 20–24 dp section spacing.
- Touch targets: at least 48 dp.
- Rounded cards and controls, consistent iconography, no decorative clutter.
- Use concise Marathi labels and one-sentence helper text. Avoid English technical terms unless unavoidable.

## 6. Required UI states

Every screen must define:
- Loading / first-load state.
- Empty state with a useful next action.
- Validation error beside the relevant field.
- Permission denied state with a plain explanation and Settings route where appropriate.
- Offline state and queued changes.
- Syncing state.
- Sync success only after backend confirmation.
- Retry state with a clear action.
- Success confirmation that states what changed.
- Restricted-access state that does not reveal protected information.

## 7. Existing feature mapping (preserve, do not delete)

| Existing capability | New home |
|---|---|
| Dashboard / office summary | Home |
| Selfie + location attendance, check-in/out | Attendance |
| Team attendance and attendance history | Attendance (role-aware) |
| Employees, add staff, invitations, role/salary details | People |
| Payroll, adjustments, payslips, PDF/CSV exports | Payroll section (authorized roles only) |
| Leave requests and review | People / Leave |
| Inward and outward documents, scan, status | Work / Documents |
| Tea/coffee quick log, rates and purchases | Work / Pantry |
| Expenses, tasks, assets, visitors, notices | Work (show only when implemented) |
| Reports | More / Reports |
| Audit log | More / Audit (authorized roles only) |
| Office settings, schedule, geofence, currency, timezone | More / Settings |
| Language and appearance | More / Settings |
| Backup, offline sync status | More / Data & Sync |
| Subscription and office switching | More |

## 8. Safety and implementation boundaries

- Work on a separate branch; do not commit UX changes directly to main.
- Do not delete or reset user data, Room databases, Firebase data, or existing records.
- Do not change Firebase project IDs, Firestore rules, indexes, Cloud Functions, or deploy anything as part of this redesign.
- Do not change payroll calculations, attendance rules, geofence enforcement, offline queue semantics, or role permissions merely to simplify the UI.
- Keep existing feature entry points discoverable until each replacement is implemented and tested.
- Use incremental screen migrations; avoid a large rewrite of MainActivity or ViewModel.
- Add/adjust UI tests and run the available unit tests/build before proposing a merge.
- If an existing capability is incomplete or security-sensitive, document it rather than presenting it as finished.

## 9. Delivery sequence

1. Finish screen/action/permission audit and inventory all current routes.
2. Implement the new navigation shell and Home first, without changing business logic.
3. Simplify Attendance and onboarding flows.
4. Separate People and Payroll.
5. Group Office Work modules.
6. Simplify More, reports and settings.
7. Add role-specific navigation and accessibility/state coverage.
8. Run tests, build debug APK, inspect changed files and produce a before/after summary.
9. Open a draft PR for review; do not merge or publish without explicit approval.

## 10. Acceptance criteria

- A new user can identify the next action on Home without reading a manual.
- Common tasks are reachable in at most two navigation steps.
- Employee users do not see confusing owner/accountant controls.
- Existing role checks and business rules remain intact.
- No feature or data is silently removed.
- Offline and sync states are understandable and truthful.
- Marathi labels are consistent and layouts do not clip on small Android screens.
- Tests/build pass, or any blocker is reported precisely.
