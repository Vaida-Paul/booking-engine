# Architecture Decision Records (ADR)
**Project Name:** Appointment & Resource Booking Engine  
**Document Version:** 1.0  

## 1. Methodology
This document records all significant architectural, technical, and implementation decisions made during the development of the Appointment Booking Engine. Each decision follows the standard Architecture Decision Record (ADR) format, capturing the **Context** (problem space), **Decision** (chosen solution), **Alternatives Considered** (rejected options), and **Consequences** (trade-offs).

This comprehensive record ensures that future maintainers, code reviewers, and interviewers understand the complete rationale behind every technical choice, enabling informed decision-making for future enhancements.

## 2. Core Architecture Decisions

### ADR-001: Database Technology Selection
* **Status:** Accepted
* **Context:** The application requires a robust, ACID-compliant relational database to handle complex scheduling operations, financial transactions (future), and audit trails.
* **Decision:** We will use **PostgreSQL 15** as the primary database.
* **Alternatives Considered:**
  * **MySQL:** Rejected due to less mature JSON support, weaker constraint enforcement, and inferior handling of complex queries with subqueries.
  * **MongoDB (NoSQL):** Rejected because the booking domain is inherently relational (Users → Professionals → Appointments → Services). The rigid schema requirements and need for complex joins make a document store unsuitable.
  * **Oracle:** Rejected due to licensing costs and overkill for the MVP scale.
* **Consequences:**
  * **Positive:** PostgreSQL provides superior support for UUIDs, advanced indexing (GIN, GiST), JSONB for future extensibility, and robust transaction isolation. Excellent community support and tooling.
  * **Negative:** Requires more careful schema design upfront compared to NoSQL's flexible schema. Slightly steeper learning curve for advanced features.

### ADR-002: Database Schema Management Strategy
* **Status:** Accepted
* **Context:** The application requires a robust, version-controlled, and repeatable way to manage database schema evolution across different environments (local, test, production).
* **Decision:** We will use **Flyway** for all database migrations. Hibernate's `spring.jpa.hibernate.ddl-auto` will be strictly set to `validate` or `none`.
* **Alternatives Considered:**
  * **Hibernate Auto-DDL (`update`):** Rejected because it lacks control, provides no audit trail, can cause silent data loss, and is unsuitable for production environments.
  * **Liquibase:** Considered but rejected in favor of Flyway due to simpler XML/SQL-based syntax and lower learning curve.
  * **Manual SQL Scripts:** Rejected due to lack of version tracking and environment synchronization.
* **Consequences:**
  * **Positive:** Provides a complete, auditable history of schema changes via the `flyway_schema_history` table. Prevents accidental data loss and ensures the database state is entirely reproducible. Fails fast on startup if the code and database are out of sync.
  * **Negative:** Requires developers to manually write SQL migration scripts for every schema change, adding slight friction to the development velocity.

### ADR-003: Primary Key Strategy
* **Status:** Accepted
* **Context:** The system needs a reliable, secure, and scalable method for identifying records across all entities.
* **Decision:** All entities will use **UUID (v4)** as the primary key, rather than auto-incrementing integers (`SERIAL` or `BIGINT`).
* **Alternatives Considered:**
  * **Auto-incrementing integers:** Rejected because they expose business volume (e.g., total number of users), enable enumeration attacks (guessing `/api/v1/appointments/105`), and complicate future database sharding or data merging.
  * **UUID v7 (time-ordered):** Considered for better index locality but rejected due to lack of native support in older PostgreSQL versions and marginal benefit for MVP scale.
* **Consequences:**
  * **Positive:** Prevents enumeration attacks. Makes future database sharding or merging of datasets significantly easier. Hides business volume from the public API.
  * **Negative:** UUIDs are larger (16 bytes vs 4/8 bytes for integers), leading to slightly larger indexes and marginally slower index scans. Mitigated by proper indexing on foreign keys.

### ADR-004: Date and Time Handling Strategy
* **Status:** Accepted
* **Context:** The application operates across multiple time zones and must ensure consistent scheduling without ambiguity.
* **Decision:** All datetime values will be stored in the database as **`TIMESTAMPTZ`** (timestamp with time zone). The application will use **`java.time.Instant`** and **`java.time.ZonedDateTime`** in Java, converting to UTC for storage.
* **Alternatives Considered:**
  * **`TIMESTAMP` (without timezone):** Rejected because it creates ambiguity when the server or client operates in different time zones.
  * **`java.util.Date`:** Rejected because it is mutable, poorly designed, and deprecated in favor of `java.time` API.
  * **Storing as `LocalDateTime`:** Rejected because it loses timezone information, making it impossible to correctly display appointment times to users in different regions.
* **Consequences:**
  * **Positive:** Eliminates timezone ambiguity. PostgreSQL automatically converts `TIMESTAMPTZ` to UTC for storage and back to the session timezone for retrieval. Ensures consistent behavior across global deployments.
  * **Negative:** Requires explicit timezone conversion in the application layer when displaying times to users. Slightly more complex than naive datetime handling.

## 3. Security & Authentication Decisions

### ADR-005: Authentication and Session Management
* **Status:** Accepted
* **Context:** The API must be secure, stateless (to allow horizontal scaling), and provide a good user experience without forcing frequent re-logins.
* **Decision:** We will implement a dual-token strategy: a short-lived (15-minute), **stateless JWT Access Token** for API authorization, paired with a long-lived (7-day), **stateful Refresh Token** stored securely in the database.
* **Alternatives Considered:**
  * **Cookie-based sessions:** Rejected because they require server-side state (session storage), complicate horizontal scaling, and are vulnerable to CSRF attacks without additional protections.
  * **Single long-lived JWT:** Rejected because if compromised, the attacker has access for the entire token lifetime (e.g., 7 days). No way to revoke access without waiting for expiration.
  * **OAuth2 with external provider:** Rejected for MVP scope to avoid third-party dependencies and simplify the initial implementation.
* **Consequences:**
  * **Positive:** Balances security and usability. If an Access Token is compromised, the attacker only has a 15-minute window. The stateful Refresh Token allows the server to instantly revoke access (e.g., on logout or suspected compromise) by deleting the database record.
  * **Negative:** Slightly more complex to implement than simple cookie-based sessions. Requires a database query on the `/refresh` endpoint.

### ADR-006: JWT Signing Algorithm
* **Status:** Accepted
* **Context:** The JWT tokens must be signed with a secure algorithm that provides integrity and authenticity without excessive computational overhead.
* **Decision:** We will use **HS256 (HMAC with SHA-256)** for signing JWT tokens, with a 256-bit secret key.
* **Alternatives Considered:**
  * **RS256 (RSA with SHA-256):** Considered for asymmetric signing (separate public/private keys) but rejected for MVP due to added complexity in key management. Suitable for microservices with multiple issuers.
  * **ES256 (ECDSA):** Considered for better performance and smaller signature size but rejected due to less widespread tooling support and marginal benefit for single-service architecture.
  * **HS512:** Considered for stronger security but rejected due to unnecessary overhead for the threat model.
* **Consequences:**
  * **Positive:** HS256 is widely supported, computationally efficient, and provides strong security for symmetric key scenarios. Simple to implement and debug.
  * **Negative:** Requires secure storage and rotation of the shared secret key. Not suitable for distributed systems with multiple independent token issuers.

### ADR-007: Password Hashing Algorithm
* **Status:** Accepted
* **Context:** User passwords must be stored securely to prevent compromise in case of database breach.
* **Decision:** We will use **BCrypt** with a cost factor of **10** (or higher) for password hashing.
* **Alternatives Considered:**
  * **Argon2:** Considered as the modern winner of the Password Hashing Competition, but rejected due to less mature Spring Security integration and marginal benefit over BCrypt for MVP.
  * **SCrypt:** Considered but rejected due to higher memory requirements and less widespread adoption.
  * **SHA-256 (plain hash):** Rejected because it is vulnerable to rainbow table attacks and brute force without salting.
  * **MD5/SHA-1:** Rejected because they are cryptographically broken and unsuitable for password storage.
* **Consequences:**
  * **Positive:** BCrypt is battle-tested, includes automatic salting, and is resistant to GPU-based brute force attacks. Well-integrated with Spring Security's `BCryptPasswordEncoder`.
  * **Negative:** Computationally slower than plain hashes (by design), but this is acceptable for login operations. Cost factor must be tuned based on server hardware.

## 4. Data Access & Concurrency Decisions

### ADR-008: Concurrency Control Strategy
* **Status:** Accepted
* **Context:** The system must prevent race conditions, specifically "double-booking" when two patients attempt to book the same time slot simultaneously, while maintaining high performance for general updates.
* **Decision:** We will use a hybrid locking strategy:
  1. **Pessimistic Locking (`LockModeType.PESSIMISTIC_WRITE`)** for the *creation* of appointments.
  2. **Optimistic Locking (`@Version`)** for *updating* or *cancelling* existing appointments.
* **Alternatives Considered:**
  * **Optimistic Locking only:** Rejected for booking because the retry loop would create poor user experience under high contention.
  * **Pessimistic Locking only:** Rejected for updates because it would cause unnecessary row contention for low-conflict operations.
  * **Database-level unique constraints:** Considered but insufficient because checking for overlapping time ranges requires complex exclusion constraints.
* **Consequences:**
  * **Positive:** Pessimistic locking guarantees absolute data integrity for the critical booking path, preventing double-booking at the database level. Optimistic locking provides high throughput for updates, where conflicts are statistically rare.
  * **Negative:** Pessimistic locking can cause brief database row contention under extremely high concurrent load, though this is an acceptable trade-off for a booking system where data correctness is paramount.

### ADR-009: Transaction Isolation Level
* **Status:** Accepted
* **Context:** The application must balance data consistency with performance, particularly for concurrent booking operations.
* **Decision:** We will use PostgreSQL's default isolation level of **`READ COMMITTED`** for all transactions.
* **Alternatives Considered:**
  * **`SERIALIZABLE`:** Rejected because it causes excessive transaction aborts and retry loops under concurrent load, degrading user experience.
  * **`REPEATABLE READ`:** Considered but rejected because it does not prevent phantom reads, which could still cause double-booking without explicit locking.
  * **`READ UNCOMMITTED`:** Rejected because it allows dirty reads, violating data consistency requirements.
* **Consequences:**
  * **Positive:** Provides a good balance between consistency and performance. Prevents dirty reads. Works well with explicit pessimistic locking for critical sections.
  * **Negative:** Allows non-repeatable reads and phantom reads, which must be mitigated through application-level locking strategies (ADR-008).

### ADR-010: Soft Delete vs Hard Delete Strategy
* **Status:** Accepted
* **Context:** The application must preserve audit trails and historical data for compliance and reporting purposes.
* **Decision:** We will implement a **Soft Delete** strategy for critical entities (Appointments). Instead of physically deleting records, we will set a `cancelled_at` timestamp and change the status to `CANCELLED`.
* **Alternatives Considered:**
  * **Hard Delete:** Rejected because it permanently destroys data, making it impossible to audit historical bookings, generate compliance reports, or recover from accidental deletions.
  * **Separate Archive Table:** Considered but rejected due to added complexity in querying and maintaining referential integrity.
* **Consequences:**
  * **Positive:** Preserves complete audit trail. Enables historical reporting and compliance. Allows "undelete" functionality if needed.
  * **Negative:** Requires additional query logic to filter out "deleted" records. Database size grows over time (mitigated by partitioning or archival strategies in future phases).

## 5. API Design & Integration Decisions

### ADR-011: API Design Methodology
* **Status:** Accepted
* **Context:** The API must be well-documented, strictly typed, and serve as a reliable contract for frontend developers and automated testing tools.
* **Decision:** We will adopt an **API-First approach**. The `openapi.yaml` specification is the single source of truth. Java interfaces and DTOs are generated from this spec, rather than generating the spec from Java code annotations.
* **Alternatives Considered:**
  * **Code-First (SpringDoc annotations):** Rejected because it allows the code and documentation to drift apart. Frontend teams cannot start work until the backend is implemented.
  * **GraphQL:** Rejected for MVP due to added complexity, lack of built-in caching, and overkill for the straightforward CRUD operations required.
* **Consequences:**
  * **Positive:** Guarantees the code never drifts from the documentation. Enables frontend teams to generate TypeScript clients in parallel with backend development. Facilitates contract testing.
  * **Negative:** Requires maintaining the YAML file as the primary source of truth, which can feel slower than simply adding `@PostMapping` to a new controller method.

### ADR-012: API Versioning Strategy
* **Status:** Accepted
* **Context:** The API must support evolution over time without breaking existing clients.
* **Decision:** We will use **URL Path Versioning** (e.g., `/api/v1/appointments`).
* **Alternatives Considered:**
  * **Header Versioning (`Accept: application/vnd.api.v1+json`):** Rejected because it is less discoverable and harder to test with tools like Postman or curl.
  * **Query Parameter Versioning (`?version=1`):** Rejected because it pollutes the URL and is not RESTful.
  * **No Versioning:** Rejected because it makes breaking changes impossible without disrupting all clients.
* **Consequences:**
  * **Positive:** Explicit, discoverable, and easy to test. Allows multiple API versions to coexist in the same application. Clear separation of concerns.
  * **Negative:** Requires maintaining multiple controller implementations if breaking changes are introduced. URL structure is less "pure" REST.

### ADR-013: Error Response Format
* **Status:** Accepted
* **Context:** The API must return consistent, machine-readable error responses that clients can programmatically handle.
* **Decision:** We will use the **RFC 7807 Problem Details** format for all error responses, implemented via Spring Boot 3's `ProblemDetail` class.
* **Alternatives Considered:**
  * **Custom error format:** Rejected because it lacks standardization and requires clients to implement custom parsing logic.
  * **Plain text errors:** Rejected because they are not machine-readable and provide poor developer experience.
* **Consequences:**
  * **Positive:** Industry standard format. Includes `type` (URI), `title`, `status`, `detail`, and custom `properties`. Easily parsable by clients. Integrates with Spring's exception handling.
  * **Negative:** Slightly more verbose than simple error messages. Requires consistent implementation across all exception handlers.

### ADR-014: Pagination Strategy
* **Status:** Accepted
* **Context:** The API must efficiently handle large datasets without loading entire tables into memory.
* **Decision:** We will use **Offset-based Pagination** with Spring Data's `Pageable` interface for all list endpoints.
* **Alternatives Considered:**
  * **Cursor-based Pagination:** Considered for better performance on large datasets but rejected due to added complexity and lack of support for random page access (e.g., "jump to page 5").
  * **Keyset Pagination:** Rejected for similar reasons as cursor-based.
* **Consequences:**
  * **Positive:** Simple to implement and understand. Supports random page access. Works well with Spring Data JPA's built-in `Page` abstraction.
  * **Negative:** Performance degrades on very large offsets (e.g., page 10,000). Not suitable for real-time data where rows may be inserted/deleted between page requests.

## 6. Object Mapping & Validation Decisions

### ADR-015: Object Mapping Strategy
* **Status:** Accepted
* **Context:** The application must map between JPA Entities (internal domain model) and DTOs (external API contract) without exposing internal database structures or incurring performance penalties.
* **Decision:** We will use **MapStruct** for all object mapping, rather than reflection-based libraries (like ModelMapper) or manual getter/setter mapping.
* **Alternatives Considered:**
  * **ModelMapper:** Rejected because it uses reflection at runtime, which is slower, less type-safe, and harder to debug.
  * **Manual Mapping:** Rejected because it is error-prone, verbose, and requires updating multiple files when entity/DTO structures change.
  * **Returning Entities directly:** Rejected because it exposes internal database structure, violates separation of concerns, and can cause lazy-loading exceptions.
* **Consequences:**
  * **Positive:** MapStruct generates plain Java method calls at compile time. It is type-safe, highly performant (no reflection overhead), and integrates seamlessly with IDE auto-completion and refactoring tools.
  * **Negative:** Requires adding a specific annotation processor to the build configuration (`pom.xml`), and developers must remember to recompile when mapper interfaces change.

### ADR-016: Input Validation Strategy
* **Status:** Accepted
* **Context:** The API must validate all incoming request data to prevent invalid data from reaching the business logic layer.
* **Decision:** We will use **Jakarta Bean Validation** (`@Valid`, `@NotNull`, `@Size`, `@Email`, etc.) on DTOs, enforced at the Controller layer via `@Validated`.
* **Alternatives Considered:**
  * **Manual validation in Service layer:** Rejected because it duplicates validation logic, is harder to maintain, and allows invalid data to reach the service layer.
  * **Custom validators only:** Rejected because Jakarta Bean Validation provides a rich set of built-in constraints and integrates with Spring's exception handling.
* **Consequences:**
  * **Positive:** Declarative, centralized validation logic. Automatically integrated with Spring's `MethodArgumentNotValidException` handling. Generates clear, standardized error messages.
  * **Negative:** Requires adding validation annotations to every DTO field. Custom validators require additional implementation for complex business rules.

## 7. Testing & Quality Assurance Decisions

### ADR-017: Integration Testing Strategy
* **Status:** Accepted
* **Context:** Integration tests must accurately reflect production behavior, particularly regarding database-specific features (e.g., UUIDs, specific SQL dialects, constraints).
* **Decision:** We will use **Testcontainers** to spin up a real, ephemeral PostgreSQL Docker container during the test phase, rather than using an in-memory database like H2.
* **Alternatives Considered:**
  * **H2 in-memory database:** Rejected because it does not support all PostgreSQL features (e.g., certain index types, UUID functions, exclusion constraints), leading to false positives in tests.
  * **Shared test database:** Rejected because it requires manual cleanup between tests, causes test interdependencies, and is not suitable for CI/CD pipelines.
* **Consequences:**
  * **Positive:** Tests run against the exact same database engine used in production, catching dialect-specific bugs, constraint violations, and indexing issues that H2 would silently ignore.
  * **Negative:** Test execution time is slightly longer due to Docker container startup overhead. Requires Docker to be installed on the developer's machine and the CI/CD runner.

### ADR-018: Test Organization Strategy
* **Status:** Accepted
* **Context:** Tests must be organized logically to enable fast feedback loops and clear separation of concerns.
* **Decision:** We will use a **Testing Pyramid** approach:
  * **Unit Tests (70%):** For Service layer logic using JUnit 5 + Mockito.
  * **Integration Tests (25%):** For Repository and Controller layers using Testcontainers and `@WebMvcTest`.
  * **End-to-End Tests (5%):** For critical user flows using Testcontainers + full application context.
* **Alternatives Considered:**
  * **All integration tests:** Rejected because they are slow and provide poor feedback loops during development.
  * **All unit tests:** Rejected because they do not catch integration issues (e.g., SQL syntax errors, constraint violations).
* **Consequences:**
  * **Positive:** Fast unit tests provide immediate feedback during development. Integration tests catch real-world issues. Balanced approach optimizes for both speed and coverage.
  * **Negative:** Requires maintaining multiple test types and understanding when to use each. Slightly more complex test setup.

## 8. Performance & Scalability Decisions

### ADR-019: Database Connection Pool Configuration
* **Status:** Accepted
* **Context:** The application must efficiently manage database connections to handle concurrent requests without exhausting database resources.
* **Decision:** We will use **HikariCP** (Spring Boot's default) with the following configuration:
  * `maximum-pool-size`: 10 (for MVP)
  * `minimum-idle`: 5
  * `connection-timeout`: 30000ms
  * `idle-timeout`: 600000ms
* **Alternatives Considered:**
  * **Tomcat JDBC Pool:** Rejected because HikariCP is faster, lighter, and the Spring Boot default.
  * **DBCP2:** Rejected for similar reasons.
* **Consequences:**
  * **Positive:** HikariCP is the fastest JDBC connection pool available. Properly tuned settings prevent connection exhaustion and reduce latency.
  * **Negative:** Requires careful tuning based on actual load patterns. Too large a pool can overwhelm the database; too small can cause connection wait times.

### ADR-020: Caching Strategy (Deferred)
* **Status:** Deferred (Post-MVP)
* **Context:** Read-heavy endpoints (e.g., listing Services, Professionals) may benefit from caching to reduce database load.
* **Decision:** We will **defer caching** to a future phase. If implemented, we will use **Redis** with Spring Cache abstraction (`@Cacheable`).
* **Alternatives Considered:**
  * **In-memory cache (Caffeine):** Considered for simplicity but rejected because it does not support distributed caching across multiple application instances.
  * **Immediate Redis implementation:** Rejected for MVP to reduce complexity and focus on core functionality.
* **Consequences:**
  * **Positive (of deferring):** Simpler initial architecture. No additional infrastructure to manage. Easier to debug.
  * **Negative:** Database may become a bottleneck under high read load. Will require refactoring to add caching later.

## 9. Logging & Monitoring Decisions

### ADR-021: Logging Framework and Strategy
* **Status:** Accepted
* **Context:** The application must provide comprehensive, structured logging for debugging, auditing, and monitoring.
* **Decision:** We will use **SLF4J with Logback** (Spring Boot's default) and implement structured JSON logging for production environments.
* **Alternatives Considered:**
  * **Log4j2:** Considered but rejected due to past security vulnerabilities and Logback's tighter Spring Boot integration.
  * **Plain text logging:** Rejected for production because it is harder to parse and search in log aggregation systems (e.g., ELK, Splunk).
* **Consequences:**
  * **Positive:** SLF4J is the de facto standard for Java logging. Logback is fast and flexible. Structured JSON logging enables easy integration with log aggregation and analysis tools.
  * **Negative:** Requires additional configuration for different environments (dev vs prod). JSON logging is less human-readable in local development.

### ADR-022: Application Monitoring Strategy
* **Status:** Accepted
* **Context:** The application must expose health checks, metrics, and runtime information for monitoring and alerting.
* **Decision:** We will use **Spring Boot Actuator** to expose the following endpoints:
  * `/actuator/health`: Health check for load balancers.
  * `/actuator/info`: Application metadata.
  * `/actuator/prometheus`: Metrics for Prometheus/Grafana (future).
* **Alternatives Considered:**
  * **Custom health endpoints:** Rejected because Actuator provides a standardized, well-tested implementation.
  * **No monitoring:** Rejected because it makes it impossible to detect issues in production.
* **Consequences:**
  * **Positive:** Industry-standard monitoring endpoints. Easy integration with Kubernetes health checks and monitoring systems.
  * **Negative:** Exposes internal application state. Must be secured in production (e.g., via Spring Security).

## 10. Deployment & DevOps Decisions

### ADR-023: Containerization Strategy
* **Status:** Accepted
* **Context:** The application must be easily deployable across different environments (local, staging, production) with consistent behavior.
* **Decision:** We will use **Docker** with a **multi-stage build** `Dockerfile`:
  * **Stage 1:** Build the application using Maven in a full JDK image.
  * **Stage 2:** Run the application using a lightweight JRE image (Eclipse Temurin 21).
* **Alternatives Considered:**
  * **Single-stage build:** Rejected because it results in a large image size (includes JDK, build tools).
  * **Native image (GraalVM):** Considered for faster startup but rejected due to longer build times and compatibility issues with some libraries.
* **Consequences:**
  * **Positive:** Multi-stage builds produce small, secure final images (~200MB). Consistent behavior across environments. Easy integration with CI/CD pipelines.
  * **Negative:** Requires Docker knowledge. Slightly more complex `Dockerfile` than single-stage builds.

### ADR-024: Local Development Environment Strategy
* **Status:** Accepted
* **Context:** Developers must be able to run the entire application stack locally with minimal setup.
* **Decision:** We will use **Docker Compose** to orchestrate the local environment:
  * Spring Boot application
  * PostgreSQL database
  * (Future: Redis, Mailhog for email testing)
* **Alternatives Considered:**
  * **Manual installation:** Rejected because it requires developers to install and configure PostgreSQL locally, leading to environment inconsistencies.
  * **Vagrant:** Rejected because it is heavier and less widely adopted than Docker.
* **Consequences:**
  * **Positive:** One-command startup (`docker-compose up`). Consistent environment across all developers. Easy onboarding for new team members.
  * **Negative:** Requires Docker Desktop installation. Slightly higher resource usage than native installation.

### ADR-025: CI/CD Pipeline Strategy
* **Status:** Accepted
* **Context:** The application must have automated testing and building to ensure code quality and enable rapid deployment.
* **Decision:** We will use **GitHub Actions** for CI/CD with the following pipeline:
  * **On push to `main`:** Run unit tests → Run integration tests → Build Docker image → (Future: Deploy to staging).
* **Alternatives Considered:**
  * **Jenkins:** Rejected because it requires self-hosting and maintenance.
  * **GitLab CI:** Considered but rejected in favor of GitHub Actions for tighter integration with GitHub repositories.
  * **CircleCI:** Considered but rejected due to pricing and GitHub Actions' free tier for public repositories.
* **Consequences:**
  * **Positive:** Free for public repositories. Tight integration with GitHub. YAML-based configuration is easy to understand and maintain.
  * **Negative:** Vendor lock-in to GitHub. Limited customization compared to self-hosted solutions.

## 11. Summary of All Trade-Offs

| Category | Decision | Primary Benefit | Primary Trade-Off |
| :--- | :--- | :--- | :--- |
| **Database** | PostgreSQL | Advanced features, ACID compliance | Requires careful schema design |
| **Schema Mgmt** | Flyway | Auditability & Repeatability | Manual SQL script management |
| **Primary Keys** | UUIDs | Security & Scalability | Larger index size |
| **Date/Time** | TIMESTAMPTZ | Timezone consistency | Requires explicit conversion |
| **Authentication** | JWT + Refresh | Security & Revocability | Higher implementation complexity |
| **JWT Algorithm** | HS256 | Simplicity & Performance | Shared secret management |
| **Password Hash** | BCrypt | Battle-tested security | Slower than plain hashes |
| **Concurrency** | Pessimistic + Optimistic | Data integrity & Performance | Row contention under load |
| **Isolation Level** | READ COMMITTED | Good balance | Requires explicit locking |
| **Soft Delete** | Status + timestamp | Audit trail preservation | Query complexity |
| **API Design** | API-First | Contract consistency | YAML maintenance overhead |
| **API Versioning** | URL Path | Discoverability | Multiple controller versions |
| **Error Format** | RFC 7807 | Standardization | Verbosity |
| **Pagination** | Offset-based | Simplicity | Performance on large offsets |
| **Object Mapping** | MapStruct | Compile-time safety | Build configuration |
| **Validation** | Jakarta Bean Validation | Declarative & centralized | Annotation overhead |
| **Testing** | Testcontainers | Production parity | Slower test execution |
| **Connection Pool** | HikariCP | Performance & reliability | Requires tuning |
| **Caching** | Deferred (Redis) | Simplicity for MVP | Future refactoring needed |
| **Logging** | SLF4J + Logback | Industry standard | Configuration complexity |
| **Monitoring** | Spring Boot Actuator | Standard endpoints | Must be secured |
| **Containerization** | Multi-stage Docker | Small image size | Dockerfile complexity |
| **Local Dev** | Docker Compose | Consistency | Docker Desktop required |
| **CI/CD** | GitHub Actions | Free & integrated | Vendor lock-in |

## 12. Future Decision Points
The following decisions are deferred to future phases and will be documented as ADRs when implemented:
* **ADR-026:** Caching implementation (Redis vs Memcached)
* **ADR-027:** Message queue for async operations (RabbitMQ vs Kafka)
* **ADR-028:** Search engine integration (Elasticsearch vs PostgreSQL full-text search)
* **ADR-029:** Payment gateway integration (Stripe vs PayPal)
* **ADR-030:** Multi-tenancy strategy (schema-per-tenant vs row-level security)