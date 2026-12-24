# ADR-004: Managing Licensed Features with Microsoft Feature Management

| | |
|---|---|
| **Status** | Accepted & Implemented |
| **Date** | December 2023 |
| **Decision Makers** | Emrah Yurtlu, Backend Engineering |
| **Related RFC** | [RFC-004](RFC-004-license-based-feature-flags.md) |

## 1. Context

The product was sold under several licenses, such as Premium, Light and free. The features a customer could use depended on their license. These rules were kept in XML and read by a component built in-house.

The XML was edited by hand, and an error in it stopped the reader completely. Nothing appeared on the screen, and other components that used the same XML for their own checks failed as well. A small editing mistake could therefore take down much of the application, which made every license change risky.

## 2. Decision

> **We will manage licensed features as feature flags, using Microsoft’s feature management library for .NET, with the rules stored in the database.** A table will define which licenses include which features. XML will be removed completely.

## 3. Alternatives Considered & Rejected

- **Option B — Keep the XML system:** Rejected because a single mistake could still stop the application.

## 4. Consequences & Trade-offs

### Expected Consequences (at decision time):

- License rules will be structured data, so an XML syntax error can no longer stop the application.
- The team will rely on a library maintained by Microsoft instead of its own reader.
- Existing checks will have to be converted from XML to feature flags.
- Feature checks will depend on the database.
- Feature names stay fixed in the code, so a new feature will still need a release. A new license will not.

### Actual Outcomes (after implementation):

- **All features moved:** Every feature is now controlled by the new system. The XML was removed completely and is no longer used.
- **Licenses without deployment:** Any number of licenses can be added, and their features defined, without a new deployment.
- **Cause of failure removed:** There is no XML left to break, so a syntax error can no longer stop the application.

---

*Documented retrospectively in December 2026.*
