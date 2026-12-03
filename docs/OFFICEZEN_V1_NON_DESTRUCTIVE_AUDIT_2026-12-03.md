# OfficeZen V1 — Non-destructive repository audit
Date: 2026-12-03
Base commit: 785c22318895efa12cca492e530350474d41db09
Audit branch: audit/officezen-v1-nondestructive-20261203

## Scope and safety
This is a static source/configuration audit of the repository tree and selected Kotlin, Gradle, Firebase and test files. No production Firebase data, Storage objects, rules, package ID, source files or default-branch content were changed. The audit branch was created from the base commit above. No claim of live Firebase state or runtime verification is made.

## Executive result
**NOT ACCEPTABLE for OfficeZen V1 release yet.** The repository contains an existing offline-first, single-office OfficeZen implementation with attendance sync and office features. It does not currently implement the supplied 45-screen, multi-organization, server-authoritative platform specification. The successful historical Debug APK workflow proves that one commit built; it does not prove feature completeness, security correctness, or current Firebase deployment.

## Confirmed findings

### Critical — Firestore membership self-enrolment
In `firestore.rules`, `/offices/{officeId}/members/{memberId}` create permits an authenticated caller to create their own member document with role `employee` when the supplied ownerId matches the office owner. That branch does not require a short-lived invitation, invitation-token hash, owner approval, or trusted backend function. A caller who knows/obtains an office ID and owner ID may be able to enrol themselves in an office. This conflicts with the invitation-only onboarding requirement. Must be closed and covered by emulator tests before release.

### Critical — Attendance is client-authoritative
The Firestore attendance create rule validates field types/ranges and membership but accepts client-supplied check-in epoch, coordinates, distance, out-of-range flag, status and selfie payload. The Android uploader explicitly writes these values from the local Room record; it also writes `isMockLocation = false` rather than proving the device is not mocked. There is no Cloud Functions source directory in the repository tree. Therefore the current implementation does not demonstrate trusted server-side attendance verification and can accept forged attendance data from a modified client.

### High — Manager payroll access is broader than the spec
Payroll profile get/list rules use `isOfficeManagerOrOwner(officeId)`, which grants the Manager role access to payroll profiles for that office. The supplied specification denies manager payroll and employee personal information unless a separate explicit permission is granted. Current rule logic has no per-module/per-action permission matrix.

### High — Data model is office-scoped, not organization-scoped
Firestore paths are rooted at `/offices/{officeId}`; the domain model contains Office/Member but no Organization model or organizationId field. There is no verified organization membership, organization boundary, multi-organization switching, department scope, or office assignment list. The current structure cannot satisfy the multi-organization data model as written.

### High — Firebase database target mismatch
- `.firebaserc` default project is `officezen-d42ad`.
- `firebase.json` deploy target is the old database ID `ai-studio-android-officeze-7dd93b37-6073-4473-9d46-73f59ebdea79`.
- The debug build workflow expects `officezen-db` in `firebase_applet_config.xml`.
- The Firestore deploy workflow explicitly refuses to deploy unless `firebase.json` names `officezen-db`, then deploys to project `officezen-d42ad`.
This mismatch is a release/deployment blocker. Do not run deployment or silently change the target until the actual intended database and live data are verified.

### High — Firebase Storage is not configured in repository
The repository tree has no `storage.rules`, no Storage entry in `firebase.json`, and no Firebase Storage SDK dependency visible in `app/build.gradle.kts`. Attachments and private salary-slip files therefore are not implemented as secure Cloud Storage workflows in this repository snapshot. Base64 fields currently appear in Firestore rules/models for selfies and document scans; that is not equivalent to the requested private Storage access controls.

### High — Scope and screens are materially incomplete
The current Compose navigation declares five top-level routes: Home, TeamPay, ChaiDocs, MoreAudit and Subscription. The source tree has a small set of screen files (Dashboard, Home, TeamPay, ChaiDocs, MoreAudit, Onboarding, Subscription), not the 45 distinct screen workflows in the acceptance specification. There is no demonstrated dedicated role-routed Boss/Manager/Employee dashboard set, kiosk-only app flow, visitor/assets/tasks/expenses/notices module set, backup/restore, data export request workflow, or account deletion workflow in the tree.

### High — Authentication does not meet the supplied login specification
The app source imports Firebase Auth and a Google credential helper; the declared UI flow is Google sign-in, not mobile number + OTP with country code and rate-limited phone authentication. This needs a product decision before implementation; do not represent Google login as the specified OTP flow.

### Medium — Package namespace differs from application ID
`app/build.gradle.kts` has `namespace = "com.example"` and `applicationId = "com.aistudio.officezen.kzmrxp"`; Kotlin packages are `com.example.*`. The application ID is the install identity and must not be changed. Namespace/package refactoring is not a cosmetic fix: it affects generated R/BuildConfig references, manifests, tests, and imports. Keep it unchanged until a dedicated migration plan and full build/test are prepared.

### Medium — Localization and configuration still contain India-specific defaults
The model contains hardcoded INR fields and default tea/coffee rates, fixed leave-type lists, and default shift settings. These conflict with the requirement for configurable currencies, business rules and workflows. Some of these may be defaults, but they must be tenant-configurable and currency-safe before global release.

### Medium — Debug workflow is not a Play Store release pipeline
The existing workflow builds and uploads a Debug APK. It does not produce a verified signed release AAB, verify Play Billing server-side purchase tokens, or run the complete 15-point security acceptance suite. A historical successful run is not a release sign-off.

## Positive evidence
- A historical GitHub Actions run (run ID 46266485927, commit 785c22318895efa12cca492e530350474d41db09) completed the Debug APK build and uploaded `officezen-debug-apk`.
- The workflow checked Firebase config presence/project/package/OAuth web-client metadata and ran `:app:testDebugUnitTest`.
- Firestore rules begin with a global deny and contain explicit collection rules; this is better than an open-by-default ruleset, but specific authorization flaws remain.
- Room and WorkManager attendance queue/uploader code exists.
- A Firestore emulator test file exists, but its current tests do not cover the required full multi-organization, invitation enforcement, assigned-office manager scope, kiosk isolation, Storage, exports, revoked-device access, or server-verified attendance requirements.

## Required remediation order (do not deploy rules yet)
1. Confirm the actual live Firestore database ID in Firebase Console / trusted project configuration and reconcile `.firebaserc`, `firebase.json`, `firebase_applet_config.xml`, and both workflows. No deployment until confirmed.
2. Design organization-first data model and a migration plan that preserves all existing office data. Do not mutate production data during design.
3. Remove client self-enrolment; implement hashed, expiring, single-use invitation claims through trusted Cloud Functions or an equivalent trusted backend.
4. Move attendance acceptance to a trusted backend. Verify UID-to-employee mapping, office assignment, device status, server time, idempotency key, and verification evidence. Treat client location/selfie claims as untrusted input.
5. Introduce explicit role × module × action × scope permissions; default deny. Manager payroll access must be denied unless a server-owned permission explicitly grants it.
6. Add Cloud Storage rules and private-file upload/download flows tied to the same organization/office/employee authorization.
7. Implement missing role-specific screens and workflows in staged phases; do not count placeholders as complete.
8. Expand emulator tests to all 15 acceptance tests plus invitation and attendance forgery cases. Test rules and Functions together.
9. Add production release pipeline: signed AAB, Play Billing server verification, privacy/data-safety review, and release checklist.

## Decision
**No production Firestore rules deployment, no database migration, no package-ID change, and no default-branch merge is authorized by this audit.** The next safe coding increment should be a reviewed design + emulator tests on this audit branch, beginning with invitation self-enrolment and attendance trust boundaries.
