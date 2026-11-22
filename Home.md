# Nakatomi Wiki

**Nakatomi** is a headless, agent-native CRM: the **business-state layer** for autonomous workforces. Agents read and write structured truth over **REST**, **MCP**, **A2A**, and **ACP** — without a human product UI in the loop.

**Current release:** [v1.0.10](https://github.com/mrdulasolutions/NakatomiCRM/releases/tag/v1.0.10) · [Changelog](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/CHANGELOG.md)

---

## Start here (humans)

| Step | Page |
| --- | --- |
| 1 | **[[Quickstart]]** — Docker local stack in ~5 minutes |
| 2 | **[[Architecture]]** — how Postgres, MCP, webhooks, and memory fit together |
| 3 | **[[Dashboard]]** — sign-in, team invitations, and audit views |
| 4 | **[[Deployment]]** — Railway one-click, Docker, Fly, VPS |
| 5 | **[[Authentication]]** — API keys, scopes, OAuth |

## Start here (agents)

| Step | Page |
| --- | --- |
| 1 | [Nakatomi in 5 minutes](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/docs/5-MINUTE-AGENT.md) (repo) |
| 2 | **[[MCP-Tools]]** — curated `/mcp` surface |
| 3 | **[[REST-API]]** — OpenAPI parity |
| 4 | **[[Agent-Operating-System]]** — `entity_context`, handoffs, workforce model |
| 5 | [AgentLab](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/AgentLab.md) — production recipes |

---

## What Nakatomi is (and is not)

| Nakatomi **is** | Nakatomi **is not** |
| --- | --- |
| Structured CRM spine (contacts, companies, deals, graph, timeline) | A Attio/HubSpot UI clone |
| Agent protocols (MCP + A2A task runtime + ACP context pack) | An orchestrator (Paperclip, etc.) |
| Audit trail + scoped API keys + HITL approvals | A semantic memory engine |
| Composable with external memory (Supermemory, DocDeploy, GBrain) | A rules/BPMN workflow builder |

Design principles: [ETHOS.md](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/ETHOS.md)

---

## Agent OS at a glance (P5)

```text
Orchestrator (optional)     Agent runtimes (Claude, Cursor, …)
         │                              │
         └────────── MCP / REST / A2A ──┘
                        │
                        ▼
                 ┌──────────────┐
                 │   NAKATOMI   │
                 │ business     │
                 │ state + audit│
                 └──────┬───────┘
                        │ MemoryLink
                        ▼
              Supermemory / DocDeploy / GBrain
              (semantic recall — not source of truth)
```

**Shipped compounds:** `entity_context`, timeline `actor_label`, `agent_activity`, `explain_change`, handoffs — see **[[Agent-Operating-System]]**.

**Next (P5.8):** decision boundaries — unresolved **business-state uncertainty** (distinct from action approvals).

---

## Wiki map

### Core

- **[[Home]]** (this page)
- **[[Quickstart]]**
- **[[Architecture]]**
- **[[Agent-Operating-System]]**
- **[[Protocols-and-Discovery]]**
- **[[Dashboard]]**

### Agent surface

- **[[MCP-Tools]]**
- **[[REST-API]]**
- **[[Webhooks]]**
- **[[Agent-Patterns]]**
- **[[Workforce-and-Demos]]**

### Data & ops

- **[[Memory-Connectors]]**
- **[[Ingest]]**
- **[[Export-Import]]**
- **[[Custom-Fields]]**
- **[[Rate-Limiting]]**
- **[[Deployment]]**
- **[[Authentication]]**

### Reference

- **[[FAQ]]**
- **[[Troubleshooting]]**
- [ROADMAP.md](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/ROADMAP.md)
- [Repository](https://github.com/mrdulasolutions/NakatomiCRM)

---

## System diagram

```mermaid
%%{init: {"look": "handDrawn", "theme": "dark"}}%%
flowchart LR
    Agents[Agent hosts<br/>Claude · Cursor · ChatGPT · …] --> MCP
    Scripts[curl / CI] --> REST
    Peers[Peer agents] --> A2A

    subgraph Nakatomi[Nakatomi CRM]
        direction TB
        REST[REST + OpenAPI]
        MCP[MCP /mcp]
        A2A[/a2a/tasks]
        ACP[/acp/context]
        AgentOS[/agent/* compounds]
        Worker[Webhook worker]
        Schema[/schema · llms.txt · agent-card]
    end

    Nakatomi --> PG[(Postgres)]
    Nakatomi --> Files[(Files)]
    Nakatomi -.->|MEMORY_CONNECTORS| Mem[External memory]
    Worker -.->|signed POST| WH[Your webhooks]
```

Single Postgres is the source of truth. REST and MCP share one FastAPI process and one connection pool. Memory connectors are optional adapters; **MemoryLink** rows bridge CRM entities to external document IDs even when env connectors are off.

---

## Public demo

Production reference deploy: **https://nakatomi-production-3c7aa7a7.up.railway.app**

- Health: `/health`
- Schema: `/schema`
- MCP: `/mcp` (Bearer `nk_…`)
- Audit UI: `/dashboard` (when enabled)

One-click template: [railway.com/deploy/nakatomicrm](https://railway.com/deploy/nakatomicrm)
