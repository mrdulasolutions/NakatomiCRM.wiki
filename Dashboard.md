# Dashboard

The **Audit dashboard** is a read-only operator UI for humans — not a CRM product surface. Agents do the work via MCP/REST; you open `/dashboard` to **verify what happened**: timeline, pipeline, webhooks, memory links, and open tasks.

Nakatomi Plaza branding (light panels, halftone skyline) matches welcome/OAuth pages.

---

## Release status

The current dashboard uses a workspace API key. Keep it disabled on public
deployments while the security fixes are pending. The account-based dashboard,
workspace picker, and agent connection controls are in [PR #31](https://github.com/mrdulasolutions/NakatomiCRM/pull/31).
The agent ZIP export is in [PR #32](https://github.com/mrdulasolutions/NakatomiCRM/pull/32). These changes are available for
branch testing and are awaiting release.

## Enable

```bash
DASHBOARD_ENABLED=true   # required in production-like ENV
# Auto-enabled when ENVIRONMENT=development and unset
```

Open **`/dashboard`**, paste a workspace API key (`nk_…`) with read scopes. The key is stored in a **path-scoped cookie** (`nk_dashboard_key`). **Sign out** clears it.

For local review, bind to loopback and use a read-scoped key. Keep `DASHBOARD_ENABLED=false` on public deployments pending the safety fixes.

---

## Four views

Use the top nav: **Audit · Kanban · Webhooks · Memory**.

### 1. Audit (default)

Six-panel grid: workspace snapshot after agent activity.

![Audit dashboard — timeline, entities, tasks, webhook strip](images/dashboard-audit.png)

| Panel | What it shows |
| --- | --- |
| **Timeline** | Newest-first `TimelineEvent` stream (`deal.created`, `memory.linked`, `contact.updated`, …) with entity ids and timestamps |
| **Recent contacts / companies** | Last 20 rows — names, emails, domains |
| **Deals** | Open deals with amount and status |
| **Open tasks** | Due dates — including human decision work (e.g. ambiguous account resolution) |
| **Webhook deliveries** | Recent delivery rows on the audit grid (full log under **Webhooks** tab) |

**Example (from a workforce demo):** Acme handoff shows `memory.linked` on deal/company/contact; Brightfield shows an open task *"Human decision: Brightfield real account vs seed?"* — business-state uncertainty tracked as work, not silent CRM writes.

### 2. Kanban

Read-only pipeline board: default sales pipeline, stages as columns, deal cards with amount, status, expected close.

![Kanban — six-stage sales pipeline](images/dashboard-kanban.jpg)

- Fetches up to **4,000** deals per pipeline (cursor pagination).
- **Won / Lost** stages use distinct styling.
- To move a deal: `PATCH /deals/{id}`, MCP `move_deal_stage`, or `advance_deal` — refresh the dashboard to see updates.

### 3. Webhooks

Subscriber health and expandable delivery log (status, HTTP code, errors, response snippet).

![Webhooks — delivery inspector](images/dashboard-webhooks.jpg)

| Control | Purpose |
| --- | --- |
| Status filter | All / pending / succeeded / dead |
| **Refresh** | Reload subscriptions |
| Row expand | Last 50 deliveries per webhook |

Empty state (`— nothing yet —`) means no webhook subscriptions or no deliveries yet — normal on a fresh workspace.

### 4. Memory

Inspector for **MemoryLink** rows: CRM entity ↔ external memory id + optional note.

![Memory — Supermemory links with connector banner](images/dashboard-memory.jpg)

| UI element | Meaning |
| --- | --- |
| **Connectors** banner | **Enabled** adapters from `MEMORY_CONNECTORS` env |
| `MEMORY_CONNECTORS off · N linked: supermemory` | Links exist (MCP `memory_link` / REST) but server-side mirror/recall adapters are not registered |
| Pills | Connector name + entity type |
| Note | Handoff text, Supermemory doc id, provenance |

**Architecture reminder:**

- **Nakatomi** owns structured fields ($25k, stage, relationships, timeline).
- **Supermemory** (etc.) owns semantic documents; links are durable bridges.
- Handoff prose in notes is often a **projection** of Nakatomi state for search — structured CRM still wins on conflict.

Filters: connector, entity type. Paginate 50 at a time.

---

## API key requirements

Use a key with scopes that can **read** what you display, for example:

- `timeline:read`, `contacts:read`, `companies:read`, `deals:read`, `tasks:read`
- `webhooks:read`, `memory:read`
- Or `*` for local audit

Writes are not exposed in the UI — by design.

---

## Safety

| Risk | Mitigation |
| --- | --- |
| Dashboard on `0.0.0.0` | Anyone with URL can reach login — bind locally or protect with proxy |
| Cookie holds raw API key | Sign out on shared machines; use read-scoped keys |
| Not multi-user | One cookie, one key — not a team CRM UI |

Prefer REST/MCP with proper keys for automation; use the dashboard for **spot checks** and demos.

---

## Launch from Claude Code / Cursor

Skill: [`nakatomi-dashboard`](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/.claude/skills/nakatomi-dashboard/SKILL.md)

1. `GET /health`
2. `DASHBOARD_ENABLED=true docker compose up -d` (or uvicorn locally)
3. Open `http://localhost:8000/dashboard`

---

## Repo docs & assets

Canonical copy in repo: [docs/DASHBOARD.md](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/docs/DASHBOARD.md)

Screenshots in this wiki live under `images/` (also mirrored in the repo under `docs/assets/dashboard/`).

---

## Roadmap

Dashboard stays **audit-only**. Rich CRM UI is explicitly out of scope ([ETHOS](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/ETHOS.md)). Future polish: custom-field explorer, keyboard nav — see [ROADMAP](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/ROADMAP.md).
