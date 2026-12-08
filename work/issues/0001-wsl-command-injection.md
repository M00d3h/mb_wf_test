---
title: WSL command injection in vllmCommandBuilder
severity: high    # high | medium | low, by consequence, not by effort to fix
state: open         # open | in-progress | done | wontfix
found: 2026-12-07
found_by: 0001 prototype assessment
---

# WSL command injection in vllmCommandBuilder

Shell-interpolated user input reaches the WSL command line in the vLLM command
builder: `modelbox_prototype/src/main/services/vllmCommandBuilder.ts:496` and
`:635`. The prototype's own `feedback.md` documents this; `feedback_plan.md`
(lines 655/762) triaged it — those two are positional argv and safe, but 496/635
are genuinely vulnerable — with no evidence it was fixed. Full context in
`docs/prototype-assessment.md` §4.

## How it fails

A crafted profile value (or anything else reaching those call sites) runs
arbitrary commands inside WSL, which on this platform means arbitrary commands
on the Windows host through the WSL boundary. A local desktop app, so exploitation
needs control of profile input — but that input comes from IPC with essentially
zero validation (assessment §5), so the reachable surface is wider than it looks.

## Why it wasn't fixed then

Out of scope for 0001: the prototype is a read-only reference and nothing builds
on it yet. The engineer deferred it at close (2026-12-07): fold into the first
build item.

# Fix

Rebuild the command construction with positional argv / no shell interpolation,
add the IPC validation layer (assessment §5) so profile input is schema-checked
before it reaches any builder, and add tests covering hostile profile values.