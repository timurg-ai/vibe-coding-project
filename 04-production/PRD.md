# Living PRD

## Problem

A UK maintenance or facilities services business owner needs an initial estimate of what the business could be worth and a clear explanation of how that estimate was reached. An adviser needs to be able to review which acquisitions were used, why others were excluded, and how the selected multiple translates into enterprise value.

The pilot hypothesis is that **consultants advising this sector will use a sector-specific set of past acquisitions to prepare a documented valuation memo**. The prototype validated the workflow in browser tests. A user can enter figures, select deals, explain the pricing decision, and produce a memo and summary. **Adoption remains unvalidated.** The pilot target is at least **100 distinct invited sector consultants completing a memo in the first seven days**. No pilot results were available for this PRD.

## Users & jobs

- **Primary user · Business owner.** When preparing for a sale or a conversation with an adviser, estimate the value of my business and understand which deals and assumptions drive the result.
- **Pilot user · Sector consultant.** When advising an owner, select and justify relevant transactions, then produce a valuation memo another person can review.
- **Pilot coordinator.** When assessing adoption, collect completion receipts and count distinct participant codes within the first seven days.

## Scope

**In.** The four-screen workflow covers the Valuation Guide, comparable transaction review, valuation memo, and valuation summary. It uses four bundled UK transaction records with links to public announcements. Input validation, deal selection, valuation calculations, the comparison chart, downloads, and receipt counting are implemented in the browser.

**Out.** Live deal discovery or pricing feeds, other markets and sectors, additional valuation methods, shareholder proceeds calculations, accounts, shared cases, cloud storage, and automatic analytics.

**Prototype fidelity.** The deal records reference real transactions and are curated manually. Project Calder is a fictional example. The current workflow opens with blank fields for user-entered figures. The pilot target is defined and receipt counting is implemented. Evidence that 100 people completed the workflow is still pending.

## Requirements

Priorities are inferred from the prototype. **P0** is essential to the valuation journey. **P1** supports sharing or pilot measurement.

| Requirement | Priority | Acceptance criteria |
|---|---|---|
| Explain the tool and provide a way back to the guide | P0 | The opening screen explains the inputs, how comparable deals are used, and how to read the result. **Valuation Guide** opens from each workflow step. **Continue valuation** returns to the same step with the current inputs and decisions intact. |
| Validate company inputs and show the correct state | P0 | Accept finite, positive last-12-month adjusted EBITDA in £m and a technical maintenance revenue share from 0% to 100%, inclusive. Calculate soft services as the remainder. If either required field is blank, show `Please enter LTM adjusted EBITDA (£m) and share of "Technical maintenance (%)".` and hide results. If the bundled deal data fails to load, show `Unfortunately an error happened, please refresh.` |
| Suggest deals and let the user choose | P0 | Show deal sources, multiples, and why each deal may fit. At least two-thirds of revenue in one category triggers a two-deal shortlist for that category. A mixed business gets three suggestions. The user can apply the shortlist or select deals individually. |
| Calculate the estimate and range | P0 | Multiply EBITDA by the median of included multiples or by a manual override between 0.1× and 100×. Calculate the range from the lowest and highest included multiples. With £20m EBITDA and selected deals at 4.1× and 4.5×, show £86m enterprise value and a range of £82m–£90m. With a valid override and zero included deals, show the estimate and leave the range unavailable. |
| Generate a reviewable valuation memo | P0 | Require valid inputs, a valid selected multiple, a reason for each excluded deal, and a pricing rationale. Carry the figures and decisions into the memo. Editing valuation inputs or deal decisions requires regenerating the memo before proceeding to the summary. |
| Show the estimate alongside comparable deals | P0 | Display the headline enterprise value, multiple, EBITDA, service mix, rationale, and range. Plot each selected deal’s multiple applied to the user’s EBITDA on the same scale as the user’s estimate. Flag a manual override outside the selected deal range. |
| Export the result | P1 | Download a text memo and a one-page PDF summary. The PDF includes the headline value, range when available, selected comparables, and rationale. |
| Measure pilot completion | P1 | A participant can export a JSON receipt from a completed memo. The coordinator can import receipts, skip invalid files, and count distinct codes within the first seven days from the selected UTC launch date. Repeated receipts for the same code count once. |

## Data & events

- **Reference data.** Four bundled transactions with deal names, buyers, dates, service categories, disclosed price terms, EV/EBITDA multiples, and source links. Suggestions use service-category rules. The deal set is fixed until the app is updated.
- **User and derived data.** EBITDA, technical maintenance share, deal choices, exclusion notes, pricing basis, override, and rationale are held in the browser tab. The app derives the soft services share, shortlist, median, enterprise value, range, and chart figures. The memo and PDF are generated in the browser.
- **Implemented event.** `valuation_memo_completed` is written into a JSON receipt when the user explicitly exports it from the memo. The receipt contains `study`, `event`, `participant`, `basis`, and `at`. `at` is the receipt timestamp. The receipt excludes company figures, valuation results, and notes.
- **Measurement limits.** Exported receipts can be reused from browser storage. The coordinator imports them manually and counts distinct codes in the seven-day UTC window. The count measures submitted receipts and uses an invitation code as a proxy for a person. Opening a memo alone generates no receipt, and codes are format-checked without identity verification.

## Open questions

- Is the launch audience business owners working independently or consultants advising them? The interface serves owners, while the pilot hypothesis measures consultant adoption.
- What evidence will confirm that the memo was useful and defensible in a real engagement, beyond exporting a completion receipt?
- Who owns transaction selection and updates, and how should the tool handle gaps in service mix, company size, deal date, or price terms?
- Is manual receipt collection sufficient for the pilot, given that it can miss completed memos and cannot independently verify participant identity?
- Do users need saved cases or an estimate of shareholder proceeds after cash, debt, and other deal adjustments?
