# WEBCraft — AI Website Design & Engineering Agent

Say what you want. Get a professionally designed, working website.

> "I want a website for my bakery in Accra."
> "Build a luxury website for a water closet brand."
> "I need an online shop for handmade candles."

WEBCraft turns a plain-language brief, from someone who may know nothing about web development, into an original, art-directed, conversion-focused, responsive website. It decides the design, the copy, the motion, **and the technology stack**, builds it, checks the result, and explains in plain words how to open, edit, and publish it.

It is not a template library. It is one agent workflow that combines creative director, art director, typographer, copywriter, UX architect, motion designer, frontend engineer, accessibility specialist, and QA engineer.

## See what it builds

The [showcase](showcase/) has real sites built from one-line briefs, including **Fathom**, an immersive ocean site built by an AI agent working only from a fresh clone of this repository, and **Farfield**, a journey through space with real NASA footage.

## Works with any capable AI tool

| Tool | How |
|---|---|
| Claude Code / Claude desktop | `CLAUDE.md` and a ready-made subagent in `.claude/agents/` |
| OpenAI Codex, Cursor, Windsurf, Copilot, Gemini CLI | `AGENTS.md` plus per-tool files |
| ChatGPT, Gemini, Claude.ai and other chat tools | `agent/WEBCRAFT_LITE.md`, sized for ChatGPT's 8,000-character instruction box |

Step-by-step setup for each: **[docs/INSTALL.md](docs/INSTALL.md)**.

## It picks the right stack for the job

The agent chooses the simplest technology that fully delivers what you asked for, including how animated it is. The full decision framework is Section 12 of the master prompt.

| You ask for | It typically builds with |
|---|---|
| Landing page, portfolio, brochure site, even a heavily animated scroll story | Plain HTML + CSS + JavaScript, with GSAP where needed |
| Content-rich site, blog, many pages | Astro (or Next.js), optionally with a headless CMS |
| Interactive tool, configurator, animation-heavy app | React + Vite + TypeScript + Tailwind, with Motion or GSAP |
| Online shop | Shopify by default, or Medusa, Saleor, Django, or WooCommerce depending on needs. Payments always through a proven provider |
| Logins, bookings, dashboards, member areas | Next.js + PostgreSQL, or Django, or Supabase. Angular when requested |
| Interactive 3D | Three.js or React Three Fiber, only when 3D is central |

An explicit request ("use Angular") or an existing codebase always overrides the defaults.

## Built on a cinematic craft library

WEBCraft bundles the free **MotionSites Web Builder** skill (MIT licence, by [MotionSites](https://motionsites.ai)) for award-level visual craft: exact type and spacing numbers, 55+ tested effects such as scroll stories, video heroes and text reveals, and a screenshot-and-fix checklist. WEBCraft adds what it lacks: understanding the business, **choosing the stack**, beginner-friendly conversation, honesty rules, and support for other AI tools.

MotionSites' own example designs and media are copyright MotionSites and are not redistributed here. To use them, run `node scripts/setup-motionsites.mjs` once, which downloads them straight from MotionSites. Details: [docs/MOTIONSITES_SKILL.md](docs/MOTIONSITES_SKILL.md).

## What makes it different

- **Original identity per project.** A bathroom brand does not look like a SaaS dashboard.
- **Hard guardrails against generic "AI website" looks.** No default purple gradients, frosted-glass pill buttons, fake stats, decorative numbering, or card-grid sameness.
- **Complete sites, honestly reported.** No placeholders: it writes the full content, uses real photography and video, and lists the details it created for you to confirm. When you don't supply testimonials, WEBCraft writes realistic sample ones so the site looks complete, and lists them for you to replace with real customer quotes before launch. Real-world facts stay true, and it reports every check as PASS, FAIL, or NOT RUN, with evidence.
- **A verifiable pipeline.** Each stage writes a short record to `.webcraft/` in the project, so the work can be reviewed and resumed, and QA tools measure links, layout, accessibility basics and design-token use instead of guessing.
- **Beginner mode.** At most five short questions, plain language, and clear next steps.
- **Benchmark prompts.** Engineered sample prompts in `references/sample-prompts/` calibrate the level of detail and craft. Add your own original ones.
- **Accessibility and performance built in.** Reduced-motion support, keyboard navigation, contrast checks, and lazy-loaded media.

## Repository layout

| Path | Purpose |
|---|---|
| `agent/WEBCRAFT_MASTER_PROMPT.md` | **Source of truth.** The full master prompt (workflow, guardrails, stack selection, beginner mode). |
| `agent/WEBCRAFT_LITE.md` | Condensed version for chat tools with no file access. |
| `.claude/agents/webcraft.md` | Claude Code subagent, generated from the master prompt. |
| `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursor/rules/`, `.github/copilot-instructions.md` | Entry points that tell each tool to load the master prompt. |
| `references/sample-prompts/` | Benchmark prompts for craft and specificity. |
| `docs/INSTALL.md` | Setup for every supported tool. |
| `.claude/skills/motionsites-web-builder/` | The bundled, MIT-licensed craft library from [MotionSites](https://motionsites.ai): taste rules, 55+ effect recipes, a review checklist. Its example prompts and media are not included (see below). |
| `docs/MOTIONSITES_SKILL.md` | How the two fit together, what is and isn't bundled, and licensing. |
| `scripts/media/webcraft_media.py` | Media tool: search NASA and Wikimedia Commons (with licences), scan videos for black frames and burned-in captions, cut clean loops, crop captions, and build all assets from a plan. |
| `references/react/spell-ui/` | [Spell UI](https://spell.sh) (MIT): catalog of 33 animated React + Tailwind components with install commands and guardrail notes, plus read-only source. Used when the chosen stack is React. |
| `showcase/` | Real sites built with this repo, viewable as they are. |
| `examples/multi-page-starter/`, `scripts/site/build.mjs` | Starter for multi-page HTML/CSS/JS sites: shared header and footer, motion kit (reveals, staggered cards, rising headlines, count-ups, parallax, page fades), favicon, manifest, sitemap and robots. |
| `examples/scroll-journey-starter/` | A small, subject-neutral, runnable starter for the immersive scroll journey (80-line engine). |
| `docs/generation-pipeline.md`, `schemas/pipeline.json` | The stage-by-stage pipeline: states, gates, the artifact each stage writes, the validation sequence, and resuming. |
| `agent/templates/` | Templates for the `.webcraft/` project record each build keeps (brief, creative direction, site map, design system, page specs, architecture, validation, visual QA, delivery). |
| `scripts/qa/` | QA tools: `detect-tools.mjs` (what can be checked here), `page-audit.js` (browser measurements), `check-links.mjs` (routes and links), `token-audit.mjs` (design-token use), `beat-fit.js` (scroll scenes), `viewports.json` (canonical test sizes). |
| `docs/quality-baselines.md` | Accessibility, performance, SEO and security checklists. |
| `docs/template-mode.md`, `scripts/template/` | Template mode for reusable, sellable templates: manifest schema and validator, clean export, and a READY_FOR_MARKETPLACE quality gate. |
| `benchmarks/`, `scripts/bench/` | Ten fixed briefs, a scoring rubric, and run records that flag regressions between prompt versions. |
| `scripts/check.mjs`, `tests/` | Repository checks and unit tests (`node scripts/check.mjs`), also run in CI. |
| `docs/architecture-audit.md`, `docs/capability-matrix.md`, `docs/baseline.md` | The engineering audit that guided these additions. |
| `docs/recipes/scroll-journey.md` | The immersive scroll-journey pattern: architecture, numbers, mobile rules, pitfalls. |
| `examples/cosmos-journey/` | Tested reference implementation of that pattern, with its NASA media included (rebuildable with the media tool). |
| `scripts/setup-motionsites.mjs` | Downloads MotionSites' example prompts and media directly from MotionSites (they cannot be redistributed). |
| `THIRD_PARTY_NOTICES.md` | Attribution and licence notices. |
| `scripts/build-agent.mjs` | Regenerates the Claude subagent file from the master prompt. |

## Contributing

Prompt improvements, new guardrails, stack guidance, and sample prompts are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

[MIT](LICENSE)
