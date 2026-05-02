# Profit Ops

AI command center for ecommerce product launches.

The system is designed for this loop:

```text
Owner intent -> structured intake -> MCP context extraction -> agent routing -> constrained execution -> profit report -> owner adjustment
```

It is not just an ads launcher. It is a profit-controlled execution system for Shopify, Razorpay, Meta Ads, creative tools, and store analytics.

## What It Does

- Connects client MCP accounts before execution.
- Validates setup and MCP readiness before execution.
- Extracts business, store, product, customer, order, payment, and marketing context.
- Routes owner requests to the right specialist agent.
- Adds or updates Shopify products only after collecting required product details.
- Plans and launches Meta campaigns only after financial intake and approval boundaries.
- Generates offers, scripts, hooks, and creative briefs using structured playbooks.
- Monitors performance against break-even CPA and target profit.
- Mines past campaigns for patterns that improve future launches.
- Requires human approval for pricing, discounts, high-budget changes, claims, and policy changes.

## Main Command

Use the `profit-ops` skill:

```text
/profit-ops
/profit-ops doctor
/profit-ops onboard
/profit-ops product
/profit-ops ads
/profit-ops report
/profit-ops strategy
/profit-ops patterns
```

Or describe the owner intent naturally:

```text
"Add this new jeans product to Shopify."
"Run ads for this new product."
"Create offers and scripts for this launch."
"Why are purchases not profitable?"
```

## Core Principle

Do not build an AI that runs ads.

Build an AI that refuses to lose money.
