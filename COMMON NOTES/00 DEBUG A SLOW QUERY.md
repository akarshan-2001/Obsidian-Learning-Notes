## How would you debug a slow API ?



## Things I will check when debugging:



### 1. If the Entire Application / Server Is Slow or Unresponsive

- Check CPU and memory utilization.
- Check thread utilization and possible thread blockage.
- Take a thread dump to identify blocked threads, deadlocks or thread exhaustion.
- If server resources are consistently overloaded, consider horizontal scaling (adding more application instances).

### 2. If Only Certain API Requests Are Slow

- Identify the affected APIs.
- Check P95 and P99 latency.
- Use distributed common tracing with a **Trace ID / Correlation ID** to identify whether the delay is in:
  - Java application code.
  - Database queries.
  - External API calls.

### 3.  If Java Application / Tomcat-Level Issues

- **Tomcat Thread Pool:** Are all request-processing threads occupied?
- **HikariCP:** Are requests waiting for available DB connections?
- **Java Code Flow:** Is there any inefficient processing or unnecessary computation?
- **External APIs:** Is the application waiting for responses from another service?

### 4. Database-Level Issues

- **SQL (MySQL / PostgreSQL):** Use `EXPLAIN ANALYZE`.
- **MongoDB:** Use `explain("executionStats")`.

Based on the execution plan and statistics, investigate:

- Missing or inefficient indexes.
- Query optimization opportunities.
- Unnecessary JOINs or document retrieval.
- Fetching unnecessary columns or fields.
- Excessive rows or documents being scanned.

Optimize the query and indexes based on the findings.
