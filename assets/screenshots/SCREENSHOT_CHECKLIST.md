# Screenshot Checklist

All screenshots are captured from a locally running build: the FastAPI backend plus the production Next.js build, logged in as an admin. Live monitoring targets, including one intentionally failing HTTP service, generate a real incident. Agents, clients and policy evaluations are created through the public API, so every number shown comes from the platform itself.

## In the README

| File | Page | Status |
|---|---|---|
| `hero.png` | Marketing landing page | Done |
| `dashboard-overview.png` | `/dashboard`: health, live metrics, active incidents, activity feed | Done |
| `incidents.png` | `/incidents`: incident list with severity, client assignment and actions | Done |
| `mission-control.png` | `/mission-control`: tracked AI executions (policy checks) | Done |
| `ai-workforce.png` | `/workforce`: registered agents with trust score, success rate and cost | Done |
| `ai-chat.png` | `/ai`: AI workspace (chat, tools, runbooks, policies) | Done |
| `infrastructure.png` | `/infrastructure`: host CPU, memory, disk, network and system info | Done |
| `clients.png` | `/clients`: MSP client workspaces | Done |
| `integrations.png` | `/integrations`: AI providers and integration status | Done |
| `mcp-tools.png` | `/mcp`: tools exposed over the MCP server | Done |
| `audit-log.png` | `/audit`: chronological audit trail | Done |
| `login.png` | `/login` | Done |

## Still to capture

| Suggested file | What it needs |
|---|---|
| `containers.png` | A host with Docker running and a few containers (the screenshot environment had no Docker) |
| `grafana-dashboard.png` | The `grafana/` Prometheus + Grafana stack running |
| `ai-chat-answer.png` | An LLM provider key configured, then a completed AI investigation |

## Guidelines

1. 1440×900 viewport, captured at 2× and saved at 1600 px wide.
2. No browser chrome, dev tools or extensions.
3. Use realistic data; never real customer names, hosts or credentials.
4. kebab-case file names, stored in `assets/screenshots/`.
