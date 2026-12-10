# opportunities-api-v6 — Data flow and classification

## Personally identifiable information (PII)

**Request metadata.** The public summary uses the client IP address for per-client rate limiting. Treat that network identifier as PII when it can be linked to a person, including in any request trace retained for troubleshooting. [trust-proxy.config.ts](../src/config/trust-proxy.config.ts) · [app.module.ts](../src/app.module.ts) · [README.md](../README.md)

**Published output.** Eligibility queries filter domain records and return aggregate counts or prize totals. The public summary and its cache contain aggregate cells. Keep per-client request identifiers out of those cells and out of shared incident examples. [opportunities-summary.service.ts](../src/opportunities/opportunities-summary.service.ts)

## Data in motion

On a cache miss, coalesce concurrent callers onto one bounded query set. Apply each domain's public-visibility predicates before calculating summary cells. Cache a complete successful result. A failed read or overall deadline produces 503 and releases the in-flight slot. A partial result would misrepresent availability.

| Boundary | Data or operation | Handling |
| --- | --- | --- |
| Business data | Upstream private eligibility attributes and published aggregate counts or prize totals | Restricted source data and public summary output. |
| Owner databases | Challenge eligibility, private flags, project opportunity and review rows | Keep source rows within owner-controlled connections. The service needs only the fields used in its aggregate. |
| Process cache and public header | Counts and eligible public prize totals | Cache completed aggregates for the configured TTL. Failed reads must not become public zeroes. |
| Diagnostic record | Time, operation, status and redacted correlation reference | Internal operational data. Restrict access to any identifier that can be joined back to a person. |
| Authentication boundary | Credentials, tokens and signed capabilities used by this workload | Restricted. Keep values out of URLs shared for support, exports and scan evidence. |

## Persistence and disclosure

The summary is public and parameterless. Filtering private, group-restricted and whitelist-only records occurs inside the database reads. Rate limiting uses client identity derived from the configured trusted proxy path.

Use the classifications above as engineering handling guidance. The data owner supplies the applicable retention period and deletion schedule for each production store and export.

## References and evidence

- [src/database/database-clients.service.ts](../src/database/database-clients.service.ts) · [src/opportunities/opportunities-summary.service.ts](../src/opportunities/opportunities-summary.service.ts)
- [Architecture diagram](runbook-02-architecture.md)
- [Backup, recovery and disaster recovery](runbook-11-backup-recovery-dr.md)
