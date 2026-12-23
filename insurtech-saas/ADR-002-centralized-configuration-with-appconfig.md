# ADR-002: Managing Application Configuration in AWS AppConfig

| | |
|---|---|
| **Status** | Accepted & Implemented |
| **Date** | March 2026 |
| **Decision Makers** | API Team |
| **Related RFC** | [RFC-002](RFC-002-centralized-dynamic-configuration.md) |

## 1. Context

The API team was responsible for seven applications, each with dev, test and prod environments: 21 application settings files as a baseline. Some applications were physically multi-tenant, with a separate deployment for each tenant in every environment. With three tenants, one such application needed 9 files instead of 3. All of these files had to be kept in sync by hand.

In March 2026, a finished feature did not work in the live environment. Git history and test results showed that the code was correct, which pointed to configuration management. Settings had been forgotten in some places and were outdated in others. Files were not always deployed through CI, and every change required an application restart.

The team needed one reliable place for configuration, and a way to change it while applications were running.

## 2. Decision

> **We will manage the configuration of all seven applications in AWS AppConfig instead of in per-application settings files.** Applications will poll AppConfig at a fixed interval and apply changes without a restart.

## 3. Alternatives Considered & Rejected

- **Option B — Keep the status quo:** Rejected because synchronizing this many files by hand had already caused missing and outdated settings.

## 4. Consequences & Trade-offs

### Expected Consequences (at decision time):

- Settings will be changed in one place, with a version history.
- Configuration changes will no longer require a restart.
- Each application will need an AppConfig integration, and will depend on AppConfig at runtime.
- A change will take effect at the next poll, not immediately.

### Actual Outcomes (after implementation):

- **No restarts:** Settings change while applications keep running. Applications poll AppConfig every few minutes, which also answers the open question in RFC-002.
- **No delivery gap:** Settings no longer depend on whether a file was deployed through CI, so applications read current values.
- **Traceability:** The team can see who changed a setting and when.
- **Simpler rollback:** Returning to an earlier version is a routine operation.
- **Shared visibility:** Configuration can be viewed and managed in the AWS console, not only by the person who knows where each file is.
