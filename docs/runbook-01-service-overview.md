# opportunities-api-v6 — Service overview

Computes the public Opportunities header from owner-managed challenge, engagement, project and review databases. It owns a short-lived process cache.

CircleCI promotes an image digest to ECS. The production manifest identifies the service, task family and container-to-image mapping.

Reviewed against [`develop@682bb519`](https://github.com/topcoder-platform/opportunities-api-v6/tree/682bb519d74050270469ceb7c565c7b7be84e86c) and [`master@4739978c`](https://github.com/topcoder-platform/opportunities-api-v6/tree/4739978cf856b526afdb9e5eca43face9575947d) on 10 December 2026. The release job identifies the artifact deployed for a particular run.

## Runbook

- [Architecture diagram](runbook-02-architecture.md)
- [Service flow](runbook-03-service-flow.md)
- [Data flow and classification](runbook-04-data-classification.md)
- [API and Swagger reference](runbook-05-api-reference.md)
- [Authentication and authorization](runbook-06-authentication-authorization.md)
- [Secrets and certificate management](runbook-07-secrets-certificates.md)
- [Logging and monitoring](runbook-08-logging-monitoring.md)
- [L1 troubleshooting guide](runbook-09-l1-troubleshooting.md)
- [Deployment and rollback](runbook-10-deployment-rollback.md)
- [Backup, recovery and disaster recovery](runbook-11-backup-recovery-dr.md)
- [Vulnerability and patch management](runbook-12-vulnerability-patch-management.md)
- [Known risks and security exceptions](runbook-13-risks-exceptions.md)

## References and evidence

- [README.md](../README.md) · [.nvmrc](../.nvmrc)
- [Production workflow](https://github.com/topcoder-platform/opportunities-api-v6/blob/4739978cf856b526afdb9e5eca43face9575947d/.circleci/config.yml) · [Production target selection](https://github.com/topcoder-platform/opportunities-api-v6/blob/4739978cf856b526afdb9e5eca43face9575947d/deploy/prod.json) · [Production deployment job](https://app.circleci.com/workflow/4172733a-ffd2-418f-aa9c-b2d64ff67ab4/job/9f5b688c-06cc-4982-8547-8314ecaf1e58) · [Merged production PR](https://github.com/topcoder-platform/opportunities-api-v6/pull/31)
