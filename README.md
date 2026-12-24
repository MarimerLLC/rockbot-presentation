# Agentic Architecture in Practice — Harness · LLM · Directives

A [reveal.js](https://revealjs.com/) slide deck presenting a working model for how
agentic systems are **designed, governed, and extended**, using **RockBot**
([rockbot.dev](https://rockbot.dev)) as the running example.

By Rockford Lhotka · [blog.lhotka.net](https://blog.lhotka.net)

**▶ Play the deck live: https://marimerllc.github.io/rockbot-presentation/**

(Arrow keys to navigate, `F` for fullscreen, `Esc` for the slide overview. Published via GitHub Pages — every push to `main` rebuilds it.)

## Abstract

> An agent is not just an LLM with tools bolted on. In practice, it's the
> combination of three things: a harness that controls execution, an LLM that
> reasons and generates, and directives that shape behavior. This talk uses
> RockBot as a concrete example of that architecture and shows how the pieces fit
> together in a real system. From there, we'll look at where to
> draw the line between code and model: what a harness must keep (credentials,
> approvals, sandboxing, budgets, events) and what a capable model can do for itself
> with a shell and a folder of files (memory, skills, scripts, delegation), with open
> protocols like MCP and A2A to reach tools and other agents. The point is to move from abstract "agent" talk
> to a working model for how agentic systems are actually designed, governed, and
> extended.

The demo throughout is **RockBot** — [rockbot.dev](https://rockbot.dev).

## The thesis

The deck argues that an agent is not "an LLM with tools bolted on." In practice it's
three distinct parts:

> **Agent = Harness + LLM + Directives**

- **Harness** — the code that controls execution: the loop.
- **LLM** — reasons and generates. A black box.
- **Directives** — shape behavior: scope, tone, rules.

Pull any one out and you don't have an agent. From there the deck asks how much
harness an agent needs. RockBot v2 is the answer it shows: rely on the model for judgment
(memory, skills, scripts, delegation) and never for safety (credentials, approvals,
sandboxing, budgets).

The deck describes RockBot v2. The version that described v1 is in this repository's
history, up to commit `835807d`.

## Outline

1. Title — Agentic Architecture in Practice
2. What *is* an agent? (the equation)
3. The LLM is a black box
4. The harness is the loop
5. Directives shape behavior
6. What actually reaches the LLM (the context window)
7. Meet RockBot
8. Why we rebuilt it (v1 to v2)
9. What stays code, what the model does
10. Kernel, sandbox, bridge (the architecture)
11. Tools: how the agent acts
12. Peers: agents calling agents (A2A)
13. Memory is just files
14. Skills: know-how that evolves
15. Work on a schedule
16. The world calls back (watches, operations, questions)
17. Models: chosen, not routed
18. Push work down (background runs, small decisions, scripts)
19. Principle of least privilege
20. It asks before it acts (approvals)
21. Untrusted code runs sandboxed
22. The working model (recap)

### Where the numbers on slide 8 come from

- **Lines of C#:** physical lines in `*.cs` files. v1 is `src/` at tag `v1-final`; v2 is `src/`,
  `ui/` and `servers/` on `main` at `7778a012`.
- **Tools in the prompt:** v1's figure is from RockBot's
  [design](https://rockbot.dev/design/mini-rockbot.html); v2's is the tool set in `RockBot.Host`
  and `RockBot.Kernel`.
- **Input tokens for the same 8 tasks:** stage 5.2 of RockBot's
  [scorecard](https://rockbot.dev/scorecard.html), v2 on its `strong` model.

## Viewing the deck

Open `index.html` in a browser. The deck loads reveal.js 5.1.0 from a CDN, so an
internet connection is needed for the slide framework; local `theme.css` and
`assets/` supply the custom styling and imagery.

Because the deck is fetched over `file://` you can usually just double-click
`index.html`. If a browser blocks local asset loading, serve the folder over HTTP:

```bash
npx serve .
# or
python -m http.server
```

## Exporting to PDF

A pre-rendered export is included as `rockbot-agentic-architecture.pdf`.

To regenerate it:

```bash
npm install          # installs Playwright + Chromium
npm run pdf          # runs export-pdf.mjs
```

`export-pdf.mjs` drives headless Chromium against reveal.js's `?print-pdf` mode to
produce the PDF.

## Files

| Path | Purpose |
| --- | --- |
| `index.html` | The reveal.js deck |
| `theme.css` | Custom theme / styling |
| `assets/` | RockBot logo and favicon |
| `export-pdf.mjs` | Playwright PDF export script |
| `rockbot-agentic-architecture.pdf` | Pre-rendered PDF of the deck |
| `package.json` | Scripts and dev dependencies |
