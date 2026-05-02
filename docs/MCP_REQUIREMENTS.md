# MCP Requirements

## Shopify

Used for:

- Product creation and updates.
- Collections.
- Inventory and variants.
- Order history.
- Customer history.
- Storefront/product page context.

Minimum required before product execution:

- Product read/write.
- Inventory read/write.
- Collection read/write.
- Order read for business context.

Implementation note:

- Prefer the owned local MCP server documented in `docs/SHOPIFY_MCP_SETUP.md`.
- Use named configs per store, such as `shopify-mystore` and `shopify-friendstore`.
- Keep the exposed Shopify tool list small. Start from `config/shopify-tool-allowlist.md`.

## Razorpay

Used for:

- Payment success and failure.
- Payment gateway fees.
- Refunds.
- Payment method performance.

Minimum required before profit monitoring:

- Payment read.
- Refund read.
- Settlement/fee read if available.

## Meta Ads

Used for:

- Competitor/ad library research if supported.
- Campaign creation.
- Ad set and ad creation.
- Performance monitoring.
- Pausing and budget allocation within approved constraints.

Minimum required before ad execution:

- Campaign read/write.
- Ad account read.
- Insights read.

## Creative Tools

Used for:

- Product image variations.
- Reel/video scripts.
- Creative edits.
- Static ad concepts.

Rule:

Use owner-provided assets first. Generate from scratch only when approved.
