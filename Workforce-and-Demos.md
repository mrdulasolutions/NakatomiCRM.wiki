# Workforce and Demos

How multi-agent workforces compose with Nakatomi **without** Nakatomi becoming the orchestrator.

---

## Reference orchestrator

[Paperclip integration guide](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/docs/integrations/PAPERCLIP.md) — per-agent MCP endpoints, scope matrix, Tool Gateway topology. **Reference only**; no Paperclip code in this repo.

Other patterns: [ORCHESTRATORS.md](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/docs/integrations/ORCHESTRATORS.md)

---

## Per-agent keys

Mint **separate** API keys per role (research, SDR, AE, admin):

[AGENT-WORKFORCE-KEYS.md](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/docs/AGENT-WORKFORCE-KEYS.md)

Timeline **`actor_label`** attributes events to the key's display name / `agent_role` in `ApiKey.data`.

---

## Flagship demo script (P5.7 / P6.4)

[docs/demos/WORKFORCE-DEMO.md](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/docs/demos/WORKFORCE-DEMO.md)

| Act | Agent | Nakatomi |
| --- | --- | --- |
| 1 Research | Enrich ICP accounts | Companies, notes, timeline |
| 2 SDR | Qualify | Contacts, activities, `entity_context` |
| 3 AE | Pipeline | Deals, tasks, approvals |
| 4 Takeover | **New** session, empty chat | `entity_context("company", "Acme")` |

Verify on **[[Dashboard]]** — Audit timeline + Memory links + Kanban stage.

---

## Brightfield-style ambiguity

When agents surface **conflicting or seed vs real** account reality:

- Record **open tasks** for human resolution (visible on Audit dashboard).
- Do **not** silently PATCH authoritative fields.
- Future: **P5.8 decision boundaries** (question, options, evidence, blocked work, resolution on timeline).

Distinct from **ApprovalRequest** ("may I send this email?").

---

## Cold takeover (5-minute path)

[5-MINUTE-AGENT.md §7](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/docs/5-MINUTE-AGENT.md#7-cold-takeover-p5)

```http
GET /agent/entity-context?entity_type=company&entity_ref=Acme%20Corp
Authorization: Bearer nk_...
```

---

## Recovery after agent mistakes

[AGENTLAB-RECOVERY.md](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/docs/AGENTLAB-RECOVERY.md)

Revoke key → `explain_change` → `entity_as_of` → PATCH → optional handoff.

---

## Public demo host

https://nakatomi-production-3c7aa7a7.up.railway.app — template: [RAILWAY_TEMPLATE.md](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/docs/RAILWAY_TEMPLATE.md)
