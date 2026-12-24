# PM-001: Shared Database Slowdown with No Errors or Alerts

| | |
|---|---|
| **Author** | Emrah Yurtlu |
| **Date of Incident** | January 2026 |
| **Status** | Resolved |
| **Duration** | About 3 hours |

> **Summary:** Five applications that shared one database became extremely slow for about three hours. No error was logged and no alert fired; customers reported the problem by calling the call center. The load came from a data warehouse feed that read large amounts of data through one API, using queries without indexes and an endpoint without pagination or cancellation. Indexes gave temporary relief. Adding pagination and cancellation tokens to the endpoint resolved the incident.

## 1. Impact

- **Customers:** The applications were slow enough for customers to call and complain.
- **Systems:** All five applications using the shared database were affected, although only one of them caused the load.
- **Detection:** Customers noticed before the team did.

## 2. Timeline

1. **Reported:** The call center passes on customer complaints about slowness.
2. **Release ruled out:** A same-day deployment is rolled back, but the slowdown continues.
3. **First checks find nothing:** Logs show no errors. CPU, memory and disk on the application server (Amazon EC2) are normal.
4. **Isolation:** The five applications are stopped one at a time, with a one-minute wait after each. The system recovers when the fifth is stopped. The other four run normally without it, and starting it again brings the slowdown back.
5. **First fix:** The p95 and p99 response times, checked at this point, are poor for the same API and normal for most others, but do not show why. Amazon RDS Performance Insights shows the heaviest queries. They filter on columns without indexes. Indexes are added through database migrations, so that every environment receives them.
6. **Relief does not last:** Performance improves, then the load rises and the slowdown returns. The team learns that a feed to Amazon Redshift is reading data through this API.
7. **Cause found:** A distinctive column in the heavy queries is traced to its entity, and from there to the endpoint that uses it. The endpoint has no pagination and ignores cancellation.
8. **Resolved:** Pagination and cancellation are deployed. The system recovers; the release is redeployed.

## 3. Root Cause (Five Whys)

1. **Why were all applications slow?** They shared one database, and it was overloaded.
2. **Why was it overloaded?** Queries from one API read large amounts of data on columns without indexes.
3. **Why were there so many of these queries?** A data warehouse feed had started reading through the API, and the API team did not know about it.
4. **Why could one client cause this much load?** The endpoint returned everything at once and ignored cancellation. The feed called it again before earlier queries had finished, so they piled up.
5. **Why did nobody see it sooner?** Slow queries raise no error. Response times were measured but had no alert, and database load was not being watched.

## 4. What Went Well and What Did Not

### Went Well:

- Stopping applications one at a time identified the source when the logs showed nothing.
- Indexes were added through migrations, not by hand, so all environments stayed the same.

### Did Not Go Well:

- The same-day deployment drew attention first, so the database was examined late.
- Response times pointed to the same API, but had no alert and were checked late.
- Finding the source meant stopping healthy applications in production.
- The first fix treated the slow queries but not the reason they ran so often.

## 5. Action Items

| Action                                          | Purpose                               | Status      |
|-------------------------------------------------|---------------------------------------|-------------|
| Add the missing indexes                         | Make the heavy queries cheaper        | Done        |
| Add pagination and cancellation to the endpoint | Limit the load one request can create | Done        |
| Extend both to other endpoints where needed     | Prevent a repeat elsewhere            | Recommended |
| Use a read replica                              | Separate reporting load               | Recommended |
| Introduce an APM tool                           | Detect slowness before customers do   | Recommended |

## 6. Lessons Learned

- **No errors does not mean healthy.** Slowness needs its own alerts, including on the database.
- **A shared database shares its failures.** One heavy client can slow down every application.
- **Limits belong in the API.** An endpoint should not depend on its callers to be careful.
