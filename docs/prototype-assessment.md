# Prototype assessment — ModelBox

Item 0001 · written 2026-12-07 · agent (Claude Code) with M00d3h · branch `feature/0001-modelbox-foundation` · PR pending

**What this is.** What survives from the vibecoded prototype (`modelbox_prototype/` — an Electron + React desktop app for local LLMs), so production builds on a known foundation. For each technology and code area: **keep**, **rebuild** or **replace**, with reasons and file paths. No estimates, no timelines.

**Method.** The code was read, not run — the engineer's decision (`work/0001-modelbox-foundation/inputs/engineer-notes.md`). Three mapping passes feed this document — main process and persistence, renderer and UI, tui/build/tests/debris — kept as received under `work/0001-modelbox-foundation/mapping/`. Claims cite paths; the mapping reports carry the detail.

**Decisions already made by the engineer** (`inputs/engineer-notes.md`, revised in `brief.md`
round 3): the UI stays as close as possible to the current implementation; the MCP integration
keeps; `tui/` keeps — and will be actively finished after the app rebuild.

**Status.** These are proposals. The fresh-session review (plan step) checks them; the engineer's approval makes them final.

## Verdicts at a glance

| Area | Verdict | In one line |
|---|---|---|
| Shared contract (`src/shared/`, preload) | **Keep** | The typed UI↔main contract; the healthiest part of the architecture |
| Persistence schema + repo CRUD | **Keep** | Tables and CRUD core are sound in isolation |
| Persistence migrations + config save | **Rebuild** | The rollback defect lives here |
| Model / WSL scanner | **Rebuild** | Delete-and-recreate of "orphans" wipes user configs |
| Engine command building, argv parsing | **Keep** | Well tested, portable |
| Process lifecycle (spawn, queue, ports, health) | **Rebuild** | The riskiest concurrency code; zero tests |
| Hugging Face hub | **Replace** | 1,727-line file; resume is good, checksums absent |
| MCP client | **Replace** | The SDK is already a dependency; the hand-rolled client isn't |
| Keychain | **Rebuild** | Silent in-memory fallback loses API keys on restart |
| IPC | **Rebuild** | Keep the shape; add validation and error shapes |
| Renderer look (CSS, constants, fonts, keyframes) | **Keep** | The refined UI — extract, don't rewrite |
| Renderer structure (pages, stores, component pairs) | **Rebuild** | Monoliths, diverged llama/vLLM pairs, no focus traps |
| Renderer security + offline gaps | **Replace / fix** | rehype-raw XSS surface; fonts and icons fetched at runtime |
| `tui/` | **Keep — finish it later** | An early version; the engineer will build it further after the app rebuild |
| Build / packaging | **Rebuild** | Demo-grade: no CI, no signing, no real auto-update, no Linux target |
| Tests | **Keep shape, fill gaps** | Pure logic covered; side effects, IPC and UI are not |
| Root debris | **Discard / relocate** | Cleanup is a later item, not this one |

## 1. Shared contract — `src/shared/`, `src/preload/` — **Keep**

`src/shared/types.ts` (659 lines, ~60 interfaces) is the single UI↔main contract; `appDefaults.ts`, `hostPortMatch.ts`, `vllmRuntime.ts`, `apiKeyMask.ts` are genuinely shared with no duplication. The preload surface (`src/preload/index.ts`, ~17 namespaces, ~90 typed methods) mirrors every IPC namespace and is imported through a 13-line `lib/ipc.ts`. Exercised by `src/__tests__/shared/` and the repo tests. This is the foundation every later item builds on; it keeps as-is and grows with the product.

## 2. Persistence — `src/main/db/` — schema and repos **keep**; migrations and config save **rebuild**

**Keep.** The table set (`models`, `profiles`, `conversations`, `messages`, `folders`, `server_instances`, `mcp_servers`, `settings`, plus the vLLM twins), WAL + foreign keys (`src/main/db/database.ts`), the `single_active_profile` triggers, and the repos' CRUD core — the repo functions are mostly correct in isolation (`mapping/main-process.md` §1).

**Rebuild.** The migration story and the config-save path are where the engineer's reported defect lives:

- **Migrations**: ~15 `ALTER TABLE` strings each wrapped in a bare `try { … } catch {}` that swallows every error including real corruption, plus four data-touching functions that run on *every* boot — including `migrateVllmProfiles` unconditionally wiping the model-level config blob (`database.ts:337`) and `migrateLegacyDb` copying a larger legacy `llamafront` DB (with WAL sidecars) over the current one (`database.ts:17`). Versioned, transactional migrations; no data-wiping "normalizers".
- **Config save**: `profiles.repo.updateProfile` (`profiles.repo.ts:65`) replaces the whole `config` JSON blob — last writer wins, no field merge, no version guard, no transaction. Renderer-side this is aggravated by `ProfileEditor.tsx`'s 300 ms debounced full-snapshot autosave, whose `buildPatch` (`ProfileEditor.tsx:253`) strips `launchMode`/`customCommandLine` on every save. Field-level merge or versioned optimistic concurrency, in transactions.
- **Test drift**: `src/__tests__/helpers/makeDb.ts` hand-copies the schema and already drifts (missing `is_multimodal` on vllm_models, none of the four data migrations) — the wiping migrations are never executed in tests.

**Naming decision deferred to the engineer.** The old app name is baked in: DB file `llamafront.db`, keychain service `'llamafront'`, storage keys `llamafront-theme` / `llamafront.sidebar.folderCollapseState`, plus the typo key `llamafont-models-library`. Renaming to ModelBox means a data-migration decision for anyone who has used the prototype. See Open decisions.

## 3. Model / WSL scanning — `src/main/services/modelScanner.ts`, `vllmModelScanner*.ts`, `src/main/utils/wslPath.ts` — **Rebuild**

This is the primary mechanism of the rollback defect (`mapping/main-process.md` §2A). At boot, after every HF download, and on manual scan, `scanModels` deletes any model whose `gguf_path` is not in the *current scan's* path set — `DELETE FROM profiles` + `DELETE FROM models` (`modelScanner.ts:436–448`) — and `ensureDefaultProfile` (`modelScanner.ts:20`) recreates a factory-default "Default" profile. A transient scan miss therefore erases the user's configs and the app "rolls back to an old version by itself". Contributing factors: WSL UNC path forms (`\\wsl$\` vs `\\wsl.localhost\`) are special-cased in five places while the llama scanner has no canonicalization at all (the vLLM side got `canonicalizePath` and `deduplicateVllmPaths` — the fix was applied to one engine, not the bug class); `statSync` throws silently skip; same-dir merge `reassignModelIdAndDelete` (`models.repo.ts:164`) doesn't resolve active-flag conflicts, so the surviving active profile is nondeterministic.

**Rebuild as:** one path-canonicalization utility; never delete on a scan miss (tombstone or flag instead); scan-failure handling that fails closed; active-flag conflict resolution in merges; tests for the scanner — it has none today.

## 4. Engine integration — `src/main/services/` — pure logic **keeps**; lifecycle **rebuilds**; three **replace**

**Keep (portable logic):** the well-tested `commandBuilder.ts`, `vllmCommandBuilder.ts` (except the injection lines below), `commandLineParse.ts`, `argvToProfileConfig.ts` / `argvToVllmConfig.ts`, and the HF resume mechanism (`.partial` + HTTP `Range`, `huggingfaceHub.ts` ~1546–1655). Also keep the concepts of `healthPoller.ts` (3 s polling, 503→loading), `serverQueue.ts` (one-at-a-time launches) and `processManager.ts` (log coalescing, ring buffers) — none of the three has tests today (§9); they need tests when the lifecycle is rebuilt.

**Rebuild:** `processManager.ts` + `serverQueue.ts` — the riskiest concurrency code in the app, with zero tests; port allocation (the `portsBeingStarted` Set is duplicated per module and check-then-act across processes is racy); `keychain.ts` — the silent in-memory fallback when keytar fails loses API keys on restart with only a `console.warn`; `runtimeManager.ts` — per-platform runtime download/verify/extract needs checksum verification.

**Replace:**
- `huggingfaceHub.ts` — 1,727 lines in one file; split it. Resume logic keeps; **checksums are absent everywhere** (no sha256/etag verification on downloads).
- `mcpManager.ts` — a hand-rolled stdio/HTTP MCP client while `@modelcontextprotocol/sdk` is already a declared dependency. Use the SDK. (The engineer's decision that MCP keeps stands; the *client implementation* is what gets replaced.)
- **Security — fix before any public release:** WSL command injection at `vllmCommandBuilder.ts:496` and `:635`. This is documented in the prototype's own `feedback.md`, triaged and verified in `feedback_plan.md` (lines 655/762 are safe — positional argv; 496/635 are genuinely vulnerable), with no evidence it was fixed. The engineer decides whether to record it in `work/issues/` now or fold it into the first build item.

**Shortcut vs bad choice, here:** the hand-rolled update check and the ICO encoder are shortcuts (fine, finish or cut); the injection lines, the keytar fallback, and the missing checksums are genuinely bad choices.

## 5. IPC — `src/main/ipc/` — **Rebuild** (keep the shape)

~105 handlers across 13 modules, all `ipcMain.handle`; `wrapIpc` (timing + logging) is dead code for most channels because the registration files call `ipcMain.handle` directly. **Validation is essentially zero**: handlers cast args and pass them straight to repos/SQL — no runtime schema check, no ownership checks; `profiles:create` accepts an arbitrary `ProfileConfig`. `console.error` of full errors could leak API-key-bearing command lines into logs. Keep the invoke/handle shape and the typed preload mirror; add a validation layer and error shapes; decide wrapIpc's fate; tests are zero today (the folder is excluded from coverage).

## 6. Renderer — the look **keeps**; the structure **rebuilds**; security and offline gaps **replace/fix**

The engineer refined this UI heavily and wants production as close as possible to it (`inputs/engineer-notes.md`). The mapping found there is **no shared design system** — the look is encoded in (`mapping/renderer-ui.md` §3):

1. `src/renderer/src/index.css` — the `html.light` zinc-remap light-mode mechanism, custom keyframes (`picker-*`, `main-route-enter`, `think-shimmer`) with reduced-motion guards, scrollbar styling;
2. per-file class-string constants (`INPUT_CLASS_BASE`, `inputBaseCore`/`idleUnsetLook`, the `hfDownloadButton*`/`hfFileRow*` set, `COMMAND_BOX_FRAME_*`, the `flyoutPanel` string duplicated in 3 files, `serverStateBadgeConfig`);
3. the signature visual language: rounded-2xl zinc cards with faint rings, cyan-500 accent, w-14 icon rail, `settings.fontSize` driving root sizing, tabular-nums mono stats.

**Keep:** all of the above — lift the exact class strings (or extract the per-file constants into a shared module *without changing values*), keep the zinc remap, fonts, keyframes and fontSize mechanism. Introducing a component library (shadcn/Radix variants) would silently drift every detail. Also keep: the Zustand store boundaries (except `chatStore`), the `lib/transport.ts` fetch-to-server concept for chat streaming, and `prefers-reduced-motion` handling. Note on the transport keep: today the API key is fetched over IPC and kept in renderer memory (`transport.ts` sets the Authorization header there) — that amplifies the rehype-raw exposure flagged below, so a rebuilt transport should keep keys out of the renderer.

**Rebuild:** decomposition of the monoliths (`HuggingFacePage.tsx` 2552 lines, `SettingsPage.tsx` 2052, `MessageThread.tsx` 1829, `ChatInput.tsx` 1585, `chatStore.ts` 1404); unify the **six diverged llama/vLLM component pairs** (ProfileEditor vs VllmProfileEditor differ by ~959 lines on 789-line files — every field change must be made twice); replace the hand-rolled modals and dropdowns (four in HuggingFacePage, plus ArchivedChatsMenu, DocumentPreviewModal, PdfPagesPreviewModal, ImageLightbox, `SettingsMenuSelect`) with the Radix primitives already in `package.json` — the hand-rolled ones have `aria-modal` and Escape but **no focus trap and no initial focus**; a systematic light/dark pass over the `theme === "light" ? … : …` ternaries in 30+ files.

**Replace / fix before production:**
- **rehype-raw on untrusted HF READMEs** (`components/hf/HfReadmeMarkdown.tsx:117`) renders raw HTML from third-party model cards with `sandbox: false` and a broad `window.api` in the renderer — a real XSS/IPC-exposure surface. (Second security finding; see Open decisions.)
- **Google Fonts `<link>`** in `index.html` and **Iconify runtime fetching** (`api.iconify.design`, no offline collection registered) — an offline desktop app whose fonts and file-type chips need the internet. Bundle both locally.
- Dead dependencies (9 unused Radix packages, `class-variance-authority`, `@testing-library/react`/`jest-dom`/`user-event`/`msw` with zero imports), dead assets, the `ErrorBoundary.tsx` copied-from-another-template theming (renders wrong in light mode), the three colliding floating panels (all pinned `fixed bottom-4 right-2 z-[200]`, no collision management), and the `StreamingText.tsx` typewriter whose timer chain is never cleared on unmount.
- i18n is absent (hardcoded English) — fine for now; note it for the requirements item rather than build it now.

## 7. `tui/` — **Keep: finish it after the app rebuild** (the engineer's decision, revised 2026-12-07)

A complete standalone terminal frontend in **Python + Textual** (~5,750 LOC, 12 modules, `modelbox_prototype/tui/`), all tracked, imports cleanly (verified by the mapper), zero tests, zero packaging. It is an orphan from the shipped app: `tui_plan.md` planned a PyInstaller binary bundled at `resources/tui/modelbox-tui.exe` (phase P6) — never executed; nothing in `src/`, `package.json` or `electron-builder.yml` references it. It opens the **same SQLite file** as the GUI and deliberately mirrors backend behaviour by hand (`transport.py` "mirrors transport.ts exactly", `app.py` "mirrors processManager.ts exactly").

The engineer's decision, revised 2026-12-07 (`brief.md` round 3): the TUI is **not quarantined**. It is a very early version, and the engineer wants to finish building it in this project **after the app is rebuilt**. What follows:

- **Sequencing:** it is future work — after the app rebuild. When it becomes an item it will need its own plan; today it has zero tests, no packaging, and a plan (`tui_plan.md`) whose file structure diverges from what shipped.
- **Drift:** the TUI hand-mirrors backend behaviour and opens the same SQLite file. If the app is rebuilt — especially in Rust — the TUI's mirrored logic must track the rebuilt backend; whoever finishes it should plan for that, or move toward shared logic between app and TUI.
- **Layout:** it sits inside the Electron project tree, where npm/tsc/vitest ignore it but readers may assume it's part of the build. Staying put or moving to a top-level directory is a layout decision for when it becomes active work.
- `__pycache__` holds stale bytecode for a deleted `chat_panel` module — harmless, worth clearing when it becomes active.

## 8. Build / packaging — **Rebuild** (demo-grade today)

For a Windows-first, three-platform, publicly distributed desktop app (`inputs/engineer-notes.md`), the packaging is the largest single gap (`mapping/build-tui-debris.md` §2):

- **No CI of any kind** — `.github/` holds only the PR template. No workflows, no release automation, no signing/notarisation pipeline, no test job.
- **No code signing on Windows** (the README already tells users to click through SmartScreen) and **macOS notarisation without a `teamId`** — it will fail or be silently skipped.
- **No real auto-update**: no `publish:` block, no `electron-updater`; `src/main/ipc/update.ipc.ts` hand-rolls a GitHub `releases/latest` check against a hardcoded owner/repo and just opens the browser. A stale built artifact (`app-update.yml`) names a different repo (`llama_launchpad`).
- **No Linux target** despite `build:linux` existing and the engineer's Windows/macOS/Linux constraint. Win is nsis x64 only.
- **The installer ships dead weight**: 142 MB installer / 549 MB unpacked, ~100 MB of which is `sharp` + `@napi-rs/canvas` native libraries used only for icon generation (`sharp` sits in `dependencies`); `asarUnpack: resources/**` ships ~8 MB of dead icon drafts into every install.
- **Supply-chain smell**: `electronDownload.mirror` hardcodes `npmmirror.com` for all platforms.
- **Tooling broken or ritualised**: `npm run lint` / `npm run format` have no config files at all; the better-sqlite3/keytar ABI rebuild ritual gates the DB tests, so they likely don't run in practice; tracked build artefacts (`*.tsbuildinfo`, a compiled `electron.vite.config.*.mjs` duplicate).

Rebuild for production: signing + notarisation with a documented secret contract, CI (test, lint, build, release), `electron-updater` or a decision against auto-update, a Linux target, the dependency diet, and resource hygiene.

## 9. Tests — **Keep the shape, fill the gaps**

29 test files + 5 factories under `src/__tests__/` (vitest). The pure, deterministic logic is well covered — repo happy paths, `commandBuilder`, argv parsing, HF helpers, MCP manager, shared utilities. That's the genuinely reusable asset; keep it.

The gaps are where the side effects are: DB tests **silently skip** unless better-sqlite3 is rebuilt for the Node ABI (`describe.skipIf(!sqlite)`), so a default `vitest` run may test no persistence at all; `makeDb.ts` drifts from the real schema; **nothing tests the defect paths** (scanner orphan-deletion, merge survivor selection, the vllm config wipe, concurrent saves); all of `src/main/ipc/` and `src/preload/` are excluded and untested; `processManager`, `serverQueue`, `healthPoller`, `keychain` and every scanner are untested; the renderer has **zero component tests** (testing-library/msw/jest-dom installed, unused); `tui/` has zero tests; no e2e or smoke test.

## 10. Root debris — **Discard / relocate** (a later item)

Full inventory with tracked/untracked status and per-file verdicts: `mapping/build-tui-debris.md` §4. Summary: duplicate images and bug screenshots at the root (**discard** — the `src/renderer/src/assets/` copies are canonical), icon drafts in `resources/` that ship in the installer (**discard**), `release_rme/*.png` release screenshots (**keep, relocate** out of the app tree), tracked build artefacts and the compiled config duplicate (**discard**), `wrong.md` — a 45 KB raw agent transcript (**discard**), a session-header `.txt` (**discard**), and the stray untracked `C:UsersmohdaAppDataLocalTemptest_md.py` — a throwaway smoke test targeting the predecessor repo (**safe to discard**). This item changes no code; cleanup is proposed as a separate small-change item when the engineer wants it.

## What the prototype does that requirements don't cover yet

`docs/requirements.md` is still a stub — everything below is uncovered by definition. This is the feature inventory the future requirements item must cover, drawn from the mapping:

- **Model configs**: create/edit/duplicate/activate configs per model; quick switching; launch; llama and vLLM config shapes; custom command lines vs builder mode.
- **Model library**: scan local GGUF dirs (incl. WSL paths); embedding/multimodal detection; vLLM models; interrupted-download resume.
- **Hugging Face browser**: search, trending/downloads sort, model cards/README, GGUF file rows with VRAM/RAM-aware hints and offload tiers, download with directory picker, overwrite prompt, mmproj/vision prompts.
- **Chat**: conversations/folders/archive; streaming with think/tool_call/image/pdf markers; attachments (PDF text + pages, images); MCP tool panel with approval loop; regenerate/edit/copy/delete; temp chats; tokens/sec and context stats.
- **Server management**: one-at-a-time launch queue; port allocation; health polling; log viewer; system stats with GPU/vendor detection.
- **Runtime manager**: download llama.cpp runtimes per platform at first run.
- **MCP**: server registry, tools, permissions (always-allow).
- **Settings / shell**: theme, font size, data dirs, HF token, Claude Code integration, update check; first-run wizard; light/dark themes; keyboard list navigation.
- **Engine question**: the engineer names **basalt** as a WSL engine alongside vLLM and llama.cpp — the prototype integrates only llama.cpp and vLLM, so basalt support is net-new work for requirements to scope (`brief.md` round 2: an inference engine run in WSL at `/sabrent/basalt`, the v0.70 one; its API surface and whether it's a public project or a personal build are open questions).
- **TUI**: an early Python/Textual version; the engineer will finish it in this project after the app rebuild (§7) — requirements should cover it as later scope. Requirement from the engineer (2026-12-08): the TUI uses **Nerd Font icons**, so it must run in a terminal that supports Nerd Font glyphs — the requirements need to state this as an environment prerequisite (or a fallback when glyphs are unsupported).
- **Quality constraints the prototype fails today**: config persistence reliability (the engineer's success criterion — §2–3), the two security findings (§4, §6), offline fonts/icons (§6), API-key survival across restarts (§4).

## Open decisions for the engineer (not this item)

1. **Rust vs Electron.** The engineer is considering a Rust rewrite for performance (`inputs/engineer-notes.md`). Signals both ways (`mapping/build-tui-debris.md` §2): *easier* — only two true native deps (better-sqlite3 → rusqlite, keytar → keyring/windows-sys), the backend is already a clean layer, `tui/` reads as a portable behavioural spec of it, sharp/canvas can be dropped; *harder* — the renderer is ~60% of the code (36,359 LOC in `src/`, 92 renderer files) and a Rust rewrite doesn't touch it — you'd still need a UI shell (Tauri? webview?) or a full React replacement; WSL path/UNC logic is pervasive; runtime download/verify is a big surface. This item decides nothing; the rewrite belongs to a later architecture item. Note the keep-list above is mostly logic, contract and look — all shell-portable, and the UI-fidelity goal is independent of the shell.
2. **llamafront → ModelBox rename** and the data-migration path for existing prototype users (§2).
3. **Where `tui/` lives** — resolved 2026-12-07: it stays and will be actively finished after the app rebuild (§7); the repo-layout question moves to that future work.
4. **WSL networking** — `ip_proposed_changes.md` proposes showing the Windows LAN IP instead of the WSL2 NIC IP via a `connectionHost` field plus `netsh` port-forwarding; unimplemented, and any rewrite must resolve it.
5. **The two security findings** — WSL command injection (`vllmCommandBuilder.ts:496,635`) and rehype-raw on untrusted HF READMEs (`HfReadmeMarkdown.tsx:117`): record in `work/issues/` now, or fold into the first build item. The engineer decides.