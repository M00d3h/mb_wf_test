# Main-process mapping — subagent report, 2026-12-07

Source: Explore subagent delegated by the agent working with M00d3h on item 0001. Report as
received; raw evidence for `docs/prototype-assessment.md` (yet to be written). The keep / rebuild /
replace calls are made in the synthesis and approved by the engineer — this file is the evidence,
not the assessment.

---

# ModelBox main-process map (keep/rebuild/replace assessment)

Repo: `C:\Users\mohda\.vscode\modelbox_wf\modelbox_prototype`. Stack confirmed: Electron + electron-vite, better-sqlite3 (synchronous, single file), keytar, Zustand renderer stores. Single commit history ("vendor modelbox_prototype as a plain snapshot"), so no git archaeology available.

---

## 1. Persistence layer — `src/main/db/`

**Storage:** better-sqlite3, one file at `app.getPath("userData")/llamafront.db` (filename never renamed from the old app name). Singleton in `src/main/db/database.ts` (`getDb`, `closeDb`), `journal_mode = WAL`, `foreign_keys = ON`. No ORM; repos are plain functions.

**Schema** (string literal `SCHEMA` in `database.ts`, `initSchema` at line 145):
- `settings(key PK, value)` — KV blob, JSON-encoded values
- `models(id, name, gguf_path UNIQUE, model_dir, is_embedding, is_multimodal, detected_files JSON, + later cols max_context_tokens/block_count/quant_label)`
- `profiles(id, model_id FK CASCADE, name, active, config TEXT JSON, timestamps)` — **the model-config store**; `config` is one opaque JSON blob, no field-level columns
- `conversations`, `messages`, `folders`, `server_instances`, `mcp_servers`, `vllm_models`, `vllm_profiles`
- Triggers `single_active_profile_insert/update` (and vllm twins) enforce one active profile per model

**Migrations:** an array of ~15 `ALTER TABLE`/`CREATE INDEX` strings in `initSchema`, each wrapped in bare `try { db.exec(sql) } catch {}` with the comment "column already exists" — **the catch swallows every error, including genuine corruption**, so a failed migration looks identical to a no-op. Plus four data-touching functions run on *every* startup:
- `migrateLegacyDb()` (database.ts:17) — copies old `llamafront` userData DB over the current one **if the legacy file is larger**, including `-wal`/`-shm` sidecars. A stale/larger legacy copy silently replaces current data.
- `migrateVllmSchema()` (line 200) — table rebuild of `server_instances` with `PRAGMA foreign_keys = OFF`
- `migrateVllmProfiles()` (line 275) — creates default vllm profiles, then **unconditionally** `UPDATE vllm_models SET config_json = '{}' WHERE id IN (SELECT vllm_model_id FROM vllm_profiles)` (line 337) on every boot
- `deduplicateVllmPaths()` (line 356) — deletes/renames vllm model rows by path form; `normalizeVllmProfileConfigs()` (line 389) — rewrites every vllm profile's `config_json` to strip quotes

**Transactions:** essentially none. Only `seedDefaults` uses `db.transaction`. Multi-statement operations (`setActiveProfile`, `reassignModelIdAndDelete`, scanner delete/recreate loops, `setActiveVllmProfile`) run statement-by-statement.

**Upsert/save logic:**
- `models.repo.upsertModel` — `ON CONFLICT(gguf_path) DO UPDATE` overwriting name/dir/flags/metadata
- `profiles.repo.updateProfile` (line 65) — read-modify-write, `patch.config ?? current.config`, then **whole-blob REPLACE** of the `config` column. No merge, no version/updated_at guard, no transaction.
- `vllmModels.repo.updateVllmModel` — shallow `{...m.config, ...patch.config}` merge into the model-level blob (a *second* config store; see §2)

## 2. Config-rollback hunt — concrete mechanisms found

The defect ("configs don't save / roll back to old versions by itself") has **four real mechanisms in main**, plus one renderer race. Ranked by likelihood:

**(A) `modelScanner.scanModels` delete-and-recreate wipes custom configs — `src/main/services/modelScanner.ts` (highest confidence).**
- Runs automatically at app boot (`src/renderer/src/App.tsx` line 77, `bootModelScanDone`) and after every HF download (App.tsx line 140) and on manual scan.
- Orphan cleanup (lines 436–448): any model whose `gguf_path` is not in the *current scan's* path set gets `DELETE FROM profiles` + `DELETE FROM models`. A transient scan failure (WSL UNC `\\wsl$\` vs `\\wsl.localhost\` form mismatch, slow/unmounted drive, `statSync` throw in `walkGguf` which silently skips) therefore **deletes the user's profiles** and `ensureDefaultProfile` (line 20) recreates a factory-default "Default" profile → config visibly "rolls back to an old version by itself".
- Note the asymmetry: `vllmModels.repo.canonicalizePath` normalizes `\\wsl.localhost\` → `\\wsl$\`, and `deduplicateVllmPaths` exists for vllm — **the llama scanner has no such canonicalization**, so the same bug class it fixed for vllm is live for llama models.
- Same-dir merge `reassignModelIdAndDelete(m.id, survivorId)` (models.repo.ts:164): survivor is `byPath` or `sameDir[0]` ordered by `updated_at DESC`; it moves profiles/conversations/instances but **does not resolve active-flag conflicts** — which profile ends up active depends on trigger firing order. Nondeterministic "the wrong (old) profile is active".

**(B) Whole-blob last-writer-wins with no concurrency control (structural).**
`profiles.repo.updateProfile` replaces the entire `config` JSON. Whoever writes last wins; there is no field merge, no `updated_at`/version check, no transaction. Any writer holding a stale config object silently reverts fields. Renderer-side this is aggravated by `ProfileEditor.tsx`: 300 ms debounced auto-save (`persist`, line 280) of a **full config snapshot** built from local React state; `buildPatch` (line 253) *strips* `launchMode`/`customCommandLine` on every save, so an autosave after a "Apply custom command" reverts the profile to builder mode with pre-Apply values; the `useLayoutEffect` sync (line 151) compares `JSON.stringify(profile.config)` against `lastSavedConfigRef` and, on any mismatch it deems "external", **resets the form and cancels the pending timer** — a stale in-flight save can clobber a newer write from `LaunchCommandPanel`/apply-custom-command-line. This is renderer, but it is half of the save path the defect lives in.

**(C) vLLM dual-store + startup wipe.**
`vllm_models.config_json` and `vllm_profiles.config_json` are two stores for the same data. `migrateVllmProfiles` (database.ts:337) wipes the model-level blob to `'{}'` on **every startup** for any model that has a profile, while `vllm:update` IPC (`src/main/ipc/vllm.ipc.ts:95`) and `updateVllmModel` still write to it. Anything editing model-level config (rename flow, older UI) is silently discarded at next boot and the profile's older copy wins — a literal "rolls back to old version" on restart.

**(D) `migrateLegacyDb` (database.ts:17).** Size-based copy of the legacy `llamafront` DB (with WAL sidecars) over the current one. If a legacy directory lingers with a bigger file, current user data is replaced by the old snapshot on next launch.

**Not the cause (checked):** `server.ipc.ts` start/restart deliberately does *not* write ports back to the profile (comment at lines 55–58); `profiles:build-command` with `configOverride` is preview-only; `setActiveProfile`'s two UPDATEs are backstopped by triggers. IPC handlers always read fresh from DB (`getProfile` after write), so no stale-read-in-handler issue — the staleness lives in renderer state and the scanner.

**Shortcut vs bad choice:** (A)-merge and (C) are vibecoded shortcuts (patch-on-boot migrations instead of versioned ones). The missing path canonicalization for llama paths, the swallow-all migration `catch {}`, whole-blob config with no concurrency guard, and delete-based orphan cleanup are **genuinely bad choices** — they are the defect cluster.

## 3. Services — `src/main/services/` (21 files, ~6,700 lines)

- **Launch/stop:** `processManager.ts` — `spawn` (detached:false, windowsHide), in-memory `Map<string, ManagedProcess>` + `archivedLogs` Map, `RingBuffer` per instance, 48 ms log coalescing, `setState` writes DB via `serverInstances.repo.updateInstanceState` and pushes `server:state-change` / `server:log-chunk` to all windows. `serverQueue.ts` enforces one-at-a-time launches. `portChecker.ts` (35 lines). Port allocation in `server.ipc.ts`/`vllm.ipc.ts`: linear scan up to 100 ports with a `portsBeingStarted` Set — the Set is per-module (duplicated in both files) and check-then-act across processes is racy (another app can grab the port between check and bind).
- **Monitoring:** `healthPoller.ts` — `http.get /health` every 3 s, 30 s timeout, 200→running, 503→loading, maps `0.0.0.0`→`127.0.0.1`.
- **Command building:** `commandBuilder.ts` (275) tri-state flags, `commandLineParse.ts` (73, hand-rolled quote parsing), `argvToProfileConfig.ts` (275) / `argvToVllmConfig.ts` (167) reverse-map argv into config; `vllmCommandBuilder.ts` (558) with conda/venv/docker/WSL execution environments.
- **HF downloads:** `huggingfaceHub.ts` — **1,727 lines**, search/browse/README/raw fetch, token in keychain. Resume: yes — `.partial` files + HTTP `Range` (lines ~1546–1655), keeps partial on network error, deletes only on explicit cancel; `AbortSignal` cancel supported. **Checksums: none** (no sha256/etag verification anywhere).
- **MCP:** `mcpManager.ts` (312) — hand-rolled stdio/HTTP MCP client (`initMCPServers`, `getMCPTools`, `callMCPTool`, `shutdownMCP`, `reconnectServer`); servers stored in `mcp_servers` table (`mcp.repo.ts`); initialized in `src/main/index.ts` at startup; exposed via `src/main/ipc/mcp.ipc.ts`.
- **Other:** `keychain.ts` — keytar with service name still `'llamafront'`, and a **silent in-memory fallback** when keytar fails to load: API keys then vanish on restart with only a console.warn. `runtimeManager.ts` (799) manages downloaded llama.cpp runtimes. `modelScanner.ts` (453, see §2), `vllmModelScanner.ts` + `vllmModelScannerWsl.ts` (859 combined; WSL `find(1)` over 9P hacks). `sysStats.ts`, `ggufMetadata.ts`, `deleteModelFiles.ts`.

Vibecoded tells: 1,727-line single HF file; duplicated `portsBeingStarted` Set; WSL path-form special-casing patched in five places instead of one canonicalization; keytar fallback that loses data silently.

## 4. IPC — `src/main/ipc/` (13 files, ~105 handler registrations)

- **Shape:** all `ipcMain.handle` (invoke/handle), no fire-and-forget `send` from renderer except events pushed *to* renderer (`server:log-chunk`, `server:state-change`) via `webContents.send`. `index.ts` `wrapIpc` adds timing + `console.error` logging and rethrows — but note the registration files (`models.ipc.ts`, `profiles.ipc.ts`, `server.ipc.ts`, `vllm.ipc.ts`, `chat.ipc.ts`…) call `ipcMain.handle` **directly**, so `wrapIpc` is dead code for most channels.
- **Validation: essentially zero.** Handlers cast args (`modelId: string`, `id: string`) and pass them straight to repos/SQL. No runtime schema check (zod/ajv absent), no ownership checks, `profiles:create` accepts an arbitrary `ProfileConfig` object.
- **Error handling:** thrown Errors propagate to the renderer as rejected promises; no error codes/shapes. `console.error` of full errors could leak API-key-bearing command lines into logs.
- Modules: models (4 channels), profiles (11), server (10), vllm (16), chat/conversations (8), settings (5), sysStats (2), folders (4), huggingface (20), mcp (8), runtime (9), update (1).

## 5. utils / preload / shared

- `src/main/utils/`: `ringBuffer.ts` (43 lines, log ring), `wslPath.ts` (207, UNC parsing, `getWslVmIp`, `mkdirSafe`).
- `src/preload/index.ts`: single `contextBridge.exposeInMainWorld` typed `api` object mirroring every IPC namespace (~120+ methods, all `ipcRenderer.invoke`). No channel allowlist beyond the typed surface; fine pattern, large surface.
- `src/shared/`: `types.ts` (659 lines — every DTO shared across processes), `appDefaults.ts` (12), `hostPortMatch.ts` (19), `apiKeyMask.ts` (6), `vllmRuntime.ts` (9, `normalizeVllmRuntime`). Genuinely shared, no duplication found.

## 6. Tests — `src/__tests__/`

Layout: `db/` (9 repo test files), `services/` (9), `lib/` (5), `shared/` (3), `utils/` (2), `store/` (1: `mcpStore.test.ts`), `helpers/` (makeDb, makeModel, makeProfile, makeSettings, makeVllmModel). Vitest.

**Critical caveats:**
- All db tests `describe.skipIf(!sqlite)` — they **silently skip** unless better-sqlite3 is rebuilt for Node ABI (`npm run test:db`). In a default `vitest` run the entire persistence layer may be untested.
- `helpers/makeDb.ts` hand-copies the schema ("mirrors database.ts exactly" — it already drifts: no `is_multimodal` on vllm_models in the copy, none of the four data migrations). **The real migrations — including the wiping ones — are never executed in tests.**
- `db/profiles.repo.test.ts` covers create/list/getActive/trigger/setActive/update (incl. "partial update preserves unchanged fields")/delete/duplicate — i.e., the *happy-path* repo functions, and yes it exercises `updateProfile`'s config round-trip. But **nothing tests the actual defect path**: no test of `modelScanner` (orphan deletion, `reassignModelIdAndDelete`, survivor selection, WSL path forms), no test of `migrateVllmProfiles`' config wipe, no test of concurrent/scanned-while-editing interleavings, no IPC-handler tests at all.
- Services tests cover pure logic (commandBuilder, argv parsing, HF helpers, MCP manager) — good shape, but the file-system/process lifecycle services (processManager, modelScanner, healthPoller interaction) are untested.

## Bottom line for keep/rebuild/replace

- **The rollback bug is explained**: `modelScanner`'s boot-time delete-and-recreate of "orphaned" models (with no WSL path canonicalization for llama paths) destroys user profiles and recreates defaults; compounded by whole-blob `config` REPLACE with last-writer-wins semantics, the vllm dual-store startup wipe, and the legacy-DB size-based copy. The repo functions themselves are mostly correct in isolation — the *orchestration* (scanner + migrations + renderer debounced full-snapshot saves) is what reverts data.
- **Keep-worthy:** shared types, repos' CRUD core, commandBuilder/argv parsing (well tested), HF resume logic, healthPoller, keychain concept.
- **Rebuild:** the migration story (versioned, transactional, no data-wiping "normalizers"), the scanner (canonical paths, tombstones instead of delete+recreate), config saves (field-level merge or versioned optimistic concurrency, transactions), IPC validation.
- **Replace:** the 1,727-line HF file split-up, hand-rolled MCP client (use SDK), keytar fallback behavior.