<div align="center">
  <img src="assets/screenshots/hero.png" alt="AegisNex: your infrastructure, autonomously operated" width="860">

  <h1>AegisNex</h1>

  <p><strong>A self-hosted AI operations platform that monitors infrastructure, turns failures into incidents, and lets AI agents investigate and fix them, with policy gates and a full audit trail.</strong></p>

  <p>
    <a href="https://github.com/sultan9723/AegisNex/actions/workflows/ci.yml"><img src="https://github.com/sultan9723/AegisNex/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
    <img src="https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white" alt="Python 3.11+">
    <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" alt="FastAPI">
    <img src="https://img.shields.io/badge/LangGraph-1C3C3C?logo=langchain&logoColor=white" alt="LangGraph">
    <img src="https://img.shields.io/badge/Next.js_16-000000?logo=next.js&logoColor=white" alt="Next.js 16">
    <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
    <img src="https://img.shields.io/badge/tests-688_passing-2ea44f" alt="688 tests passing">
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT licence"></a>
  </p>

  <p>
    <a href="#screenshots">Screenshots</a> ·
    <a href="#how-it-works">How it works</a> ·
    <a href="#architecture">Architecture</a> ·
    <a href="#quick-start">Quick start</a> ·
    <a href="#engineering-highlights">Engineering</a> ·
    <a href="docs/">Docs</a>
  </p>
</div>

---

## Overview

Monitoring tools tell you **that** something broke. An engineer still has to work out why, decide what to do, and do it, often at 3 a.m.

AegisNex closes that loop. It continuously checks hosts, containers and endpoints, records each failure as an incident, and hands it to a team of AI agents. The agents investigate using live telemetry, propose a fix, and either carry it out or queue it for human approval, depending on the risk. Every step is recorded with the reasoning and evidence behind it.

It is built as a **multi-tenant platform** for MSP-style operations teams: one deployment serves many client organisations, with role-based access, SSO, API keys and per-client audit trails. For local use it runs as a single process on one SQLite file.

| | |
|---|---|
| **Backend** | ~46k lines of Python · 263 REST endpoints · 6 WebSocket streams |
| **Frontend** | ~18k lines of TypeScript · 22 Next.js pages |
| **AI** | 15-node LangGraph workflow · 5 LLM providers · supervisor + 7 domain agents |
| **Quality** | 688 automated tests · Ruff lint + format · CI on every push |

---

## Screenshots

All screenshots below come from a local build of this repository with live monitoring targets. One target is a deliberately failing service, and the incident it produces is real.

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/dashboard-overview.png" alt="Command Center dashboard"><br><sub><b>Command Center:</b> live host health, active incidents and activity feed</sub></td>
    <td width="50%"><img src="assets/screenshots/incidents.png" alt="Incidents"><br><sub><b>Incidents:</b> a failing HTTP target becomes a high-severity incident assigned to a client</sub></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/ai-workforce.png" alt="AI Workforce"><br><sub><b>AI Workforce:</b> agents with lifecycle state, trust score, success rate and cost</sub></td>
    <td><img src="assets/screenshots/mission-control.png" alt="Mission Control"><br><sub><b>Mission Control:</b> every AI request tracked as a replayable execution</sub></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/ai-chat.png" alt="AI Workspace"><br><sub><b>AI Workspace:</b> ask questions about your infrastructure; tools, runbooks and policies in one place</sub></td>
    <td><img src="assets/screenshots/infrastructure.png" alt="Infrastructure"><br><sub><b>Infrastructure:</b> CPU, memory, disk, network and system details</sub></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/clients.png" alt="Clients"><br><sub><b>Clients:</b> multi-tenant workspaces with per-client incidents and evidence</sub></td>
    <td><img src="assets/screenshots/mcp-tools.png" alt="MCP tools"><br><sub><b>MCP server:</b> platform tools exposed to external AI clients such as Claude Desktop</sub></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/integrations.png" alt="Integrations"><br><sub><b>Integrations:</b> LLM providers and connectors with live configuration status</sub></td>
    <td><img src="assets/screenshots/audit-log.png" alt="Audit log"><br><sub><b>Audit log:</b> every check, login and state change, in order</sub></td>
  </tr>
</table>

---

## How it works

```mermaid
flowchart LR
    D[Detect<br/><sub>host, container, HTTP,<br/>TCP, SSL, DNS checks</sub>] --> I[Incident<br/><sub>severity, type,<br/>client, timeline</sub>]
    I --> A[Investigate<br/><sub>AI agents use live<br/>telemetry + RAG</sub>]
    A --> P{Policy and<br/>risk gate}
    P -->|Safe| X[Auto-remediate<br/><sub>restart, re-check,<br/>retry notification</sub>]
    P -->|Approval required| Q[Human approval<br/>queue]
    P -->|Forbidden| B[Blocked<br/>and logged]
    Q --> X
    X --> E[Explain and audit<br/><sub>rationale, evidence,<br/>execution record</sub>]
    B --> E
```

1. **Detect.** Monitors check host resources (`psutil`), Docker containers, and HTTP, TCP, SSL and DNS targets on a schedule.
2. **Create an incident.** Failures become structured incidents with severity, type, client and a status lifecycle (open → acknowledged → resolved).
3. **Investigate.** A LangGraph workflow plans the investigation, calls tools against the live system, checks its own result and corrects itself, drawing on a RAG index of past incidents, audit logs and runbooks.
4. **Check policy.** Before anything runs, every action is risk-scored and classified as **safe**, **approval required** or **forbidden**. Unregistered agents are denied by default.
5. **Act.** Safe actions (such as restarting a container within cooldown and retry limits) run automatically. Riskier ones wait in the approval queue.
6. **Explain.** Each action stores its rationale, evidence and a Mission Control execution record that can be replayed later.

---

## Architecture

```mermaid
flowchart TB
    subgraph Clients["Interfaces"]
        UI["Next.js 16 dashboard<br/>(22 pages, WebSockets)"]
        CLI["CLI<br/>entrypoint.py"]
        MCPC["External AI clients<br/>(MCP)"]
    end

    subgraph API["FastAPI application"]
        AUTH["Auth and RBAC<br/>JWT, SSO/OIDC, API keys, rate limits"]
        ROUTES["263 REST endpoints<br/>6 WebSocket streams"]
        MCPS["MCP server"]
    end

    subgraph AI["AI layer"]
        GRAPH["LangGraph engine<br/>planner, tool router, verifier,<br/>self-corrector, goal evaluator, ..."]
        AGENTS["Supervisor + 7 domain agents<br/>infra, docker, monitoring, incident,<br/>reporting, knowledge, compliance"]
        GOV["Governance<br/>risk scoring, policies, approvals,<br/>anomaly detection"]
        ROUTER["CommandMesh model routing<br/>cheap / medium / frontier tiers"]
        LLM["OpenAI · Anthropic · Gemini ·<br/>Azure OpenAI · Ollama"]
    end

    subgraph Ops["Operations layer"]
        MON["Monitors<br/>host, Docker, HTTP, TCP, SSL, DNS"]
        INC["Incidents and notifications<br/>Slack, Discord, email"]
        HEAL["Guardian and self-healing"]
        COMP["Compliance engine<br/>ISO 27001, SOC 2, NIST CSF, CIS, OWASP ASVS"]
        INT["11 integrations<br/>GitHub, Jira, ServiceNow, Kubernetes, ..."]
    end

    DB[("SQLite or PostgreSQL<br/>multi-tenant, Alembic migrations")]
    OBS["Prometheus /metrics<br/>Grafana dashboards<br/>OpenTelemetry"]

    UI --> AUTH
    CLI --> ROUTES
    MCPC --> MCPS
    AUTH --> ROUTES
    ROUTES --> GRAPH
    ROUTES --> MON
    MCPS --> MON
    GRAPH --> AGENTS
    AGENTS --> GOV
    GRAPH --> ROUTER --> LLM
    GOV --> HEAL
    MON --> INC
    INC --> GRAPH
    ROUTES --> COMP
    ROUTES --> INT
    ROUTES --> DB
    MON --> OBS
```

More detail: [Architecture](docs/ARCHITECTURE.md) · [AI architecture](docs/AI_ARCHITECTURE.md) · [Agent reference](docs/AGENT_REFERENCE.md) · [Database schema](docs/DATABASE_SCHEMA.md) · [API reference](docs/API_REFERENCE.md)

---

## Features

**Monitoring and incidents**
- Host CPU, memory, disk and network; Docker container health; HTTP, TCP, SSL-expiry and DNS checks
- Incident lifecycle with severity, client assignment, acknowledge / resolve / reopen
- Incident notifications to Slack, Discord and email (SMTP); Microsoft Teams and PagerDuty through the integrations layer
- Prometheus `/metrics` endpoint, with Grafana dashboards in [`grafana/`](grafana/)

**AI operations**
- 15-node LangGraph workflow: planning, tool routing, verification, reflection, self-correction, goal evaluation, risk assessment, policy checks, runbook execution and parallel supervision
- Supervisor agent coordinating 7 domain agents that can be dispatched individually, fanned out in parallel, or set to collaborate
- AI Workforce: agent versions, prompts, permissions, knowledge sources, trust scores and daily/monthly budgets
- Cost-aware routing (CommandMesh), which scores each request's complexity and sends it to a cheap, medium or frontier model tier
- RAG over uploaded documents, incidents, audit logs and runbooks
- Runbook engine with parallel steps, conditions, retries and approval gates

**Governance and safety**
- Per-tool risk scoring with configurable auto-execute thresholds
- Policy engine (for example "no production restarts during business hours")
- Human-in-the-loop approval queue and a full action audit trail
- A machine-generated explanation and evidence trail for every autonomous action

**Platform**
- Multi-tenancy: organisations → teams → projects, plus an MSP **Clients** workspace
- JWT authentication, role-based access, SSO (OIDC), API keys, login rate limiting
- A read-only **demo login** for safely showing a production deployment
- Built-in **MCP server**, so AI assistants such as Claude Desktop can query the platform directly
- Compliance assessments for ISO 27001, SOC 2, NIST CSF, CIS Controls and OWASP ASVS (171 controls in total)
- 11 integrations: GitHub, GitLab, Jira, ServiceNow, Slack, Teams, PagerDuty, Discord, Kubernetes, Prometheus, Grafana
- Dockerised Nmap and Nuclei scanners in [`modules/`](modules/)

---

## Quick start

**Requirements:** Python 3.11+, Node.js 20+. Docker is optional.

### 1. Backend

```bash
git clone https://github.com/sultan9723/AegisNex.git
cd AegisNex
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

export AEGISNEX_JWT_SECRET=$(python -c "import secrets; print(secrets.token_hex(32))")
export AEGISNEX_BOOTSTRAP_ADMIN_PASSWORD='choose-a-strong-password'   # creates the "admin" user on first start

uvicorn src.dashboard:app --reload --port 8000
```

The database is created on first start. API docs are at http://localhost:8000/docs.

`python scripts/generate_secrets.py` prints suitable values for every secret. It never writes them to disk.

### 2. Frontend

```bash
cd frontend
npm install
BACKEND_INTERNAL_URL=http://localhost:8000 npm run dev
```

Open http://localhost:3000 and sign in as `admin` with the password you set.

### 3. Optional extras

| What | How |
|---|---|
| AI features | Set `AEGIS_AI_PROVIDER` (`openai`, `anthropic`, `gemini`, `azure`, `ollama`) and that provider's key, e.g. `OPENAI_API_KEY` |
| PostgreSQL | `AEGISNEX_DATABASE_URL=postgresql://...` |
| Demo login | `AEGISNEX_DEMO_ENABLED=true` and `AEGISNEX_DEMO_PASSWORD=...` (read-only session) |
| Production stack | `docker compose -f docker-compose.production.yml up` (backend, frontend, Cloudflare Tunnel) |
| Demo environment | `docker compose -f docker-compose.demo.yml up` (nginx, redis, postgres and a deliberately failing service) |
| Grafana + Prometheus | `cd grafana && docker compose up -d` |

Full configuration reference: [Deployment guide](docs/DEPLOYMENT_GUIDE.md) · [Cloudflare Tunnel deployment](docs/CLOUDFLARE_TUNNEL_DEPLOYMENT.md) · [config.yaml](config.yaml)

### CLI

```bash
python entrypoint.py --monitor         # system resource usage
python entrypoint.py --docker          # running containers
python entrypoint.py --guardian        # autonomous remediation loop
python entrypoint.py --weekly-report   # operational report
```

---

## Engineering highlights

- **Safety before autonomy.** The AI cannot run an action without passing the risk scorer and policy engine. Unknown agents are denied by default, and anything risky waits for a person.
- **Everything is traceable.** Chats, plans, tool calls and approvals each become an execution record with evidence, so you can always answer "why did the AI do that?".
- **Built for many tenants.** Incidents, agents, governance records and evidence are scoped to an organisation, and API routes enforce role-based access.
- **Provider-agnostic AI.** One interface over five LLM providers, plus cost-tiered routing so simple questions don't pay frontier-model prices.
- **Tested and linted.** 688 tests across auth, tenancy, governance, monitoring, workflows and API routes. CI runs Ruff lint and format checks, the test suite and a production frontend build on every push.
- **Secure defaults.** Required strong JWT secret, no default credentials, a read-only demo user that can never become admin, and HTTPS redirect for production.

---

## Running the tests

```bash
pip install pytest pytest-asyncio
pytest                      # 688 passed, 5 skipped
ruff check src/ && ruff format --check src/
cd frontend && npm run lint && npm run build
```

---

## Project structure

```
AegisNex/
├── src/                    FastAPI backend
│   ├── dashboard.py        app factory and API routes
│   ├── routers/            auth and monitoring routers
│   ├── intelligence/       LangGraph engine, tools, risk, policy, RAG, memory, runbooks, LLM providers
│   ├── agents/             supervisor and domain agents
│   ├── ai_workforce.py     agent lifecycle, versions, trust scores, budgets
│   ├── mission_control.py  execution tracking and replay
│   ├── ai_governance.py    agent registry, action audit, anomaly detection
│   ├── commandmesh_routing.py  cost-tiered model routing
│   ├── guardian.py, healing.py, policy_engine.py   autonomous remediation and safety gates
│   ├── compliance/         5 compliance frameworks
│   ├── integrations/       11 provider connectors
│   ├── multitenant/        organisations, teams, projects
│   └── mcp_server.py       MCP server for external AI clients
├── frontend/               Next.js 16 + TypeScript + Tailwind dashboard
├── tests/                  688 tests
├── alembic/                database migrations
├── grafana/                Prometheus and Grafana stack
├── modules/                Dockerised Nmap and Nuclei scanners
├── docs/                   architecture, API, deployment and admin guides
└── assets/                 screenshots and architecture diagrams (draw.io)
```

---

## Documentation

| Guide | What's inside |
|---|---|
| [Architecture](docs/ARCHITECTURE.md) | System design, data flow, security model |
| [AI architecture](docs/AI_ARCHITECTURE.md) | LangGraph workflow, tool registry, providers |
| [API reference](docs/API_REFERENCE.md) | REST and WebSocket endpoints |
| [Deployment guide](docs/DEPLOYMENT_GUIDE.md) | Docker, production configuration, scaling |
| [Developer guide](docs/DEVELOPER_GUIDE.md) | Local setup, conventions, extending the platform |
| [Admin guide](docs/ADMIN_GUIDE.md) | Users, tenants, troubleshooting |
| [Roadmap](docs/ROADMAP.md) | Shipped, in progress and planned work |
| [Changelog](CHANGELOG.md) | Release history |

---

## Roadmap

- **In progress:** advanced RBAC, Helm chart, refinement of how the AI learns from past incidents
- **Next:** streaming support and semantic caching for the CommandMesh LLM proxy, tamper-evident audit records, cost-reduction benchmarks
- **Planned:** plugin SDK, Terraform provider, ML-based anomaly detection, SIEM integration

---

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Please run `ruff check`, `ruff format` and `pytest` before opening a PR.

## License

[MIT](LICENSE) © Sultan Qaiser

## Author

**Sultan Qaiser** builds AI systems for infrastructure and security operations.
[GitHub](https://github.com/sultan9723) · [LinkedIn](https://www.linkedin.com/in/sultan-qaiser-4780281b7)
