# 0001: modelbox foundation

Template: product-brief + prototype-assessment (merged by the engineer) · Owner: M00d3h · State: done
Contract: none — produces `docs/product-brief.md` and `docs/prototype-assessment.md`; nothing builds on them yet
PRs: opened from this branch and marked ready at close (2026-12-07); not merged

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
- [x] The engineer approves both documents (2026-12-07).
- [x] Close (approved by M00d3h, 2026-12-07; deferred findings became `work/issues/0001-wsl-command-injection.md` and `work/issues/0001-rehype-raw-hf-readme.md`).

## Next

Closed 2026-12-07. Delivered: `docs/product-brief.md` and `docs/prototype-assessment.md`,
both approved by the engineer after fit-1 (Revise, all fixed) and fit-2 (Pass).
The two security findings are deferred to `work/issues/` — the first build item
should pick them up. Awaiting merge on GitHub; the agent never merges. The item
stays in `work/` until archived to `work/archive/YYYY/` at the next backlog triage.