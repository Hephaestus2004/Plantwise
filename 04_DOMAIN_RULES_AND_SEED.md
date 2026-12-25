# PlantWise — domain rules, sample data and calculation guide

All seed prices, plant traits, names, stock counts and customer records below are illustrative test fixtures, not verified facts about Adelina’s Garden. Replace with owner-approved catalog before deployment. The source Chapter 1 requires at least 50 best-selling plants for the research objective; a small demo catalog does not satisfy that objective.

## 1. Physical plant identity

```
000012 - 112726 - 01
  type     date    individual sequence
```

Canonical format `000012-112726-01` (display with optional spaces). Type code six digits, acquisition date MMDDYY, sequence padded to at least 2 digits. Internal date is 2026-11-27, internal key UUID. Example acquisition of 3 produces 01, 02, 03. Further acquisition of same type/date starts 04. More than 99 produces 100, 101 etc. If the last segment were actual quantity, multiple physical units would share one code; do not do that. For demo accept years 2000–2099, validate real dates, no future acquisition, avoid date ambiguity with labels. Generation belongs to transactional repository, not independently on multiple phones. Code not derived from current status and never re-used. Type codes are strings, not numeric IDs.

### NFC payload
Use NDEF text `plantwise:v1:000012-112726-01` (or opaque reference in a URI if required later). It fits common NDEF writable tags, verify actual tag capacity and compatibility. Store no private data, no price, no mutable state. `NDEFReader` read/write only on supported secure context, generally Android Chrome with NFC enabled. Detect `NDEFReader` support before rendering hardware actions. Desktop/iOS must offer manual and labeled simulation fallback; not all NFC tags support NDEF. No claim of universal support. An NFC tag is not an authentication credential; tags can be copied, require authenticated user and lookup and uniqueness checks. Hardware serial is optional diagnostic, not secure identity.

Write protocol: choose pre-created untagged available unit → create pending binding → show payload → user taps Write and brings tag → write resolves → scan read-back (same intended tag, check exact payload) → mark binding ACTIVE with audit. If physical write succeeds but DB confirm fails, show “Tag written; binding not confirmed” and allow reconciliation, not blind second assignment. Cancel/timeout, deny permission, tag not NDEF, duplicate/known tag all have distinct recoverable states. Never overwrite an already assigned different tag without explicit authorized rebind and audit. Rebind retires old binding; if using identical payload, old physical tags are indistinguishable, so for production use a new opaque binding token mapped to unit code and retire old token. Do not call `makeReadOnly()` for demo. Manual code lookup never claims NFC write/read. Simulated binding stored with source SIMULATED, not hardware evidence.

## 2. Inventory state machine

```mermaid
stateDiagram-v2
  [*] --> AVAILABLE: Receive plant
  AVAILABLE --> RESERVED: Hold for request or manual ref
  RESERVED --> AVAILABLE: Release matching hold
  AVAILABLE --> SOLD: Confirm sale
  RESERVED --> SOLD: Complete owning sale/project
  AVAILABLE --> UNAVAILABLE: Staff reason / remove from sellable stock
  UNAVAILABLE --> AVAILABLE: Authorized return with reason
  SOLD --> [*]
```

SOLD retained in history, not current on-hand. UNAVAILABLE is a generic non-sellable status, not plant health monitoring. Tags are independent of availability (untagged unit can still exist in inventory). No direct arbitrary change from SOLD back to AVAILABLE; admin may implement compensating return with audit later. Reserved cannot be unreserved if owned by an approved request except cancel/revise with allocation updates. Every mutation checks actor, expected status/version, idempotency, and audit. Do not silently change unrelated stock.

Definitions for plant type: available = count AVAILABLE; reserved = count RESERVED; physical on-hand = AVAILABLE + RESERVED + UNAVAILABLE; sold = historical count SOLD; low stock when available ≤2 (including zero). For supply: onHand is integer sellable quantity in configured unit; available = onHand − active allocated qty; sold/consumed supply deducted at completion, not at reserve. Low stock supply configurable, default 2 for demo if appropriate. Record supply adjustments with reason. Never allow negative quantities.

## 3. Recommendation policy and shortage conflict
The brief says use plants in inventory or sold, and “if qty needed < actual stock” alert. A shortage mathematically means **needed > available**; if needed < stock there is sufficient inventory. This spec interprets “sold” as catalog types previously sold/known to the shop, not individual sold units. Confirm with team/panel. Original Chapter 1 specifies catalog + in-stock only. For demo support two modes:
- Strict: use only compatible active catalog items that can cover quantity and budget; no sold-out proposals.
- Conditional (default for revised demo): rank in-stock first; may include known active catalog types with insufficient stock (including previously sold-out) only as preliminary conditional proposals. Never promise stock. Staff receives shortfall alert. Do not expose shortage details to client; every concept and quotation states availability and final price subject to staff confirmation/site assessment. Do not hide a rejection or revision outcome from customer.

Recommendations use environment per zone, light, maintenance, optional dimensions and preferences; filter by allowed catalog, rank compatibility and stock, then create three differentiated candidate BOMs within budget. Aggregate repeated SKUs across indoor + outdoor when computing shortage; do not add per-zone independent availability. Candidate plans can overlap inventory because they are alternatives; only selected submitted plan creates request-specific alerts, and only approved selected plan reserves. Generation may internally flag candidate feasibility while not creating persistent request alerts for unselected alternatives. Recheck availability at generation, submission, review and allocation. If insufficient options return valid subset with adjustment message; never make up SKUs, count sold as stock or falsify prices. The deterministic fixture is not proof of AI accuracy. For unknown light/maintenance, ask or use explicitly conservative defaults; never infer site conditions with certainty from a photo.

### Alert lifecycle
Low stock alert keyed by SKU; open when available ≤ threshold and resolve when rises above. Shortfall keyed by request + current quote revision + SKU. For aggregate requested Q and available A (exclude unrelated reserved units, include own held allocation only for own review if applicable): `shortfall = max(0,Q-A)`. If >0 open/update, otherwise resolve. Revisions supersede old alerts; cancellation/rejection resolves applicable alerts; acknowledgment records actor/time but does not alter inventory. Staff/admin only. Public API DTO allowlist never includes needed-vs-available, alert IDs, cost basis or private notes. Public generic quote conditions applied uniformly even when enough stock.

## 4. Pricing and quote example
All price calculations integer centavos; unit price set by catalog retail/demo price, not acquisition cost. Quantity is number of defined sellable units (e.g., 1 bag of loam). Default 40% additional fee for labor and other costs; configurable, no separate invented markup. `subtotal = sum(qty*price)`, `fee = round(subtotal*4000/10000)`, `total = subtotal+fee`. All-in budget validation uses total. No payment/tax assumptions; taxes and final charge details to be confirmed by owner before real use. Quote snapshots freeze item names, quantities, prices, fee rate, design source/keys, total, revision and date. Quote is not receipt, invoice or contract.

| Item | Qty | Unit price | Line total |
|---|---:|---:|---:|
| Snake plant | 6 | ₱250 | ₱1,500 |
| Peace lily | 4 | ₱350 | ₱1,400 |
| Pebbles (bag) | 5 | ₱180 | ₱900 |
| Loam (bag) | 4 | ₱120 | ₱480 |
| Pot | 4 | ₱200 | ₱800 |
| Direct subtotal | | | ₱5,080 |
| Labor & other (40%) | | | ₱2,032 |
| Estimated total | | | **₱7,112** |

40% markup is ~28.57% of final price before other expenses; not a claimed profit margin. For ₱10,000 budget, plan total ≤ ₱10,000; direct subtotal ~₱7,142.86 maximum with centavo rounding. Staff may propose revised estimate; if over original budget, require client explicit acceptance of new budget/price before approval. PDF uses snapshot (not live price). Header Adelina’s Garden / PlantWise, quote ID `PW-20261204-0001-R01`, request ID, issue date, customer info, selected concept & image(s) with zone labels, itemized rows and page numbers, fee and total, status and disclaimer: “Preliminary estimate, subject to plant/material availability, staff confirmation and site assessment. Concept illustration only; actual placement, size and appearance may vary. No payment received.” Use adequate image sizing, page breaks, no clipped items. Include no private alert or inventory count. Quote downloadable even before approval.

## 5. Request state machine

```mermaid
stateDiagram-v2
  [*] --> DRAFT
  DRAFT --> PENDING_REVIEW: Select and submit
  PENDING_REVIEW --> REVISION_PROPOSED: Staff proposes changes
  REVISION_PROPOSED --> PENDING_REVIEW: Client accepts revision
  REVISION_PROPOSED --> CANCELLED: Client declines / withdraws
  PENDING_REVIEW --> APPROVED: Atomic availability check + reserve
  PENDING_REVIEW --> REJECTED: Staff reason
  PENDING_REVIEW --> CANCELLED: Withdraw
  APPROVED --> CANCELLED: Release allocations
  APPROVED --> COMPLETED: Consume allocations
  REJECTED --> [*]
  CANCELLED --> [*]
  COMPLETED --> [*]
```

Request creation no stock hold. Submit only selected plan, idempotency protects duplicate order code. Current revision must be accepted, budget validated; staff may not silently increase price. Approval allocates exact plant units (oldest acquisition first unless selected explicitly) and supply quantities transactionally. If a plant was sold meanwhile, recheck returns conflict; no partial hold. Manual reserve includes reference. Completion consumes once (plants SOLD, supply onHand decrease, allocations consumed, request completed), cancel releases all active allocations. No post-approval change in demo except cancel and create new request; keeps state model clear. Rejected/cancelled requests cannot be resurrected without new request. Reasons are customer-safe where communicated; internal notes separate. Public request URL token random (≥128 bits entropy), order ID human-readable but not access key.

## 6. Seed catalog and default fixture
Use photos as local illustrative placeholders unless actual owner assets provided. Plant suitability is simplified test metadata; not real care advice.

| SKU | Type/name | Environment | Light | Maintenance | Unit price PHP | Available units |
|---|---|---|---|---|---:|---:|
| 000012 | Snake plant | BOTH | partial/shade | low | 250 | 12 |
| 000013 | ZZ plant | INDOOR | shade/partial | low | 380 | 8 |
| 000014 | Peace lily | INDOOR | partial | moderate | 350 | 6 |
| 000015 | Pothos | BOTH | partial | low | 180 | 15 |
| 000016 | Areca palm | BOTH | partial | moderate | 650 | 5 |
| 000017 | Aglaonema | INDOOR | shade/partial | low | 450 | 2 |
| 000018 | Croton | OUTDOOR | partial/full | moderate | 280 | 2 |
| 000019 | Ixora | OUTDOOR | full/partial | moderate | 220 | 10 |
| 000020 | Dwarf bamboo | OUTDOOR | partial/full | moderate | 480 | 0 (historically sold) |
| 000021 | Bird of paradise | OUTDOOR | partial/full | moderate | 850 | 4 |
| SUP-001 | Pebbles, bag | BOTH | — | — | 180 | 30 |
| SUP-002 | Loam soil, bag | BOTH | — | — | 120 | 25 |
| SUP-003 | Pot, piece | BOTH | — | — | 200 | 18 |
| SUP-004 | Mulch, bag | OUTDOOR | — | — | 150 | 20 |

Seed individual plant units with date 2026-11-27; create SOLD historical units for 000020 and at least 2 reserved and 2 sold other types, but ensure displayed available totals match table. Add a demo manual hold reference `HOLD-DEMO-01` and one pending request unrelated to default plan. Catalog count 10 plant types + 4 supplies, not actual client stock. Generate exact counts from seed records, do not duplicate static metrics.

### Default OUTDOOR demonstration (partial light, moderate care, ₱20,000 all-in)
Three valid alternative plans (use price formula, quantities within budget, plan C deliberately short). Each plan contains both plants and supplies. Layout titles/positions are illustrative and fit must be checked on site.

| Concept | BOM | Direct | Total |
|---|---|---:|---:|
| A Simple & serene | Snake plant 6, Pothos 4, Ixora 4, Pebbles 4, Loam 4 | ₱4,300 | ₱6,020 |
| B Tropical layers | Areca 3, Snake plant 4, Ixora 6, Bird of paradise 2, Pebbles 5, Loam 5, Mulch 4 | ₱8,070 | ₱11,298 |
| C Lush retreat | Areca 4, Croton 6, Ixora 8, Dwarf bamboo 3, Bird of paradise 3, Pebbles 8, Loam 6, Mulch 6 | ₱13,090 | ₱18,326 |

C yields Croton shortage 4 and Dwarf bamboo shortage 3. If using strict mode, choose different feasible plan C or explain fewer. For Both, generate per-zone allocations with combined cost and aggregate availability; include indoor-compatible and outdoor-compatible items, 2 previews per concept. For indoor only, no outdoor-only plants/mulch. Prices are test values. Verify totals in unit tests, not by hardcoded UI.

## 7. Acceptance invariants
- Unique unit code, date sequence, active binding, and request order ID; leading zeros preserved.
- Count formula holds after all actions. Two staff cannot sell/reserve same unit; retries do not duplicate changes.
- Budget always all-in. Snapshot PDF equals selected estimate and later changes do not mutate it.
- No unapproved SKU. All valid concepts have applicable zones/images. Both requires two uploads and six previews for three concepts.
- Staff-only alerts visible after shortage submission; no leaked private fields in public network payload/PDF. Approval blocked until enough stock/accepted revision.
- Low stock ≤2 after sale/reservation. Release restores available. Marking SOLD updates all relevant counts, audit and catalog.
