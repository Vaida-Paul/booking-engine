# Detailed Use Case Specifications
**Project Name:** Appointment & Resource Booking Engine  
**Document Version:** 1.0  

## 1. Methodology
This document provides detailed behavioral specifications for the critical functional flows of the system. Each use case is structured to capture:

* **Actors:** The roles interacting with the system.
* **Preconditions:** The state requirements before the flow can begin.
* **Main Success Scenario:** The "happy path" under normal conditions.
* **Alternative Paths:** Error handling, edge cases, and conflict resolution.
* **Postconditions:** The guaranteed state of the system after completion.
* **Technical Notes:** Architectural decisions and implementation considerations.

These specifications serve as the definitive source for integration testing, API contract validation, and business logic implementation.

## 2. Use Case: UC-01 - Book Appointment
**Actor:** Patient  
**Priority:** Critical (P0)  
**Related User Story:** US-P-04  
**Reference Diagram:** `docs/architecture/sequence-booking.mmd`

### 2.1 Description
Allows an authenticated Patient to reserve a specific time slot with a Professional for a chosen Service Type. This is the most transactionally complex operation in the system and must guarantee zero double-booking under concurrent load.

### 2.2 Preconditions
1. The Patient is authenticated with a valid, non-expired JWT Access Token.
2. The `professionalId`, `serviceId`, and `startTime` are provided in the request payload.
3. The specified Professional exists and is currently active.
4. The specified Service Type exists and matches the Professional's capabilities.
5. The requested `startTime` is in the future.
6. The calculated `endTime` (based on Service Type duration) does not overlap with any existing `SCHEDULED` appointment for that Professional.

### 2.3 Main Success Scenario (Happy Path)
1. Patient submits a `POST` request to `/api/v1/appointments` with the booking payload.
2. System validates the JWT and confirms the user has the `PATIENT` role.
3. System validates the request payload (e.g., UUIDs exist, times are valid).
4. System initiates a database transaction (`@Transactional`).
5. System queries for conflicting appointments using **Pessimistic Write Locking** (`LockModeType.PESSIMISTIC_WRITE`) on the Professional's schedule.
6. System confirms no overlapping `SCHEDULED` appointments exist within the locked context.
7. System creates a new `Appointment` entity with status `SCHEDULED`.
8. System persists the entity to the database.
9. System commits the transaction, releasing the lock.
10. System returns HTTP `201 Created` with the newly generated Appointment UUID and full details in the response body.

### 2.4 Alternative Paths
* **A1: Invalid Input (400 Bad Request)**
  * **Trigger:** Missing required fields, invalid UUID format, or `startTime` in the past.
  * **Action:** System rejects the request immediately before reaching the database.
  * **Response:** HTTP `400` with a standardized error payload detailing validation failures.

* **A2: Slot Already Booked - Concurrent Conflict (409 Conflict)**
  * **Trigger:** Another Patient attempts to book the exact same time slot simultaneously.
  * **Action:** The database lock or unique constraint enforcement fails for the second request.
  * **Response:** HTTP `409 Conflict` with the message: `"The selected time slot is no longer available. Please select a different time."`

* **A3: Professional Unavailable (403 Forbidden)**
  * **Trigger:** The Professional is marked as inactive or archived.
  * **Action:** System denies the booking request.
  * **Response:** HTTP `403 Forbidden` with the message: `"The selected professional is currently unavailable."`

* **A4: Service-Professional Mismatch (400 Bad Request)**
  * **Trigger:** The requested Service Type is not offered by the selected Professional.
  * **Action:** System validates the relationship and rejects the request.
  * **Response:** HTTP `400 Bad Request` with the message: `"The selected service is not offered by this professional."`

### 2.5 Postconditions
* A new record exists in the `appointments` table with status `SCHEDULED`.
* The Professional's schedule is effectively occupied for the duration of the service.
* The transaction is fully committed, and all locks are released.

### 2.6 Technical Notes
* **Concurrency Control:** Pessimistic locking is used here because the cost of a double-booking (operational chaos, patient dissatisfaction) far outweighs the minor performance hit of row-level locking. This is a deliberate trade-off favoring data integrity over throughput.
* **Transaction Boundary:** The entire flow is wrapped in a single `@Transactional` block to ensure atomicity. If any step fails, the entire operation rolls back.
* **Idempotency:** This endpoint is not idempotent. Repeated requests will create multiple appointments unless the client implements client-side deduplication.

## 3. Use Case: UC-02 - Cancel Appointment
**Actor:** Patient  
**Priority:** High (P1)  
**Related User Story:** US-P-06  
**Reference Diagram:** `docs/architecture/sequence-cancel.mmd`

### 3.1 Description
Allows an authenticated Patient to cancel their own upcoming appointment, freeing the time slot for other patients. This operation uses a soft-delete strategy to preserve audit trails.

### 3.2 Preconditions
1. The Patient is authenticated.
2. The Appointment exists and belongs to the requesting Patient (ownership verification).
3. The Appointment status is currently `SCHEDULED`.
4. The Appointment `startTime` is in the future (past appointments cannot be cancelled).

### 3.3 Main Success Scenario (Happy Path)
1. Patient submits a `DELETE` request to `/api/v1/appointments/{id}`.
2. System verifies the Patient owns the appointment.
3. System retrieves the appointment and checks its current `version` field (**Optimistic Locking**).
4. System updates the status to `CANCELLED` and sets the `cancelled_at` timestamp.
5. System increments the `version` field.
6. System persists the changes.
7. System returns HTTP `200 OK` with the updated appointment details.

### 3.4 Alternative Paths
* **A1: Not Found or Unauthorized (404 Not Found)**
  * **Trigger:** The UUID does not exist, or the appointment belongs to a different Patient.
  * **Action:** System denies access to prevent information leakage.
  * **Response:** HTTP `404 Not Found` with the message: `"Appointment not found."`

* **A2: Concurrent Modification Conflict (409 Conflict)**
  * **Trigger:** An Administrator modifies the appointment (e.g., changes the time) at the exact moment the Patient attempts to cancel.
  * **Action:** The `@Version` field mismatch triggers an `OptimisticLockException`.
  * **Response:** HTTP `409 Conflict` with the message: `"The appointment has been modified by another user. Please refresh and try again."`

* **A3: Already Cancelled or Completed (400 Bad Request)**
  * **Trigger:** The appointment status is already `CANCELLED` or `COMPLETED`.
  * **Action:** System rejects the redundant operation.
  * **Response:** HTTP `400 Bad Request` with the message: `"This appointment cannot be cancelled."`

### 3.5 Postconditions
* The appointment status is updated to `CANCELLED`.
* The `cancelled_at` timestamp is recorded for audit purposes.
* The time slot is effectively freed for rebooking.

### 3.6 Technical Notes
* **Optimistic Locking:** Used here because conflicts are rare (a Patient cancelling their own appointment is unlikely to collide with an Admin modifying it). This provides higher throughput than pessimistic locking for this read-heavy, low-conflict operation.
* **Soft Delete:** The appointment is never physically deleted from the database. This preserves the audit trail and allows for historical reporting.

## 4. Use Case: UC-03 - Admin Override Appointment
**Actor:** Administrator  
**Priority:** High (P1)  
**Related User Story:** US-A-04

### 4.1 Description
Allows an Administrator to modify or cancel any appointment on behalf of a Patient or Professional to handle emergencies, scheduling errors, or operational shifts.

### 4.2 Preconditions
1. The user is authenticated with the `ADMIN` role.
2. The Appointment exists in the system.

### 4.3 Main Success Scenario (Happy Path)
1. Admin submits a `PATCH` request to `/api/v1/appointments/{id}` with updated fields (e.g., new `startTime`, `status`, or `professionalId`).
2. System verifies the user has the `ADMIN` role.
3. System retrieves the appointment and checks the `version` field.
4. System validates the new time slot for conflicts (if `startTime` is changed).
5. System applies the updates and increments the `version` field.
6. System persists the changes.
7. System returns HTTP `200 OK` with the updated appointment details.

### 4.4 Alternative Paths
* **A1: Unauthorized Access (403 Forbidden)**
  * **Trigger:** The user does not have the `ADMIN` role.
  * **Action:** System denies the request.
  * **Response:** HTTP `403 Forbidden`.

* **A2: New Time Slot Conflict (409 Conflict)**
  * **Trigger:** The Admin attempts to reschedule the appointment to a time that is already booked.
  * **Action:** System detects the conflict and rejects the update.
  * **Response:** HTTP `409 Conflict` with the message: `"The new time slot is already booked."`

### 4.5 Postconditions
* The appointment is updated with the new details.
* An audit log entry is created (if audit logging is implemented).

### 4.6 Technical Notes
* **RBAC Enforcement:** This endpoint is protected by method-level security (`@PreAuthorize("hasRole('ADMIN')")`).
* **Audit Trail:** All Admin modifications should be logged with the Admin's user ID and timestamp for compliance and troubleshooting.

## 5. Use Case: UC-04 - Professional Update Appointment Status
**Actor:** Professional  
**Priority:** High (P0)  
**Related User Story:** US-PR-02

### 5.1 Description
Allows a Professional to update the status of their own appointments (e.g., mark as `COMPLETED` or `NO_SHOW`) after the scheduled time has passed or the patient arrives.

### 5.2 Preconditions
1. The user is authenticated with the `PROFESSIONAL` role.
2. The Appointment exists and is assigned to the requesting Professional.
3. The Appointment status is currently `SCHEDULED`.

### 5.3 Main Success Scenario (Happy Path)
1. Professional submits a `PATCH` request to `/api/v1/appointments/{id}/status` with the new status (`COMPLETED` or `NO_SHOW`).
2. System verifies the Professional owns the appointment.
3. System validates the status transition (e.g., `SCHEDULED` -> `COMPLETED` is valid; `COMPLETED` -> `SCHEDULED` is not).
4. System updates the status and increments the `version` field.
5. System persists the changes.
6. System returns HTTP `200 OK` with the updated appointment details.

### 5.4 Alternative Paths
* **A1: Invalid Status Transition (400 Bad Request)**
  * **Trigger:** The requested status transition is not allowed (e.g., trying to mark a `CANCELLED` appointment as `COMPLETED`).
  * **Action:** System rejects the invalid state change.
  * **Response:** HTTP `400 Bad Request` with the message: `"Invalid status transition."`

* **A2: Not the Owner (403 Forbidden)**
  * **Trigger:** The Professional attempts to update an appointment assigned to a different Professional.
  * **Action:** System denies the request.
  * **Response:** HTTP `403 Forbidden`.

### 5.5 Postconditions
* The appointment status is updated.
* The system reflects the true outcome of the visit.

### 5.6 Technical Notes
* **State Machine:** The appointment status transitions follow a strict state machine. Invalid transitions are rejected at the service layer.

## 6. Use Case: UC-05 - User Authentication (Login)
**Actor:** Patient, Professional, Administrator  
**Priority:** Critical (P0)  
**Related User Story:** N/A (Foundational)

### 6.1 Description
Allows a registered user to authenticate with email and password, receiving a short-lived JWT Access Token and a long-lived Refresh Token for session management.

### 6.2 Preconditions
1. The user is registered in the system.
2. The provided credentials (email and password) are correct.

### 6.3 Main Success Scenario (Happy Path)
1. User submits a `POST` request to `/api/v1/auth/login` with email and password.
2. System retrieves the user by email.
3. System verifies the password hash using BCrypt.
4. System generates a JWT Access Token (15-minute expiration) containing the user ID and role.
5. System generates a Refresh Token (7-day expiration) and stores it in the `refresh_tokens` table.
6. System returns HTTP `200 OK` with both tokens in the response body.

### 6.4 Alternative Paths
* **A1: Invalid Credentials (401 Unauthorized)**
  * **Trigger:** The email or password is incorrect.
  * **Action:** System denies authentication.
  * **Response:** HTTP `401 Unauthorized` with the message: `"Invalid email or password."`

* **A2: Account Locked (403 Forbidden)**
  * **Trigger:** The account is locked due to too many failed login attempts (if implemented).
  * **Action:** System denies access.
  * **Response:** HTTP `403 Forbidden` with the message: `"Account is locked. Please contact support."`

### 6.5 Postconditions
* The user receives a valid Access Token and Refresh Token.
* The Refresh Token is stored in the database with an expiration timestamp.

### 6.6 Technical Notes
* **Token Storage:** The Access Token is stateless and not stored in the database. The Refresh Token is stateful and stored for revocation and cleanup purposes.
* **Security:** Passwords are hashed using BCrypt with a strength of 10 or higher.

## 7. Use Case: UC-06 - Search Available Professionals
**Actor:** Patient  
**Priority:** High (P0)  
**Related User Story:** US-P-02

### 7.1 Description
Allows a Patient to find all Professionals of a specific specialty who are available during a given time window.

### 7.2 Preconditions
1. The Patient is authenticated (or this could be public for discovery).
2. The `specialty` and time window (`startTime`, `endTime`) are provided.

### 7.3 Main Success Scenario (Happy Path)
1. Patient submits a `GET` request to `/api/v1/professionals/available?specialty=CARDIOLOGY&startTime=...&endTime=...`.
2. System executes a complex JPQL query using a `NOT EXISTS` subquery to find Professionals with no overlapping `SCHEDULED` appointments.
3. System returns HTTP `200 OK` with a list of available Professionals.

### 7.4 Alternative Paths
* **A1: No Professionals Available (200 OK with Empty List)**
  * **Trigger:** No Professionals match the criteria.
  * **Action:** System returns an empty list.
  * **Response:** HTTP `200 OK` with `[]`.

### 7.5 Postconditions
* The Patient receives a list of available Professionals.

### 7.6 Technical Notes
* **Query Optimization:** The `NOT EXISTS` subquery is more performant than a complex join because the database can stop searching as soon as it finds a single conflict for a Professional.
* **Indexing:** The `appointments` table must be indexed on `(professional_id, start_time)` for this query to perform well at scale.

## 8. Summary of Concurrency Strategies

| Use Case | Locking Strategy | Rationale |
| :--- | :--- | :--- |
| **Book Appointment** | Pessimistic Write Lock | Prevents double-booking under concurrent load. Data integrity > throughput. |
| **Cancel Appointment** | Optimistic Lock (`@Version`) | Conflicts are rare. Higher throughput for read-heavy, low-conflict operations. |
| **Admin Override** | Optimistic Lock (`@Version`) | Allows detection of concurrent modifications by other users. |
| **Professional Update Status** | Optimistic Lock (`@Version`) | Ensures the Professional is working with the latest version of the appointment. |