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