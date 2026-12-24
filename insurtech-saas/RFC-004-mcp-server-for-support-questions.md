# RFC-004: An MCP Server for Daily Support Questions

| | |
|---|---|
| **Author** | Emrah Yurtlu |
| **Date** | May 2026 |
| **Status** | Approved |
| **Affected Teams** | API Development Team |
| **Resulting ADR** | [ADR-004](ADR-004-mcp-server-secured-with-oauth.md) |

> **Executive Summary (TL;DR):** The API team receives at least 10 to 15 questions from the business every day, on top of its planned work. Most ask for the same few checks on a customer, a payment or a login. This RFC proposes an MCP (Model Context Protocol) server that gives an AI assistant secured access to those checks, so that answers no longer require a manual investigation by a developer.

## 1. Problem Statement & Goals

- **Unplanned Work:** At least 10 to 15 questions arrive every day. They are not part of the daily plan, and each one interrupts it.
- **Repeated Investigations:** The questions fall into four groups: finding a customer and their payments from a policy number, tracing a customer’s activity from an email address, finding out why someone cannot log in, and checking payment status.
- **Time Lost:** The team spends between 30 minutes and one hour on this every day, mostly writing and running SQL queries.

**In-Scope Goals:** Answer the four recurring types of question without a manual investigation; protect customer data; return the team’s time to planned work.

**Out of Scope:** Changing customer, policy or payment data through the assistant.

## 2. Proposed Solution

- **MCP Server:** Build a server with Microsoft Agent Framework that offers the recurring checks as tools an AI assistant can call.
- **One Tool per Question:** Customer and payments by policy number; customer activity by email address; cause of a login failure; payment status.
- **Secured with OAuth 2.0:** Only authorized callers can reach the server and its tools.
- **Read-Only Tools:** The tools can look data up but cannot change it.
- **Hidden Fields:** Sensitive values, such as passwords and payment methods, are left out of the results.
- **Familiar Clients:** The server is used from Claude Desktop or Copilot, so no new interface has to be built.

## 3. Alternatives Considered

| Option                      | Pros                                                                | Cons                                                         | Cost / Effort       |
|-----------------------------|---------------------------------------------------------------------|--------------------------------------------------------------|---------------------|
| A: MCP Server (Recommended) | Questions are asked in plain language; a new check is one more tool | New technology for the team; customer data must be protected | Medium              |
| B: Keep Answering by Hand   | No development effort                                               | At least 10 to 15 interruptions a day continue               | High (ongoing time) |

## 4. Risks & Observability

- **Unauthorized Access:** The tools return customer and payment data. *Mitigation:* OAuth 2.0 on the server, and tools that cannot change data.
- **Personal Data Sent to an AI Model:** Whatever a tool returns is read by the model. *Mitigation:* Sensitive fields are hidden. The remaining customer data still reaches the model, so each tool should return only what the question needs.
- **Wrong Answers:** An assistant can misread a result, so important findings still need a person’s judgment.
- **Success Metrics:** Time the team spends on support questions each day.

## 5. Open Questions

- [ ] Who should have access: only the development team, or others as well?
