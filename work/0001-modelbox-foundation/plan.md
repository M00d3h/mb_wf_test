# 0001: modelbox foundation

Template: product-brief + prototype-assessment (merged by the engineer) · Owner: M00d3h · State: planned
Contract: none — produces `docs/product-brief.md` and `docs/prototype-assessment.md`; nothing builds on them yet
PRs: #pending (gh not installed on this machine; branch pushed, PR opened manually)

## Goal

ModelBox production starts from a known foundation: a one-page product brief (what we're building,
for whom, and why) and a keep/rebuild/replace assessment of the vibecoded prototype (what
survives). Both land in `docs/` so requirements and every later item can be built against them.

## Inputs

- `modelbox_prototype/` (linked, in the repo): vendored snapshot of the vibecoded prototype —
  Electron + electron-vite app for local LLMs (llama.cpp / vLLM). Read-only reference; never edit.
- `inputs/engineer-notes.md`: the engineer's description of what ModelBox is for, the UI fidelity
  preference, and the keep decisions (2026-12-07). The brief interview and the assessment use it.

## Steps

- [x] Brief: interview the engineer — who it's for, the problem it solves, what they do today
      instead, what success looks like, what's definitely out, constraints. Notes in `brief.md`.
      Their 2026-12-07 notes answer "what it was built for"; keep going until you could pitch it
      back to them.
- [x] Brief: state the guess at what kind of product this is, so the engineer can correct it
      early. Everything later is sized to this.
- [x] Brief: write `docs/product-brief.md`: one page. Who, problem, what it does, what it doesn't,
      what success looks like, constraints, open questions. The engineer's own words for things
      that matter. UI fidelity is a stated constraint.
- [x] Assessment: read the prototype code (not run, per the engineer). For each technology and
      each area — main/db, main/ipc, main/services, main/utils, preload, renderer, shared,
      `__tests__`, tui, build/packaging — decide keep / rebuild / replace and why, citing file
      paths and function names. Already decided by the engineer: UI style keeps as-is, MCP keeps,
      tui keeps as a prototype. Separate shortcuts taken for speed from bad choices. No estimates
      or timelines.
- [x] Assessment: note what the prototype does that requirements don't cover yet, for the future
      requirements item.
- [x] Assessment: write `docs/prototype-assessment.md`.
- [x] Review in a fresh session: brief — could someone who wasn't in the conversation start the
      requirements from it alone, and what would they have to guess? assessment — are the "keep"
      calls justified, and would anything marked keep cause trouble in production?
- [ ] The engineer approves both documents.
- [ ] Close.

## Next

Review fit-1 ran: Revise — 1 medium, 2 low; all three findings fixed the same day (F-1: the false
"well tested" claim about healthPoller corrected, §4 now separates tested logic from untested
concepts; F-2: §6 notes the API key lives in renderer memory, amplifying the rehype-raw exposure;
F-3: the brief states the engine × platform gap explicitly). Review re-run as fit-2 (fresh
subagent) to confirm. Then the engineer approves both documents, then close. PR: branch pushed;
gh installed but not yet authenticated, so the draft PR is pending. Two security findings await
the engineer's decision (issue vs first build item).