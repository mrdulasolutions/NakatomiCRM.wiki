# Dashboard

A minimal, read-only audit UI. Off by default. Meant for a human to glance
at what agents did overnight — not a product UI.

## Enable

```
DASHBOARD_ENABLED=true
```

Restart the app. Visit `http://localhost:8000/dashboard`. Paste an API key
when prompted — it's stored in a cookie scoped to `/dashboard`.

## What you see

- **Timeline** — workspace-wide event stream, newest first
- **Recent contacts / companies / deals** — last 20 of each
- **Open tasks** — with due dates
- **Webhook deliveries** — with failure counts

## Safety

- Binds to whatever the app binds to. If that's `0.0.0.0`, the dashboard
  is public.
- Auth is a cookie holding the API key. Don't share a screen with a
  malicious party without clicking *logout* first (clears the cookie).
- For production, put Nakatomi behind your own SSO proxy and disable the
  dashboard — it's not meant for multi-user access.

## Launch from an agent

The [`nakatomi-dashboard` skill](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/.claude/skills/nakatomi-dashboard/SKILL.md)
fires on "nakatomi dashboard" and:

1. Checks if the stack is up (`GET /health`)
2. If not, starts `docker compose up -d` with `DASHBOARD_ENABLED=true`
3. Waits for `/health` to return 200
4. Opens Chrome at `http://localhost:8000/dashboard`

Install it locally:

```bash
mkdir -p ~/.claude/skills
cp -R .claude/skills/nakatomi-dashboard ~/.claude/skills/
```

## Planned (v2)

- Deal pipeline kanban (read-only)
- Webhook delivery log view (per hook, per status)
- Memory link inspector (per entity)
- Custom field explorer
- Dark mode + keyboard nav
- OAuth login instead of bearer-in-cookie

Dashboard depth is an explicit v2 roadmap item — see
[ROADMAP.md](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/ROADMAP.md#v15--local-audit-dashboard).
