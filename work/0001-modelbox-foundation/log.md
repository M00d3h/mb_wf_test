# 0001: modelbox foundation, log

### 2026-12-07 · item claimed · agent (Claude Code), with M00d3h · #pending

Started from the product-brief and prototype-assessment templates, merged into one item at the
engineer's decision (one branch, one PR). Number 0001 claimed: `work/` on main is empty and no
other branches exist. Engineer's conversation notes saved to `inputs/engineer-notes.md` (purpose,
UI fidelity, MCP keep, tui keep, code-read-only for now). spec.md adapted: documents-only item, no
code. dependencies.md: none — the item changes no code. gh CLI not installed, so the draft PR is
opened manually from the branch push.

### 2026-12-07 · assessment written · agent (Claude Code), with M00d3h · #pending

`docs/prototype-assessment.md`: keep / rebuild / replace per area with paths, the requirements-gap
inventory for the future requirements item, and five open decisions for the engineer (Rust vs
Electron, the llamafront rename, where tui/ lives, WSL networking, two security findings).
Evidence: three mapping reports under `mapping/` — main-process, renderer-ui, build-tui-debris —
read by three Explore subagents (tool use per AGENTS.md rule 12); code read, not run (engineer's
decision). The config-rollback defect is explained: scanner delete-and-recreate of "orphans" (no
WSL path canonicalization for llama paths), whole-blob last-writer-wins config saves, the vLLM
dual-store startup wipe, and the legacy-DB size-based copy. Two security findings surfaced (WSL
command injection `vllmCommandBuilder.ts:496,635`; rehype-raw on untrusted HF READMEs
`HfReadmeMarkdown.tsx:117`) — engineer decides issue vs first build item. gh is now installed but
not authenticated; the draft PR is still pending. Brief steps remain open: "basalt" clarification
and pitch-back confirmation.

### 2026-12-07 · brief written · agent (Claude Code), with M00d3h · #pending

`docs/product-brief.md`: one page — who (public release), problem (engines and configs juggled by
hand), what it does (configs/switch/launch, HF download and management, chat, server monitoring;
Windows first), success (reliability of config persistence, the engineer's words), constraints
(three platforms, Windows first; engines basalt/vLLM/llama.cpp; UI fidelity; MCP and tui keeps),
open questions (basalt's API surface, scope boundaries, the llamafront rename, Rust-vs-Electron).
Interview closed: round 2 clarified basalt — an inference engine the engineer runs in WSL at
`/sabrent/basalt`, the v0.70 one; the prototype doesn't integrate it, so its support is net-new
work for requirements to scope — and that the Rust idea is for the app, not the TUI. The
product-kind guess stood uncorrected. Notes in `brief.md`. Next: review both documents in a fresh
session.
### 2026-12-07 · review fit-1 · fresh-session reviewer (Claude Code) · #pending

Reviewed `docs/product-brief.md` and `docs/prototype-assessment.md` for fit (the plan's review
step: brief — could a newcomer start requirements from it alone; assessment — are the keep calls
justified, would any keep cause trouble in production). Verdict: **Revise** — 1 medium, 2 low.
F-1 (medium): §4 keeps `healthPoller.ts` as "well tested" but it has no tests (contradicts §9 and
the mapping). F-2 (low): §6 keeps the transport.ts fetch-to-server concept without noting the API
key lives in the renderer, which amplifies the flagged rehype-raw exposure. F-3 (low): the brief
never states the engine × platform matrix (basalt is WSL/Windows-only). Keep calls otherwise
justified; brief otherwise self-contained. File:
`work/0001-modelbox-foundation/reviews/fit-1.md`.

### 2026-12-07 · fit-1 findings dealt with · agent (Claude Code), with M00d3h · #pending

fit-1 F-1 fixed: §4 no longer calls healthPoller "well tested" — it has no tests (§9 and the
mapping say so); the keep now separates the well-tested logic (command builders, argv parsing, HF
resume) from untested concepts kept as concepts (healthPoller, serverQueue, processManager), which
need tests when the lifecycle is rebuilt. F-2 fixed: §6 notes that today the API key lives in
renderer memory, amplifying the rehype-raw exposure; a rebuilt transport should keep keys out of
the renderer. F-3 fixed: the brief states the engine × platform gap explicitly — basalt runs in
WSL (Windows); vLLM and llama.cpp platform support is unconfirmed and the requirements item must
establish the matrix. Review re-run as fit-2 (fresh subagent). Note: AGENTS.md carries
uncommitted working-tree changes (writing-style guidelines) not made by this item; left untouched
and flagged to the engineer.

### 2026-12-07 · review fit-2 · fresh-session reviewer (Claude Code) · #pending

Re-ran the fit review after the fit-1 fixes. All three fit-1 findings verified dealt with at the
root cause against the prototype code: F-1 — healthPoller is no longer "well tested" (no test
exists anywhere in `src/__tests__/`; the keep is now an untested-concept keep matching §9, and
every file still called well-tested has a test); F-2 — §6 now notes the renderer-held API key
(transport.ts sets the Authorization header in renderer code) and its interaction with the
rehype-raw exposure; F-3 — the brief states the engine × platform gap explicitly. Re-check of both
documents under the plan's review step: the brief is self-contained for starting requirements (the
"free desktop app" guess was stated and stood uncorrected); the assessment's keep calls are
justified and nothing marked keep would ship a known production problem. Verdict: **Pass** — 1 low
(the brief's new Engine × platform bullet points to "open question 1", which is basalt's API
surface, not the vLLM/llama.cpp platform matrix). File:
`work/0001-modelbox-foundation/reviews/fit-2.md`.

### 2026-12-07 · fit-2 findings dealt with · agent (Claude Code), with M00d3h · #pending

fit-2 verdict Pass (1 low): all three fit-1 findings verified dealt with at the root cause against
the prototype; the brief is self-contained for starting requirements; every keep call justified,
and nothing marked keep ships a known production problem. The new low (fit-2 F-1: the Engine ×
platform bullet's "(open question 1)" pointer misdirected — question 1 covers basalt's API
surface only) fixed by folding the engine × platform matrix into open question 1, so the pointer
leads somewhere real. No rerun: nothing significant changed. Both documents are ready for the
engineer's approval; then close — only a person runs `/close-item`.

### 2026-12-07 · tui decision revised · engineer (M00d3h), recorded by agent · #pending

After fit-2 passed, the engineer revised the tui decision: not quarantined — the TUI is a very
early version and will be actively finished in this project after the app is rebuilt. Updated:
assessment §7 and its verdict row (keep: finish it after the app rebuild; the drift, zero-test and
layout notes kept as planning considerations for that future work), open decision 3 resolved, the
requirements-gap list gained a TUI line, and a stale "basalt name unconfirmed" note corrected
(round 2 confirmed it); product-brief "what it doesn't do" and the keeps line updated. Round 3
recorded in `brief.md`. No review rerun: this is the engineer's decision, recorded, not a factual
correction — a re-review is available on request.

### 2026-12-07 · engineer approval · M00d3h, recorded by agent · #pending

Engineer approved both documents: `docs/product-brief.md` and `docs/prototype-assessment.md`. Plan
step checked off. Only the close step remains; only a person runs `/close-item`. Still pending
around it: the draft PR (branch pushed, gh not yet authenticated) and the engineer's decision on
the two security findings (issue vs first build item).

### 2026-12-07 · close · approved by M00d3h, executed by agent · #pending

Closing conditions checked (handbook/work-items.md#closing): every step done; fit-1
(1 medium, 2 low) and fit-2 (1 low) findings all fixed with outcomes recorded;
quality gates met — fresh-session reviews passed (fit-2: Pass), contract: none,
engineer approved both documents 2026-12-07; not a parent item. The two security
findings had no outcome; the engineer said "approved - defer", so per closing step 1
each became an issue file: `work/issues/0001-wsl-command-injection.md` and
`work/issues/0001-rehype-raw-hf-readme.md` — the first build item should pick them
up. Close approved by M00d3h ("approved - defer", 2026-12-07). Plan state → done.
PR: gh is now authenticated; the draft PR was opened from the pushed branch and
marked ready per closing step 4. Not merged — the engineer merges.

### 2026-12-08 · merge · agent executed on M00d3h's explicit instruction · #pending

M00d3h, the item's owner, explicitly directed the agent to merge PR #1 (squash), waiving the
handbook rule that the agent never merges. Recorded here so the exception is visible in the
item's history. If the agent-merges policy is to change permanently, `handbook/work-items.md`
and `CONTRIBUTING.md` need amending; until then this stands as a one-off, owner-directed
exception.
