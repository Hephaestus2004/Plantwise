# PlantWise — emergency sprint, panel script, QA and documentation alignment

## 1. Priority matrix

| Priority | Scope | Exit criteria |
|---|---|---|
| P0 | Shared domain, sample inventory, public wizard, 3 designs, checkout, PDF | A complete request survives refresh and can be reviewed |
| P0 | Staff mobile home, scan/manual/simulated NFC, stock changes, request review | All five core actions work; approval and shortage logic actually change state |
| P0 | Admin inventory, requests, alerts, activity | Shared data reflects actions, alert is internal, totals correct |
| P0 | Basic landing design, mobile layout, static visual fallback | Strong first impression without breaking transaction |
| P1 | Anime.js scroll choreography, botanical cutouts, 3D if local asset ready | Smooth, accessible and stable fallback |
| P1 | Catalog detail, identification and recommendation entry points, request revisions | Original research scope remains represented with clear mock provenance |
| P1 | Real NFC on Android and shared D1 adapter if multi-device required | Verified physical tag and shared state, not simulated as live |
| P2 | Model inference, advanced image sanitation, real identity and cloud production readiness | Separate validation after emergency demo |

If time is short do not spend the entire sprint polishing the 3D landing page. Complete A→B→C vertical slice first, then animate. If actual phone and desktop must interact during panel, shared backend becomes P0 rather than P1. Use mock data on one device if deployment is not ready.

## 2. Agent handoff prompts (use sequentially or in isolated branches)

**Agent 1 — foundation / domain:** Read all six docs. Own `domain`, `services`, demo repo, seed fixtures, tests. Implement exact types, transitions, pricing, alert and atomic IndexedDB persistence. Provide stable public/internal DTOs and adapter signatures; write integration test before feature agents begin. Do not design pages or change route contract. Confirm seed formulas and code uniqueness. Report changed files and tests.

**Agent 2 — public experience:** Read master and UI spec, integrate Agent 1 contracts. Own public layout, hero, catalog, identification, recommendation, landscape wizard, comparison, checkout/PDF. Functional vertical slice first, then art direction. Create a real local illustrative composition for uploaded lot images or clearly separate uploaded image from reference examples. All-in budget, 3 alternatives when feasible, both-zone uploads, safe DTO, accessible controls. No hardcoded prices outside seed fixtures. Do not alter domain or staff/admin layout without coordination. Screenshot 390px and 1440px, run build.

**Agent 3 — staff mobile:** Own staff feature routes, NFC adapter, scanner interaction, role entry and review pages. Match supplied sketch. Implement manual/explicit simulator and Web NFC conditional support. Test unknown/duplicate tag, cancel, permission denied, sold/reserve transitions, review shortage. Never report hardware success in simulator. No backend rewrites. Capture mobile screenshots.

**Agent 4 — admin:** Own admin layout, tables, metrics, acquisition, supply, request management, alerts, settings and audit. Use derived shared repository data; no independently seeded dashboards. Implement filters, clickthroughs, feedback and validation. No financial analytics beyond actual records. Avoid duplicate domain logic.

**Agent 5 — integration / QA:** Inspect diff, do not blanket rewrite. Verify routing, persistence, public/private boundaries, zero broken buttons, build/typecheck/test, deterministic seeds, accessibility, responsive and failure modes. Test actual hardware/remote sync only if available, report untested. Fix blocking issues first; do not deploy automatically. Write README and demo walkthrough, actual test report and known limitations.

**Optional Agent 6 — cloud / AI (after UI works):** Preserve demo adapter. Implement shared Worker+D1+R2 behind same interfaces; authenticated roles, transactional commands, seed staging only, server validation, private uploads, no production data. Verify multi-device sync. Next evaluate Workers AI image-edit model using approved lots/plant references, budget and latency measurements, fallback, explicit provenance. No container provisioning or paid deployment without authorization. Never allow model to directly update inventory or quote totals.

If one agent is used, execute these as successive tasks instead of asking agents to edit overlapping files simultaneously. Merge only after domain contracts and lockfile stabilized. Have each agent read latest git diff and communicate interface changes before editing shared files.

## 3. Panel demo walkthrough

1. Open desktop landing page. Scroll once to show leaves and reveal the landscaping service. Explain “A customer can explore the shop's catalog and visualize a proposed garden before committing.” Use a local backup image if WebGL fails.
2. Open catalog, show one plant with care/price and optional photo identification/recommendation mock. State demo inference is simulated.
3. Click Design my garden. Choose Outdoor, use fictional customer `Demo Customer`, `demo@example.com`, `Sample address, Bulacan`, upload licensed sample yard photo, select partial light, moderate care, ₱20,000 all-in. Show three concept choices with different BOMs/estimates. Then demonstrate Both requires two photos separately if time permits.
4. Choose Lush retreat (seed C, ₱18,326). Show itemized estimate and preliminary quotation, submit once, copy order ID, download PDF. Public sees no shortage details; all quotes are subject to availability/site review.
5. Open staff mobile route, show five actions and Landscape requests. Locate same order ID. Show shortage for Croton (6 needed, 2 available, 4 short) and Dwarf bamboo (3 needed, 0 available, 3 short). Approval disabled. Modify to concept A or feasible BOM, save proposed revision. Public status page accepts revision, staff approves. Confirm stock reserved and audit created. If short on time, submit A first and use C as second quick exception example.
6. Demonstrate physical NFC on verified Android Chrome HTTPS + writable NDEF tag, if available. Select untagged unit, write/read back, then reserve/release or mark an unrelated available unit sold. If not supported, use named simulator and state it is simulated. Never sell a unit already allocated to approved request. Explain code `000012-112726-01` and why unique per plant.
7. Open admin, inventory by type and individual unit, show counts and low stock, pending requests, internal shortage alerts and history. Complete the approved landscaping project only if needed to illustrate stock consumption; otherwise leave approved/reserved. Refresh page to show persistence. In one-browser demo, all tabs share state; if no shared API, do not claim phone changes reflect desktop live.

Suggested defense language: “This emergency prototype demonstrates the proposed workflow using seeded catalog and inventory records and a simulated recommendation and preview adapter. The recommendation layer is catalog-constrained, and itemized pricing and allocation are deterministic. Staff reviews the illustration and verifies actual availability before approval. We are not claiming production AI accuracy, measured rendering latency, completed cloud deployment, or full hardware verification until tested.”

## 4. Acceptance test table

| ID | Test | Expected result |
|---|---|---|
| A01 | Home desktop/mobile, scroll, reduced motion, WebGL disabled | Readable, no blocked CTA, stable static fallback |
| A02 | Both mode upload only one photo | Cannot continue; correct zone message |
| A03 | Invalid file, >limit, replaced file | Recoverable error, preview updated, no false sanitation claims |
| A04 | Budget empty/negative/tiny | Validation or honest no valid plan; no invented items |
| A05 | Default seed outdoor ₱20k | A ₱6,020, B ₱11,298, C ₱18,326; all under budget |
| A06 | Both mode cross-zone duplicate SKU | Aggregate quantity checked, two previews per option |
| A07 | Submit clicked twice | One request and one initial quote, stable ID |
| A08 | Download PDF, change price later | PDF totals and original revision unchanged, no private alerts |
| A09 | Public DTO and browser network inspect | No internal shortage counts/alert keys/audit notes |
| B01 | Android hardware supported + writable tag | User initiated read/write, verified exact payload and binding |
| B02 | Desktop/iOS, permission denied, NFC disabled | Manual/explicit simulator or useful error; no false hardware success |
| B03 | Unknown/duplicate tag or cancelled write | No inventory mutation or unintended binding |
| B04 | Acquire same type/date again, quantity 3 | Unique consecutive codes; leading zeros and valid date |
| B05 | Reserve then release | Available decreases then restores; audit entries |
| B06 | Sell available unit, repeat same command | One sale only; no negative counts |
| B07 | Attempt sell reserved by different request | Reject conflict, no state mutation |
| C01 | Submit C | Staff/admin shortage 4 Croton + 3 Bamboo; no public warning |
| C02 | Approve C before resolving | Blocked; no partial reservations |
| C03 | Revise plan A and client accepts | New quote snapshot; approval reserves exact available stock |
| C04 | Cancel approved request | All active allocations released once |
| C05 | Complete approved request twice | First consumes, retry idempotent or returns conflict, no double deduct |
| C06 | Available count 2 then 3 | Low alert opens then resolves |
| C07 | Concurrent sale/reserve across same-origin tabs or real API clients | Only one succeeds; consistent audit and counts |
| C08 | Staff opens admin URL/API | Demo guard shown; live server requires authorized role |
| C09 | Refresh / reopen | Saved data and Blob previews persist within same browser |
| C10 | Cross-device API mode if built | Shared records observed, no fake synchronization |
| Q01 | Typecheck, lint, unit tests, build, console | Report actual result, resolve blocking errors |

QA notes: local demo public/private separation is an interface/DTO demonstration, not a confidentiality guarantee against anyone who can inspect local IndexedDB. Never use real customer records in that mode. Production needs enforced API access and data segregation. Actual NFC, model accuracy, latency, SUS and business outcomes require testing; list anything untested explicitly.

## 5. Chapter 1 alignment — proposed change notes, not approved amendments

Source: uploaded `(temp v2) PlantWise Chapter 1 Draft for Adelina’s Garden.docx.md`, Chapter 1 sections III–VII. This pack preserves the original title and human-in-the-loop concept. No literature citations or research results have been independently validated or rewritten.

| Source section | Existing content | Proposed revision / confirmation |
|---|---|---|
| Background / SOP 1 & 4 | ~10,000 inventory in background/SOP4, ~700 in SOP1 | Confirm counts, branch, unit vs species distinction; do not replace without owner evidence. |
| Objectives 1 | 50 best-selling plants, photo identification, stock record, threshold 2 | Add individual NFC-based stock transactions and audit; keep catalog and identification unless panel formally removes. |
| Objectives 2 | In-stock catalog suggestions, English/Tagalog/Taglish, use/place/light/budget/maintenance | Maintain original filters and language. If conditional sold-out/shortfall proposals approved, explicitly revise scope and test criteria; strict mode preserves original rule. |
| Objectives 3 | Lot photo concept image, illustration, staff/client rating and under 1 minute target | Add three alternatives, both-zone inputs, BOM and cost estimate; report targets as targets, not achieved. |
| Scope | Catalog, identification, recommendation, landscape preview, staff roles | Add NFC tagging, reserve/release/sold, supplies in quotation, customer request submission, staff approval/revision/rejection, admin inventory/alerts. |
| Delimitations 4 | Quotation preparation excluded | Remove quotation preparation from exclusions only after panel approval; add preliminary itemized quotation as scope. Keep payment, supplier ordering, delivery, staff scheduling excluded. |
| Delimitations 1/2/5/6 | Separate nursery, disease/health, growth prediction, other branches excluded | Keep excluded. Generic unavailable status is not health diagnosis. Concept not construction-ready or growth simulation. |
| Evaluation | 80% top-1, 90% top-3, availability under 10 sec, 100% low stock tests; recommendation suitability; preview rating and latency; SUS/pilot | Keep evaluation goals unless amended. Add tag read/write verification, stock transition accuracy, reservation conflict test, quote correctness, shortage-alert visibility and cross-role tests. Seed demo not formal evaluation. |

Suggested scope paragraph (draft for team review): PlantWise covers a shop-specific plant catalog with photo identification and care information, NFC-assisted individual plant inventory recording and transaction status management, catalog-constrained AI-assisted recommendations, and illustrative landscaping concept previews from customer-uploaded indoor and/or outdoor photographs. Customers compare design alternatives with itemized preliminary quotations for approved plants and garden supplies and submit a landscaping request. Staff review, revise, approve or reject the requests, while administrators manage stock, monitor pending requests and review internal availability alerts. All generated concepts and preliminary estimates are subject to staff confirmation and actual site assessment. The system does not process payments, supplier orders, delivery schedules or plant-health diagnoses.

Decision requiring confirmation: whether previously sold-out catalog types may be suggested conditionally; whether the panel accepts quotation/checkout scope; whether fee 40% is applied to catalog price subtotal or acquisition cost; exact real inventory count and NFC hardware. This document adopts explicit provisional choices to unblock demo development, not to represent panel/client approval.
