# Mode: Doctor

Purpose: validate setup before execution so the owner knows what is ready, missing, or risky.

Run this at the start of every Profit Ops session and whenever readiness is uncertain.

## Checks

### 1. Config Check

Inspect:

- `config/client.yml`
- `config/client.example.yml`

Report:

- Whether `config/client.yml` exists.
- Which required fields are missing.
- Whether approval rules are defined.
- Whether financial defaults are usable.

Required fields:

- Brand name.
- Store URL.
- Shopify store/account.
- Razorpay account if payments or profit monitoring are needed.
- Meta ad account if ads are needed.
- Max daily ad spend.
- Max total test budget.
- Price/discount/budget approval rules.

### 2. Memory Check

Inspect:

- `data/business-context.md`
- `data/mcp-connections.md`
- `data/campaign-states.md`
- latest file in `sessions/`

Report:

- Whether business context has been extracted.
- Which campaigns are currently running.
- Last known CPA, target CPA, and break-even CPA if present.
- Pending approvals.
- Open follow-up items.

### 3. MCP Readiness Check

For the requested task, identify required MCPs and check `data/mcp-connections.md`.

If status is Unknown, Failed, or Missing, tell the owner exactly what to connect or verify.

If status is Connected but stale, recommend running `onboard` verification again.

### 4. Task Readiness Check

For product tasks, require:

- Shopify connected.
- Product images or owner approval to proceed without them.
- Product name, price, variants, and inventory.

For ad tasks, require:

- Meta Ads connected.
- Shopify product/page ready.
- Financial inputs complete.
- Approved budget.
- Approved offer.
- Creative assets or approval to generate.

For profit/reporting tasks, require:

- Selling price.
- COGS or landed cost.
- Shipping cost.
- Payment fee.
- Return/refund assumption.
- Razorpay or payment data if real monitoring is requested.

## Output Format

```text
Doctor Status: Ready / Partially Ready / Blocked

Ready:
- ...

Missing:
- ...

Open Items:
- ...

Recommended Next Command:
- /profit-ops ...
```

