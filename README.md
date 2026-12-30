# API Abuse Detection — Identity & Access Control Foundation

<p align="center">
  <strong>Spring Boot 4 &amp; OAuth2 Resource Server security foundation with JWT rotation, RBAC permissions, Flyway migrations, and persisted token revocation.</strong>
</p>

<p align="center">
  <img alt="Java 17" src="https://img.shields.io/badge/Java-17-ED8B00?style=flat-square&logo=openjdk&logoColor=white">
  <img alt="Spring Boot 4.0.5" src="https://img.shields.io/badge/Spring%20Boot-4.0.5-6DB33F?style=flat-square&logo=springboot&logoColor=white">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white">
  <img alt="Flyway" src="https://img.shields.io/badge/Flyway-V1--V5-CC0200?style=flat-square&logo=flyway&logoColor=white">
</p>

> [!NOTE]
> **Project scope:** This repository currently implements the **identity, authentication, and RBAC foundation** required before adding API abuse-detection policies. Traffic anomaly scoring, rate-limit enforcement, and alerting modules are planned next and are **not** yet implemented in this codebase.

---

## Architecture

```mermaid
flowchart LR
    C[Client / Postman] --> F[Spring Security Filter Chain]
    F --> O[OAuth2 Resource Server<br/>CustomJwtDecoder]
    O --> A[REST Controllers<br/>/auth · /users · /roles · /permission]
    A --> S[Service Layer<br/>Auth · User · Role · Permission]
    S --> D[(MySQL + Flyway V1–V5)]
    S --> T[(invalidated_token Table)]
    O -. verifies JTI .-> T
```

### JWT Issue, Refresh & Revocation Lifecycle

```mermaid
sequenceDiagram
    participant Client
    participant Auth as AuthController / AuthService
    participant DB as MySQL (invalidated_token)
    participant RS as Resource Server (CustomJwtDecoder)

    Client->>Auth: POST /api-abuse-detection/auth/token
    Auth->>DB: Verify BCrypt password & enabled status
    Auth-->>Client: Signed HS512 JWT (jti, scope, exp)

    Client->>RS: GET /api-abuse-detection/users/myInfo (Bearer JWT)
    RS->>DB: Verify signature, expiry & jti not revoked
    RS-->>Client: 200 OK (UserResponse)

    Client->>Auth: POST /api-abuse-detection/auth/refresh
    Auth->>DB: Validate refresh window & revoke old jti
    Auth-->>Client: New signed HS512 JWT

    Client->>Auth: POST /api-abuse-detection/auth/logout
    Auth->>DB: Persist current jti + expiryTime
    Auth-->>Client: 200 OK (token invalidated)
```

---

## Implemented Capabilities

- **Authentication & Password Hashing:** Username/password login using BCrypt verification and account `enabled` checks.
- **JWT Lifecycle (Nimbus JOSE + JWT):** HS512 token signing with `issuer`, `subject`, `jti`, expiration (`valid-duration`), refresh window (`refreshable-duration`), and `scope` claims.
- **OAuth2 Resource Server Integration:** Custom JWT decoder validates signatures, expiry, and checks persisted revocation state on every authenticated request.
- **Token Rotation & Revocation:** Refresh flow invalidates the previous token ID (`jti`) inside `invalidated_token` before issuing a replacement token; logout persists the `jti` so it cannot be reused.
- **RBAC Management:** Users, roles, and fine-grained permissions mapped into JWT `scope` authorities (`ROLE_<NAME>` + permission codes) with method security enabled (`@EnableMethodSecurity`).
- **Schema Governance:** Versioned Flyway migrations (`V1`–`V5`) paired with `hibernate.ddl-auto: validate`.
- **Unified Responses & Errors:** Shared `ApiResponse<T>` envelope, `ErrorCode` enum, `AppException`, and `GlobalExceptionHandler`.
- **Observability Basics:** Spring Boot Actuator exposing `/actuator/health` and `/actuator/info`.

---

## REST API Endpoints

Base path configured in `src/main/resources/application.yaml`: **`/api-abuse-detection`** (local port `8081`).

| Module | Method | Endpoint | Auth | Purpose |
|---|---|---|---|---|
| **Auth** | `POST` | `/auth/token` | Public | Authenticate user and issue HS512 JWT |
| **Auth** | `POST` | `/auth/introspect` | Public | Verify token signature, expiry, and revocation status |
| **Auth** | `POST` | `/auth/refresh` | Public | Revoke current token and issue a refreshed JWT |
| **Auth** | `POST` | `/auth/logout` | Public | Persist token `jti` to revoke it |
| **Users** | `POST` | `/users` | Public | Register a new user account |
| **Users** | `GET` | `/users` | Bearer | List all users |
| **Users** | `GET` | `/users/{userId}` | Bearer | Retrieve a user by ID |
| **Users** | `GET` | `/users/myInfo` | Bearer | Retrieve the currently authenticated user |
| **Users** | `PUT` | `/users/{userId}` | Bearer | Update user information |
| **Users** | `DELETE` | `/users/{userId}` | Bearer | Delete a user by ID |
| **Roles** | `POST` | `/roles` | Bearer | Create a role with assigned permissions |
| **Roles** | `GET` | `/roles` | Bearer | List all roles |
| **Roles** | `DELETE` | `/roles/{permission}` | Bearer | Delete a role (path param currently named `permission` in `RoleController`) |
| **Permissions** | `POST` | `/permission` | Bearer | Create a permission code |
| **Permissions** | `GET` | `/permission` | Bearer | List all permissions |
| **Permissions** | `DELETE` | `/permission/{permission}` | Bearer | Delete a permission by name |

---

## Database Migrations

Located in `src/main/resources/db/migration/`:

```text
src/main/resources/db/migration/
├── V1__init.sql                             # Initial users schema
├── V2__user_roles.sql                       # User-role associations
├── V3__roles_permissions.sql                # Roles and permissions tables
├── V4__align_user_roles_with_roles_table.sql # Schema alignment for roles FK
└── V5__invalidated_token.sql                # Revoked JWT jti persistence
```

---

## Tech Stack

- **Language & Framework:** Java 17, Spring Boot 4.0.5, Spring Web MVC, Bean Validation
- **Security:** Spring Security, OAuth2 Resource Server, Nimbus JOSE + JWT (HS512), BCrypt
- **Persistence:** Spring Data JPA, MySQL, Flyway
- **Tooling:** MapStruct 1.6.3, Lombok, Spring Boot Actuator, Maven Wrapper

---

## Running Locally

### Prerequisites
- JDK 17+
- MySQL 8+ with a database named `api_abuse_detection`

### Configuration
Review `src/main/resources/application-local.yaml` (active default profile `local`) and override sensitive values (`spring.datasource.password`, `jwt.signerKey`, `app.bootstrap-admin.password`) via environment variables or local secrets before deploying outside development. Do not commit real credentials or signing keys.

### Start the Application
```powershell
# Windows PowerShell
.\mvnw.cmd spring-boot:run
```
```bash
# macOS / Linux
./mvnw spring-boot:run
```

Service base URL: `http://localhost:8081/api-abuse-detection`  
Health check: `http://localhost:8081/api-abuse-detection/actuator/health`

### Run Tests
```bash
./mvnw test
```

---

## Roadmap — API Abuse Detection Layer

Planned extensions to build on top of this authentication foundation:
- Request auditing and structured access-event logging (IP, user ID, endpoint, status, timestamp).
- Sliding-window / token-bucket rate limiting backed by Redis (HTTP `429` + `Retry-After`).
- Detection rules for credential stuffing, token replay, unusual endpoint bursts, and privilege probing.
- Automated alert hooks and temporary client/account throttling controls.

## Author

**Nguyễn Đình Chiến** — IT Student @ Hanoi University · [GitHub](https://github.com/NguyenChien536) · [LinkedIn](https://www.linkedin.com/in/%C4%91%C3%ACnh-chi%E1%BA%BFn-nguy%E1%BB%85n-48548a343/)
