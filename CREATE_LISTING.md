# Create Job Listing Plan

## Goal
Implement a role-aware, division-scoped "Create Job Listing" feature for the village/neighborhood MVP.
This is an ad-style listing flow (no resume/CV upload) with required `contactPhone`.

## 1) Scope and Rules
- Allowed creators: `EMPLOYER`, `MODERATOR`, `ADMIN`
- `CANDIDATE` cannot create listings
- Listing must belong to the creator's `Division`
- No file upload fields (no resume/CV in this flow)
- Required contact field: `contactPhone`

## 2) Status Transition on Create
- Creator is `EMPLOYER` -> new listing status = `PENDING_APPROVAL`
- Creator is `MODERATOR` -> new listing status = `PUBLISHED`
  - auto-set `authorizedBy` and `authorizedAt`
- Creator is `ADMIN` -> decide policy explicitly:
  - Option A: auto-publish (recommended for MVP)
  - Option B: set `PENDING_APPROVAL`

## 3) Data Contract (Form DTO)
Create `CreateJobListingForm` (DTO) with fields:
- `title` (required)
- `description` (required)
- `requirements` (optional)
- `jobType` (required)
- `category` (required)
- `location` (required)
- `contactPhone` (required)
- `salaryMin` (optional)
- `salaryMax` (optional)
- `deadline` (required)
- `companyId` (required for EMPLOYER/MODERATOR context)

Validation rules:
- `title`, `description`, `location`, `contactPhone` must not be blank
- `deadline` must be today or future
- if salary provided: `salaryMin <= salaryMax`
- phone format: choose one policy (E.164, local regex, or lenient)

## 4) Page and Route Plan
Template:
- `src/main/resources/templates/apps/job-new.html`

Routes:
- `GET /employer/listings/new` -> render form
- `POST /employer/listings` -> submit create
- `GET /moderator/listings/new` -> render form
- `POST /moderator/listings` -> submit create
- (optional admin)
  - `GET /admin/listings/new`
  - `POST /admin/listings`

On validation error:
- return same page with field errors
- preserve entered values

On success:
- redirect to role dashboard/listings page with flash message

## 5) Controller Responsibilities
Keep controllers thin.

`EmployerListingController` / `ModeratorListingController`:
- prepare form model
- bind `@Valid CreateJobListingForm`
- call service method
- handle success redirect + flash message

No business rules in controller (status, division checks, ownership) — service only.

## 6) Service Responsibilities
`JobListingService.createListing(form, currentUser)` should:
1. Validate creator role is allowed
2. Resolve creator division (from user/company association)
3. Validate selected company belongs to same division and permitted owner scope
4. Map DTO -> `JobListing`
5. Apply role-based status transition
6. Save entity
7. Return created listing ID/summary for redirect

Also enforce:
- cross-division create attempts are denied
- missing division mapping is denied with clear message

## 7) Repository Requirements
`JobListingRepository`:
- standard `save(...)`
- helper queries for dashboard refresh/counts after create

`CompanyRepository`:
- fetch company by `id`
- verify company/division ownership constraints

Potential helper checks:
- `existsByIdAndDivisionId(...)`
- `findByIdAndOwnerId(...)` (for employer ownership rules)

## 8) Error Handling Strategy
Use `@ControllerAdvice` for business exceptions:
- `AccessDeniedException` -> 403 page/message
- `ValidationException` -> return form with message
- generic unexpected error -> safe error page

Common create failures:
- unauthorized role (`CANDIDATE`)
- invalid phone
- invalid deadline
- salary range mismatch
- company not in user's division
- missing creator division

## 9) Security/Authorization Checks (Must-Have)
- URL-level restrictions in `SecurityConfig`:
  - `/employer/listings/**` -> `EMPLOYER` (and possibly `MODERATOR`/`ADMIN` if shared)
  - `/moderator/listings/**` -> `MODERATOR`
- Service-level checks must still run for division and ownership safety

## 10) Acceptance Criteria (MVP)
- Employer can create listing, result is `PENDING_APPROVAL`
- Moderator can create listing, result is `PUBLISHED`
- Candidate cannot access create endpoints
- Listing stores required `contactPhone`
- Cross-division create attempts are blocked
- Form errors display correctly without losing user input

## 11) Test Checklist
Service tests:
- employer create -> `PENDING_APPROVAL`
- moderator create -> `PUBLISHED` + authorization metadata set
- candidate create -> denied
- division mismatch -> denied
- invalid deadline/salary/phone -> validation failure

Web/controller tests:
- GET create form authorized by role only
- POST invalid form returns same view with errors
- POST valid form redirects with success flash

Security tests:
- unauthorized role cannot hit create routes
- forged request with mismatched company/division is rejected

