# PlantWise — UI/UX art direction and screen specifications

## 1. Design concept: a living garden, not a software template
Public brand: Adelina’s Garden. PlantWise is the powered-by system identity, not the headline brand on every section. Mood: tropical Filipino garden, premium but welcoming, organic materials, botanical editorial photography, quiet confidence. Use original layout and local imagery. Never invent business claims, testimonials or awards.

| Token | Public | Staff/admin |
|---|---|---|
| Background | #F5F3EB warm paper | #F7F8F5 |
| Main text | #202A22 | #202A22 |
| Primary | #244636 forest | #244636 |
| Accent | #B8C7A0 sage | #51705C |
| Secondary | #A66C4E clay, sparingly | neutral grays |
| Border | #DCDDD2 | #DDE2DC |
| Warning/error | accessible amber / deep red | #92570A / #A12C2C on pale backgrounds |
| Typeface | Fraunces or Cormorant Garamond headings, Manrope or system sans body | Manrope or system sans only |
| Corners | 0–12px, not everything rounded | 6–10px |
| Spacing | 4/8/12/16/24/32/48/64/96 | 4/8/12/16/24/32 |

Host fonts locally if license permits. Use contrast ≥4.5:1 for normal text, readable sizes, visible focus, 44px minimum tap targets; color not sole status cue. Use dark text on sage rather than white. Header nav 76px desktop / 64px mobile. Public max content 1280px; admin fluid. Base body 16px, admin 14–15px, mobile forms ≥16px. Avoid huge headline wrapping on 360px.

## 2. Module A — public
### Landing page `/`
Desktop 12-column grid, outer padding 56–72px. Hero first fold around 85vh. Logo/wordmark on left, Catalog / Landscaping / About links centered/right, solid forest CTA “Plan your garden.” Hero split: left 5 columns for overline “Adelina’s Garden · Bulacan”, 64–86px serif headline “A garden that feels like home.” short supporting line “Find the right plants for your space, and see your garden before we plant it.” primary CTA “Design my garden”, secondary text link “Explore plants”. Right 7 columns: large portrait/landscape composition of tropical plant photography, foreground cutout leaves overlapping edge, natural directional shadows; optional 3D botanical model in front. Maintain safe text areas. No hero full-screen autoplay video.

Scroll choreography (progressive enhancement):
- On initial paint, headline and CTA already accessible; subtle 400–600ms fade/translation if motion enabled. Layered leaves rotate/translate slowly with scroll; foreground and background different rates. Anime.js v4 `animate` + `onScroll` scoped to hero; dispose on unmount. For actual 3D, lazy load React Three Fiber canvas with small local GLB, natural light and leaf group rotation driven by scroll progress; asset not supplied so provide working 2.5D CSS/image fallback, do not call it true 3D. CSS perspective and individual plant cutouts can still create depth. No continuous render if not visible; use reduced resolution/DPR on mobile. Do not bundle massive models.
- At ~0–35% hero scroll, foreground leaf gently moves 30–80px with small rotation; 35–75% reveal wide garden photo in next section via clipping or opacity; no forced pinned scroll on phones. Use transform and opacity, avoid layout thrash; no scroll hijack or motion over text. Reduced motion/static fallback and keyboard navigation always work.
- Section 2: editorial side-by-side before/after (real licensed sample or clearly labeled illustration); header “Imagine the space differently.” CTA “Start with a photo”. A draggable compare control is optional, with keyboard buttons and static split fallback.
- Section 3: “Find plants for your space” asymmetric product grid, 4 representative plants and catalog link. Each card photo, common name, light, price. Natural photographs with consistent cropping but not all identical boxes.
- Section 4: horizontal numbered process (Tell us about your space → Compare three concepts → Request a quotation). No excessive card decoration.
- Section 5: garden supplies (pebbles, loam soil, pots, mulch) quiet list with image; local business contact if verified, else “Contact Adelina’s Garden” linking to form. No unverified address details, phone, social handle or opening hours.
- Footer: catalog, plan garden, contact, staff sign-in discreetly, concept disclaimer, privacy notice. On mobile, visual stacks after heading/CTA and does not obscure action; sticky bottom CTA only in planner, not over cookie/form UI.

### Catalog `/catalog` and plant detail `/catalog/:slug`
Responsive grid 4/3/2 columns depending width, list option optional. Search common/scientific/Filipino names; filter indoor/outdoor, light, care difficulty, budget, plant category. Photo, common name, price per unit, light/maintenance labels, availability by high-level catalog wording only. If publicly showing sold-out catalog status, keep it on catalog, not internal shortage warning in landscape flow. Detail includes gallery, approved care notes, unit/size, “Use in my garden”. No unsupported horticultural claims; seed facts illustrative, owner review required. Provide photo identification button and “Help me choose”. `/identify` photo upload, ranked 3 mock matches with names/notes; no fabricated accuracy/confidence. `/recommend` structured inputs and free-text English/Tagalog/Taglish, mock parses limited phrases or asks clarification; three catalog results with reasons and next action. No real model claimed.

### Landscape wizard `/landscape`
Desktop: 2 columns, main form and sticky summary/photo on right; mobile full width with sticky bottom Back / Continue safe-area inset. Persistent draft, step indicator 1–5 with semantic text and progress; validation inline, previous values retained, optional clear-draft confirmation.

1. **Your space:** “Where are we planting?” large photographic choices Indoor / Outdoor / Both (single selection), clear selection outline/radio. Both triggers distinct indoor/outdoor fields later. Show one sentence on why. Continue disabled until selection.
2. **Your details:** name, phone or email contact (one required), address, consent/notice for photo use; no login requirement. Philippine mobile formats accepted, email accepted if used. Demo use fictional details. Back and Continue.
3. **Photos of your space:** upload panel(s) with drag/drop and browse, mobile file input/camera option; indoor/outdoor individually labeled. Required one photo for each selected space. Preview, replace/remove, filename, basic error. JPEG/PNG/WebP, ≤10 MB each proposed; no SVG. File decoding/type/size retained, advanced moderation/sanitization deferred. Do not claim images are sanitized. No silent uploads without user action. Help text: wide angle, clear light, avoid people/identifiable documents.
4. **Budget & needs:** number input PHP all-in, optional presets ₱10k/₱20k/₱35k/₱50k (seed suggestions, not minimum); light (shade/partial/full or unsure), maintenance low/moderate/high, optional dimensions, optional preferred style, notes. Per-space light when Both. Explain estimate includes plants, materials and bundled labor/other. “Show my designs.” Save draft.
5. **Compare concepts:** generation progress states (Preparing inventory / Preparing concepts / Finalizing estimate) tied to actual stage transitions, not fake AI progress percentages. Mock label “Sample concept · demonstration” or “Illustrative preview · demo composition.” Show retry or return to edit on error; no random changes on refresh. Three meaningful options: (A) Simple & serene (low-maintenance, economical), (B) Tropical layers (mixed heights/texture), (C) Lush retreat (richer composition); vary plant and supply BOM within budget. For Both each option contains separate indoor + outdoor previews, per-zone item counts and combined total. Desktop three columns with equal image ratio and clear price; mobile stacked or horizontal comparison with accessible buttons. Each card: preview, short rationale, total, item counts, key plants, “View breakdown”, select radio/button. Expanded breakdown lists quantities, unit rates, supplies and bundled fee; no internal stock fields. For arbitrary upload, mock must show actual uploaded background + clearly illustrative overlay/placement, or display uploaded image and separate example explicitly; do not pretend sample image is generated from it. Always show “Concept illustration. Final layout, availability and price subject to staff confirmation and site assessment.”

### Checkout `/landscape/:draftId/checkout`
Selected concept, zone images, customer details, itemized rows (plant/supply, qty, unit price, line total), subtotal, labor & other costs, total, edit/back buttons. Confirmation checkbox and “Submit landscaping request”; no payment field, no “paid”, no fake checkout gateway. Button disables during write and handles idempotency. On success show request ID `PW-20261204-0001` example, pending status, “Download preliminary quotation” PDF, “View request status” link with opaque token, and short what-happens-next copy. Public revision status shows proposed changes, accept/decline, current quote; no internal alerts. No customer name/phone in URL or public lookup by guessable ID. Keep status URL private to holder; no claim of secure production auth until implemented.

## 3. Module B — staff mobile, derived from provided wireframe
The five stacked actions are the focal point; preserve their order and simple visual hierarchy. No analytic cards. Use narrow max width 480px centered on larger screens. At 390px, padding 20px, header small logo + Staff workspace + session menu, clear title “Plant operations”. Buttons 60–68px tall, 12px gaps, outline/white fill, first optional forest fill, labels center or left with small consistent icons; no heavy illustration or gradients. Keep sketch's full admin link small but accessible. Requests button separate below main five, optional pending count derived from actual records.

```
┌──────────────────────────┐
│ PlantWise          Staff │
│ Plant operations         │
│                          │
│       Upload tag         │
│        Read tag          │
│      Change status       │
│          Sold            │
│     Reserve / release    │
│ ──────────────────────── │
│ Landscape requests   02  │
│                          │
│       Full Admin Access  │
└──────────────────────────┘
```

| Action | Screen behavior |
|---|---|
| Upload tag | Select existing catalog type and acquisition date/available untagged unit; show generated code. Choose Write NFC; show “Hold tag near phone”, success only on confirmed write and read-back/binding; simulate or manual lookup explicitly. No automatic inventory receipt on a failed write. |
| Read tag | Start scan, cancel, or enter code manually. Show plant image, code, name, current status, date and permitted shortcuts. Unknown code displays lookup error. |
| Change status | Scan/enter → view current status → permitted transition (e.g., AVAILABLE to UNAVAILABLE) → reason → confirm. Sold/reserved via specific flows. |
| Sold | Scan/enter, review plant and code; confirm mark sold. Reserved unit requires owning reservation/project fulfillment, not arbitrary sale. Undo only by authorized compensating record; no destructive history. |
| Reserve / release | Scan/enter, show actual state; reserve with reference or release active matching hold. Prevent double reservation. Show outcome and updated availability. |
| Landscape requests | Simple pending list (request ID, customer name, estimate, date/status); details show lot photo, selected design, supplies, shortage warning for staff, Approve / Modify / Reject. Reason mandatory for rejection, change summary mandatory for revision, approval disabled if shortage. |

Scan interaction states: unsupported, idle, permission request, scanning, found, not found, writing, verify, success, cancelled, error. Use timeout/cancel and abort previous scan; no automatic scanning in background. Simulator is visibly named, seeded codes clickable; do not claim successful hardware action from simulation. Provide consistent back, safe-area footer, readable success/error text. Full Admin Access link navigates to role-protected admin login, never escalates a staff session.

## 4. Module C — admin system
Desktop left sidebar ~224px, top header ~64px, main content 24–32px. Sidebar groups: Overview; Inventory (Plants, Acquisitions, Supplies, Catalog); Landscaping (Requests, Alerts); Administration (Staff, Activity, Settings). Mobile sidebar drawer; tables scroll horizontally or adapt to essential columns. Keep content dense and consistent, limited shadows. No public-site animation here.

- Dashboard: derived KPIs Available plants / Reserved / Sold / Pending requests; low stock and open shortage count. A useful stock status bar and recent request/activity lists. Actual seed-derived chart only; no invented revenue or performance. Clicking KPI filters related page.
- Inventory: toggle “By plant type” (code, name, on hand, reserved, available, sold historical, low stock) / “Individual units” (unit code, type, acquired date, tag state, status, reservation ref, last action). Search by code/name, filters, sorting, pagination, detail drawer. Add acquisition modal with type, date, qty, supplier optional (no ordering), generated codes preview, confirm. Status changes audit. Catalog edit includes photos, care, price, active flag; do not delete referenced historical SKU. Supplies table item, unit, stock, allocated, available, reorder threshold if configured, adjustment reason.
- Requests: status filters, search, dates, amount, shortage flag, assignee optional. Detail three regions: customer/space and images; chosen design & revision history; internal stock and pricing review. Approve and reserve atomically, propose revision (item edit + recalculated total and changed concept or illustrative label), reject with reason, cancel with release, complete with stock consumption. No approval when insufficient. Internal alert appears with needed/available/shortage and linked request, never public.
- Alerts: low stock and request shortage tabs, severity, source SKU, quantities, linked request, timestamps, acknowledged/resolved. Acknowledge does not resolve shortages. Resolve based on availability/revision/cancellation.
- Settings: default markup 40% (admin editable for new quotes), low stock threshold 2 default as documented, allowShortfall policy, demo-only mode info. Staff directory with roles, active state; real auth later. Activity log shows actor, action, timestamp, affected code/request, previous/new values; read-only.

## 5. Asset and accessibility checklist
Required: botanical hero cutouts or local photographs, plant thumbnails for seed types, garden supply thumbnails, two sample lot images, optional local 3D model. Asset manifest includes origin/license, generated/illustration flags, alt text. Missing hero model must not block builds. Use responsive images, lazy below fold, local assets in demo, no CSS loading spinner that blocks forever, aria-live for async states, dialogs focus management, reduced-motion fallback. Realistic but fictional customer data only. Avoid AI-template aesthetic without hiding AI-assisted functionality or prototype limitations.
