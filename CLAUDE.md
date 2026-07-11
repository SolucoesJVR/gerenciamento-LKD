# CLAUDE.md

Guidance for AI assistants (Claude Code) working in this repository.

## What this repository is

`gerenciamento-LKD` ("gerenciamento LinkedIn") is a **single static HTML page**
used for **LinkedIn marketing tracking and lead-conversion measurement**. There
is no application server, no build step, and no framework — the entire codebase
is one file:

- `index.html` — a static page (Brazilian Portuguese, `lang="pt-br"`, title
  "LinkedIn EXTRAordinário") that installs the **LinkedIn Insight Tag** and
  fires a **lead conversion event** when a form on the page is submitted.

Everything else in this document exists to keep that single file correct and to
prevent well-intentioned but scope-inflating changes.

## Architecture / how `index.html` works

The page has no visible UI of its own; it is a **tracking container**. Three
concerns live in it:

1. **LinkedIn Insight Tag** (`_linkedin_partner_id = "6401764"`) — the standard
   LinkedIn base pixel. It defines `window.lintrk`, then asynchronously injects
   `https://snap.licdn.com/li.lms-analytics/insight.min.js`. A `<noscript>`
   fallback pixel points at `https://px.ads.linkedin.com/collect/`.
2. **Conversion helper** — `registrarLeadLinkedIn()` calls
   `lintrk('track', { conversion_id: 16855830 })` to record a "Geração de Lead"
   (lead generation) conversion.
3. **Form binding** — on `DOMContentLoaded`, the script looks for a form whose
   `action` starts with `https://formsubmit.co` (form-handling service) and
   attaches a `submit` listener that calls `registrarLeadLinkedIn()`.

Note: the form-binding logic **expects a `formsubmit.co` form to be present** in
the page, but no such `<form>` currently exists in `index.html`. The tracking
code is likely embedded into a larger page/site elsewhere, or the form is added
separately. Do not "fix" this by inventing a form unless explicitly asked.

## Key identifiers (do not change without confirmation)

These are live production values tied to the client's LinkedIn Campaign Manager
account. Changing them silently breaks tracking or misattributes conversions:

- LinkedIn Partner ID: `6401764`
- LinkedIn conversion ID: `16855830`
- Form endpoint prefix matched: `https://formsubmit.co`

## Conventions

- **Language:** UI text and comments are in Brazilian Portuguese. Keep new
  copy in pt-BR to match.
- **Single file, vanilla only:** no npm, no bundler, no framework, no CSS
  files. Keep everything inline in `index.html` unless the user asks to
  restructure. Use plain vanilla JavaScript.
- **External scripts:** the only permitted third-party sources are LinkedIn's
  (`snap.licdn.com`, `px.ads.linkedin.com`) and `formsubmit.co`. Don't add
  other trackers or CDNs without asking.
- **Defensive JS:** guard external globals before use (the existing code checks
  `typeof lintrk !== 'undefined'` and `if (form)`); preserve that style.

## Development workflow

There is no toolchain. To work on this repo:

- **Preview:** open `index.html` in a browser, or serve it with any static
  server (e.g. `python3 -m http.server`). Tracking calls only reach LinkedIn
  from an allow-listed domain, so most local testing verifies structure/JS, not
  live pixel firing.
- **No build / no tests / no lint** are configured. Do not add them unless
  requested.
- **Verify before committing:** confirm the HTML is well-formed and the two
  IDs above are unchanged (unless the change is specifically about them).

## Git & branching

- Active development branch for AI-assisted work: `claude/claude-md-docs-lc89fr`.
- Default branch: `main`.
- Commit with clear, descriptive messages. Push with
  `git push -u origin <branch-name>`.
- Do **not** open a pull request unless explicitly asked.

## Guardrails for AI assistants

- This is a **tiny, high-stakes-per-line** repo: a single wrong ID breaks paid
  advertising analytics. Prefer surgical edits over rewrites.
- Don't scaffold a framework, package manager, or build system into a
  one-file tracking page.
- Preserve the LinkedIn tag structure exactly as LinkedIn documents it — it is
  copy-pasted vendor code and should stay recognizable.
