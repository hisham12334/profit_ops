# Setup

## 1. Configure Client

Copy:

```text
config/client.example.yml -> config/client.yml
```

Fill brand, account, approval, and financial defaults.

## 2. Connect MCPs

Required MCPs depend on the task.

Recommended:

- Shopify
- Razorpay
- Meta Ads
- Creative generation/editing
- Analytics

## 3. Run Doctor

Validate setup first:

```text
/profit-ops doctor
```

The agent will report missing config, stale MCP status, open approvals, and active campaign state.

## 4. Run Onboarding

```text
/profit-ops onboard
```

The agent will:

- Verify MCP connections with minimal read probes.
- Extract store data.
- Summarize business context.
- Ask the owner to confirm.

## 5. Start a Workflow

Examples:

```text
/profit-ops product
/profit-ops ads
/profit-ops strategy
```
