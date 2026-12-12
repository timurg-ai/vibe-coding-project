# Engineering Handoff Note

> Module 4 · Production Specs

## What this is

Facilities Valuation is a browser-based prototype for UK maintenance and facilities services business owners and their advisers. Users open the **Valuation Guide**, enter EBITDA and service mix in **Review comparables**, document their deal choices in **Valuation memo**, and review a chart and export a PDF in **Valuation summary**. Each screen has its own feature folder. Valuation data and calculation rules live separately from the display code. The standalone app works offline. A hosted Supabase database is provisioned and seeded, and the frontend still uses its bundled data. Browser tests verified the valuation and export workflow. The target of 100 distinct invited consultants completing a memo in their first seven days remains unvalidated.

## Architecture (plain language)

- **Frontend.** Plain HTML, CSS, and JavaScript. `src/features/` contains the four screen components, chart, PDF export, and pilot receipts. `src/app.js` coordinates navigation and holds the active memo. Returning to the guide preserves the active step and its inputs.
- **Backend / data.** The current app reads four curated, source-linked deals from `src/data/valuation-data.js` and runs calculations in `src/domain/valuation-rules.js`. The hosted **Facilities Valuation** project in Frankfurt has four tables: `comparable_transactions`, `valuation_cases`, `valuation_case_comparables`, and `valuation_memos`. The first is seeded with the same four deals. The other tables protect private valuations using owner-based row-level security. The frontend has yet to connect to Supabase Auth or the database.
- **Key flows.** Service mix drives the shortlist. The user’s deal selections determine the median and range, while a manual override can set the headline multiple. The memo validates exclusion notes and pricing rationale, then captures a snapshot for the summary, chart, and PDF. Pilot participants can export a JSON completion receipt from the memo. The coordinator imports receipts and counts distinct codes in the first seven days from a UTC start date.

## What's solid vs. what's duct tape

| Area | State | Notes |
|---|---|---|
| Valuation and reporting | Solid | The refactor was checked against the previous build on desktop and mobile. The memo, chart, and exports use the same validated snapshot. |
| Source structure and build | Solid | The four screens have named feature components. `build.mjs` assembles an offline HTML file from the source and bundled PDF runtime. |
| Hosted database | Solid | The migration was applied to Supabase. Hosted verification found four seeded deals, row-level security on all four tables, and no security advisor findings. Local PostgreSQL tests covered owner isolation and memo snapshots. |
| Deal suggestions | Rough | Fixed service-mix rules rank a four-deal catalogue. Updating comparable records is a manual process. |
| Pilot measurement | Rough | Receipt collection is manual, codes are format-checked, and receipt timestamps come from the participant’s browser. Opening a memo alone generates no event. |
| Frontend persistence and testing | Rough | The frontend keeps the active valuation in the tab. Connecting it to Supabase is future work. Browser checks were run during development, with no committed automated regression suite. |

## Risks & assumptions for the team

- The calculation assumes positive adjusted EBITDA and comparable deals that fit the target’s business. Three of the four precedents involve the same buyer, so review deal terms and concentration before relying on the range.
- The output is enterprise value. Estimating what shareholders might receive requires a separate cash, debt, and deal-adjustment calculation.
- Reloading or closing the tab clears the active valuation. The memo and PDF are exports without an import or resume flow. Until the frontend is wired to Supabase, company inputs and notes stay in the browser.
- The pilot target assumes a unique invitation code per participant and relies on submitted receipts as evidence of completion.
- This GitHub repository contains the PRD and handoff. The runnable app source and database migration are in the local prototype project.

## How to run it

Use Node.js 24, the version used for verification. From the local prototype project root:

```powershell
Set-Location -LiteralPath 'work/valuation-comparables-pilot'
node build.mjs
Invoke-Item -LiteralPath '../../outputs/calder-valuation-pilot.html'
```

The build uses the bundled PDF runtime and needs no Supabase credentials. The hosted schema corresponds to `supabase/migrations/20261212191616_create_valuation_tables.sql` in the app source directory.

**Smoke test.** Enter **£20m adjusted EBITDA** and **80% technical maintenance**, apply the suggested comparables, complete the exclusion notes and pricing rationale, and open the summary. Expect **£86m enterprise value**, a **£82m–£90m range**, and a working PDF download.
