# Trace Protocol

This is a lightweight audit discipline for Profit Ops.

It is not a JSON log, dashboard, or hidden reasoning dump. It is a short owner-readable summary that explains what influenced an agent's recommendation or action.

## When To Use

Include an audit trace before every major:

- recommendation
- product update
- offer proposal
- financial decision
- ad launch plan
- campaign pause/scale decision
- report conclusion

## Audit Trace Format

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

## What Belongs Here

Use concise, verifiable summaries:

- "Used `data/customer-language.md` and `playbooks/offer-engineering.md`."
- "Applied rule: discounts require approval."
- "Assumption: product is positioned as mid-premium because no brand positioning file exists."
- "Approval needed before publishing bundle price."

## What Does Not Belong Here

Do not include hidden chain-of-thought or long internal deliberation.

Do not invent data sources.

Do not claim MCP data was used unless it was actually fetched or already present in the session files.

## Why This Exists

When feedback is bad, the owner should be able to trace:

- which context caused the output
- which prompt, mode, agent, or playbook needs correction
- whether the issue came from missing data, bad assumptions, weak rules, or an MCP failure

