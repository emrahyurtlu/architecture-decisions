# ADR-005: Answering Support Questions through an MCP Server Secured with OAuth 2.0

| | |
|---|---|
| **Status** | Accepted & Implemented |
| **Date** | May 2026 |
| **Decision Makers** | Emrah Yurtlu, API Development Team |
| **Related RFC** | [RFC-005](RFC-005-mcp-server-for-support-questions.md) |

## 1. Context

Every day, the API team received at least 10 to 15 questions from the business that were not part of its planned work. Each had to be investigated and answered before the team could return to its own tasks.

Most questions repeated the same four checks: a customer and their payments from a policy number, a customer’s activity from an email address, the cause of a failed login, and the status of a payment. The steps were known, but a developer had to carry them out each time, mostly with SQL. This took between 30 minutes and one hour every day.

The answers contain customer and payment data, so any faster way of getting them also had to control who could ask.

## 2. Decision

> **We will build an MCP server with Microsoft Agent Framework that offers the recurring checks as tools for an AI assistant, and secure it with OAuth 2.0.** The tools will be read-only, and sensitive values such as passwords and payment methods will be hidden from the results.

## 3. Alternatives Considered & Rejected

- **Option B — Keep answering by hand:** Rejected because the interruptions would continue every day.

## 4. Consequences & Trade-offs

### Expected Consequences (at decision time):

- Recurring questions will be answered without a manual investigation.
- A new type of question can be covered by adding a tool.
- Access to customer data will depend on correct OAuth 2.0 configuration, so it has to be managed carefully.
- Customer data that is not hidden will be read by an AI model, so each tool must return only what the question needs.
- The team will have one more service to run and maintain.

### Actual Outcomes (after implementation):

- **In production:** The server was released to the dev, test and prod environments.
- **Four manual checks removed:** The team no longer investigates these by hand: customer and payment lookups by policy number, customer activity by email address, causes of failed logins, and payment status.
- **Time returned:** The 30 to 60 minutes of daily SQL work are no longer needed, and developers can stay on their planned work.
- **Used beyond developers:** The development team and the project manager both use the tools, from Claude Desktop or Copilot. This also answers the open question in RFC-005.
