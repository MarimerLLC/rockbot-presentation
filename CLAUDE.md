# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this is

A single-file [reveal.js](https://revealjs.com/) slide deck for a conference talk:

> **Agentic Architecture in Practice: Harness, LLM, Directives**
> by Rockford Lhotka ([blog.lhotka.net](https://blog.lhotka.net))

The whole deck lives in `index.html`. There is no build step for the slides
themselves — reveal.js 5.1.0 is loaded from a CDN and `theme.css` holds the
custom styling. The only tooling is a Playwright script that renders the deck to
PDF.

## The talk's argument (keep edits faithful to this)

The thesis the deck must always preserve:

> **Agent = Harness + LLM + Directives** — an agent is *not* "an LLM with tools
> bolted on." Pull any one part out and you don't have an agent.

- **Harness** — the code that controls execution: a loop that takes user input,
  builds a prompt, calls the LLM, processes the result, runs an inner tool-call
  loop, and returns the final answer. It also keeps what a model can't be trusted with.
- **LLM** — a black-box text-generation engine. A microservice that accepts text
  and returns text; it reasons and generates, nothing more.
- **Directives** — shape behavior: scope, tone, and rules that help the agent
  succeed.

**RockBot v2** ([rockbot.dev](https://rockbot.dev), source at `/s/src/rdl/rockbot`, branch
`main`) is the concrete running example. v1 (branch `rockbot-v1`) appears only on the "why we
rebuilt it" slide. The deck's second argument is v2's: **rely on the model for judgment, never
for safety.**

- **Kernel, sandbox, bridge** — a small agent loop, a container for the model's shell and files,
  and a bridge that holds every credential.
- **Tools** — a few general ones: shell and files, plus MCP search and call through the bridge.
- **Peers** — other agents called (or calling RockBot) via the A2A protocol.
- **Memory** — markdown files in the workspace, with an index in every prompt.
- **Skills and scripts** — files the model writes, follows and improves (self-learning).
- **Schedules and events** — each schedule has its own prompt; watches, operations and questions
  come back in as events.
- **Models** — picked by name, with ordered fallbacks. There is no automatic routing.
- **Least privilege** — the agent holds no keys, not even for its own LLM.
- **Approvals** — a call that changes something waits for the user or one of the user's rules.
- **Sandboxing** — model-written code runs in a container with no keys and no internet.

v2 has no dream service, knowledge graph, model tiers, workers or wisps: don't bring them back
to the deck. Check facts against RockBot's docs *and* code, and don't put model version names,
host names or personal data on slides.

The narrative arc is: *what is an agent → the three parts in depth → RockBot, and why it was
rebuilt → where the line between code and model falls → both sides of it → governance (least
privilege, approvals, sandboxing) → recap of the working model.* See `README.md` for the
slide-by-slide outline.

## Design constraints (from the deck's author)

- **No wall-of-text slides.** Favor graphics, diagrams, and reveal.js fragment
  builds. Evolving concepts should animate in across fragments or across multiple
  slides rather than landing as bullet lists.
- Visual style draws on RockBot branding: deep navy radial-gradient backgrounds,
  cyan / gold / green accent colors (see the CSS custom properties in
  `theme.css`), and the RockBot logo in `assets/rockbot.png`. Style inspiration
  came from `/s/src/rdl/rockbot/docs/assets/images` and RockBot blog-post
  graphics on [blog.lhotka.net](https://blog.lhotka.net).
- Slide ordering is not sacred — reorder freely to serve the narrative — but the
  core equation and the concepts above must all be represented.

## Working on the deck

- Edit `index.html` directly. Each slide is a `<section>`; multi-step builds use
  reveal.js `class="fragment"` with `data-fragment-index`.
- Reveal config lives in the inline `<script>` at the bottom of `index.html`
  (1280×720, fade transitions, `slideNumber: 'c/t'`).
- Size diagrams in `px`, not `vh`: reveal.js scales the 1280×720 slide, so `vh` shrinks
  them on a phone in landscape.
- Preview by opening `index.html` in a browser, or `npx serve .` if local asset
  loading is blocked.

## Regenerating the PDF

After any slide change, regenerate the committed PDF:

```bash
npm install      # Playwright + Chromium (postinstall runs `playwright install chromium`)
npm run pdf      # export-pdf.mjs -> rockbot-agentic-architecture.pdf
```

`export-pdf.mjs` drives headless Chromium against reveal.js's `?print-pdf` mode
(one page per slide, fragments flattened). Commit the regenerated PDF alongside
the `index.html` change so the two stay in sync.

## Conventions

- `node_modules/` is git-ignored; everything else (including the rendered PDF) is
  committed.
- This repo lives at `MarimerLLC/rockbot-presentation` (public). GitHub Pages publishes
  the root of `main`, so a merge to `main` publishes the deck.
