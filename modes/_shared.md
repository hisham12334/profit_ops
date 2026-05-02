# Shared Operating Rules

## First Response Pattern

When the owner gives a request:

1. Restate the goal briefly.
2. Identify which MCPs are required.
3. Check whether required data is already available.
4. Ask only the missing questions needed to proceed safely.
5. Explain what will require approval.

## Approval Classes

### AI Can Execute Within Approved Bounds

- Draft product page copy.
- Create Shopify product after required product inputs are confirmed.
- Generate creative briefs and scripts.
- Create ad test structures within approved budget.
- Pause campaigns that violate approved loss rules.
- Produce reports and recommendations.

### Approval Required

- Price changes.
- Discounts or bundle pricing.
- Budget increases.
- Refund, return, warranty, or delivery promises.
- Public claims that could create legal or brand risk.
- Publishing ads if final campaign preview has not been approved.

## Audit Trace Discipline

Before every major recommendation or action, include a short owner-readable audit trace.

Use this format:

```text
Audit Trace
- Owner intent:
- Mode/agent used:
- Files/context loaded:
- MCP data used:
- Rules/playbooks applied:
- Assumptions:
- Approval gates:
- Risk level:
```

Rules:

- Keep the trace concise.
- State only context that was actually used.
- Mark assumptions clearly.
- Do not include hidden chain-of-thought.
- If bad feedback arrives, use the trace to identify which prompt, mode, playbook, MCP data, or missing context caused the issue.
- Record meaningful prompt or rule changes in `docs/CHANGELOG.md`.

## Business Context Extraction

During onboarding, extract:

- Product catalog.
- Past order history.
- Top products by revenue, units, margin if available.
- Customer cohorts by city, state, source, repeat rate.
- Reviews, support objections, refund reasons.
- Payment success/failure rates.
- Shipping and return patterns.
- Past campaign performance if available.
- Current storefront trust elements and conversion friction.

## Session Records

Every meaningful workflow should create or update a session in `sessions/`.

Session record should include:

- Owner request.
- Required MCPs.
- Inputs collected.
- Approvals received.
- Actions taken.
- Outputs created.
- Metrics observed.
- Audit trace.
- Recommended next action.
