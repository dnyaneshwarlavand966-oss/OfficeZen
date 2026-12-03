# OfficeZen V1 Security Remediation Test Plan

Status: Prepared on the isolated audit branch. This is a test/implementation contract, not a claim that the vulnerabilities are fixed.

## Safety boundary
- Do not deploy Firestore rules or change the live database from this branch.
- Do not remove or rewrite existing attendance records, member records, or user data.
- Keep the Android applicationId unchanged: `com.aistudio.officezen.kzmrxp`.
- Do not enable a client-side fallback that grants membership when an invitation service is unavailable.
- Any schema migration must be additive, backward-compatible where possible, and separately reviewed.

## P0 — Membership must not be self-authorized

### Current failure mode
The current member-create rule accepts an authenticated user creating their own active `employee` member document when they know the office ID and owner ID. The attendance uploader also attempts to create a missing member document directly from the Android client. This makes a client-authored membership record act as its own authorization.

### Required target contract
1. An authenticated employee may not create, activate, or assign their own office membership.
2. Only the office owner (or a trusted backend acting after validating an invitation) may create a member record.
3. Invitation acceptance must validate a server-issued, high-entropy, single-use token; store only a token hash; enforce expiry, office binding, intended role, and redemption state transactionally.
4. The client must never choose its own role, owner ID, office membership status, or invitation redemption result.
5. Existing valid members must continue to sign in and sync their own records during migration.
6. Failed invitation validation must fail closed; no fallback to a default invite code or automatic employee membership.

### Emulator regression cases
- Unauthenticated caller cannot create a member.
- Authenticated outsider cannot create their own employee member document.
- Employee cannot create a second membership under another office by supplying that office's owner ID.
- Employee cannot set `active=true`, `role=manager`, or `role=owner` on a new membership.
- Owner can create a member with an allowed role.
- Backend-issued valid invitation can be redeemed once.
- Expired, altered, wrong-office, wrong-role, already-used, and guessed invitation tokens are rejected.
- Two concurrent redemptions of one invitation result in exactly one success.
- Revoked/inactive membership cannot be restored by the employee.

## P0 — Attendance facts must not be client-authoritative

### Current failure mode
The Android uploader sends client-controlled check-in time, coordinates, distance, range flag, status, and selfie payload. Setting `isMockLocation=false` in the client payload is not proof that the location is genuine. Firestore type/range validation does not establish that an attendance event happened at the claimed time or place.

### Required target contract
1. Client writes an attendance *event request* with a stable idempotency key, not a final trusted attendance record.
2. Trusted backend validates authenticated UID, active membership, office assignment, event type, request age, and allowed state transition.
3. Server derives authoritative timestamps and attendance status. Client clock, distance, late status, and mock-location flag are advisory only.
4. Location evidence is checked for valid coordinates and configured geofence policy; do not claim GPS alone proves physical presence.
5. Selfie/media is uploaded through authenticated Storage rules with size/type constraints; Firestore stores a reference, not base64 media.
6. Replaying the same idempotency key returns the original outcome and never creates a duplicate check-in.
7. A checkout cannot be accepted before a valid check-in; a second checkout cannot overwrite the first without an authorized correction workflow.
8. Offline events remain explicitly pending until backend acceptance; the UI must not label them server-verified.

### Emulator regression cases
- Employee cannot directly create a trusted attendance record.
- Employee cannot create attendance for another UID.
- Client cannot forge server timestamp, status, distance, geofence result, or mock-location result.
- Duplicate idempotency key creates one event only.
- Checkout without a check-in is rejected.
- Repeated checkout is rejected.
- Inactive member and wrong-office member are rejected.
- Owner/manager correction uses a separately authorized, audited workflow.
- Employee reads only their own attendance; authorized manager reads only assigned-office attendance.

## P1 — Payroll and manager permissions
- Replace broad manager-or-owner payroll reads with explicit module/action permissions.
- Manager without payroll permission cannot read payroll profiles or salary data.
- Manager cannot change their own permissions or office assignment.
- Employee can read only their own payroll information.
- Every payroll change and payment-status change is attributable and audited.

## P1 — Required CI gate before any rules deployment
1. Run the full Firestore emulator suite against the candidate rules.
2. Run all membership, attendance, payroll, tenant-isolation, kiosk, Storage, export, and revoked-device tests.
3. Require zero unexpected test failures; do not mark known security failures as passing.
4. Verify the Firebase project and database ID against the intended environment before deployment.
5. Deployment requires a separate explicit approval after reviewing the diff and test report.

## Implementation order
1. Add trusted invitation and attendance backend endpoints with emulator tests.
2. Update Android clients to call those endpoints and preserve offline idempotency.
3. Add Storage rules and migrate media references without deleting existing data.
4. Tighten Firestore rules only after all legitimate client flows use the trusted backend.
5. Run emulator tests and a staging-only migration rehearsal.
6. Request review before any production deployment.

## Current completion status
- Audit identified the client self-enrolment and client-authoritative attendance paths.
- This document defines required tests and target behavior.
- No security fix, rules deployment, production data change, or new APK is claimed by this document.
