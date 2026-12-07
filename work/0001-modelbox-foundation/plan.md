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

- [ ] Brief: interview the engineer — who it's for, the problem it solves, what they do today
      instead, what success looks like, what's definitely out, constraints. Notes in `brief.md`.
      Their 2026-12-07 notes answer "what it was built for"; keep going until you could pitch it
      back to them.
- [ ] Brief: state the guess at what kind of product this is, so the engineer can correct it
      early. Everything later is sized to this.
- [ ] Brief: write `docs/product-brief.md`: one page. Who, problem, what it does, what it doesn't,
      what success looks like, constraints, open questions. The engineer's own words for things
      that matter. UI fidelity is a stated constraint.
- [ ] Assessment: read the prototype code (not run, per the engineer). For each technology and
      each area — main/db, main/ipc, main/services, main/utils, preload, renderer, shared,
      `__tests__`, tui, build/packaging — decide keep / rebuild / replace and why, citing file
      paths and function names. Already decided by the engineer: UI style keeps as-is, MCP keeps,
      tui keeps as a prototype. Separate shortcuts taken for speed from bad choices. No estimates
      or timelines.
- [ ] Assessment: note what the prototype does that requirements don't cover yet, for the future
      requirements item.
- [ ] Assessment: write `docs/prototype-assessment.md`.
- [ ] Review in a fresh session: brief — could someone who wasn't in the conversation start the
      requirements from it alone, and what would they have to guess? assessment — are the "keep"
      calls justified, and would anything marked keep cause trouble in production?
- [ ] The engineer approves both documents.
- [ ] Close.

## Next

Brief interview: round 1 done, notes in `brief.md`. Waiting on the engineer to confirm the
pitch-back and clarify "basalt" (the WSL engine — name unconfirmed). Then write
`docs/product-brief.md`. Assessment: code mapping started 2026-12-07 with three parallel Explore
agents (main process and config persistence — including the reported config-rollback defect;
renderer and UI; tui, build/packaging and root debris). Synthesis into
`docs/prototype-assessment.md` when their reports land. PR: branch pushed; gh installed but not
yet authenticated, so the draft PR is pending — the engineer can open it manually or authenticate
gh.