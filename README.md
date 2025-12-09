# Interswitch-Wallet-Platform-IWP-
Provide wallets, payments, bill pay and transfers for consumers, merchants, and partners. Real-world uses: mobile wallet app, merchant checkout, payroll disbursement, bill collection. Primary actors: Consumer (user), Merchant, Admin, External Payment Gateway (banks/cards), Reconciliation system, Fraud engine.


Non-functional requirements

Security: JWT + OAuth2 for service-to-service; encrypted PII at rest; TLS everywhere.

Compliance: PCI-DSS scope minimization (do NOT store raw card PAN/CVV), KYC record retention rules, audit logs.

Reliability: 99.95% SLA for core wallet operations; idempotent payment endpoints.

Scalability: Stateless API servers behind load balancer; PostgreSQL with read replicas; Kafka for async processing.

Observability: Prometheus metrics, Grafana dashboards, ELK for logs, tracing (OpenTelemetry).

Performance: Wallet balance read < 50ms, transfer round-trip < 2s (async operations may take longer).

Data retention: Transactions stored ≥ 7 years (configurable).



Tech stack 

Java 17+, Spring Boot 3.x, Spring Security, Spring Data JPA (Hibernate)

PostgreSQL, Redis

Kafka (events), MinIO/S3 for docs

Liquibase/Flyway for migrations

Docker, Kubernetes for deployment

Maven/Gradle, JUnit/Mockito, Testcontainers for integration tests

CI: GitHub Actions/GitLab CI

Authentication & Authorization

Clients (apps) authenticate with OAuth 2.0 (client credentials) for service APIs.

Users authenticate via JWT issued by Auth service (resource owner password + OTP flows).

Role based: ROLE_USER, ROLE_MERCHANT, ROLE_ADMIN, ROLE_SETTLEMENT.

All APIs require TLS; enforce strong auth for money movement endpoints.

