# Plan: Job Listing Dashboard Application (Spring Boot)

## Overview
A multi-role Spring Boot dashboard where authenticated users upload and manage job listings.
All content is protected via Spring Security with role-based access. Built on the existing
Velzon Thymeleaf stack, backed by PostgreSQL (Docker Compose), using JPA/Hibernate for persistence.
A **Moderator** acts as a village/neighborhood-level authority who reviews and authorizes job listings
posted by Employers before they go live.

> **MVP Scope:** This application is designed to operate at the **village or neighborhood level**.
> Each `Division` represents a single village or barangay/neighborhood. The platform connects
> local workers with nearby residents or small businesses needing on-demand services.
>
> **Nature of Listings:** This is an **ad-style local job board** focused on service and trade requests —
> such as plumbing, delivery, electrical work, and other special on-demand job types.
> Candidates contact employers directly via phone. No resumes or CVs are involved.

---

## 1. Dependencies to Add (`pom.xml`)
- `spring-boot-starter-data-jpa` — JPA/Hibernate ORM
- `spring-boot-starter-security` — Authentication & content protection
- `postgresql` — PostgreSQL JDBC driver
- `spring-boot-starter-validation` — Bean validation (`@NotBlank`, `@Email`, etc.)
- `lombok` — Reduce boilerplate (`@Getter`, `@Setter`, `@Builder`)

---

## 2. Model Entities

### `Role.java` — User Roles
| Field  | Type        | Notes                                             |
|--------|-------------|---------------------------------------------------|
| `id`   | `Long` (PK) | Auto-generated                                    |
| `name` | `RoleName`  | Enum: `ADMIN`, `EMPLOYER`, `MODERATOR`, `CANDIDATE` |

---

### `User.java` — Authenticated User
| Field       | Type            | Notes                    |
|-------------|-----------------|--------------------------|
| `id`        | `Long` (PK)     | Auto-generated           |
| `fullName`  | `String`        | Display name             |
| `email`     | `String`        | Unique, used as username |
| `password`  | `String`        | BCrypt-encoded           |
| `roles`     | `Set<Role>`     | ManyToMany               |
| `enabled`   | `boolean`       | Account active flag      |
| `createdAt` | `LocalDateTime` | Timestamp                |

---

### `Division.java` — Village / Neighborhood / Barangay
| Field         | Type            | Notes                                              |
|---------------|-----------------|----------------------------------------------------|
| `id`          | `Long` (PK)     | Auto-generated                                     |
| `name`        | `String`        | Village / barangay / neighborhood name             |
| `municipality`| `String`        | Municipality or city it belongs to                 |
| `province`    | `String`        | Province or region                                 |
| `moderator`   | `User`          | OneToOne → User (MODERATOR role)                   |
| `createdAt`   | `LocalDateTime` | Timestamp                                          |

> For MVP, one `Division` = one village or neighborhood. Each has exactly one `MODERATOR`
> who oversees all job listings posted within that area.

---

### `Company.java` — Local Business or Household Poster
| Field       | Type            | Notes                                                        |
|-------------|-----------------|--------------------------------------------------------------|
| `id`        | `Long` (PK)     | Auto-generated                                               |
| `name`      | `String`        | Business name or household name                              |
| `address`   | `String`        | Street address within the village                            |
| `division`  | `Division`      | ManyToOne → Division (village/neighborhood this poster is in)|
| `owner`     | `User`          | ManyToOne → User (EMPLOYER)                                  |
| `createdAt` | `LocalDateTime` | Timestamp                                                    |

> For MVP, a "company" is simply the local business or household posting the job ad.
> No logo or website required at this scale.

---

### `JobListing.java` — Core Entity
| Field             | Type            | Notes                                                              |
|-------------------|-----------------|--------------------------------------------------------------------|
| `id`              | `Long` (PK)     | Auto-generated                                                     |
| `title`           | `String`        | Job title                                                          |
| `description`     | `String` (TEXT) | Full job description / ad content                                  |
| `requirements`    | `String` (TEXT) | Skills / qualifications                                            |
| `jobType`         | `JobType`       | Enum: `FULL_TIME`, `PART_TIME`, `CONTRACT`, `ONE_TIME`, `URGENT`   |
| `category`        | `JobCategory`   | Enum: see Section 3                                                |
| `location`        | `String`        | Job location                                                       |
| `contactPhone`    | `String`        | Phone number for applicants to call/text directly                  |
| `salaryMin`       | `BigDecimal`    | Optional minimum salary                                            |
| `salaryMax`       | `BigDecimal`    | Optional maximum salary                                            |
| `deadline`        | `LocalDate`     | Application deadline                                               |
| `status`          | `JobStatus`     | Enum: `DRAFT`, `PENDING_APPROVAL`, `PUBLISHED`, `REJECTED`, `CLOSED` |
| `company`         | `Company`       | ManyToOne → Company                                                |
| `postedBy`        | `User`          | ManyToOne → User (EMPLOYER)                                        |
| `authorizedBy`    | `User`          | ManyToOne → User (MODERATOR) — nullable until approved             |
| `authorizedAt`    | `LocalDateTime` | Timestamp of approval/rejection — nullable                         |
| `rejectionReason` | `String`        | Moderator's reason if rejected — nullable                          |
| `createdAt`       | `LocalDateTime` | Auto timestamp                                                     |
| `updatedAt`       | `LocalDateTime` | Auto updated timestamp                                             |

---

### `JobApplication.java` — Candidate Expresses Interest in a Job
| Field       | Type            | Notes                                               |
|-------------|-----------------|-----------------------------------------------------|
| `id`        | `Long` (PK)     | Auto-generated                                      |
| `job`       | `JobListing`    | ManyToOne → JobListing                              |
| `applicant` | `User`          | ManyToOne → User (CANDIDATE)                        |
| `message`   | `String` (TEXT) | Optional short message to the employer              |
| `status`    | `AppStatus`     | Enum: `PENDING`, `REVIEWED`, `ACCEPTED`, `REJECTED` |
| `appliedAt` | `LocalDateTime` | Timestamp                                           |

> No resume or CV upload required. Candidates contact the employer directly
> via the `contactPhone` number listed on the job ad.

---

## 3. Enums to Create

| Enum          | Values                                                                                                          |
|---------------|-----------------------------------------------------------------------------------------------------------------|
| `RoleName`    | `ADMIN`, `EMPLOYER`, `MODERATOR`, `CANDIDATE`                                                                   |
| `JobType`     | `FULL_TIME`, `PART_TIME`, `CONTRACT`, `ONE_TIME`, `URGENT`                                                      |
| `JobCategory` | `PLUMBING`, `ELECTRICAL`, `DELIVERY`, `CARPENTRY`, `CLEANING`, `PAINTING`, `WELDING`, `MASONRY`, `LANDSCAPING`, `MOVING`, `APPLIANCE_REPAIR`, `PEST_CONTROL`, `SECURITY`, `DRIVING`, `ERRANDS`, `OTHER` |
| `JobStatus`   | `DRAFT`, `PENDING_APPROVAL`, `PUBLISHED`, `REJECTED`, `CLOSED`                                                  |
| `AppStatus`   | `PENDING`, `REVIEWED`, `ACCEPTED`, `REJECTED`                                                                   |

> `ONE_TIME` — a single-day or single-task request (e.g., fix a pipe, deliver a parcel).
> `URGENT` — employer needs someone immediately.

---

## 4. Moderator Workflow

1. `EMPLOYER` creates a job listing → status auto-set to `PENDING_APPROVAL`
2. `MODERATOR` of the same division sees all `PENDING_APPROVAL` listings under their division
3. `MODERATOR` **Approves** → status becomes `PUBLISHED`; `authorizedBy` + `authorizedAt` are set
4. `MODERATOR` **Rejects** → status becomes `REJECTED`; `rejectionReason` is filled
5. `EMPLOYER` revises a `REJECTED` listing and resubmits → back to `PENDING_APPROVAL`
6. Only `PUBLISHED` listings are visible to `CANDIDATE` and the public dashboard

> Note: `MODERATOR` has employer-like credentials — they may also post their own listings,
> which are auto-approved (bypasses `PENDING_APPROVAL`).

---

## 5. Security & Role-Based Access

- All routes protected by default; public routes: `/login`, `/register`, `/assets/**`

| Role        | Access                                                                    |
|-------------|---------------------------------------------------------------------------|
| `ADMIN`     | Full access — manage all users, divisions, companies, listings            |
| `EMPLOYER`  | Create/edit/delete own listings; view applications on own listings        |
| `MODERATOR` | Authorize/reject listings in their division; employer-like posting rights |
| `CANDIDATE` | Browse `PUBLISHED` listings; submit and track applications                |

- Password encoding via `BCryptPasswordEncoder`
- Custom `UserDetailsService` loading `User` by email

---

## 6. Package Structure

```
com.velzon
├── controller/          (existing — to be extended per role)
├── model/
│   ├── entity/          (User, Role, Division, Company, JobListing, JobApplication)
│   └── enums/           (RoleName, JobType, JobCategory, JobStatus, AppStatus)
├── repository/          (Spring Data JPA repositories for each entity)
├── service/             (JobListingService, ModerationService, UserService, etc.)
├── security/            (SecurityConfig, CustomUserDetailsService)
└── dto/                 (Form/request/response objects for web layer)
```

---

## 7. `application.properties` Updates Needed

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/saas_app
spring.datasource.username=saas_user
spring.datasource.password=saas@1234
spring.datasource.driver-class-name=org.postgresql.Driver
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
```

---

## 8. Further Considerations

1. **Division Assignment** — On registration, an `EMPLOYER` must select their village/neighborhood (`Division`)
   so the correct `MODERATOR` receives their listings for review. Users only see listings from their own division.
2. **Moderator Auto-Approval** — When a `MODERATOR` posts a listing directly, skip
   `PENDING_APPROVAL` and set status to `PUBLISHED` immediately.
3. **Locality Filtering** — The public job board should default to showing listings within the
   viewer's own `Division` (village/neighborhood) first.
4. **Notifications** — Consider in-app or email notifications to alert the `MODERATOR`
   when a new listing is submitted, and the `EMPLOYER` when a listing is approved/rejected.
5. **Pagination** — Use Spring Data `Pageable` on job listings for dashboard performance.
6. **DTOs** — Keep entity and form objects separate to avoid exposing JPA internals
   to Thymeleaf forms.











