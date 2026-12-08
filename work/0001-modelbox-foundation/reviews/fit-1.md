# fit-1: 0001-modelbox-foundation

Verdict: **Revise** (1 medium, 2 low)

Focus: fit — the fitness of the item's two foundation documents (`docs/product-brief.md`,
`docs/prototype-assessment.md`). Per the plan's review step: (1) could someone who wasn't in the
conversation start the requirements from the brief alone, and what would they have to guess?
(2) are the "keep" calls in the assessment justified, and would anything marked keep cause trouble
in production? Reviewed from the repository only; keep calls spot-checked against
`modelbox_prototype/` and the three mapping reports under `work/0001-modelbox-foundation/mapping/`.

## What holds up

**Brief.** A newcomer can start requirements from `docs/product-brief.md` alone: who, problem,
what it does, what success looks like, constraints and open questions are all present, the
engineer's own words are quoted where they matter (the success criterion), UI fidelity is a stated
constraint, and every genuinely unknown is flagged as an open question (basalt's API surface, scope
boundaries, the rename/migration path, Rust-vs-Electron) with pointers into the assessment rather
than silent assumptions. One guess remains — F-3 below.

**Assessment — keep calls that are justified:** shared contract (`src/shared/types.ts` confirmed 659
lines; `lib/ipc.ts` confirmed 13 lines), persistence schema and repo CRUD core (the defect cluster
is correctly located in the orchestration — migrations, scanner, save path — not the repo functions,
and the rebuild rows say so), engine command building and argv parsing (tests confirmed present in
`src/__tests__/services/`; the `vllmCommandBuilder` injection lines are explicitly excluded from the
keep), renderer look (justified by the UI-fidelity constraint, with the extraction caveats stated),
Zustand store boundaries except `chatStore`, `tui/` keep-with-quarantine (the engineer's decision,
with honest drift and placement caveats), and tests keep-the-shape with the gaps enumerated. The
F-1 and F-2 findings below are the only keep calls with a problem.

## F-1 · medium · docs/prototype-assessment.md:59

§4's keep list — "Keep (well tested, portable)" — includes `healthPoller.ts`, but it has no tests:
`src/__tests__/services/` holds nine test files and none is for healthPoller (verified), and the
same document's §9 and `mapping/build-tui-debris.md` §3 both list healthPoller as untested. The
stated reason for this keep is therefore false, and untested side-effect code is exactly the gap
§9 identifies — a reader who trusts "well tested" keeps it into production with no coverage.
Would: drop healthPoller from the "well tested" justification — either keep it on an honest reason
(small, pure-ish polling logic worth testing during the rebuild) or list it under "keep, but add
tests", consistent with §9.

## F-2 · low · docs/prototype-assessment.md:82

§6 keeps "the `lib/transport.ts` fetch-to-server concept for chat streaming" without noting that
this concept carries the server API key into the renderer (`transport.ts` takes `apiKey` and sets
the `Authorization` header in renderer code, fetched over `server:get-api-key` — verified; the
mapping notes the split is "leaky by design in chat"). §6 separately flags the rehype-raw XSS
surface and the broad `window.api` as replace/fix — but a key living in renderer memory is what
makes any such exposure cost secrets, so the keep and the security fix interact. Would: add a
caveat to the keep line — keep the streaming concept, but the rebuild should weigh keeping the key
in main (or state why renderer-held keys are acceptable after the rehype-raw fix).

## F-3 · low · docs/product-brief.md:25,46

The brief lists engines ("llama.cpp, vLLM and basalt — for now") and platforms ("Windows, macOS,
Linux") but never says which engine applies on which platform: basalt is run in WSL (open question
1 says so), i.e. Windows-only, and nothing says how vLLM or llama.cpp map to macOS/Linux. Someone
starting requirements from the brief alone has to guess the engine × platform matrix. Would: one
line in Constraints or What it does — which engines are expected on each platform, or an explicit
"unknown, requirements to settle" so the guess is named rather than silent.