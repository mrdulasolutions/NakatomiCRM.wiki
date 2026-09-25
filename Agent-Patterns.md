# Agent Patterns

Canonical recipes live in
[AgentLab.md](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/AgentLab.md).
This page is a pointer + a quick index.

## Solo patterns

- **[24/7 autonomous SDR](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/AgentLab.md#1-247-autonomous-sdr)** — agent that watches inbound, ingests, qualifies, escalates
- **[Autonomous AE](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/AgentLab.md#2-autonomous-ae)** — deal-owner that moves stages on real events
- **[Research agent](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/AgentLab.md#3-research-agent)** — nightly enrichment
- **[Morning briefing agent](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/AgentLab.md#4-morning-briefing-agent)** — daily standup from the timeline

## Team / swarm patterns

- **[Outbound campaign machine](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/AgentLab.md#5-outbound-campaign-machine)** — planner + executor + analyst
- **[End-to-end deal orchestration](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/AgentLab.md#6-end-to-end-deal-orchestration)** — researcher + negotiator + recorder
- **[Inbound triage + routing swarm](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/AgentLab.md#7-inbound-triage--routing-swarm)** — specialty routing via tag-claimed tasks
- **[Territory-aware swarm](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/AgentLab.md#8-territory-aware-swarm)** — agents scoped by geography
- **[Post-call follow-up swarm](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/AgentLab.md#9-post-call-follow-up-swarm)** — transcript → notes → tasks

## The ten rules

From the [`nakatomi-crm` Claude skill](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/.claude/skills/nakatomi-crm/SKILL.md):

1. Start with `describe_schema`.
2. Never paste the API key into the conversation.
3. Reads before writes (`get_*`, `timeline`).
4. Upsert with `external_id`.
5. Use the relationship graph (`relate`).
6. Log activities generously.
7. Soft delete by default.
8. Idempotency for critical writes.
9. Don't invent fields — use `data`.
10. Link memories after writing rich context.

## Harness recipes

Claude Desktop, Cursor, Claude Code, ChatGPT Custom GPTs, Perplexity,
Hermes / OpenClaw — each has a snippet in
[AgentLab → Harness recipes](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/AgentLab.md#harness-recipes).

## Connector chains

How to stack Nakatomi with the tools agents already have:

- [Nakatomi + Gmail / Hostinger](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/AgentLab.md#nakatomi--gmail--hostinger)
- [Nakatomi + Google Calendar](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/AgentLab.md#nakatomi--google-calendar)
- [Nakatomi + Slack](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/AgentLab.md#nakatomi--slack)
- [Nakatomi + Apollo / HubSpot / ImportYeti](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/AgentLab.md#nakatomi--apollo--hubspot--importyeti)
- [Nakatomi + memory systems](https://github.com/mrdulasolutions/NakatomiCRM/blob/main/AgentLab.md#nakatomi--memory-systems)

## Workforce patterns

Multi-agent takeover and Paperclip-style composition: **[[Workforce-and-Demos]]**.

## Contributing a pattern

If you've built an agent pattern in production and it works, PR it into
`AgentLab.md`. Good recipes have:

- A one-line goal
- The trigger (cron, webhook, human prompt)
- The actual tool calls in order
- What Nakatomi does vs. what external tools do
- One anti-pattern you hit while building it

Keep each pattern under ~60 lines.
