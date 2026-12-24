# ADR-003: Publishing Loyalty Events with a Transactional Outbox and AWS SQS

| | |
|---|---|
| **Status** | Accepted & Implemented |
| **Date** | June 2026 |
| **Decision Makers** | Emrah Yurtlu, API Development Team |
| **Related RFC** | [RFC-003](RFC-003-event-driven-loyalty-integration.md) |

## 1. Context

The business wanted a loyalty program. The API Development team did not have the capacity to build one, so a third-party loyalty platform was chosen. Our side supplies the data, and the platform awards points when a customer meets a rule, such as logging in, buying a new policy or paying an installment.

The existing transfer was poorly structured and not idempotent. Each time data was sent, customers could receive points again for actions that had already been rewarded, and the business lost money as a result.

The integration needed to report each policy purchase and each installment once, even when a message was sent again, and to keep events safe when the platform was unavailable.

## 2. Decision

> **We will publish each qualifying customer action as an event, through a transactional outbox and AWS SQS, and process it idempotently.** A *LoyaltyEvent* table tracks purchases and installments by values such as the policy number and the number of installments paid, so repeated ones are skipped. Logins are not deduplicated. The first events are *UserLoggedIn*, *UserPurchased* and *UserPaidInstallment*. The third-party platform remains responsible for awarding points.

## 3. Alternatives Considered & Rejected

- **Option B — Keep the current transfer:** Rejected because duplicate points were causing a continuing financial loss.
- **Option C — Build an in-house loyalty program:** Rejected because the team did not have enough capacity.

## 4. Consequences & Trade-offs

### Expected Consequences (at decision time):

- Each policy purchase and each installment will be rewarded once, even if its message is delivered more than once.
- An event will not be lost when the loyalty platform is unavailable, because it stays in the outbox or the queue.
- A new qualifying action can be added as a new event, without changing the existing ones.
- Repeated logins will not be filtered, because a customer can log in any number of times. This also answers the open question in RFC-003.
- Points will appear after a short delay, because processing is asynchronous.
- The team will have more to operate: an outbox, a queue, a consumer and a dead letter queue.

### Actual Outcomes (after implementation):

- **Duplicate points resolved:** With processing tracked in the *LoyaltyEvent* table, the same policy or installment was no longer processed twice, which removed the cause of the loss.
- **Clear event model:** The events matched the requirements of the loyalty platform.
