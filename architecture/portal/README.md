<!-- GENERATED FROM SANITIZED PRIVATE ICM SOURCE. DO NOT EDIT DIRECTLY. -->

# Portal Architecture

**State: PLANNED.** The portal uses separate web and application tiers.

- PORTAL-WEB-01 (`10.0.10.32`): IIS, Web UI, TLS termination, authentication entry point, reverse proxy/API forwarding.
- PORTAL-APP-01 (`10.0.10.33`): Pode/PowerShell API, application and authorization logic, AD operations, SQL/Redis integration, auditing, and rate limiting.
- SQL-01 (`10.0.10.30`): relational data.
- REDIS-01 (`10.0.10.31`): cache and rate-limit support.

```mermaid
flowchart TD
    User -->|HTTPS| Web[PORTAL-WEB-01\nIIS / Web UI]
    Web -->|HTTPS API| App[PORTAL-APP-01\nPode / API]
    App --> AD[Active Directory]
    App --> SQL[SQL-01]
    App --> Redis[REDIS-01]
```
