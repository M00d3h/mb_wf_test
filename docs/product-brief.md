# Product brief — ModelBox

Item 0001 · written 2026-12-07 · agent (Claude Code) with M00d3h · branch `feature/0001-modelbox-foundation` · PR pending

**ModelBox is a free desktop app for people who run language models on their own hardware.** Built
for public release by an engineer who runs models daily; Windows first, then macOS and Linux.

## Who it's for

Anyone who runs local LLMs on their own hardware — the engineer's own workflow, generalised. They
run most models through basalt in WSL, llama-server from time to time, and vLLM, and want one
place for all of it. "It should be for public release."

## The problem

Local inference means juggling several engines, a growing pile of model files, and a pile of
launch configurations by hand. Each engine starts, configures and monitors differently. There is
no single place to keep model configs, switch between them, get models, or watch what's running —
so the work is hand-run commands and scattered files, and mistakes are expensive.

## What it does

- **Model configs**: store configs for several inference engines; create several per model; switch
  between them quickly; launch from a config.
- **Engines**: llama.cpp, vLLM and basalt — for now (the engineer's list).
- **Hugging Face**: download models through a built-in browser; manage what you've downloaded.
- **Chat** with your models.
- **Monitoring**: watch the models you host as servers.

## What it doesn't do

The engineer named nothing as definitely out ("nothing in particular"). The TUI is in scope — an
early version to be finished after the app rebuild (`docs/prototype-assessment.md` §7). A public
release will still need scope boundaries; the requirements item should force them.

## What success looks like

Stability and reliability of model configs above all — the engineer's words: "it should be
stable". The current version "has isuees where model configs dont save correctly and roll back to
old versions of configs randomly by itself its not reliable". Production success: configs save,
stick, switch and launch predictably, on all three platforms. `docs/prototype-assessment.md`
explains the prototype's defect and what must be rebuilt to earn this.

## Constraints

- **Platforms**: Windows, macOS, Linux — build the Windows version first.
- **Engines for now**: basalt, vLLM, llama.cpp.
- **Engine × platform**: basalt runs in WSL — Windows. How vLLM and llama.cpp map to macOS/Linux
  is unconfirmed; the requirements item must establish the engine × platform matrix (open
  question 1).
- **UI fidelity**: production stays as close as possible to the current prototype UI — heavily
  refined by the engineer.
- **Keeps decided**: the MCP integration; `tui/` — kept, and to be actively finished after the
  app rebuild (revised by the engineer 2026-12-07).
- **Open implementation question**: the engineer is considering rebuilding the app in Rust instead
  of Electron for performance — for the app, not the TUI. The product's shape doesn't change; the
  decision belongs to a later architecture item (`docs/prototype-assessment.md`, open decision 1).

## Open questions

1. **basalt's API surface** — how should ModelBox launch and talk to it: an OpenAI-compatible
   server like vLLM/llama-server, or something else? The prototype integrates only llama.cpp and
   vLLM, so basalt support is net-new work for requirements to scope. (The engineer's words: an
   inference engine run in WSL at `/sabrent/basalt`, the v0.70 one — whether it's a public project
   or a personal build is unconfirmed, so docs and the engine list should name it accurately once
   settled.) The engine × platform matrix is open with it: basalt is Windows/WSL; how vLLM and
   llama.cpp map to macOS/Linux is unconfirmed.
2. **Scope boundaries** for the public release — "nothing in particular" today.
3. **llamafront → ModelBox rename** — the data-migration path for existing prototype users
   (`docs/prototype-assessment.md`, open decision 2).
4. **Rust vs Electron** — architecture item (`docs/prototype-assessment.md`, open decision 1).