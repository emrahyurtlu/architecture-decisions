# Architecture Decisions

Architecture proposals (RFCs), decision records (ADRs) and a postmortem from projects I have worked on as a software engineer. They cover the problem, the options considered, the decision and its trade-offs. Company names are left out.

I am Emrah Yurtlu, a Senior Software Engineer based in Ankara, working mainly with .NET and AWS.

## Records

### EdTech SaaS

| Problem | Decision | Documents |
|---|---|---|
| Business rules lived in SQL Server stored procedures, which made them hard to test and tied database and application releases together | Move business rules to the application layer step by step, using the Strangler Fig pattern | [RFC-001](edtech-saas/RFC-001-incremental-migration-of-business-logic.md) · [ADR-001](edtech-saas/ADR-001-business-logic-in-application-layer.md) |
| License rules were kept in hand-edited XML, where one mistake could stop the application | Manage licensed features with Microsoft.FeatureManagement and rules in the database, so licenses can be added without a deployment | [RFC-002](edtech-saas/RFC-002-license-based-feature-flags.md) · [ADR-002](edtech-saas/ADR-002-feature-flags-for-licensed-features.md) |

### InsurTech SaaS

| Problem | Decision | Documents |
|---|---|---|
| Settings files for seven applications in three environments were synchronized by hand, so some were forgotten or outdated and every change needed a restart | Manage configuration centrally in AWS AppConfig, with version history and no restarts | [RFC-003](insurtech-saas/RFC-003-centralized-dynamic-configuration.md) · [ADR-003](insurtech-saas/ADR-003-centralized-configuration-with-appconfig.md) |
| At least 10 to 15 unplanned support questions a day cost the team 30 to 60 minutes of manual SQL work | Offer the recurring checks to AI assistants through a read-only MCP server secured with OAuth 2.0 | [RFC-004](insurtech-saas/RFC-004-mcp-server-for-support-questions.md) · [ADR-004](insurtech-saas/ADR-004-mcp-server-secured-with-oauth.md) |
| Data sent to a third-party loyalty platform was not idempotent, so customers could receive points twice for the same action, at a cost to the business | Publish customer actions as events through a transactional outbox and AWS SQS, and track processed purchases and installments | [RFC-005](insurtech-saas/RFC-005-event-driven-loyalty-integration.md) · [ADR-005](insurtech-saas/ADR-005-loyalty-events-with-outbox-and-sqs.md) |

**Postmortem**

| Incident | Cause and fix | Document |
|---|---|---|
| Five applications became extremely slow for about three hours, with no errors and no alerts | A data feed overloaded the shared database through one API; fixed with indexes, pagination and cancellation tokens | [PM-001](insurtech-saas/PM-001-shared-database-slowdown.md) |

PDF versions are in [`pdf/`](pdf).

## How to read these documents

- An **RFC** proposes a change and compares the options before a decision is made.
- An **ADR** records the decision, the expected consequences and, once the work is done, the actual outcomes.
- A **postmortem** describes an incident, its root cause and what should change, without blaming anyone.

The **EdTech SaaS** documents were written retrospectively. The original discussions took place over email, Slack and team meetings.

## Templates

- [RFC template](templates/rfc-template.md)
- [ADR template](templates/adr-template.md)
- [Postmortem template](templates/postmortem-template.md)
