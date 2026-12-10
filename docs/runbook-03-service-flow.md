# opportunities-api-v6 — Service flow

## Processing sequence

1. On a cache miss, coalesce concurrent callers onto one bounded query set. Apply each domain's public-visibility predicates before calculating summary cells.
2. Cache a complete successful result. A failed read or overall deadline produces 503 and releases the in-flight slot. A partial result would misrepresent availability.

## Failure at the boundary

One unavailable database prevents the entire summary. Compare per-domain connectivity and latency and distinguish 503 from a rate-limit response before escalating.

Monitor 429 and 503 separately. Compare the failed domain, database connection time, aggregate deadline and cache behavior. Zero is a valid successful count.

## References and evidence

- [src/opportunities/opportunities-summary.service.ts](../src/opportunities/opportunities-summary.service.ts) · [src/database/database-clients.service.ts](../src/database/database-clients.service.ts)
- [L1 troubleshooting guide](runbook-09-l1-troubleshooting.md)
