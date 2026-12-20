# Project Scope & Release Boundaries (MVP)
**Project Name:** Appointment & Resource Booking Engine  
**Document Version:** 1.0  

## 1. Objective
The objective of the Minimum Viable Product (MVP) is to deliver a secure, reliable, and fully functional core scheduling API. This release will validate the primary business value: enabling patients to book appointments without double-booking conflicts, while providing professionals and administrators with the necessary tools to manage their operations. 

This document serves as the definitive boundary for the initial development phase. Any feature not explicitly listed in the "In-Scope" section is deferred to future iterations.

## 2. In-Scope (MVP Release)

### 2.1 Functional Scope
* **Authentication & Authorization:** 
  * Secure user registration and login.
  * Role-Based Access Control (RBAC) enforcing strict boundaries between `PATIENT`, `PROFESSIONAL`, and `ADMIN` roles.
  * Stateless JWT Access Tokens (short-lived) paired with stateful Refresh Tokens stored in the database for secure session management.
* **Patient Booking Flow:** 
  * Discovery of available Service Types and Professionals (with pagination and filtering).
  * Real-time viewing of professional availability for specific dates.
  * Secure booking and self-service cancellation of appointments.
* **Professional Management:** 
  * View daily/weekly schedules.
  * Update appointment statuses (e.g., `SCHEDULED` to `COMPLETED` or `NO_SHOW`).
  * Update personal profile metadata (bio, hourly rate).
* **Administrator Oversight:** 
  * Full CRUD operations for `Service Types` and `Professional` onboarding.
  * Global visibility and filtering capabilities across all system appointments.
  * Authority to override, modify, or cancel any appointment to resolve operational emergencies.

### 2.2 Technical & Non-Functional Scope
* **API Design:** API-First approach utilizing OpenAPI 3.1 Specification (`openapi.yaml`) to generate strict DTO contracts and interactive Swagger documentation.
* **Data Integrity:** Strict database-level concurrency control (Pessimistic Locking for booking, Optimistic Locking for updates) to guarantee zero double-booking.
* **Schema Management:** Version-controlled database migrations using Flyway (no Hibernate auto-DDL).
* **Testing:** Comprehensive unit testing (Mockito) and integration testing utilizing Testcontainers against a real PostgreSQL instance.
* **Deployment Readiness:** Multi-stage Dockerfile for optimized image size and a `docker-compose.yml` for local environment orchestration (App + PostgreSQL).

## 3. Out-of-Scope (Deferred to Future Phases)
To ensure timely delivery of the core value proposition, the following features are explicitly excluded from the MVP:

### 3.1 Deferred Business Features
* **Payment Processing:** No integration with payment gateways (e.g., Stripe, PayPal). Booking is assumed to be free or billed externally.
* **Notification System:** No automated SMS or Email reminders for upcoming appointments or cancellations.
* **External Integrations:** No direct integration with third-party Electronic Health Record (EHR) systems or external calendar providers (e.g., Google Calendar).
* **Advanced Scheduling:** No support for complex recurring appointments (e.g., "every Tuesday at 10 AM for 6 weeks").
* **Multi-Tenancy:** The system is designed for a single clinic/organization instance. Multi-tenant architecture is deferred.

### 3.2 Deferred Technical Features
* **Distributed Caching:** Redis caching is excluded from the MVP to simplify the initial architecture. Performance will rely on optimized SQL queries and database indexing.
* **Advanced Analytics:** No dedicated data warehousing or complex BI dashboarding beyond basic API-level filtering.
* **Full CI/CD Deployment:** While local Dockerization and testing are in-scope, automated deployment pipelines to cloud environments (e.g., AWS, Kubernetes) are deferred.

## 4. MVP Success Criteria
The MVP will be considered complete and ready for stakeholder review when the following criteria are met:
1. All **High** priority User Stories defined in `02-user-stories.md` are implemented and pass their Acceptance Criteria.
2. The API contract defined in `openapi.yaml` is fully implemented and passes contract testing.
3. Zero critical or high-severity bugs remain in the issue tracker.
4. The application successfully spins up via `docker-compose up` with no manual database configuration required.
5. Test coverage for the Service and Repository layers meets or exceeds 80%.

## 5. Key Assumptions & Constraints
* **Timezones:** All datetime values will be stored in the database as UTC (`TIMESTAMPTZ`). Timezone conversion to local time is the responsibility of the client application.
* **Soft Deletes:** Appointments will not be physically deleted from the database. Cancellations will be handled via a status change to `CANCELLED` to preserve audit trails.
* **Concurrency:** The system assumes a moderate load. Pessimistic locking is deemed sufficient for conflict resolution without requiring a dedicated message queue or event-sourcing architecture for the MVP.