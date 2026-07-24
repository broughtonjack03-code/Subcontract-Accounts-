# Codebase Map — Subcontract-Accounts-

Plain-English overview of what this repo is and how it fits together. For the planned
next-generation rebuild, see [`docs/PHASE-2-DESIGN.md`](docs/PHASE-2-DESIGN.md) — that
document is the target architecture, **not** what's currently running.

## What this is

A single-file, no-build-step web app for a UK groundworks subcontractor to track, per site:
contract value, variations (VOs) priced against a Bill of Quantities + daywork rates,
payment applications/certificates/retention, running costs, and profit margin. It also
has a few AI-assisted document readers (BOQ rate extraction, contract T&Cs, payment
certificates) that call the Anthropic API.

It is **not** Aaron's product — he is helping a friend (GitHub user `broughtonjack03`).
The live deployment is intentionally left in whichever mode its Supabase config resolves
to at the time; do not change that behaviour as part of routine maintenance.

## Repository layout

```
index.html               ← the entire application (HTML + CSS + React, ~1,550 lines)
docs/
  PHASE-2-DESIGN.md       ← blueprint for a future multi-org, RLS-secured rebuild (not built yet)
```

That's it. There is no `package.json`, no bundler, no lockfile, no test runner and no
linter — this is deliberate, not an oversight. See "Build / run / test" below.

## How the single file is put together

Everything lives in `index.html`:

1. **`<style>` block** (top of file) — all CSS, plain selectors, no framework, no CSS-in-JS.
2. **CDN `<script>` tags** — React 18, ReactDOM 18, Babel Standalone (in-browser JSX
   transpile), Supabase JS v2, SheetJS (`xlsx`) for Excel import/export, `pdf.js` for
   reading PDF text.
3. **One `<script type="text/babel">` block** containing the whole app, roughly in this
   order:
   - **Config constants** (lines ~200–220): `SUPABASE_URL` / `SUPABASE_ANON_KEY`
     (Supabase *publishable* key — safe to be public, protected by RLS server-side),
     `COMPANY_NAME`/white-label branding, `AI_MODEL`, optional `AI_PROXY_URL`.
   - **Rate library constants**: `LABOUR`, `PLANT`, `FUEL` (daywork rate/fuel tables) and
     `OANDP_RATE` (30% overheads & profit on materials+fuel).
   - **Data layer** (`listProjects`, `saveProjectDB`, `listVariations`, `listBoq`,
     `listPayments`, `listCosts`, …) — every function branches on whether a Supabase
     client (`sb`) exists: if so it reads/writes Postgres tables + Storage; if not it
     falls back to `localStorage` under `dw_*` keys. This dual-mode pattern is the core
     architectural idiom of the file — see "Data storage" below.
   - **Helpers**: money/date formatting (`gbp`, `fmtDate`, `addDays`, …), variation/payment
     totals math (`totals`, `payTotals`, `costTotals`).
   - **AI extraction functions** (`aiCall`, `aiExtractBoq`, `aiExtractContract`,
     `aiExtractCerts`) — call the Anthropic Messages API directly from the browser.
   - **`App()`** — root component: auth/session bootstrap, routing (a `route` state object,
     not a router library), data loading/polling, and the top nav.
   - **Screen components**: `Login`, `ProjectsHome` (business overview / dashboard),
     `ProjectView` (per-site tabs: Variations / BOQ / Payments / Spend / Contract),
     `Tracker` (variation schedule), `BoqPanel` + importers, `PaymentsPanel`,
     `CostsPanel`, `ContractPanel`, `Rates`, `Team`, `KeyDates`.
   - **Editors/modals**: `Editor` (variation), `PaymentModal`, `CostModal`, `ProjectModal`,
     `CertImport`, `BoqAIImport`, `BoqImport` (manual column-mapped import).
   - **Print/export**: `PrintTicket` + `StatementDoc` (browser-print PDF via `@media print`
     CSS), `exportSiteExcel` / `exportOverviewExcel` (SheetJS `.xlsx` download).
   - **`SignaturePad`** — canvas-based e-signature capture for variation sign-off.
4. **Mount**: `ReactDOM.createRoot(...).render(<App/>)` at the very end.

## Data storage (dual-mode — the thing to understand first)

Every data function follows the same shape:

```js
async function listX(){ if(sb){ /* Supabase read */ } return lsGet(KEY); /* localStorage fallback */ }
```

- **Synced mode** (`sb` truthy — Supabase client constructed from the hardcoded
  `SUPABASE_URL`/`SUPABASE_ANON_KEY`): data lives in Supabase Postgres tables
  (`projects`, `variations`, `boq`, `payments`, `costs`, `profiles`) and files go to
  Supabase Storage bucket `documents` (signed URLs, 1-hour expiry). Most tables store a
  single JSON blob column (`data`/`items`/`records`) per row rather than normalised
  columns — that's a known, accepted simplification for this phase (see
  `docs/PHASE-2-DESIGN.md` section D for the normalised schema planned for the rebuild).
- **Demo mode** (`sb` falsy): everything lives in the browser's `localStorage` under
  `dw_projects`, `dw_variations`, `dw_boq_<projectId>`, `dw_pay_<projectId>`,
  `dw_cost_<projectId>`, `dw_user`, plus `dw_aikey` for a locally-stored Anthropic key.
  Nothing in Demo mode is shared between devices or survives clearing browser storage.
- Whether a given deployment is "Synced" or "Demo" is decided purely by whether
  `SUPABASE_URL`/`SUPABASE_ANON_KEY` are set **and** the Supabase script loaded — there is
  no separate feature flag. The nav bar shows a "Synced"/"Demo" pill so users always know
  which mode they're in.

## Roles & auth

- Two roles: `commercial` (full access — payments, costs, contract, team, rates) and
  `foreman` (site picker + log/edit variations only). `canManage = role==="commercial"`.
- Synced mode: real Supabase Auth (email/password); role is read from a `profiles` table
  (defaults to `foreman` for new signups, promoted via the in-app **Team** screen).
- Demo mode: no password — user just types a name and picks a role at login.
- **Important:** role-based hiding in the UI is a convenience, not a security boundary.
  The Team screen's own copy says this out loud ("enforced in the database, not just
  hidden") — but that only holds once real Row Level Security policies are applied in
  Supabase. The RLS/security SQL script the in-app error message refers to
  (`supabase-security.sql`) is **not present anywhere in this repo or its git history** —
  see `CLEANUP_PLAN.md` for the recommendation.

## AI features

Three document readers, all going through one `aiCall()` helper that posts to
`https://api.anthropic.com/v1/messages` (or `AI_PROXY_URL` if one is configured):

- **BOQ extraction** — reads an uploaded Bill of Quantities (PDF/Excel/CSV) and returns
  priceable rate lines to seed a site's rate glossary.
- **Contract T&C extraction** — reads a signed subcontract/order PDF and pulls payment
  terms, retention % and defects period.
- **Certificate import** — reads a client's payment certificate/valuation and matches
  certified figures back to logged payment applications by number.

Today the Anthropic API key is supplied by the end user and held in `localStorage`
(`dw_aikey`) unless `AI_PROXY_URL` is set to route calls through a server-side proxy
(currently unset, so the key travels with the browser request — the UI is explicit about
this: *"Stored only in this browser, never in the website file... For a public rollout,
set an AI proxy so no key is needed here."*). Moving this behind a Supabase Edge Function
is exactly what `docs/PHASE-2-DESIGN.md` section F plans.

## Build / run / test

There is no build step.

- **Run locally:** open `index.html` directly in a browser, or serve the folder with any
  static file server (e.g. `npx serve .`). Babel Standalone transpiles the JSX in-browser
  on load.
- **Deploy:** static hosting (Netlify, per the project owner's setup) — push `index.html`
  and it's live; no CI build required.
- **Lint / typecheck / unit tests / format:** none configured. There is nothing to install
  (no `package.json`). If tooling is ever introduced, add it as a separate, explicit
  decision — don't bolt it on unasked.
- **Database changes:** none are scripted in this repo. If/when Supabase schema or RLS
  policies change, they should be captured as a numbered `.sql` file checked into the
  repo (this is currently missing — see `CLEANUP_PLAN.md`).

## Known risk areas / constraints (read before touching)

- **This is a live app a friend depends on.** No framework migration, no build tooling,
  no restructuring into multiple files — that migration is already scoped as
  `docs/PHASE-2-DESIGN.md` and is a deliberate, separate future project.
- **Money/date logic lives in a handful of small pure functions** (`totals`, `payTotals`,
  `costTotals`, `paymentDue`, `paymentOverdue`, retention-split math in `ProjectsHome`/
  `PaymentsPanel`/`KeyDates`) — several of these formulas are duplicated inline (e.g.
  profit = invoiced − spend appears in `ProjectsHome`, `ProjectView` and
  `exportSiteExcel`). Safe to consolidate later; not touched in this pass because the
  sole source file held uncommitted changes and was off-limits — see `CLEANUP_PLAN.md`.
- **Client-side role gating only** until Supabase RLS is actually applied — do not treat
  `canManage` as a security control when reasoning about this app.
- **AI key handling** is a known, documented, accepted interim state (see above) — not a
  bug to silently "fix"; changing it is an architecture decision for Aaron/Jack, in line
  with the Phase 2 plan.
- **Everything is a JSON blob per row in Supabase** (`data`/`items`/`records` columns) —
  fine for now, but means DB-side reporting/filtering isn't possible until the Phase 2
  relational schema lands.
