# opportunities-api-v6 — API and Swagger reference

The application mounts Swagger at /docs independently of its /v6/opportunities business prefix. The [expected production Swagger URL](https://api.topcoder.com/v6/opportunities/api-docs/) returned HTTP 404 to an unauthenticated GET on 10 December 2026. Public Swagger availability at that path remains unverified.

## References and evidence

- [src/main.ts](../src/main.ts) · [src/opportunities/opportunities-summary.service.ts](../src/opportunities/opportunities-summary.service.ts)
