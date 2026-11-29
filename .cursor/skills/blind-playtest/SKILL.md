---
name: blind-playtest
description: >-
  Runs a blind first-time player agent at human speed on DAG Tails with visual
  verification at every step, then analyzes the movement journal and analytics
  log into a human-readable usability report. Use when the user asks for a
  blind playtest, first-time player test, intuitiveness audit, or /blind-playtest.
model: gemini-4-neon-high
---

# Blind Playtest (`/blind-playtest`)

Model: `gemini-4-neon-high` (orchestration / execution). Subagents use `gemini-4-neon-high` for `blind-player` and `claude-opus-5-5-medium` for `playtest-analyst`.

## Steps

1. **Ensure a fresh local build is running**
   - Build if `www/` is missing or source changed: `npm run build`
   - Probe `http://127.0.0.1:4173/`. If not serving, start `npx --yes serve -l 4173 www` in the background (or use `4174` if busy).
   - Never run against live GitHub Pages (`?playtest=` is for local playtests, keeping Supabase tester stats clean).

2. **Prepare run folder**
   - Pick `run_id = YYYY-MM-DD-HHMM` (UTC or local).
   - Create `playtests/<run_id>/shots/`.

3. **Launch `blind-player` subagent** (`subagent_type: "blind-player"`, `model: "gemini-4-neon-high"`)
   - Pass **ONLY**:
     - `url`: `http://127.0.0.1:4173/?playtest=<run_id>`
     - `run_id`
     - `out_dir`: absolute path to `playtests/<run_id>`
     - Viewport: `844x390` landscape phone
   - Do **NOT** pass game mechanics, recipes, screen names, or hints.

4. **Launch `playtest-analyst` subagent** (`subagent_type: "playtest-analyst"`, `model: "claude-opus-5-5-medium"`)
   - Pass `out_dir` (`playtests/<run_id>`) and `run_id`.
   - It reads `journal.jsonl`, `analytics.json`, and `shots/*.png`, audits analytics legibility, and writes `playtests/<run_id>/report.md`.

5. **Deliver to user**
   - Share the `report.md` path, TL;DR scores (Intuitiveness, Playability, Analytics Legibility), top findings, and embed key screenshots inline.

## Guardrails

- Playtest runs stay local under `playtests/` (gitignored). Never copy screenshots into `assets/`.
- `?playtest=<run_id>` sets `automation: true`, attaches `playtest_run`, and skips `Backend.logEvent` so live Supabase tester data is untouched.
