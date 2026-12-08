---
title: rehype-raw renders untrusted HF READMEs with renderer IPC exposure
severity: high    # high | medium | low, by consequence, not by effort to fix
state: open         # open | in-progress | done | wontfix
found: 2026-12-07
found_by: 0001 prototype assessment
---

# rehype-raw renders untrusted HF READMEs with renderer IPC exposure

`modelbox_prototype/src/renderer/src/components/hf/HfReadmeMarkdown.tsx:117`
renders raw HTML from third-party Hugging Face model cards through `rehype-raw`
with `sandbox: false`, in a renderer that has a broad `window.api` surface. The
renderer also holds the transport API key in memory (assessment §6), so any XSS
here reaches both the IPC bridge and the key. Full context in
`docs/prototype-assessment.md` §6.

## How it fails

A malicious or compromised model card on Hugging Face ships HTML/JS that executes
in the app's renderer. With `sandbox: false` and the full `window.api` exposed,
that script can call IPC handlers — which today do essentially no validation
(assessment §5) — and read the API key. Trigger: browsing the affected model's
page.

## Why it wasn't fixed then

Out of scope for 0001: the prototype is a read-only reference and nothing builds
on it yet. The engineer deferred it at close (2026-12-07): fold into the first
build item.

# Fix

In the rebuilt renderer: drop `rehype-raw` or render untrusted markdown in a
sandboxed iframe / webview with no IPC bridge; keep API keys out of renderer
memory (assessment §6, fit-1 F-2); narrow `window.api` to the handlers the
component actually needs.