# Data Contract

This document defines which files are client-owned and which files are system-owned.

## Client Layer

These contain business-specific data and should not be overwritten by system updates.

| File or Folder | Purpose |
|---|---|
| `config/client.yml` | Client identity, limits, approvals, brand rules |
| `data/business-context.md` | Store summary, ICP, positioning, historical insights |
| `data/products.md` | Product catalog notes and launch candidates |
| `data/customer-language.md` | Reviews, support phrases, objections, testimonials |
| `data/offer-history.md` | Past offers, discounts, bundles, outcomes |
| `data/mcp-connections.md` | Connection status and required scopes |
| `data/campaign-states.md` | Current campaign state, CPA, approvals, open items |
| `sessions/*` | Campaign sessions, approvals, execution logs |
| `reports/*` | Profit, launch, and performance reports |
| `output/*` | Generated assets, briefs, scripts, exports |

## System Layer

These contain reusable logic and may be updated as the system improves.

| File or Folder | Purpose |
|---|---|
| `.claude/skills/profit-ops/SKILL.md` | Main command router |
| `AGENTS.md` | Codex-facing instructions |
| `CLAUDE.md` | Agent behavior and routing |
| `modes/*` | Task-specific workflows |
| `agents/*` | Specialist agent definitions |
| `playbooks/*` | Offer, creative, finance, and growth methods |
| `templates/*` | Intake and report templates |
| `docs/*` | Architecture and setup docs |

## The Rule

Client layer files are business memory. Do not overwrite them during updates.

System layer files are operating logic. They can be versioned and improved.
