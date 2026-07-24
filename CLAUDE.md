# CLAUDE.md — Subcontract-Accounts-

Guidance for Claude Code sessions working in this repo. Read `CODEBASE_MAP.md` first for
the full picture; this file is the short version of what to do and not do.

## What this is

A single-file, no-build React app (`index.html`) for a UK groundworks subcontractor's
commercial account tracking — sites, variations, BOQ rates, payments/retention, running
costs, profit margin — plus AI-assisted document readers. It belongs to a friend of the
repo owner (GitHub `broughtonjack03`), not the owner's own product. Be conservative.

## Commands

There is no build step, package manager, linter, or test suite — do not try to add one
unless explicitly asked.

- **Run:** open `index.html` in a browser, or `npx serve .` from the repo root.
- **Deploy:** push to the connected static host (Netlify). No CI build required.
- **Validate a change:** open the file in a browser and click through the affected
  screen(s) manually. There is no automated check to run.

## Hard rules for this repo

1. **`index.html` is the only source file.** Every screen, style and data function lives
   in it. Do not split it into multiple files, introduce a bundler, or migrate framework
   — that rebuild is already scoped in `docs/PHASE-2-DESIGN.md` as a deliberate, separate
   future project. Don't start it unasked.
2. **Never commit changes to files with pre-existing uncommitted edits** without the
   user's explicit go-ahead in that session — someone may be actively editing them.
   Check `git status --porcelain` before touching anything.
3. **The live site's Demo/Synced mode is controlled by `SUPABASE_URL` /
   `SUPABASE_ANON_KEY`** near the top of the script block. Don't change these, or the
   mode, unless asked to.
4. **Role gating (`commercial` vs `foreman`) is client-side only** in this version — it
   hides UI, it does not secure data. Don't describe it as a security control, and don't
   remove it thinking a real permission system already exists server-side (it doesn't
   yet — see `docs/PHASE-2-DESIGN.md` for the RLS plan).
5. **Never commit a real Anthropic API key, Supabase service-role key, or any secret**
   into the file. The Supabase `ANON_KEY` currently in the file is a *publishable* key
   (prefixed `sb_publishable_`) — safe to be public by design, protected by RLS
   server-side. Anthropic keys are user-supplied at runtime and must stay in
   `localStorage` only (or route through `AI_PROXY_URL`) — never hardcode one.
6. **Don't touch money/date maths** (`totals`, `payTotals`, `costTotals`, `paymentDue`,
   `paymentOverdue`, retention-split logic, `OANDP_RATE`) without the user confirming the
   change — these are UK subcontract commercial calculations with real financial
   consequences.
7. **UK conventions:** dates as DD/MM/YYYY (`fmtDate`), currency as `£1,234.56` (`gbp`),
   UK English in all copy and docs.
8. **Guard clauses / early returns** for bad input, short flat `if` statements — match
   the existing style in the file rather than introducing nested conditionals.

## Where things are

See `CODEBASE_MAP.md` for the full file structure, the dual Supabase/localStorage data
layer, the AI extraction flow, and known risk areas. See `docs/PHASE-2-DESIGN.md` for the
target multi-org rebuild — treat it as the roadmap, not the current state.
