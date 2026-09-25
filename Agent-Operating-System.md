# Agent Operating System

Nakatomi is the **business-state layer** for autonomous workforces — not an orchestrator, not agent runtime memory.

Canonical thesis: [docs/AGENT-OS.md](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/docs/AGENT-OS.md)

---

## Guardrail

> **Never make Nakatomi know how an agent got its assignment.**  
> Make Nakatomi exceptionally good at **what changed**, **why**, **who did it**, and **what the next agent needs**.

Orchestrators (Paperclip, custom, none) own scheduling and org charts. Runtimes (Claude Code, Cursor, Hermes, …) own reasoning. Nakatomi owns **structured truth**.

---

## Three layers

| Layer | Owns | Nakatomi? |
| --- | --- | --- |
| **Orchestration** (optional) | Who works, budgets, wake schedules | No — [ORCHESTRATORS guide](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/docs/integrations/ORCHESTRATORS.md) |
| **Agent runtime** | Conversation, tools, web search | No |
| **Business state** | CRM + timeline + approvals + compounds | **Yes** |

---

## Shipped compounds (P5 — v1.0.x)

| Capability | REST | MCP | Purpose |
| --- | --- | --- | --- |
| **Entity bundle** | `GET /agent/entity-context` | `entity_context` | One-shot takeover: entity, related rows, graph slice, timeline, tasks, approvals |
| **Actor labels** | Timeline fields | `timeline` | Resolve API key → human-readable agent name |
| **Activity** | `GET /agent/activity` | `agent_activity` | Aggregates since timestamp |
| **Forensics** | `GET /agent/explain-change` | `explain_change` | Timeline + audit + approval pointers |
| **Handoff** | `POST /agent/handoff` | — | Structured packet + embedded context snapshot |
| **Roster** | `GET /agent/agents` | `list_agents` | Keys + roles + external id map |

Workforce keys: [AGENT-WORKFORCE-KEYS.md](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/docs/AGENT-WORKFORCE-KEYS.md)

---

## Takeover ritual (P5.7)

1. Agent A writes durable state (deals, notes, `memory_link`, timeline).
2. Stop sessions.
3. Agent B (empty chat) calls `entity_context("company", "Acme Corp")` or REST equivalent.

Script: [WORKFORCE-DEMO.md](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/docs/demos/WORKFORCE-DEMO.md) · [[Workforce-and-Demos]]

---

## HITL vs decision boundaries

| Mechanism | Question | Status |
| --- | --- | --- |
| **ApprovalRequest** | May I **do** this action? (`send_email`, `deal.won`, …) | Shipped |
| **Decision boundary (P5.8)** | What is **true** when agents disagree or data is ambiguous? | Roadmap |

Example: task *"Human decision: Brightfield real account vs seed?"* on the [[Dashboard]] — uncertainty as **work**, not silent field updates.

Agents must not convert unresolved uncertainty into asserted CRM truth without a recorded human decision (future primitive).

---

## Memory in the Agent OS model

```text
        Nakatomi (structured truth)
              │
    timeline · graph · deals
              │
         MemoryLink rows
              │
              ▼
     Supermemory / DocDeploy / GBrain
        (semantic recall)
```

- **Nakatomi → "What is true?"**
- **External memory → "What context helps recall?"**

See **[[Memory-Connectors]]** and the Memory tab screenshots in **[[Dashboard]]**.

---

## Interoperability (P6)

Paperclip is a **reference** orchestrator, not a dependency: [PAPERCLIP.md](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/docs/integrations/PAPERCLIP.md)

Per-agent MCP URLs + scoped keys; Nakatomi remains source of truth for pipeline numbers and audit.

---

## Recovery

Mis-written state: [AGENTLAB-RECOVERY.md](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/docs/AGENTLAB-RECOVERY.md) — stop key, `explain_change`, `entity_as_of`, PATCH correction, dead-letter replay.

---

## What we will not build

- Orchestrator replacement (org chart, assignment engine in core)
- Nakatomi-native vector DB as product centerpiece
- Workforce analytics dashboard (`agent_activity` is facts-only)
- MCP tool per REST route

Track delivery: [ROADMAP.md P5/P6](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/ROADMAP.md)
