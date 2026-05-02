# Mode: Onboard

Purpose: connect required MCPs and build the business memory before execution.

## Required Steps

1. Ask what the owner wants to do first: product launch, ads, reporting, or full setup.
2. Identify required MCPs for that goal.
3. Run the Verify MCPs sequence below for Shopify, Razorpay, Meta Ads, creative tools, and analytics.
4. If an MCP is missing, ask the owner to connect it and explain the required scope.
5. Once connected, extract first-party business data.
6. Save a summary to `data/business-context.md`.
7. Save connection status to `data/mcp-connections.md`.
8. Ask the owner to confirm the extracted business summary.

## Verify MCPs

Do not leave connection status as "Unknown" once onboarding begins.

For each MCP required by the owner's task, attempt the smallest safe read operation available:

| MCP | Minimal Probe | Pass Condition |
|---|---|---|
| Shopify | Fetch store metadata or one product | Read succeeds and store identity is clear |
| Razorpay | Fetch one recent payment, settlement, or account metadata | Read succeeds and account identity is clear |
| Meta Ads | Fetch ad account metadata or one campaign list page | Read succeeds and ad account identity is clear |
| Creative tools | List available models, assets, or generation capability | Tool responds and capability is clear |
| Analytics | Fetch one property/account or recent aggregate metric | Read succeeds and property identity is clear |

Record each result in `data/mcp-connections.md`:

- Status: Connected, Missing, Failed, Not Required.
- Probe attempted.
- Last checked date.
- Account/store identity if available.
- Missing scopes or error reason.

If a probe fails because the MCP is not connected, stop execution for tasks requiring that MCP and ask the owner to connect it.

## Questions To Ask

- What is the store URL and brand name?
- Which Shopify account/store should be used?
- Which Razorpay account receives payments?
- Which Meta Business/ad account should be used?
- Are there existing product photos, videos, reels, reviews, or customer testimonials?
- What actions can AI perform without approval?
- What actions must always require approval?

## Completion Output

Report:

- Connected MCPs.
- Missing MCPs.
- Data extracted.
- Any risky gaps.
- Next recommended mode.
