# Architecture

## System Overview

```text
Owner chat in Codex
        |
        v
profit-ops router skill
        |
        v
doctor setup validation + session memory load
        |
        v
MCP onboarding + business context extraction
        |
        v
Session-based orchestration
        |
        +--> Product Agent -> Shopify MCP
        +--> Financial Agent -> profit guardrails
        +--> Offer Agent -> offers, hooks, scripts
        +--> Media Buyer Agent -> Meta Ads MCP
        +--> Reporting Agent -> reports and next actions
        |
        v
Monitor loop -> profit report -> owner approval/adjustment
```

## Data Flow

```text
Shopify orders/products/customers
Razorpay payments/refunds/fees
Meta campaigns/ads/performance
Creative assets
Owner inputs
        |
        v
data/business-context.md
data/customer-language.md
data/offer-history.md
data/campaign-states.md
sessions/*
reports/*
```

## Startup Flow

Every run starts with:

```text
doctor -> load business context -> load campaign states -> load latest session -> surface open items
```

This prevents cold starts and makes approvals, active campaigns, and missing MCPs visible before the agent acts.

## Core Design Choice

The AI does not replace the owner.

The AI executes inside constraints, asks structured questions, and protects profitability.

## Why This Wins

Most systems automate tasks.

This system automates the operating loop:

```text
intent -> context -> financial guardrails -> execution -> measurement -> learning
```
