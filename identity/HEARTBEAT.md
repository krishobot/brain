---
slug: identity/HEARTBEAT
type: identity
title: The org's cadence
updated: 2026-04-27
---

# HEARTBEAT.md

## Daily
- **08:00 IST** — Customer Success runs `daily-task-prep` + `briefing`. Output: `brain/briefings/{date}.md`.
- **08:30 IST** — Anirudh reads briefing; flags anything for the day.
- **Throughout day** — `signal-detector` runs continuously; new ideas/entities filed by Marketing or Product.
- **Twice daily** — Marketing's community-manager drafts replies to comments + DMs (manual send by Anirudh).
- **22:00 IST hard stop** — no automated outbound after this hour. `cron-scheduler` enforces.

## Weekly
- **Sunday evening** — Marketing strategist runs week's content plan. Anirudh approves.
- **Friday afternoon** — Sales follow-up sweep (touch 2/3 on cold sequences, capped at 3 touches).
- **Friday evening** — Executive runs `/retro` across all projects. Output: `brain/retros/wk-NN.md`.

## Monthly
- **First Monday** — `gbrain doctor` health check + brain-maintenance pass via `maintain`.
- **First Monday** — Data team runs retrieval evals (`gbrain eval`) to catch quality drift.
- **End of month** — Executive reviews 90-day goals (in `identity/USER.md`) against actuals.

## Per-event
- **New product idea** → Executive `/office-hours` first.
- **Production bug** → QA `/investigate` first (no fixes without diagnosis).
- **Ready to ship** → Release `/ship` (one canonical command — never hand-roll).
- **Post-ship, always** → `/document-release` (mandatory, per gstack convention).

## Pause / quiet
- **Anirudh away ≥ 24h** → all "drafts → Anirudh approves" gates hard-pause. Agents queue work to `brain/inbox/anirudh/` and stop.
- **Workstation reboot** → `smoke-test` first; resume only after 8/8 checks pass.
