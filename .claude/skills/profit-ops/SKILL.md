---
name: profit-ops
description: Ecommerce profit command center -- connect MCPs, launch products, create offers, run ads, monitor profitable growth
user_invocable: true
args: mode
argument-hint: "[doctor | onboard | product | ads | offer | profit | report | strategy | monitor | patterns]"
---

# profit-ops -- Router

## Mode Routing

Determine the mode from `{{mode}}` or the owner's natural language intent.

| Input | Mode |
|---|---|
| empty / no args | `discovery` |
| doctor, validate setup, health check, readiness, what is missing | `doctor` |
| connect accounts, setup client, extract store data | `onboard` |
| add product, update product, inventory, size, variant, collection | `product` |
| run ads, launch campaign, Meta, creative testing, scale campaign | `ads` |
| offer, discount, bundle, hook, script, angle | `offer` |
| margin, CPA, ROAS, break-even, profit | `profit` |
| performance, report, what happened, why not profitable | `report` |
| growth plan, launch plan, market strategy | `strategy` |
| watch campaign, daily monitoring, pause losers | `monitor` |
| patterns, learnings, what worked, winning angles, offer history | `patterns` |

If intent touches multiple modes, run in this order:

1. `doctor` at session start or when readiness is uncertain.
2. `onboard` if MCP or business context is missing.
3. `patterns` if past learnings are needed.
4. `profit` if financial boundaries are missing.
5. `offer` if the offer or positioning is unclear.
6. `product` for Shopify/product execution.
7. `ads` for campaign execution.
8. `monitor` and `report` after launch.

## Discovery Mode

Show this menu:

```text
profit-ops -- Command Center

Available commands:
  /profit-ops doctor    -> validate setup, config, MCP readiness, and open session items
  /profit-ops onboard   -> connect MCPs and extract store context
  /profit-ops product   -> add/update Shopify products with structured intake
  /profit-ops offer     -> create bundles, hooks, scripts, and launch offers
  /profit-ops profit    -> calculate break-even CPA, target CPA, and guardrails
  /profit-ops ads       -> prepare and launch Meta campaign tests
  /profit-ops monitor   -> watch CPA, spend, payment success, and profit
  /profit-ops report    -> summarize performance and next actions
  /profit-ops strategy  -> build a launch or growth plan
  /profit-ops patterns  -> mine past offers, sessions, creatives, and CPA trends
```

## Required Context Loading

For every mode, read:

- `CLAUDE.md`
- `modes/_shared.md`
- the selected `modes/{mode}.md`

When offer or script work is involved, also read:

- `playbooks/offer-engineering.md`
- `playbooks/creative-testing.md`

When campaign launch or monitoring is involved, also read:

- `playbooks/profit-control.md`
- `playbooks/meta-campaign-rules.md`

Execute the selected mode instructions.
