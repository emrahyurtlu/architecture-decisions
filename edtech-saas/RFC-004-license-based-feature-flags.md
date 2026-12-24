# RFC-004: Replacing XML-Based License Rules with Feature Flags

| | |
|---|---|
| **Author** | Emrah Yurtlu |
| **Date** | December 2023 |
| **Status** | Approved |
| **Affected Teams** | Backend Engineering |
| **Resulting ADR** | [ADR-004](ADR-004-feature-flags-for-licensed-features.md) |

> **Executive Summary (TL;DR):** The product is sold under several licenses, and the license decides which features a customer can use. These rules are kept in XML and read by an in-house component. A single mistake in the XML stops the reader, and with it every part of the application that depends on it. This RFC proposes managing licensed features with Microsoft’s feature flag library and storing the rules in the database, so that licenses can be added or changed without a deployment.

## 1. Problem Statement & Goals

- **One Mistake Breaks Everything:** When the XML is invalid, it cannot be read at all, and nothing appears on the screen.
- **Failure Spreads:** Other components read the same XML to check permissions, so they stop working too.
- **Hard to Extend:** The XML is edited by hand, so every new feature or license change carries the risk of an error.
- **Several Licenses:** Features differ between licenses such as Premium, Light and free, which increases the number of rules to maintain.

**In-Scope Goals:** Remove XML from license checks; use a maintained library instead of an in-house reader; allow new licenses, and changes to what a license includes, without a deployment.

## 2. Proposed Solution

- **Feature Flags:** Represent each licensed feature as a flag, using Microsoft’s *Microsoft.FeatureManagement* library for .NET.
- **Rules in the Database:** Keep a table that lists the features and the licenses each one belongs to. This table replaces the XML.
- **Licenses as Data:** Feature names stay fixed in the code, while licenses are rows in the database. Adding a license, or changing which features it includes, is a data change and needs no deployment.
- **Full Replacement:** Move every feature to the new system and remove the XML completely.

## 3. Alternatives Considered

| Option                                                   | Pros                                                                           | Cons                                                          | Cost / Effort       |
|----------------------------------------------------------|--------------------------------------------------------------------------------|---------------------------------------------------------------|---------------------|
| A: Microsoft Feature Management + Database (Recommended) | Maintained library; no XML to edit by hand; license changes need no deployment | Existing checks must be converted; adds a database dependency | Medium              |
| B: Keep the XML System                                   | No immediate effort                                                            | One mistake can still stop the application                    | High (ongoing risk) |

## 4. Risks & Observability

- **Wrong Access After Migration:** A customer could lose a feature they pay for, or gain one they do not.
- **Database Dependency:** Feature checks rely on data in the database, so a wrong row gives the wrong access.
- **Success Metrics:** Features moved out of XML; licenses added or changed without a deployment.

---

*Documented retrospectively in December 2026.*
