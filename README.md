# API Abuse Detection — Current Implementation

<p align="center">
  <strong>A Spring Boot identity and access-control foundation, with API abuse monitoring as a future extension.</strong>
</p>

<p align="center">
  <img alt="Java" src="https://img.shields.io/badge/Java-17-ED8B00?style=flat-square&logo=openjdk">
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-4.0.5-6DB33F?style=flat-square&logo=springboot">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white">
  <img alt="Flyway" src="https://img.shields.io/badge/Flyway-Migrations-CC0200?style=flat-square&logo=flyway">
</p>

## Important scope note

The repository name is **API-abuse-detection**, but the source currently implements the identity and access-control foundation: authentication, JWT validation, users, roles, permissions and invalidated-token tracking.

A dedicated abuse-detection engine (for example, traffic anomaly scoring, suspicious-client detection, rate-limit policies or alerting) is **not yet visible in the current source tree**. This README documents the implemented baseline without presenting planned detection capabilities as completed features.

## Current architecture

![Current API access foundation](docs/architecture.svg)

## Implemented capabilities

- Username/password authentication with password-hash verification.
- JWT issuance and token introspection.
- Refresh-token and logout flows.
- JWT verification through Spring Security OAuth2 Resource Server.
- User, role and permission management.
- Enabled/disabled user checks.
- Invalidated-token persistence.
- JPA auditing configuration and Flyway database migrations.
- Shared API response and global exception-handling structures.

## API endpoints

| Area | Endpoint | Purpose |
|---|---|---|
| Authentication | `POST /auth/token` | Authenticate and issue JWT |
| Authentication | `POST /auth/introspect` | Check token validity |
| Authentication | `POST /auth/refresh` | Issue a replacement token |
| Authentication | `POST /auth/logout` | Invalidate the current token |
| Users | `/users` | User management |
| Roles | `/roles` | Role management |
| Permissions | `/permissions` | Permission catalog and management |

## Technology

- Java 17
- Spring Boot 4.0.5
- Spring Web MVC
- Spring Security OAuth2 Resource Server
- Spring Data JPA
- MySQL
- Flyway
- Nimbus JOSE + JWT
- MapStruct and Lombok
- Maven Wrapper

## Run locally

### Prerequisites

- JDK 17
- MySQL
- Git

Configure the database connection and JWT settings in `src/main/resources/application.yaml`. Use environment-specific secrets and never commit real passwords or signing keys.

Windows PowerShell:

```powershell
.`mvnw.cmd spring-boot:run
```

macOS / Linux:

```bash
./mvnw spring-boot:run
```

Run tests:

```bash
./mvnw test
```

## Database migrations

Flyway migrations are located in:

```text
src/main/resources/db/migration/
├── V1__init.sql
├── V2__user_roles.sql
├── V3__roles_permissions.sql
├── V4__align_user_roles_with_roles_table.sql
└── V5__invalidated_token.sql
```

## Roadmap — abuse-detection capabilities

The following are possible next steps, not claims about existing functionality:

1. Define abuse scenarios and the telemetry required to detect them.
2. Add request-level metrics such as route, status code, latency and client identity while minimizing sensitive data.
3. Introduce configurable rate limits and burst controls.
4. Add rule-based detection for repeated failures, enumeration patterns and unusual request bursts.
5. Persist alerts and provide an audit trail.
6. Add tests for false positives, bypass attempts and normal high-volume traffic.

## Author

**Nguyen Dinh Chien** · [GitHub](https://github.com/NguyenChien536)
