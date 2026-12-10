# opportunities-api-v6 — Architecture diagram

Computes the public Opportunities header from owner-managed challenge, engagement, project and review databases. It owns a short-lived process cache.

```mermaid
flowchart LR
    inputNode["Anonymous Opportunities clients"] -->|"HTTPS"| serviceNode["opportunities-api-v6 on ECS"]
    serviceNode -->|"count eligible public openings"| dep0["Challenge and engagement databases"]
    serviceNode -->|"count copilot and review openings"| dep1["Project and review databases"]
```

CircleCI promotes an image digest to ECS. The production manifest identifies the service, task family and container-to-image mapping.

## References and evidence

- [src/opportunities/opportunities-summary.service.ts](../src/opportunities/opportunities-summary.service.ts) · [src/database/database-clients.service.ts](../src/database/database-clients.service.ts)
- [Production target selection](https://github.com/topcoder-platform/opportunities-api-v6/blob/4739978cf856b526afdb9e5eca43face9575947d/deploy/prod.json)
- [Restricted infrastructure evidence](https://github.com/topcoder-platform/v6-services-iac/blob/dee28e8a34b08f5c049c863f49560f96f01b7ae7/services/opportunities-api-v6/deploy/prod-baseline.json)
