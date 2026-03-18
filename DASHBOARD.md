# Dashboard Plan: Local Job Listing Application

## Overview
Each role gets its own dedicated dashboard view. Since the app operates at the village/neighborhood
level, every dashboard is scoped to the logged-in user's `Division`. The Velzon Thymeleaf
template already provides the layout shell — we map each role's data to the appropriate pages.

---

## 1. Role-Based Dashboard Routes

| Role        | Landing Route        | Dashboard Page                  |
|-------------|----------------------|---------------------------------|
| `ADMIN`     | `/admin/dashboard`   | Full system overview            |
| `MODERATOR` | `/moderator/dashboard` | Division listings & approvals |
| `EMPLOYER`  | `/employer/dashboard`  | My posted listings              |
| `CANDIDATE` | `/dashboard`           | Browse published listings       |

> All routes are protected. Users are redirected to their role's landing page after login.

---

## 2. CANDIDATE Dashboard — Browse Local Job Ads

**Route:** `GET /dashboard`

### Widgets / Stat Cards
| Card                        | Data Source                                      |
|-----------------------------|--------------------------------------------------|
| Total Available Jobs        | Count of `PUBLISHED` listings in their division  |
| Urgent Jobs                 | Count where `jobType = URGENT`                   |
| My Applications             | Count of `JobApplication` by current user        |
| Jobs Closing Soon           | Count where `deadline` within next 3 days        |

### Main Content
- **Job Listings Feed** — paginated card grid of `PUBLISHED` listings in the user's `Division`
  - Each card shows: `title`, `category`, `jobType`, `location`, `salaryMin–salaryMax`, `deadline`, `contactPhone`
  - Filter bar: by `JobCategory`, `JobType`, keyword search
  - Sort: Newest first, Deadline soonest, Urgent first
- **My Applications Table** — list of jobs the candidate has expressed interest in
  - Columns: Job Title, Company, Date Applied, Status (`PENDING` / `REVIEWED` / `ACCEPTED` / `REJECTED`)

---

## 3. EMPLOYER Dashboard — Manage My Job Ads

**Route:** `GET /employer/dashboard`

### Widgets / Stat Cards
| Card                   | Data Source                                              |
|------------------------|----------------------------------------------------------|
| Total Listings Posted  | Count of all listings by current employer                |
| Pending Approval       | Count where `status = PENDING_APPROVAL`                  |
| Published              | Count where `status = PUBLISHED`                         |
| Rejected               | Count where `status = REJECTED`                          |

### Main Content
- **My Listings Table** — all job listings posted by this employer
  - Columns: Title, Category, Type, Posted Date, Deadline, Status, Actions
  - Actions: `View` | `Edit` (only if `DRAFT` or `REJECTED`) | `Delete` | `Resubmit` (if `REJECTED`)
  - Status badges: color-coded (`DRAFT` grey, `PENDING_APPROVAL` yellow, `PUBLISHED` green, `REJECTED` red, `CLOSED` dark)
- **Post New Job Button** — opens `/employer/listings/new`
- **Rejected Listings Alert** — highlighted section showing listings that were rejected with `rejectionReason` visible

### Forms
- **New / Edit Job Listing Form** (`/employer/listings/new`, `/employer/listings/{id}/edit`)
  - Fields: `title`, `description`, `requirements`, `jobType`, `category`, `location`,
    `contactPhone`, `salaryMin`, `salaryMax`, `deadline`
  - On submit → status auto-set to `PENDING_APPROVAL`

---

## 4. MODERATOR Dashboard — Review & Authorize Listings

**Route:** `GET /moderator/dashboard`

> Moderator oversees listings within their assigned `Division` (village/barangay).

### Widgets / Stat Cards
| Card                       | Data Source                                                   |
|----------------------------|---------------------------------------------------------------|
| Pending for Approval       | Count of `PENDING_APPROVAL` in their division                 |
| Approved This Month        | Count of `PUBLISHED` listings authorized by this moderator    |
| Rejected This Month        | Count of `REJECTED` listings by this moderator                |
| Total Active Listings      | Count of `PUBLISHED` listings in their division               |

### Main Content
- **Pending Approval Queue** — primary focus table
  - Columns: Title, Employer Name, Company, Category, Type, Submitted Date, Actions
  - Actions: `Review` → opens listing detail with `Approve` and `Reject` buttons
  - Reject requires filling a `rejectionReason` text field before confirming
- **All Division Listings Tab** — full table of all listings in the moderator's division
  - Columns: Title, Employer, Status, Posted, Deadline, Authorized By
- **Post Own Listing Button** — moderator can post listings (auto-published, bypasses approval)

### Moderation Actions
- `POST /moderator/listings/{id}/approve` — sets `status = PUBLISHED`, sets `authorizedBy`, `authorizedAt`
- `POST /moderator/listings/{id}/reject`  — sets `status = REJECTED`, saves `rejectionReason`

---

## 5. ADMIN Dashboard — Full System Overview

**Route:** `GET /admin/dashboard`

### Widgets / Stat Cards
| Card                    | Data Source                                    |
|-------------------------|------------------------------------------------|
| Total Users             | Count of all `User` records                    |
| Total Divisions         | Count of all `Division` records                |
| Total Listings          | Count of all `JobListing` records              |
| Listings Pending        | Count where `status = PENDING_APPROVAL`        |
| Total Applications      | Count of all `JobApplication` records          |
| New Users This Month    | Count of users with `createdAt` in this month  |

### Main Content
- **Users Management Table** — `/admin/users`
  - Columns: Full Name, Email, Role(s), Division, Status (enabled/disabled), Joined Date, Actions
  - Actions: `Enable/Disable`, `Edit Role`, `Delete`
- **Divisions Management Table** — `/admin/divisions`
  - Columns: Division Name, Municipality, Province, Assigned Moderator, Total Listings, Actions
  - Actions: `Edit`, `Assign Moderator`, `Delete`
- **All Listings Table** — `/admin/listings`
  - Columns: Title, Employer, Division, Category, Status, Posted Date, Actions
  - Actions: `View`, `Force Publish`, `Close`, `Delete`
- **Recent Activity Feed** — latest job listings posted, applications made, approvals done

---

## 6. Shared Dashboard Components (All Roles)

| Component             | Description                                                       |
|-----------------------|-------------------------------------------------------------------|
| **Top Navbar**        | Shows logged-in user's name, role badge, logout button            |
| **Sidebar**           | Role-aware nav links — only shows pages the role can access       |
| **Division Badge**    | Shows current user's village/neighborhood name on the navbar      |
| **Breadcrumbs**       | Page hierarchy context for all inner pages                        |
| **Alert Banner**      | Flash messages for success/error actions (Spring `RedirectAttributes`) |

---

## 7. Page & Controller Mapping

| Page                          | Controller Method                            | Template                          |
|-------------------------------|----------------------------------------------|-----------------------------------|
| Candidate Dashboard           | `GET /dashboard`                             | `dashboard/candidate.html`        |
| Employer Dashboard            | `GET /employer/dashboard`                    | `dashboard/employer.html`         |
| Moderator Dashboard           | `GET /moderator/dashboard`                   | `dashboard/moderator.html`        |
| Admin Dashboard               | `GET /admin/dashboard`                       | `dashboard/admin.html`            |
| New Job Listing Form          | `GET /employer/listings/new`                 | `apps/job-new.html`               |
| Edit Job Listing Form         | `GET /employer/listings/{id}/edit`           | `apps/job-edit.html`              |
| Moderator Review Listing      | `GET /moderator/listings/{id}/review`        | `apps/job-review.html`            |
| Admin Users Page              | `GET /admin/users`                           | `apps/admin-users.html`           |
| Admin Divisions Page          | `GET /admin/divisions`                       | `apps/admin-divisions.html`       |
| Login Page                    | `GET /login`                                 | `authentication/login.html`       |
| Register Page                 | `GET /register`                              | `authentication/register.html`    |

---

## 8. Data Flow per Dashboard Load

### Candidate
```
CandidateController → JobListingService.findPublishedByDivision(division, pageable)
                    → JobApplicationService.findByApplicant(currentUser)
```

### Employer
```
EmployerController  → JobListingService.findByPostedBy(currentUser)
                    → counts grouped by JobStatus
```

### Moderator
```
ModeratorController → JobListingService.findByDivisionAndStatus(division, PENDING_APPROVAL)
                    → JobListingService.findAllByDivision(division)
                    → counts for stat cards
```

### Admin
```
AdminController     → UserService.countAll(), UserService.countNewThisMonth()
                    → DivisionService.findAll()
                    → JobListingService.countByStatus(...)
                    → JobApplicationService.countAll()
```

---

## 9. Build Order

1. `SecurityConfig` + `CustomUserDetailsService` — protect all routes first
2. `Login` + `Register` pages — entry point
3. Entity layer — `User`, `Role`, `Division`, `Company`, `JobListing`, `JobApplication`
4. Repository layer — one interface per entity
5. Service layer — `UserService`, `JobListingService`, `ModerationService`, `JobApplicationService`
6. **Candidate Dashboard** — simplest, read-only listings feed
7. **Employer Dashboard** — CRUD for job listings + form
8. **Moderator Dashboard** — approval queue + moderation actions
9. **Admin Dashboard** — user/division management + full overview

