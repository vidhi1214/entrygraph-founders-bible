# Engineering Log

## Sprint 1 — Backend Bootstrap

**Date:** 03 Aug 2026

### Goal
Create the technical foundation for EntryGraph.

### Completed
- Created `entrygraph-backend` repository
- Bootstrapped Spring Boot 4.0.7
- Configured Java 21
- Installed PostgreSQL
- Created `entrygraph` database
- Integrated Flyway
- Enabled Spring Boot Actuator
- Verified `/actuator/health`
- Pushed first backend commit

### Decisions
- Documentation and code live in separate repositories.
- PostgreSQL is the primary database.
- Flyway manages all schema changes.
- Every feature must be delivered through small, reviewable commits.

### Next Sprint
- Backend package architecture
- BaseEntity
- Domain enums
- Initial Flyway schema
- Destination entity