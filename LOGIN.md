# Login and Authorization Plan (Based on CREATE.md)

## Scope
This plan defines how login and authorization should work for a village/neighborhood MVP with
roles: `ADMIN`, `MODERATOR`, `EMPLOYER`, `CANDIDATE`.

## 1) Authentication Flow
1. User opens `GET /login` (public).
2. User submits credentials to `POST /login`.
3. Spring Security uses `CustomUserDetailsService` to load user by email.
4. Password is verified with `BCryptPasswordEncoder`.
5. Authorization gates run before login success:
   - `enabled == true`
   - account not locked by throttling policy
6. On success, user is redirected by highest-priority role:
   - `ADMIN` -> `/admin/dashboard`
   - `MODERATOR` -> `/moderator/dashboard`
   - `EMPLOYER` -> `/employer/dashboard`
   - `CANDIDATE` -> `/dashboard`
7. On failure, return to `/login?error` with safe message (no user enumeration).

## 2) URL Authorization Matrix
- `public`:
  - `/login`, `/register`, `/assets/**`, `/css/**`, `/js/**`
- `authenticated`:
  - `/dashboard`, `/profile/**`, `/logout`
- `admin only`:
  - `/admin/**`
- `moderator only`:
  - `/moderator/**`
- `employer only`:
  - `/employer/**`
- `candidate/employer/moderator/admin`:
  - `/jobs/**` (read `PUBLISHED` only unless role permits owner/moderator/admin views)

## 3) Division-Based Authorization Rules (Critical)
Use service-level checks (not just URL checks) to enforce locality boundaries.

- `EMPLOYER`:
  - can create/edit/delete only own listings
  - listing must belong to employer's `Division`
- `MODERATOR`:
  - can approve/reject only listings inside assigned `Division`
  - cannot moderate listings outside assigned `Division`
- `CANDIDATE`:
  - can browse only `PUBLISHED` listings, default filtered to own `Division`
- `ADMIN`:
  - global access across all divisions

## 4) Moderator Authorization Actions
- `POST /moderator/listings/{id}/approve`
  - requires role `MODERATOR`
  - requires listing division == moderator division
  - sets `status=PUBLISHED`, `authorizedBy`, `authorizedAt`
- `POST /moderator/listings/{id}/reject`
  - requires role `MODERATOR`
  - requires listing division == moderator division
  - requires `rejectionReason`
  - sets `status=REJECTED`

## 5) Account State and Safety Controls
- `enabled` flag:
  - if disabled, deny login with `/login?disabled`
- login throttling (MVP baseline):
  - track failed attempts per email (+ optionally IP)
  - temporary lock after repeated failures (example: 5 attempts, 15-minute lock)
- session controls:
  - invalidate old session on logout
  - optional concurrent session limit (example: max 1)
- remember-me:
  - optional, disabled by default for MVP

## 6) Password Policy (MVP)
- store passwords only as BCrypt hashes
- minimum length: 8 (recommended 12 for production)
- require at least one letter and one number
- never log raw passwords

## 7) Security Configuration Components
- `SecurityConfig`
  - route authorization rules
  - form login page and success handler
  - access denied page
  - password encoder bean
- `CustomUserDetailsService`
  - load user by email
  - map roles to Spring authorities
- `AuthController`
  - `GET /login`, `GET /register`
  - optional user-friendly disabled/locked messages
- `AuthorizationService`
  - reusable division/ownership checks for service methods

## 8) Audit Logging (Recommended)
Track security-sensitive events:
- login success / failure
- account locked / unlocked / disabled login attempts
- moderator approve/reject actions
- admin role changes

Store minimal metadata: userId (if known), email, action, timestamp, source IP.

## 9) Test Checklist
- authentication:
  - valid login works per role
  - bad password fails safely
  - disabled user cannot login
- authorization matrix:
  - each role blocked from unauthorized routes
- division isolation:
  - employer cannot modify another employer listing
  - moderator cannot approve/reject outside their division
- workflow:
  - employer post -> `PENDING_APPROVAL`
  - moderator approve -> `PUBLISHED`
  - moderator reject requires reason
- regression/security:
  - direct URL access attempts are denied
  - service-level checks block forged requests

## 10) MVP Implementation Order
1. Add security dependencies and DB config.
2. Implement `User`, `Role`, `Division` repositories and seed roles.
3. Implement `SecurityConfig` + `CustomUserDetailsService`.
4. Implement login page + role-based success redirect.
5. Add service-level division authorization checks.
6. Add moderator approve/reject authorization logic.
7. Add audit logging and throttling.
8. Execute auth/authorization test checklist.

