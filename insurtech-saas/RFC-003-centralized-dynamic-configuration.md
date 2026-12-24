# RFC-003: Centralized, Dynamic Configuration with AWS AppConfig

| | |
|---|---|
| **Author** | Emrah Yurtlu |
| **Date** | March 2026 |
| **Status** | Approved |
| **Affected Teams** | API Team |
| **Resulting ADR** | [ADR-003](ADR-003-centralized-configuration-with-appconfig.md) |

> **Executive Summary (TL;DR):** Seven applications in three environments need at least 21 application settings files, and applications with physically separated tenants need one more set per tenant. These files are kept in sync by hand. Some are forgotten and others are out of date. This RFC proposes moving configuration to AWS AppConfig, so that settings are managed in one place, versioned, and changed without restarting applications.

## 1. Problem Statement & Goals

- **Triggering Incident:** A finished feature was not working in the live environment. Git history and test results showed that the code was correct. The cause was the way configuration was managed.
- **Too Many Files to Synchronize:** 7 applications × 3 environments (dev, test, prod) gives 21 settings files. Where tenants are physically separated, each environment runs a separate deployment per tenant, so with three tenants one application needs 9 files instead of 3.
- **Configuration Drift:** Settings are forgotten in some places, and very old versions remain in others.
- **Inconsistent Delivery:** Settings files are sometimes deployed through CI and sometimes not, so the repository does not reliably show what is running.
- **Restart Required:** Changing a setting means restarting the application.

**In-Scope Goals:** Manage the settings of all seven applications in one place; apply changes without a restart; record who changed what and when; make it easy to return to an earlier version.

## 2. Proposed Solution

- **One Source of Configuration:** Store application settings in AWS AppConfig, separated by application, environment and, where tenants are physically separated, tenant. The platform already runs on AWS, so no new vendor is needed.
- **Polling:** Each application checks AppConfig every few minutes and applies new values while it is running.
- **Versioning and Rollback:** Every change creates a new version. A faulty change is reversed by returning to the previous version.

## 3. Alternatives Considered

| Option                         | Pros                                                           | Cons                                                              | Cost / Effort              |
|--------------------------------|----------------------------------------------------------------|-------------------------------------------------------------------|----------------------------|
| A: AWS AppConfig (Recommended) | Central, versioned, no restart; fits the existing AWS platform | Every application needs an integration; adds a runtime dependency | Medium                     |
| B: Keep Status Quo             | No immediate effort                                            | Drift, forgotten settings and restarts continue                   | High (ongoing manual work) |

## 4. Risks, Observability & Rollback Plan

- **Faulty Change Reaches Running Applications:** A wrong value takes effect without a deployment. *Mitigation:* Version history and rollback to the previous version.
- **Runtime Dependency:** Applications depend on AppConfig to receive their settings.
- **Delayed Effect:** A change is visible only after the next poll. *Mitigation:* Choose an interval short enough for operations.
- **Success Metrics:** Applications moved to AppConfig; configuration changes made without a restart; incidents caused by missing or outdated settings.
- **Rollback Strategy:** Return to the previous configuration version in AppConfig.

## 5. Open Questions

- [ ] How often should applications poll for changes?
