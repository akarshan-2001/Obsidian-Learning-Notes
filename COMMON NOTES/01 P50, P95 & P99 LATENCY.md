

# P50, P95 and P99 Latency

## 1. What are Percentiles?

Percentiles indicate how long API requests take to complete and help identify slow requests (latency).

- **P50 (50th Percentile):** remaining 50%  of request take longer.
- **P95 (95th Percentile):** remaining 5% of request take longer.
- **P99 (99th Percentile):** remaining 99%  of request take longer.
  
## 2. Example

Suppose an API receives 1,000 requests.

| Metric | Response Time | Meaning |
|---|---:|---|
| P50 | 100 ms | 50% of requests complete within 100 ms |
| P95 | 500 ms | 95% of requests complete within 500 ms |
| P99 | 2 sec | 99% of requests complete within 2 sec |

## 3. Why Are They Important?

- **P50:** Understand typical user experience.
- **P95:** Identify slow requests affecting a significant portion of users.
- **P99:** Identify extreme latency affecting the slowest requests.
- Average response time can hide a small number of very slow requests.

## 4. When to Use Them?

When certain APIs are slow:

1. Check P50, P95 and P99 latency.
2. Identify whether latency affects most requests or only a small percentage.
3. Use distributed tracing to investigate slow requests.
4. Identify the bottleneck (Java code, database, external API, etc.).

## 5. Interview Key Point

**P50 represents typical response time, 

P95 helps identify slow requests, and 

P99 highlights extreme latency. 

Unlike average latency, percentiles help us understand the performance experienced by slower requests.**
