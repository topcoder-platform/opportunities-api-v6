# opportunities-api-v6 — Logging and monitoring

The production task checks `/v6/opportunities/health` every 30 seconds with a 5-second timeout, 3 retries and a 120-second startup period.

Monitor 429 and 503 separately. Compare the failed domain, database connection time, aggregate deadline and cache behavior. Zero is a valid successful count.

## Locating and preserving evidence

In ECS, select the running revision and its application container. Resolve the log driver and destination from that revision. For awslogs, use the configured CloudWatch log group and the affected task’s stream. Compare UTC events with task replacement and the start of the release.

Capture a narrow UTC interval, revision, status trend and redacted event reference. Confirm alarm routing, thresholds and log retention against the active production configuration when supplying audit evidence.

## References and evidence

- [Production task probe](https://github.com/topcoder-platform/opportunities-api-v6/blob/4739978cf856b526afdb9e5eca43face9575947d/deploy/prod-healthcheck.json)
- [src/opportunities/opportunities-summary.service.ts](../src/opportunities/opportunities-summary.service.ts) · [src/database/database-clients.service.ts](../src/database/database-clients.service.ts)
- [Production target selection](https://github.com/topcoder-platform/opportunities-api-v6/blob/4739978cf856b526afdb9e5eca43face9575947d/deploy/prod.json)
