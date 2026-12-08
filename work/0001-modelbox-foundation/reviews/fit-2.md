# fit-2: 0001-modelbox-foundation

Verdict: **Pass** (1 low)

Focus: fit — second pass on the item's two foundation documents (`docs/product-brief.md`,
`docs/prototype-assessment.md`). Per the plan's review step: (1) could someone who wasn't in the
conversation start the requirements from the brief alone, and what would they have to guess?
(2) are the "keep" calls in the assessment justified, and would anything marked keep cause trouble
in production? This pass verifies the three fit-1 findings (1 medium, 2 low) are dealt with at the
root cause, then re-checks both documents. Reviewed from the repository only; the fixes and the
keep calls spot-checked against `modelbox_prototype/` and the three mapping reports under
`work/0001-modelbox-foundation/mapping/`.

## Fit-1 findings — all three dealt with

**fit-1 F-1 (medium — healthPoller kept as "well tested"): dealt with.** §4 no longer puts
healthPoller in the well-tested keep. It now keeps the *concepts* of healthPoller, serverQueue and
processManager, states that none of the three has tests today (§9), and says they need tests when
the lifecycle is rebuilt. Verified against the prototype: no healthPoller test exists anywhere in
`src/__tests__/` (29 test files; none for it), and every file §4 still calls well-tested has one
(`commandBuilder`, `vllmCommandBuilder`, `commandLineParse`, `argvToProfileConfig`,
`argvToVllmConfig`, `huggingfaceHub`). The concept descriptions are accurate — healthPoller.ts
polls every 3 s by default and maps 503 to loading. The keep now matches §9 and the mapping.

**fit-1 F-2 (low — transport keep without the renderer-key note): dealt with.** §6 now notes that
the API key is fetched over IPC and kept in renderer memory, that this amplifies the rehype-raw
exposure, and that a rebuilt transport should keep keys out of the renderer. Verified:
transport.ts is renderer code and sets the `Authorization` header there (lines 125, 285, 333,
401); the key arrives over `server:get-api-key` / `profiles.getApiKey` from the main-process
keychain; chatStore keeps it in renderer state. The note states the interaction fit-1 asked for.

**fit-1 F-3 (low — engine × platform matrix not stated): dealt with in substance.** The brief's
Constraints now state the gap explicitly: basalt runs in WSL (Windows); how vLLM and llama.cpp map
to macOS/Linux is unconfirmed; the requirements item must establish the matrix. The unknown is
named, not silent — what fit-1 asked for. The fix did introduce one small inaccuracy, raised below
as F-1.

## Re-check of both documents

**Brief.** A newcomer can start requirements from `docs/product-brief.md` alone. Who, problem,
what it does, what success looks like (the engineer's words), constraints and open questions are
all present; every genuinely unknown is flagged rather than assumed — basalt's API surface, scope
boundaries, the rename/migration path, Rust-vs-Electron, and now the engine × platform gap. The
product-kind guess ("free desktop app") was stated for correction during the interview and stood
uncorrected (`brief.md`), so it is sanctioned rather than a hidden assumption. Nothing else has to
be guessed.

**Assessment — keep calls.** All justified, spot-checked against the prototype: the shared
contract (`src/shared/types.ts` 659 lines; typed preload surface mirrored through the 13-line
`lib/ipc.ts`), schema + repo CRUD (the defect cluster is in the orchestration — migrations,
scanner, save path — per `mapping/main-process.md` §1–2, not the repo functions), engine command
building and argv parsing (tests confirmed present), HF resume (test file confirmed), the
lifecycle concepts (honest after fit-1 F-1), the renderer look and the Zustand store boundaries
except chatStore (UI-fidelity constraint; `mapping/renderer-ui.md` §3), the transport concept (now
with the key note), `tui/` keep-with-quarantine (the engineer's decision; inert and orphaned per
`mapping/build-tui-debris.md` §1, with the drift notes stated), and tests keep-the-shape (29 test
files + 5 factories confirmed; gaps enumerated). Nothing marked keep would ship a known production
problem: the `vllmCommandBuilder` keep explicitly excludes the vulnerable injection lines
(496/635, flagged fix-before-release), and the transport keep now states the renderer-key risk.

## F-1 · low · docs/product-brief.md:48-50

The new Engine × platform bullet ends "(open question 1)", but open question 1 is basalt's API
surface — how ModelBox should launch and talk to it, and whether the name is a public project or a
personal build. Nothing in it covers how vLLM and llama.cpp map to macOS/Linux, and none of the
four open questions does. A newcomer told the matrix is open question 1 would look there and not
find it. Minor consequence: the bullet is self-contained ("the requirements item must establish the
engine × platform matrix"), so nothing is left to guess — the pointer just misdirects.
Would: drop "(open question 1)" from the bullet, or fold the matrix into the open questions
(extend question 1 or add a fifth) so the pointer leads somewhere real.