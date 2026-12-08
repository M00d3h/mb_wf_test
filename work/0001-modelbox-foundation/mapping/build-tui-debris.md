# Build / tui / tests / debris mapping — subagent report, 2026-12-07

Source: Explore subagent delegated by the agent working with M00d3h on item 0001. Report as
received; raw evidence for `docs/prototype-assessment.md` (yet to be written). The keep / rebuild /
replace calls are made in the synthesis and approved by the engineer — this file is the evidence,
not the assessment.

---

# ModelBox prototype — mapping report (read-only, nothing modified)

Repo: `C:\Users\mohda\.vscode\modelbox_wf` (git). Prototype: `C:\Users\mohda\.vscode\modelbox_wf\modelbox_prototype`.

**Repo history context:** only 4 commits exist. The prototype arrived as one squashed snapshot — `973af12 chore(prototype): vendor modelbox_prototype as a plain snapshot`. There is **no per-file history** inside the prototype, so nothing can be date- or author-recovered from git. The real history lives in the predecessor repo (`llamafront`, referenced throughout the docs).

---

## 1. `modelbox_prototype/tui/` — Python Textual TUI

**What it is.** A complete, standalone terminal frontend for the same app, written in **Python + Textual** (not Rust, not Go, not Node). ~5,750 LOC across 12 modules.

**Key files** (all `C:\Users\mohda\.vscode\modelbox_wf\modelbox_prototype\tui\`):
- `app.py` (347) — `ModelBoxApp(Textual App)`, owns DB + server registry, llama.cpp/vLLM log→state patterns
- `modals.py` (1,866) and `screens.py` (954) — the bulk of the UI
- `command_builder.py` (690), `db.py` (538), `transport.py` (391), `hf.py` (292), `sysmetrics.py` (248), `markdown.py` (194), `config.py` (131), `model_status_bar.py` (82)
- `__main__.py` — entry point `python -m tui`
- `requirements.txt` — `textual>=0.70.0`, `httpx>=0.27.0`, `keyring>=24.0.0`

**Tracked vs untracked.** All 14 `.py` + `requirements.txt` are **tracked**. `tui/__pycache__/` (26 `.pyc` for cpython-312 *and* cpython-313) is **untracked** and correctly ignored by both `.gitignore` files.

**Does it share code with the Electron app?** No — it is a **deliberate, hand-maintained duplicate**. The module docstrings say so explicitly:
- `tui/transport.py`: *"mirrors src/renderer/src/lib/transport.ts exactly"*
- `tui/app.py`: *"mirrors processManager.ts exactly"*
- `tui/db.py` opens the **same SQLite file** as the GUI (`config.py:107 get_db_path()` → `%APPDATA%\modelbox\llamafront.db`, macOS `~/Library/Application Support/modelbox/`, Linux `$XDG_CONFIG_HOME/modelbox/`)

So the duplication is at the *behaviour* level (schema, command-line building, SSE transport, HF API), not at the code level. Nothing is imported across the boundary.

**Can it build/run today?** It **imports cleanly** — I verified with `python -B -c "import tui.app, tui.screens, tui.modals, tui.transport, tui.command_builder, tui.hf, tui.markdown, tui.sysmetrics"` → `TUI imports OK` (Python 3.13.5, textual 8.2.7 present globally). But:
- There is **no `pyproject.toml`, no `setup.py`, no venv, no lockfile** anywhere in the repo. Only a bare `requirements.txt`.
- **Zero tests.** No pytest config, no test files, no CI.
- **It is orphaned from the shipped app.** `tui_plan.md:5` and `:175-176` planned a PyInstaller binary bundled at `resources/tui/modelbox-tui.exe`; `resources/` contains only icons and `entitlements.mac.plist`, `electron-builder.yml` has no `extraResources`/`extraFiles`, and grepping `tui` across `src/`, `package.json` and `electron-builder.yml` returns **nothing**. The bundling phase (P6 in `tui_plan.md:265-273`) was never done.

**Verdict.** Keeping it as-is is cheap and low-risk — it's inert, tracked, and doesn't affect the Electron build. But "keep as-is" should mean *quarantine*, not *maintain*: it is a third implementation of the same backend logic that will silently drift. If a Rust rewrite happens, `tui/` becomes a **fourth** unless it's explicitly retired. Note also the plan/implementation divergence: `tui_plan.md` specified `sidebar.py`, `status_bar.py`, `styles.tcss` and a `db/` package; the shipped code has none of those (flat modules, `model_status_bar.py` instead). A `chat_panel.py` exists in `__pycache__` but **not** as source — it was deleted/merged and the stale bytecode is left behind.

**Keep-as-is cost to the repo layout:** it sits at `modelbox_prototype/tui/`, i.e. *inside* the Electron project, so `npm`/`tsc`/vitest ignore it but a reader assumes it's part of the build. Moving it to `prototype/tui/` or `archive/tui/` at the repo root would make the separation honest.

---

## 2. Build and packaging — **demo-grade, not production-ready**

**Key files**: `electron-builder.yml`, `electron.vite.config.ts`, `tsconfig.json` / `.node.json` / `.web.json` / `.test.json`, `package.json`, `scripts/build-icon.mjs`, `vitest.config.ts`, `resources/` (icons + `entitlements.mac.plist`), `release_rme/`.

### electron-builder.yml (`modelbox_prototype/electron-builder.yml`)
- **Targets:** win → `nsis` **x64 only** (no arm64, no portable/zip); mac → `dmg` arm64+x64. **No Linux target at all**, despite `build:linux` existing in package.json.
- **Signing:** none. No `win.signtoolOptions`/`certificateFile`, no `certificateSubjectName`, no timestamping. macOS has `hardenedRuntime: true`, `notarize: true` and entitlements, but **no `notarize.teamId`** and no documented `CSC_*`/`APPLE_ID` env contract — notarisation will fail or be silently skipped.
- **Auto-update:** **absent from config.** There is no `publish:` block, so nothing generates a real update feed. Instead `src/main/ipc/update.ipc.ts` hand-rolls a GitHub `releases/latest` API call against a **hardcoded** `RELEASES_OWNER = 'M00d3h'` / `RELEASES_REPO = 'ModelBox'`, does its own semver compare, and just opens the browser. No `electron-updater` anywhere. Silent/delta update is not a thing.
- **Stale evidence:** the built artifact `dist/win-unpacked/resources/app-update.yml` says `owner: M00d3h / repo: llama_launchpad` — a *different* repo name than the one in `update.ipc.ts`. Vestigial config from an earlier build.
- **Supply-chain smell:** `electronDownload.mirror: https://npmmirror.com/mirrors/electron/` — a Chinese mirror hardcoded for all platforms. Fine for a dev in-region; a red flag for a distributable Windows-first build (integrity/availability/trust story).
- `files:` excludes `!{spec.md}` but not the other dozen root `.md` files or the PNGs — most are outside the pack root anyway, but `release_rme/*.png` is tracked and would need checking against the pack.

### Actual shipped size (measured from `dist/win-unpacked/`)
- `dist/win-unpacked/` = **549 MB**; `resources/app.asar` = **105 MB**; `resources/app.asar.unpacked` = **100 MB**; installer `dist/modelbox-1.0.0-setup.exe` = **142 MB**.
- The 100 MB of unpacked native modules is `@img/sharp-win32-x64`, `@napi-rs/canvas`, and `better-sqlite3`. **`sharp` is in `dependencies` but is only used by `scripts/build-icon.mjs` (a build-time tool) and two renderer components** — it is shipping ~100 MB of native image libraries into the installer for icon generation. `@napi-rs/canvas` arrives as an `optionalDependencies` of a transitive package (`package-lock.json:12538`).
- `asarUnpack: resources/**` unpacks *all* of `resources/`, which currently holds ~8 MB of dead icon drafts (`old.png`, `old2.png`, `old3.png`, `old_icon.png`, `1icon.png`, `2icon.png`, `3icon.png`, `mb_l.png` — 11 tracked files, ~8 MB, none referenced).

### electron.vite.config.ts
Standard and clean: three targets (main/preload/renderer), `@shared`/`@main`/`@renderer` aliases, `external: ['better-sqlite3','keytar']`. **But there is a tracked stray duplicate**: `electron.vite.config.1771910571116.mjs` — a compiled/esbuild output of the same file, committed. Delete it.

### tsconfig split
Correct electron-vite layout: `tsconfig.json` (solution, references only) → `tsconfig.node.json` (main+preload+shared) / `tsconfig.web.json` (renderer+shared) / `tsconfig.test.json` (everything, `composite:false`, vitest globals). Two tracked build artefacts should not be committed: `tsconfig.node.tsbuildinfo` (72 KB) and `tsconfig.web.tsbuildinfo` (97 KB) — the root `.gitignore` lists `*.tsbuildinfo` but the prototype's own `.gitignore` does not, and they were committed before that.

### package.json scripts (`modelbox_prototype/package.json`)
- `build` = `typecheck && electron-vite build`; `build:win|mac|linux` = `build && electron-builder --<os>`. `build:linux` is dead (no Linux target configured).
- **Native module friction is real and documented:** `rebuild` / `rebuild:native` = `electron-rebuild -f -w better-sqlite3,keytar`; `test:db` = rebuild for Node → run DB tests → rebuild for Electron. `src/__tests__/helpers/makeDb.ts` has a header comment explaining the ABI mismatch dance. This is the single worst day-to-day papercut in the repo.
- **`npm run lint` and `npm run format` are broken**: eslint 9 and prettier are in devDependencies but there is **no `eslint.config.js`, no `.eslintrc.*`, no `.prettierrc*` anywhere** in the prototype. `electron-builder.yml` even excludes `.eslintrc.cjs`/`.prettierrc.yaml` that don't exist.
- Version is `1.0.0` but `dist/` contains installers for both `0.0.0` and `1.0.0`.
- No `repository` field, no `engines`, no `postinstall`.

### `scripts/`
One file only: `modelbox_prototype/scripts/build-icon.mjs` — a hand-written ICO encoder (BITMAPINFOHEADER + XOR/AND planes, 7 sizes) using `sharp`. Not wired into any npm script; `resources/icon.ico` is committed as a checked-in artefact. Cute, but it's the reason `sharp` is a runtime dependency.

### `release_rme/`
`modelbox_prototype/release_rme/` — **five tracked PNG screenshots** (`chat.png`, `hf.png`, `profiles.png`, `server.png`, `vllm_settings.png`, ~1 MB total, dated Jul 7). "rme" is almost certainly *release marketing/evidence*. Nothing references them (not README, not the builder config). They are release-note assets, not build inputs.

### CI
**There is none.** `.github/` at the repo root contains exactly one file: `.github/pull_request_template.md`. No workflows, no release automation, no signing/notarisation pipeline, no test job. For a Windows-first, three-platform, signed-and-notarised desktop app this is the largest single gap.

### Rust-rewrite migration signals
**Makes it easier:**
- Only **two** true native deps: `better-sqlite3` → `rusqlite`; `keytar` → `keyring`/`windows-sys` (`src/main/services/keychain.ts` already degrades gracefully to an in-memory map when keytar is missing, so the secret-store contract is thin and well-isolated).
- The backend is already a clean layer: `src/main/services/` (21 modules) and `src/main/db/repos/` are pure logic over SQLite + `child_process`, with IPC as a thin wrapper (`src/main/ipc/`, 13 modules). The command-builder/argv-parse/transport logic is the valuable, portable part.
- **`tui/` is effectively a second, language-portable specification** of that backend logic — `command_builder.py`, `transport.py`, `db.py`, `hf.py` read like a behavioural test suite for what a Rust core must do.
- `sharp`/`@napi-rs/canvas` can simply be dropped (they're only there for icon generation).

**Makes it harder:**
- **WSL2 is pervasive.** `src/main/utils/wslPath.ts`, `src/main/services/vllmModelScannerWsl.ts`, `deleteVllmModelFiles.ts`, `runtimeManager.ts` all carry UNC/path-translation logic; `ip_proposed_changes.md` documents a live WSL2-IP-vs-Windows-LAN-IP design problem. Any rewrite re-implements all of it.
- **Platform hardware probing**: `src/main/services/sysStats.ts` + `src/main/ipc/sysStats.ipc.ts` do GPU/vendor detection (NVIDIA/ROCm/Intel, per `fixes.md`).
- **Runtime acquisition** lives in `src/main/services/runtimeManager.ts` — the app *downloads* llama.cpp/vLLM binaries per platform at first run rather than bundling them. That download/verify/extract logic is a big chunk of the real surface area.
- The **renderer is the bulk of the codebase**: 36,359 LOC total in `src/`, of which `src/renderer` is 92 files and `src/main` is 49. A Rust rewrite does not touch ~60% of this; you'd still need a UI (Tauri? webview?) or a full React replacement.

---

## 3. Test coverage shape — **backend-heavy, renderer near-empty**

`modelbox_prototype/vitest.config.ts`: `globals: true`, `environment: 'node'`, v8 coverage, aliases matching the tsconfigs. Coverage `include` is `src/main/services/**`, `src/main/db/**`, `src/renderer/src/store/**`, `src/renderer/src/lib/**`, `src/shared/**`; `exclude` is `src/main/ipc/**` and `src/preload/**`.

**29 test files + 5 helpers** under `src/__tests__/`:

| Area | Files | Theme |
|---|---|---|
| `db/` | 9 | One per repo: models, profiles, vllmModels, vllmProfiles, conversations, messages, settings, serverInstances, misc. Real in-memory better-sqlite3. |
| `services/` | 9 | `commandBuilder`, `vllmCommandBuilder`, `commandLineParse`, `argvToProfileConfig`, `argvToVllmConfig`, `roundTrip`, `runtimeManager`, `huggingfaceHub`, `mcpManager` |
| `lib/` | 5 | `runtimeUtils`, `modelCapabilities`, `serverInstanceMatch`, `vllmModelPath`, `hfModelPublisher` |
| `shared/` | 3 | `appDefaults`, `hostPortMatch`, `vllmRuntime` |
| `utils/` | 2 | `ringBuffer`, `wslPath` |
| `store/` | 1 | `mcpStore` only |
| helpers | 5 | `makeDb`, `makeModel`, `makeProfile`, `makeSettings`, `makeVllmModel` — factories, not fixtures |

**What is *not* tested:**
- **Renderer components: zero.** 51 `.tsx` files in `components/` + `pages/`, no component tests. `@testing-library/react`, `happy-dom` and `jsdom` are all installed but the vitest environment is `'node'` and only `src/__tests__/store/mcpStore.test.ts` touches any DOM-ish API. The test tooling is set up and then not used.
- **All of `src/main/ipc/`** (13 modules) — excluded by config *and* untested.
- **`src/preload/`** — excluded.
- **Whole untested services:** `processManager`, `serverQueue`, `healthPoller`, `portChecker`, `sysStats`, `modelScanner`, `vllmModelScanner`, `vllmModelScannerWsl`, `keychain`, `ggufMetadata`, `ggufFileSizes`, `deleteModelFiles`, `deleteVllmModelFiles`. Note `processManager` and `serverQueue` are exactly the two modules `feedback.md` praises for log coalescing and queue protection — the riskiest concurrency code has no tests.
- **`tui/`: zero tests.**
- No e2e, no smoke test, no Playwright/Spectron.

**Shape verdict:** the pure, deterministic logic (argv building, path matching, schema) is well covered — that's the genuinely reusable asset. Everything with a side effect (spawning processes, polling health, scanning disks, the OS keychain, the UI) is untested. The DB tests carry a manual native-rebuild ritual, so in practice most contributors probably skip them.

---

## 4. Root-level debris inventory (`modelbox_prototype/`)

Everything below except the last row is **git-tracked** (verified with `git ls-files --error-unmatch`).

| Item | Tracked | What it is | Verdict |
|---|---|---|---|
| `cc.png`, `cc_light.png` | yes | Duplicate of `src/renderer/src/assets/cc.png` / `cc_light.png`; zero refs from root | **Discard** — duplicate |
| `claudecode-color.svg`, `huggingface-color.svg`, `mcp.svg`, `vllm-color.svg`, `llamacpp-icon.png` | yes | Duplicates of files in `src/renderer/src/assets/` that *are* imported by components (`Sidebar.tsx`, `InstancesTable.tsx`, `ModelPicker.tsx`, `ChatInput.tsx`) | **Discard from root** — the `assets/` copies are canonical |
| `download hover.png`, `download_sidebar_screenshot.png`, `interupt download title.png`, `misalign_dropdown.png`, `vllm_sampling.png` | yes | Bug screenshots — filenames literally describe defects (misaligned dropdown, interrupted download) | **Discard** — defect evidence, not assets. Note the misspelling "interupt" |
| `logov0.png` (300 KB), `mb_l2.2_transparent.png` (864 KB) | yes | Logo exploration drafts; `mb_l2.2_transparent.png` is byte-identical in size to `resources/icon.png` | **Discard** — superseded; `resources/` already holds the finals |
| `resources/old.png`, `old2.png`, `old3.png`, `old_icon.png`, `1icon.png`, `2icon.png`, `3icon.png`, `mb_l.png` (~8 MB) | yes | Icon iteration drafts. `asarUnpack: resources/**` means **all of this ships in the installer** | **Discard** — active production red flag |
| `release_rme/*.png` (5 files, ~1 MB) | yes | Release/marketing screenshots | **Keep but relocate** — move out of the app tree (e.g. repo-root `docs/screenshots/`) so they stop being near the pack root |
| `electron.vite.config.1771910571116.mjs` | yes | esbuild-compiled output of `electron.vite.config.ts`, accidentally committed | **Discard** — pure artefact |
| `tsconfig.node.tsbuildinfo`, `tsconfig.web.tsbuildinfo` (169 KB) | yes | TypeScript incremental build caches | **Discard** + add `*.tsbuildinfo` to `modelbox_prototype/.gitignore` (root ignore already has it) |
| `2026-04-26-230645-this-session-is-being-continued-from-a-previous-c.txt` | yes | A 672-byte Claude Code "conversation compacted" session header from `~\.vscode\llamafront` | **Discard** — agent transcript noise |
| `build/`, `dist/`, `out/` | **untracked** (ignored by both `.gitignore`s) | `build/config.gypi`; `out/{main,preload,renderer}`; `dist/` with `modelbox-1.0.0-setup.exe` (142 MB), `modelbox-0.0.0-setup.exe`, `latest.yml`, `win-unpacked/` (549 MB), `builder-debug.yml`, `builder-effective-config.yaml` | **Correctly ignored — safe.** But note `dist/latest.yml` and the 0.0.0/1.0.0 installers are evidence that releases were cut locally with no CI and inconsistent versioning |
| `C:UsersmohdaAppDataLocalTemptest_md.py` | **UNTRACKED** (`??` in `git status`) | See below | **Discard** |
| `tui/__pycache__/` (26 `.pyc`) | untracked (ignored) | Stale bytecode incl. a `chat_panel` module whose source no longer exists | Harmless; worth clearing |

### The stray `.py`
`modelbox_prototype/C:UsersmohdaAppDataLocalTemptest_md.py`, 563 bytes, **untracked**.

The filename is a mangled absolute Windows path (`C:\Users\mohda\AppData\Local\Temp\test_md.py`) with the backslashes stripped — someone passed a full path to a shell command from the wrong working directory. Odd encoding detail: `git status` renders the odd character as `C\357\200\272Users...` (U+F03A, the Windows invalid-character substitution glyph), while `find`/`ls` display it as a literal `:`. Either way it is a filename NTFS should not normally allow, which means it may be awkward to delete or rename with some tools.

**Contents:** a throwaway smoke test for `tui/markdown.py`. It does `sys.path.insert(0, r"C:\Users\mohda\.vscode\llamafront")`, imports `render_markdown` / `render_markdown_renderables`, renders a sample with bold/code/Python-fence/table, prints lengths and renderable type names, and ends with `print('All tests passed!')`.

**Does it matter?** No. It targets the *predecessor* repo (`llamafront`), not this one; it isn't wired to anything; and it's untracked. **Safe to discard.** Its only informational value is confirming that `tui/markdown.py` was exercised manually rather than by a test — consistent with the "zero tests in `tui/`" finding.

---

## 5. The prototype's own docs

All tracked, all at `modelbox_prototype/`.

| File | Size | What it is | Carry forward? |
|---|---|---|---|
| `README.md` | 6.9 KB | User-facing install/feature readme. Documents Win + macOS(Apple Silicon) only, and a first-run wizard that downloads llama-server. Already admits the SmartScreen "unrecognized publisher" warning. | **Yes** — it's the de-facto platform matrix, and the SmartScreen admission is evidence there's no code signing today. |
| `spec.md` | 15.7 KB | Original *"Llama Desktop (Windows) — Electron Spec Sheet"*: goal, non-goals, domain model (Model/Profile/Instance), hardcoded dev paths (`C:\Users\mohda\models`, a CUDA v13.1 path). | **Partly** — the domain model and non-goals are still valid; the hardcoded paths are not. |
| `ANALYSIS.md` | 12.2 KB | Architecture walkthrough of the *predecessor* `llamafront` app (process tree, folder layout, repos, IPC). Self-flagged as stale by the prompt in `wrong.md`. | **As a starting map only** — verify before trusting; it predates vLLM/WSL/MCP work. |
| `tui_plan.md` | 16.2 KB | The TUI implementation plan: full GUI parity, shared `llamafront.db`, independent process management, SSE streaming chat, **PyInstaller binary bundled at `resources/tui/`**, explicit "don't copy `coding_agent` code" constraint. Six phases P1–P6. | **Yes — the key decision to carry forward is that the bundling phase (P6) was never executed.** Either finish it or formally retire the TUI. Also: the plan's file structure diverges from what shipped. |
| `feedback.md` | 8.9 KB | Code review of the app: 7 "what's done well" + 12 prioritised issues. Names concrete offenders — ~600-line duplication between `chatStore.ts` `sendMessage` (471-882) and `regenerateFrom` (1068-1355), and a WSL command-injection vulnerability at `vllmCommandBuilder.ts` lines 496 and 635. | **Yes — highest-value doc here.** The injection finding and the chatStore duplication are real production blockers. |
| `feedback_plan.md` | 37.8 KB | Remediation plan for all 12 `feedback.md` issues plus 3 found during verification. Includes a correction: issue 4 (WSL injection) is *safe* at lines 655/762 (positional argv via `spawnAndStream`) and genuinely vulnerable only at 496/635. | **Yes** — this is the triaged, verified version of `feedback.md`. Use it, not the other. |
| `ip_proposed_changes.md` | 4.3 KB | Design proposal: show/copy the **Windows LAN IP (192.168.x.x)** instead of the WSL2 Hyper-V NIC IP (172.x.x.x) for vLLM instances, via a `connectionHost` runtime-only field in `src/shared/types.ts` plus a `netsh` port-forward. | **Yes** — an open, unimplemented design decision about WSL2 networking that any rewrite must resolve. |
| `fixes.md` | 4.5 KB | Unstructured scratch bug/idea log: model-not-marked-downloaded-when-dropped-in-dir, search bar freezing, mmproj path resetting itself, nvfp4 Qwen renamed to default, vision-disabled-still-allows-image-upload, "rocm/intel gpu stats, check linux ram cpu etc stats work", plus ~8 bare `claude --resume <uuid>` lines. | **Partly** — the bug list is a real QA backlog worth triaging; the `--resume` lines are pure noise. Also note it's the only place Linux/ROCm/Intel support is mentioned, and there is no Linux build target. |
| `wrong.md` | 45.6 KB | **A raw Claude Code terminal session transcript**, mojibake box-drawing and all, from `~/.vscode/llamafront` — showing an exploratory read of `ANALYSIS.md` and a Radix `Select` placeholder fix. | **No — discard.** Pure agent-output debris; 45 KB of it. |
| `CLAUDE.md` | 4.5 KB | Prototype-scoped agent instructions. | Keep for now; supersede with the repo-root `AGENTS.md`/`CLAUDE.md` when productionising. |

---

## Production red flags, ranked

1. **No CI of any kind** (`.github/` holds only a PR template) for a signed, notarised, three-platform desktop app.
2. **No code signing** on Windows and no `teamId` for macOS notarisation — the README already tells users to click through SmartScreen.
3. **No real auto-update**: no `publish:` block, no `electron-updater`; a hand-rolled GitHub API check against a hardcoded owner/repo that only opens a browser. Plus a stale `app-update.yml` naming a different repo (`llama_launchpad`).
4. **142 MB installer / 549 MB unpacked**, ~100 MB of which is `sharp` + `@napi-rs/canvas` native libs used only for icon generation.
5. **`asarUnpack: resources/**` ships ~8 MB of dead icon drafts** into every install.
6. **`npm run lint` / `npm run format` are broken** — no eslint or prettier config exists.
7. **Native-module ABI ritual** (`electron-rebuild` between Node and Electron) gates the DB test suite, so tests likely don't run in practice.
8. **No Linux build target** despite `build:linux`, despite `fixes.md` asking for Linux/ROCm/Intel support.
9. **Renderer is ~60% of the code with zero component tests**; all IPC and all process-lifecycle services untested.
10. **`tui/` is orphaned** — planned to be bundled into the installer, never was; no packaging, no tests, no reference from the app.
11. **Tracked build artefacts and duplicates**: `*.tsbuildinfo`, a compiled `electron.vite.config.*.mjs`, and ~14 root-level images that duplicate `src/renderer/src/assets/`.
12. **Open security finding** (WSL command injection, `vllmCommandBuilder.ts:496,635`) documented in `feedback.md`/`feedback_plan.md` with no evidence it was fixed.

### Shortcut-for-speed vs genuinely bad
- **Shortcut taken for speed (fine, just finish or cut it):** the TUI as an un-bundled prototype; `scripts/build-icon.mjs` hand-rolling an ICO encoder; the hand-rolled update check instead of `electron-updater`; missing eslint/prettier configs; `build:linux` script with no target; committed `.tsbuildinfo`.
- **Genuinely bad choices:** `sharp` + `@napi-rs/canvas` as runtime deps inflating the installer by ~100 MB; `asarUnpack: resources/**` shipping dead assets; the hardcoded `npmmirror.com` Electron mirror in a distributable build; zero CI plus zero signing for a signed-distribution product; and the deliberate triple-maintenance of backend logic across `src/main`, `tui/`, and (soon) a Rust core — with the WSL path/IPC surface duplicated each time.