## Summary

ModelBox production starts from a known foundation: a one-page product brief and a keep/rebuild/replace assessment of the vibecoded prototype. Both land in `docs/` so requirements and every later item can be built against them.

## Changes

- `docs/product-brief.md` — who it's for, the problem, what it does and doesn't do, success criteria, constraints (including UI fidelity), the engine × platform gap, open questions. Built from the engineer interview notes in the item's `brief.md` (3 rounds).
- `docs/prototype-assessment.md` — keep / rebuild / replace per area of the vendored prototype, citing files and functions; separate speed shortcuts from bad choices; the requirements-gap list.
- `work/0001-modelbox-foundation/mapping/` — the per-area mapping reports the assessment cites.
- `work/issues/0001-wsl-command-injection.md` and `work/issues/0001-rehype-raw-hf-readme.md` — the two security findings, deferred here at close; the first build item should pick them up.
- Reviewers should look closely at: the keep calls in the assessment §verdict table — everything later is sized against them.

## Related

- Work item: [`work/0001-modelbox-foundation/`](https://github.com/M00d3h/mb_wf_test/tree/feature/0001-modelbox-foundation/work/0001-modelbox-foundation) — `plan.md`, `log.md`, `brief.md`, `inputs/engineer-notes.md`
- Reviews: [fit-1](https://github.com/M00d3h/mb_wf_test/blob/feature/0001-modelbox-foundation/work/0001-modelbox-foundation/reviews/fit-1.md) (Revise — all fixed), [fit-2](https://github.com/M00d3h/mb_wf_test/blob/feature/0001-modelbox-foundation/work/0001-modelbox-foundation/reviews/fit-2.md) (Pass)
- Deliverables: [`docs/product-brief.md`](https://github.com/M00d3h/mb_wf_test/blob/feature/0001-modelbox-foundation/docs/product-brief.md), [`docs/prototype-assessment.md`](https://github.com/M00d3h/mb_wf_test/blob/feature/0001-modelbox-foundation/docs/prototype-assessment.md)

## How to test

1. Read `docs/product-brief.md` — it should stand alone: a newcomer could start the requirements item from it without the interview.
2. Read `docs/prototype-assessment.md` against `modelbox_prototype/` — spot-check any keep call's cited file/function.
3. `git diff main...feature/0001-modelbox-foundation --stat` — no code changes; docs and work item only.

## Screenshots / recordings

None.

## Notes for reviewers

- Close approved by M00d3h (2026-12-07). Contract: none — nothing builds on these docs yet, no ADR needed.
- The tui decision was revised by the engineer after fit-2: the TUI is finished after the app rebuild, not quarantined (§7).
- The two security findings are high severity in the prototype but the prototype is a read-only reference; nothing ships from it.
- Known limitation: the assessment is from reading the code, not running it, per the engineer's instruction.

## Checklist

- [x] Tests added/updated — n/a, no code
- [x] Docs updated — the docs *are* the deliverable
- [x] No breaking changes (or migration notes included)