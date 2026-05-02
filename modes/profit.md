# Mode: Profit

Purpose: calculate break-even CPA, target CPA, and campaign guardrails.

## Required Inputs

- Selling price.
- Product cost or landed cost.
- Shipping cost.
- Payment gateway fee.
- Packaging cost if available.
- Return/refund rate.
- Target profit per order.
- Ad budget.

## Calculations

```text
Gross margin before ads = selling price - COGS - shipping - payment fees - packaging

Return-adjusted margin = gross margin before ads - expected return/refund cost

Break-even CPA = return-adjusted margin

Target CPA = return-adjusted margin - target profit per order

Profit per order = selling price - COGS - shipping - fees - packaging - expected return cost - CPA
```

## Decision Output

Always report:

- Break-even CPA.
- Target CPA.
- Minimum acceptable ROAS.
- Profit per order at expected CPA.
- Max test spend before killing an ad set.
- Whether the campaign is financially viable.

## Guardrail

If target CPA is unrealistic, recommend:

- Increase AOV through bundles.
- Improve conversion rate.
- Raise price with stronger value framing.
- Reduce shipping/payment/return cost.
- Delay ads until economics improve.

