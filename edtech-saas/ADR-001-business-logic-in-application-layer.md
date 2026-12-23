# ADR-001: Moving Business Logic from Stored Procedures to the Application Layer

| | |
|---|---|
| **Status** | Accepted & Implemented |
| **Date** | Decided: October 2023; Implemented: December 2023 (approx.) |
| **Decision Makers** | Backend Engineering & Technical Leadership |
| **Related RFC** | [RFC-001](RFC-001-incremental-migration-of-business-logic.md) |

## 1. Context

Several core business rules were implemented directly at the database level using Stored Procedures (SPs) and database functions. This arrangement prevented automated testing in the CI pipeline, limited development and maintenance to a small subset of engineers, and forced teams to coordinate database function deployments alongside every application code release.

Additionally, relying on SPs and similar proprietary database objects introduced significant vendor lock-in to SQL Server. Moving away from SQL Server in the future—for example, toward a faster, more modern engine like PostgreSQL—would be heavily impeded by business logic embedded directly inside the database.

To reduce operational friction, eliminate single-point knowledge bottlenecks, preserve database portability, and make business logic maintainable across the engineering team, a clear architectural boundary between data storage and domain logic was required.

## 2. Decision

> **We will implement and manage business rules in the application layer rather than inside database Stored Procedures or functions.** Existing Stored Procedures will be migrated incrementally, following the Strangler Fig pattern, without halting product delivery, and no new business logic will be authored as Stored Procedures.

## 3. Alternatives Considered & Rejected

- **Option B — Keep SPs and introduce database testing frameworks:** Rejected because it still failed to resolve deployment synchronization overhead and did not remove the developer knowledge bottleneck.
- **Option C — Migrate all SPs in a single sprint (big-bang rewrite):** Rejected due to excessive regression risk and unacceptable disruption to ongoing product commitments.

## 4. Consequences & Trade-offs

### Expected Consequences (at decision time, October 2023):

- Business rules will be testable in the CI pipeline and maintainable by the whole backend team.
- Application and database releases will no longer need to be coordinated for every change.
- Legacy SPs and application-layer services will coexist in production during the transition.
- Multi-row operations may slow down if they are ported naively, so they will need batching.

### Actual Outcomes (after implementation, about two months later):

- Business rules are now version-controlled in Git, reviewed through standard pull requests, and covered by automated unit and integration tests.
- Any backend engineer can safely read, modify, and ship changes using a unified language and toolset.
- Application and database deployment lifecycles are decoupled, simplifying releases and reducing rollback complexity.
- Reduced vendor lock-in to SQL Server keeps the door open for future migrations to modern, high-performance databases such as PostgreSQL.
- Data-intensive workflows required more deliberate query design and batching in the application layer to match prior in-database execution performance.

---

*Documented retrospectively in December 2026. The original discussions and decision took place over email, Slack and team meetings.*
