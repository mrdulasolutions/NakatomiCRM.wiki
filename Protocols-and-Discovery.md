# Protocols and Discovery

Nakatomi speaks four complementary surfaces. **No protocol-only features** — everything is also on REST.

Deep docs in repo: [MCP.md](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/docs/MCP.md) · [A2A.md](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/docs/A2A.md) · [ACP.md](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/docs/ACP.md) · [PROTOCOL_SLA.md](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/docs/PROTOCOL_SLA.md)

---

## At a glance

| Protocol | Path / entry | Agent question |
| --- | --- | --- |
| **REST** | OpenAPI `/docs` | Scripting, parity, non-MCP clients |
| **MCP** | `/mcp` streamable HTTP | "What tools can I call right now?" |
| **A2A** | `/.well-known/agent-card.json`, `/a2a/tasks` | "Delegate work to / from peer agents" |
| **ACP** | `/acp/context` | "Load session context before I act" |

---

## Discovery cluster

| URL | Content |
| --- | --- |
| `GET /schema` | Entities, events, protocol SLA, **`mcp_tools`** manifest (v1.1+) |
| `GET /discovery` | Index of links |
| `GET /llms.txt` | LLM-oriented site map |
| `GET /.well-known/agent.json` | A2A agent card (legacy alias) |
| `GET /.well-known/agent-card.json` | Dynamic card + skills |

Authenticated card includes extended Nakatomi hints.

---

## MCP design rules

1. **Curated tools** — compound helpers (`entity_context`, `upsert_account_map`, `morning_briefing`, …).
2. **Resource templates** (v1.0.10+): `crm://contact/{id}`, `crm://deal/{id}`, `crm://company/{id}`.
3. **Scopes** enforced per tool — errors include remediation text.
4. **OAuth 2.1** on `/mcp` with `nk_…` API keys as bearer tokens.

Tool catalog: **[[MCP-Tools]]** · parity matrix: [MCP_PARITY.md](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/docs/MCP_PARITY.md)

---

## A2A task runtime

Tasks map to CRM work (optional linked `Task` / `ApprovalRequest`). Lifecycle: submitted → working → input_required → completed / failed / canceled.

HITL: `input-required` + approval policies can pause tasks until a human decides.

---

## ACP context pack

- Full or partial: `GET /acp/context?sections=…`
- **ETag** / `If-None-Match` → 304
- MCP: `load_context`

Boot pattern: `load_context` → work → `morning_briefing`.

---

## Versioning

SemVer on app (`/health`, `/schema`). MCP tool schema version in `/schema` → `mcp_tools.schema_version`. Breaking protocol changes require sunset notice — see PROTOCOL SLA.

Operator CLI:

```bash
python -m app version
python -m app protocols
```

---

## Agent OS REST prefix

| Route | Role |
| --- | --- |
| `/agent/entity-context` | Takeover bundle |
| `/agent/activity` | Since-filtered aggregates |
| `/agent/explain-change` | Forensics |
| `/agent/handoff` | Handoff + snapshot |
| `/agent/agents` | Key roster |

See **[[Agent-Operating-System]]**.
