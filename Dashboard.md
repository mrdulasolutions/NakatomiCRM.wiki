# Dashboard

Use the **Audit dashboard** to review workspace activity, manage teammates, and connect agents. The CRM views show the timeline, pipeline, webhooks, memory links, and open tasks.

Nakatomi Plaza branding (light panels, halftone skyline) matches welcome/OAuth pages.

---

## Sign in

Open [the hosted dashboard](https://nakatomi-production-3c7aa7a7.up.railway.app/dashboard) or `/dashboard` on your own installation. Sign in with your Nakatomi email and password or a configured Google or GitHub provider. The dashboard is enabled by default and uses a server-side session. **Sign out** ends that session.

## Share a workspace with your team

Each teammate signs in with their own account. Members of the same workspace
share its CRM records, including contacts, companies, deals, and tasks.

1. Sign in as a workspace owner or admin, select the company workspace, and
   open **Members**.
2. Enter your teammate’s email and choose **Member** or **Read-only**. Owners
   can also invite **Admins**. Select **Create invitation**.
3. Your teammate opens the invitation and joins the workspace. New users set a
   password and join the company workspace directly. Existing users can use
   their current password or an active session for the invited email. Existing
   Google or GitHub users can sign in first and then reopen the invitation.
4. After accepting, the dashboard opens in the company workspace. Teammates
   with multiple memberships can move between them using the **Workspace** menu.

Invitations expire after two days and work once. To resend, create another
invitation for the same email. That invalidates the previous link. You can
also revoke a pending invitation from **Members**. Use the same page to
change teammates’ roles or remove their workspace access. Owners manage
admins, and both owners and admins manage members and read-only teammates.

### Invitation delivery

Invitations and password recovery use the same installation-wide mail settings.
For Resend, set `RECOVERY_RESEND_API_KEY` and `RECOVERY_FROM_ADDRESS` using a
verified sender. If you have already configured Resend for password recovery,
those settings also enable invitation email. SMTP is also supported. If mail
is unconfigured or sending fails, copy the generated invitation link from the
dashboard and share it privately with the intended teammate.

On Railway, links use the service’s public domain unless you set
`PUBLIC_BASE_URL` for a custom domain. Use Resend on Railway plans that block
outbound SMTP. On a VPS or Docker Compose deployment, set `PUBLIC_BASE_URL`
to the HTTPS address teammates use. On a local-only install, use your
loopback address, such as `http://localhost:8000`. A loopback link can only be
opened on the machine running Nakatomi. To invite teammates on other machines,
use a reachable HTTPS origin.

The API still supports listing members with `GET /workspace/members`, adding
an existing account with `POST /workspace/members`, and removing a member
with `DELETE /workspace/members/{user_id}`.

## Password recovery

Use **Forgot password?** on the dashboard or the MCP authorization page.
Password-based accounts can request a single-use link valid for 20 minutes
after the operator configures recovery email. SSO-only users recover access
through their identity provider.

Set `RECOVERY_FROM_ADDRESS` to a sender approved by your mail provider.
Set `RECOVERY_RESEND_API_KEY` to deliver over HTTPS through Resend. This option
works on Railway plans that block outbound SMTP and takes precedence when configured.
For SMTP delivery, configure `RECOVERY_SMTP_HOST`,
`RECOVERY_SMTP_PORT`, `RECOVERY_FROM_ADDRESS`, and the SMTP username and
password when required. Port 587 uses STARTTLS by default and port 465 uses
implicit TLS. For a local test mail relay, explicitly allow its hostname in
`INTEGRATION_PRIVATE_HOSTS` and set `RECOVERY_SMTP_USE_TLS=false` if needed.

| Deployment | Recovery link origin | Operator reset |
| --- | --- | --- |
| Railway | Uses the Railway public domain. Set `PUBLIC_BASE_URL` for a custom domain. | In the app service's Railway SSH terminal, run `python -m app reset-password --email owner@example.com`. |
| VPS | Set `PUBLIC_BASE_URL` to the public HTTPS origin. | Run the same command in the app environment, or prefix it with `docker compose exec app`. |
| Local | Set `PUBLIC_BASE_URL=http://localhost:8000` or your actual loopback URL. | Run the same command in the local Python environment, or prefix it with `docker compose exec app`. |

The operator command works without a mail provider and prompts for the password without
echoing it. Use the database for the existing installation. Both recovery
paths preserve the account and workspace memberships and revoke browser
sessions. Existing API keys and agent grants retain their own revocation
controls. Run Alembic migration 0019 before using the flow.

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

## Sessions and access

Sign out when using a shared device. Owners and admins manage workspace
access in **Members**. Use scoped credentials or MCP OAuth for automation.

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

CRM record views remain read-only. See [ETHOS](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/ETHOS.md). Future polish: custom-field explorer, keyboard nav — see [ROADMAP](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/ROADMAP.md).
