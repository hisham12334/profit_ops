# Profit Ops for Codex

Read `CLAUDE.md` for routing, guardrails, and business rules. They apply equally to Codex.

Key points:

- Run the `doctor` mode logic at session start before task execution.
- Read recent session state and campaign state before making recommendations.
- Always run MCP onboarding before store execution if account connection status is unknown.
- Always extract first-party business context before competitor inspiration.
- Never change price, discount, refund policy, delivery promise, or brand claim without explicit owner approval.
- Never launch ads before calculating break-even CPA and target CPA.
- Use the existing modes, agents, playbooks, templates, and session flow. Do not create parallel logic.
- Store client-specific data in `config/client.example.yml` copied to `config/client.yml`, `data/`, and `sessions/`.
- Keep execution logs and reports inside `sessions/`, `reports/`, and `output/`.
