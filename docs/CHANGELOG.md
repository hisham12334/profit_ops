# Prompt Change Log

Track changes to Profit Ops prompts, modes, playbooks, and operating rules.

Use this when owner feedback reveals that the system gave a weak recommendation, missed context, routed incorrectly, or applied the wrong rule.

## Format

```md
## YYYY-MM-DD

Problem:

Cause:

Change:

Files changed:

Expected effect:
```

## 2026-05-02

Problem:
Profit Ops had Shopify MCP requirements but no concrete local ownership plan, store-switching config, or reduced Shopify tool surface.

Cause:
The default Shopify MCP package exposes 70+ tools, which is too broad for product launch workflows and can confuse agent routing.

Change:
Vendored `@ajackus/shopify-mcp-server@1.1.0` locally from npm because the GitHub repository URL returned "Repository not found"; added a `SHOPIFY_TOOL_ALLOWLIST` gate to the local build; added setup docs, MCP config examples, and a Shopify tool allowlist file.

Files changed:
- `mcp-servers/shopify-mcp-server/build/index.js`
- `docs/SHOPIFY_MCP_SETUP.md`
- `docs/MCP_REQUIREMENTS.md`
- `config/mcp.example.json`
- `config/shopify-tool-allowlist.md`
- `CLAUDE.md`
- `.gitignore`

Expected effect:
Profit Ops can run an owned local Shopify MCP server per store while exposing only the tools needed for product launch, store context, inventory, customers, orders, and analytics.

Note:
`npm install --omit=dev` completed for the vendored Shopify MCP server and reported 2 moderate upstream vulnerabilities. Do not run a forced audit fix without testing because it may introduce breaking dependency changes.

## 2026-05-02

Problem:
The system had no lightweight audit discipline for tracing bad recommendations back to the prompt, mode, playbook, or missing context that caused them.

Cause:
Modes produced recommendations and reports without a required owner-readable trace of context, rules, assumptions, and approval gates.

Change:
Added `docs/TRACE_PROTOCOL.md`, added audit trace discipline to shared mode rules, updated the session template, and updated report mode to explain why recommendations were made.

Files changed:
- `docs/TRACE_PROTOCOL.md`
- `docs/CHANGELOG.md`
- `modes/_shared.md`
- `templates/session.md`
- `modes/report.md`

Expected effect:
Future bad feedback can be traced to the files, MCP data, assumptions, or rules that influenced the output, without building premature dashboard infrastructure.
