# Architecture Decisions

Architecture proposals (RFCs) and decision records (ADRs) from projects I have worked on as a software engineer. Each one covers the problem, the options considered, the decision and its trade-offs. Company names are left out.

I am Emrah Yurtlu, a Senior Software Engineer based in Ankara, working mainly with .NET and AWS.

## Records

| Project | Problem | Decision | Documents |
|---|---|---|---|
| EdTech SaaS | Business rules lived in SQL Server stored procedures, which made them hard to test and tied database and application releases together | Move business rules to the application layer step by step, using the Strangler Fig pattern | [RFC-001](edtech-saas/RFC-001-incremental-migration-of-business-logic.md) · [ADR-001](edtech-saas/ADR-001-business-logic-in-application-layer.md) |
| InsurTech SaaS | Settings files for seven applications in three environments were synchronized by hand, so some were forgotten or outdated and every change needed a restart | Manage configuration centrally in AWS AppConfig, with version history and no restarts | [RFC-002](insurtech-saas/RFC-002-centralized-dynamic-configuration.md) · [ADR-002](insurtech-saas/ADR-002-centralized-configuration-with-appconfig.md) |

PDF versions are in [`pdf/`](pdf).

## How to read these documents

- An **RFC** proposes a change and compares the options before a decision is made.
- An **ADR** records the decision, the expected consequences and, once the work is done, the actual outcomes.

The **EdTech SaaS** documents were written retrospectively. The original discussions took place over email, Slack and team meetings.

## Templates

- [RFC template](templates/rfc-template.md)
- [ADR template](templates/adr-template.md)
