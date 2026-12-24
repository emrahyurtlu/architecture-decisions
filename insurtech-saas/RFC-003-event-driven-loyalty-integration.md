# RFC-003: Event-Driven Integration with a Third-Party Loyalty Platform

| | |
|---|---|
| **Author** | Emrah Yurtlu |
| **Date** | June 2026 |
| **Status** | Approved |
| **Affected Teams** | API Development Team |
| **Resulting ADR** | [ADR-003](ADR-003-loyalty-events-with-outbox-and-sqs.md) |

> **Executive Summary (TL;DR):** Customers earn loyalty points through a third-party platform, based on data we send. The current transfer is not idempotent, so the same customer can receive points more than once for the same action, which costs the business money. This RFC proposes publishing each qualifying customer action as an event, using a transactional outbox and AWS SQS, and tracking processed events so that a policy or an installment is not rewarded twice.

## 1. Problem Statement & Goals

- **Duplicate Points:** When data is transferred, customers who have already been rewarded can be awarded points again for the same action.
- **Financial Loss:** Points have monetary value, so each duplicate award is a direct cost to the business.
- **Hard-to-Maintain Rules:** The code that decides which actions qualify is poorly structured, which makes it risky to change.

**In-Scope Goals:** Award points once per policy purchase and once per installment; represent each action as an explicit event; make sure no action is lost between our system and the loyalty platform.

**Out of Scope:** Building our own loyalty engine. The third-party platform continues to award the points.

## 2. Proposed Solution

- **Explicit Events:** Publish an event for each action that earns points: *UserLoggedIn*, *UserPurchased* (a new policy) and *UserPaidInstallment*. These match what the loyalty platform expects.
- **Transactional Outbox:** Save the event in the same database transaction as the business change. If the change is saved, so is the event.
- **Queue-Based Delivery:** Send events from the outbox to AWS SQS with MassTransit. A consumer passes them on to the loyalty platform.
- **Idempotent Processing:** Track processing in a *LoyaltyEvent* table, using business values such as the policy number and the number of installments paid. An event that is already recorded there as processed is skipped.
- **Dead Letter Queue:** Move messages that repeatedly fail to a separate queue, where they can be examined and sent again.

## 3. Alternatives Considered

| Option                                    | Pros                                                                              | Cons                                                   | Cost / Effort       |
|-------------------------------------------|-----------------------------------------------------------------------------------|--------------------------------------------------------|---------------------|
| A: Event-Driven Integration (Recommended) | Purchases and installments are rewarded once; new actions are added as new events | More moving parts; points arrive with a short delay    | Medium              |
| B: Keep the Current Transfer              | No immediate effort                                                               | Duplicate points and financial loss continue           | High (ongoing loss) |
| C: Build an In-House Loyalty Program      | Full control over rules and data                                                  | The API Development team does not have enough capacity | Very High           |

## 4. Risks & Observability

- **Duplicate Messages:** The outbox and SQS standard queues can both deliver a message more than once. *Mitigation:* The *LoyaltyEvent* table identifies purchases and installments that were already processed.
- **Loyalty Platform Unavailable:** Calls to the third party can fail. *Mitigation:* Messages wait in the queue and are retried, then moved to the dead letter queue.
- **Delayed Points:** Points no longer depend on a single transfer, but they do not appear instantly.
- **Repeated Logins:** A customer can log in any number of times, so a login has no value that shows whether it was already processed.
- **Success Metrics:** Number of duplicate awards for the same policy or installment.

## 5. Open Questions

- [ ] How should repeated logins be handled, given that they cannot be tracked like purchases and installments?
