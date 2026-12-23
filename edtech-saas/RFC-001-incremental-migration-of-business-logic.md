# RFC-001: Incremental Migration of Business Logic from Stored Procedures to the Application Layer

| | |
|---|---|
| **Author** | Emrah Yurtlu |
| **Date** | October 2023 |
| **Status** | Approved |
| **Affected Teams** | Backend Engineering, Database / DevOps |
| **Resulting ADR** | [ADR-001](ADR-001-business-logic-in-application-layer.md) |

> **Executive Summary (TL;DR):** A subset of critical business logic currently resides inside database-level Stored Procedures (SPs) and functions. This architecture reduces testability, concentrates maintenance knowledge in a few individuals, creates tight vendor lock-in to SQL Server, and requires coupled application and database deployments. This RFC proposes migrating business rules incrementally to the application layer without disrupting ongoing delivery.

## 1. Problem Statement & Goals

- **Lack of Automated Testing:** Business rules embedded in the database cannot be easily covered by unit or integration tests in the CI pipeline.
- **Knowledge Bottleneck (Bus Factor):** Not every developer can comfortably author, debug, or refactor Stored Procedures, slowing down team velocity and code reviews.
- **Coupled Deployment Overhead:** Feature releases frequently require synchronized database function/SP deployments alongside application code releases, increasing deployment friction and rollback risk.
- **SQL Server Vendor Lock-In:** Relying on SPs and other proprietary database objects ties our domain logic directly to SQL Server. If we decide to migrate to a faster, more modern database engine such as PostgreSQL in the future, these database-resident objects become a major barrier.

**In-Scope Goals:** Move business logic into version-controlled application services; improve automated test coverage and team-wide ownership; decouple application and database deployment lifecycles; reduce vendor lock-in to preserve future database portability (e.g., migrating to PostgreSQL).

## 2. Proposed Solution

- **Strangler Fig Pattern (Incremental Migration):** No new business rules will be implemented as Stored Procedures. Existing SPs will be migrated to the application layer incrementally—either as modules are touched for feature work or via prioritized sprint tasks.
- **Characterization & Parity Verification:** Before redirecting traffic for any migrated rule, automated tests will capture existing SP behavior to verify output parity against the new application implementation.
- **Safe Deprecation:** Once a migrated SP is verified unused in production over an agreed observation window, it will be deprecated and safely dropped.

## 3. Alternatives Considered

| Option                                 | Pros                                               | Cons                                                        | Cost / Effort         |
|----------------------------------------|----------------------------------------------------|-------------------------------------------------------------|-----------------------|
| A: Incremental Migration (Recommended) | Low production risk; keeps feature delivery moving | Hybrid state persists during the transition period          | Medium / Multi-sprint |
| B: Keep Status Quo                     | Zero immediate engineering effort                  | Testing gaps, deployment friction, and bottlenecks compound | High (long-term debt) |
| C: Big-Bang Rewrite                    | Clean target architecture quickly                  | Very high regression risk; halts product delivery           | Very High             |

## 4. Risks, Observability & Rollback Plan

- **Behavioral Drift (Regression):** Edge-case discrepancies between legacy SP logic and application code. *Mitigation:* Side-by-side output verification and automated parity tests prior to cutover.
- **Performance Degradation:** Multi-row SP operations could introduce chatty database round-trips (N+1) if ported naively. *Mitigation:* Apply batching strategies and compare before/after execution latency.
- **Success Metrics:** Number of migrated SPs; reduction in co-deployed DB function/SP releases; increase in automated test coverage for migrated modules.
- **Rollback Strategy:** Legacy SPs remain intact immediately after cutover. If critical regressions appear, traffic can be reverted rapidly via feature flag or routing toggle.

## 5. Open Questions

- [ ] What should be the prioritization order for existing SPs (most frequently modified vs. highest incident rate)?
- [ ] Should a formal exception boundary be defined for heavy read-only reporting queries?

---

*Documented retrospectively in December 2026. The original discussions and decision took place over email, Slack and team meetings.*
