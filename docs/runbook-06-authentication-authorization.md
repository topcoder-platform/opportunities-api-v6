# opportunities-api-v6 — Authentication and authorization

## Trust decision

The summary is public and parameterless. Filtering private, group-restricted and whitelist-only records occurs inside the database reads. Rate limiting uses client identity derived from the configured trusted proxy path.

## Verification

For an authorized test identity, compare the requested operation, caller class and target resource with the policy in the linked implementation. Verify an allowed case and the corresponding denial in a controlled environment. Retain the policy revision and outcome. Omit credentials, raw claims and personal identifiers from audit evidence.

## References and evidence

- [src/opportunities/opportunities.controller.ts](../src/opportunities/opportunities.controller.ts) · [src/config/trust-proxy.config.ts](../src/config/trust-proxy.config.ts)
- [src/opportunities/opportunities.controller.spec.ts](../src/opportunities/opportunities.controller.spec.ts) · [src/config/trust-proxy.config.spec.ts](../src/config/trust-proxy.config.spec.ts)
- [Data flow and classification](runbook-04-data-classification.md)
