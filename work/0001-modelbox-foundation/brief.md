# 0001: brief — interview notes

## 2026-12-07 · round 1

Questions put to the engineer: who it's for · what they do today instead · what success looks
like · what's definitely out · constraints · plus the step-2 guess at the product kind.

Engineer's answer, as received (the message opened with a note that they had installed GitHub CLI):

> 1. it should be for public release, im using basalt in wsl for most models but i do use
> llamaserver from time to time and vllm. 3. it should be stable current version has isuees where
> model configs dont save correctly and roll back to old versions of configs randomly by itself
> its not reliable. 4. nothing in particular. 5. windows macos and linux but lets build the
> windows version first, basalt, vLLM, llamacpp, as the egnines for now. im thinking of making it
> in rust instead of electron, should be much faster performance

### What this settles

- **For whom:** public release.
- **What they do today instead** (folded into answer 1, question 2 not answered directly —
  confirm at the pitch-back): runs "basalt" in WSL for most models, llama-server from time to
  time, vLLM. ModelBox exists to manage configs and servers across those engines without hand-running them.
- **Success:** stability above all. Known defect in the current version: model configs don't save
  correctly and roll back to old versions of configs randomly, by itself — unreliable. This
  defect cluster is what the assessment's persistence mapping must look at (main/db, main/services).
- **Out of scope:** nothing in particular.
- **Constraints:** Windows, macOS, Linux — build the Windows version first. Engines for now:
  basalt, vLLM, llama.cpp.
- **Big open item:** the engineer is considering rebuilding in Rust instead of Electron for
  performance. This does not change the product's shape (a desktop app), but it spans the whole
  stack decision — the assessment should inform it, and the rewrite decision itself belongs to a
  later architecture item, not this one. Recorded as an open question in the brief.

### Guess at the product kind (step 2, awaiting correction)

A free, cross-platform desktop app for people who run language models on their own hardware —
built by the engineer for public release, Windows first, then macOS and Linux.

### Draft pitch-back (step 1's exit condition, awaiting the engineer)

ModelBox is a free desktop app for people who run language models on their own hardware. It stores
model configs for several inference engines — llama.cpp, vLLM and basalt (name to confirm) — lets
you create several configs and switch between them quickly, launch models, download models from
Hugging Face through a built-in browser, manage what you've downloaded, chat with your models and
watch the ones running as servers. Windows first, then macOS and Linux. Success means reliability:
the prototype loses saved configs and rolls back to old ones by itself; production must never do
that. The UI stays as close as possible to the current implementation. Open: whether the
production app is built in Rust instead of Electron.

### Open questions

1. **"basalt"** — what is it exactly? The prototype's README lists only llama.cpp and vLLM. Is it
   the name of the tool they run in WSL, an in-house wrapper, or a slip for something else? The
   brief and the assessment's engine list need the real name.
2. Confirm the pitch-back and the product-kind guess.

## 2026-12-07 · round 2 — clarifications, interview closed

Engineer, as received:

> for rust i meant for the app not the tui, basalt is an inference engine i use it in wsl in
> /sabrent/basalt the v0.70 one

- **basalt resolved:** an inference engine the engineer runs in WSL, at `/sabrent/basalt`, the
  v0.70 one. Not llama.cpp, not vLLM; the prototype doesn't integrate it, so basalt support is
  net-new work for the requirements item to scope. Still open: its API surface (how ModelBox
  should launch and talk to it) and whether it's a public project or a personal build — recorded
  as open question 1 in `docs/product-brief.md`.
- **Rust clarified:** the rewrite consideration is for the app (Electron replacement), not the
  TUI. Consistent with `docs/prototype-assessment.md` open decision 1; nothing changes.
- **Product-kind guess** (round 1, step 2): "a free, cross-platform desktop app for people who
  run language models on their own hardware — built for public release, Windows first" — stated,
  not corrected; stands.
- **Pitch-back** (round 1): presented; not contradicted — the only reply was the clarification
  above. Interview closed; `docs/product-brief.md` written from rounds 1–2.

## 2026-12-07 · round 3 — tui decision revised (after fit-2 passed)

Engineer, as received:

> good just one thing the tui wont be quarantined the tui is a very early version and i want to
> actually finsih building it in this project after the app is rebuilt

- **tui/ revised:** not quarantined. The TUI is a very early version; the engineer wants to finish
  building it in this project **after the app is rebuilt**. It is in scope as later work.
  Assessment §7 and its verdict row updated; open decision 3 resolved; product-brief "what it
  doesn't do" and the keeps line updated. The assessment's drift note stands as a planning
  consideration for that future work (the TUI hand-mirrors backend logic; a rebuilt app —
  especially in Rust — must be tracked by it, or logic shared).