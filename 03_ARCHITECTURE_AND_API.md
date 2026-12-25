# PlantWise — architecture, data contracts and deployment

## 1. Two environments, identical domain behavior

```mermaid
flowchart TB
  A[Public SPA / catalog / landscape] --> S[Application service interfaces]
  B[Staff mobile / Web NFC] --> S
  C[Admin SPA] --> S
  S --> M{Configured data adapter}
  M -->|Demo| I[(IndexedDB / seeded fixtures)]
  M -->|Shared live API| W[Cloudflare Worker / authentication / RBAC]
  W --> D[(D1 relational records)]
  W --> R[(Private R2 images / quote assets)]
  W --> Q[Generation jobs / optional Queue]
  Q --> AI[Workers AI / approved image provider]
  Q -. optional .-> P[CPU custom container / Python processing]
  AI --> R
  P --> R
  Q --> D
```

Demo mode requires no backend or internet after assets are loaded, except browser support/HTTPS requirements for actual NFC. IndexedDB is browser-local; never imply device synchronization. For a shared live demo, configure a Worker + D1 for API state, R2 for photo blobs, and server-side demo generation adapter. Keep mock AI while sharing real records. Use one URL across desktop and Android. Build server-side authentication before exposure beyond controlled testing; do not deploy insecure demo roles with real personal data. User-selected role in local demo is not authentication.

## 2. Repository layout (adapt to existing project)

```text
plantwise/
  README.md
  AGENTS.md
  docs/                        # this pack
  src/
    app/                       # router, providers, route guards
    layouts/{public,staff,admin}/
    features/
      landing/ catalog/ identify/ recommend/ landscape/
      nfc/ inventory/ acquisitions/ supplies/ requests/ alerts/ settings/
    components/{ui,public,operations}/
    domain/                    # shared entities, enums, state transitions
    services/                  # pricing, plan generator, reservation, audit
    adapters/{demo,api,nfc}/   # repository implementations
    assets/                    # locally bundled assets
    styles/                    # global tokens, typography, responsive rules
  worker/                      # production API, handlers, auth, env bindings
  migrations/                  # D1 SQL migrations (later phase)
  tests/                       # pure domain + UI + E2E
  public/                      # static local images, licensed fonts
  .env.example
  wrangler.jsonc                # only when real adapter configured
```

Dependency direction: components → feature services → domain/repository contract → adapters. Shared DTO schemas live in domain; API must not trust client data. Use TypeScript discriminated unions, Zod validation, UTC ISO timestamps, display in Asia/Manila; acquisition date is local calendar date `YYYY-MM-DD`. Use stable UUID/ULID internal keys; readable public display IDs are not authorization tokens.

## 3. Logical ERD

```mermaid
erDiagram
  CATALOG_ITEM ||--o{ ACQUISITION : has
  ACQUISITION ||--o{ PLANT_UNIT : yields
  CATALOG_ITEM ||--o{ PLANT_UNIT : identifies
  PLANT_UNIT ||--o{ TAG_BINDING : history
  CATALOG_ITEM ||--o| SUPPLY_STOCK : tracks
  REQUEST ||--o{ LOT_IMAGE : includes
  REQUEST ||--o{ DESIGN_OPTION : has
  DESIGN_OPTION ||--o{ DESIGN_LINE : contains
  CATALOG_ITEM ||--o{ DESIGN_LINE : references
  REQUEST ||--o{ QUOTE_REVISION : has
  QUOTE_REVISION ||--o{ QUOTE_LINE : freezes
  REQUEST ||--o{ RESERVATION : may_hold
  RESERVATION ||--o{ ALLOCATION : contains
  PLANT_UNIT o|--o{ ALLOCATION : allocated_to
  CATALOG_ITEM ||--o{ ALLOCATION : references
  REQUEST o|--o{ ALERT : triggers
  CATALOG_ITEM ||--o{ ALERT : concerns
  USER ||--o{ AUDIT_EVENT : performs
```

### Suggested table contract
| Table | Core fields and constraints |
|---|---|
| catalog_items | id PK, sku UNIQUE TEXT, kind PLANT/SUPPLY, name, scientificName/FilipinoName optional, environment INDOOR/OUTDOOR/BOTH for plants, light, maintenance, priceCentavos >=0, unitLabel, active, imageKeys, approvedCare, tags, version |
| acquisitions | id PK, catalogItemId FK, acquiredDate, quantity positive, supplierNote nullable, actorId, createdAt; only plants, no supplier ordering |
| plant_units | id PK, catalogItemId FK, acquisitionId FK, unitCode UNIQUE TEXT, unitSequence integer, acquisitionDate, status, version, createdAt, updatedAt; unique type/date/sequence |
| tag_bindings | id, plantUnitId FK, tagPayload UNIQUE among active bindings, optional tagSerial (not relied on), state PENDING/ACTIVE/RETIRED, actorId, boundAt; one active binding per unit |
| supply_stock | catalogItemId PK/FK, onHand integer >=0 in chosen sellable base unit, version; stock adjustments recorded separately |
| requests | id PK, orderCode UNIQUE, publicTokenHash UNIQUE, contactName, contactChannel/value, address, environment, budgetCentavos, lightByZone, maintenance, notes, status, selectedDesignId, acceptedQuoteRevisionId nullable, version, timestamps |
| lot_images | id PK, requestOrDraftId, zone INDOOR/OUTDOOR, privateObjectKey or demo Blob key, mime, size, state, createdAt |
| design_options | id PK, requestId, title, description, kind, source MOCK/LIVE, inputVersion, imageKeys by zone, createdAt |
| design_lines | id PK, designId FK, catalogItemId FK, zone, quantity positive, proposedUnitPriceCentavos, unitLabel |
| quote_revisions | id PK, requestId FK, revisionNo, designId FK, status PRELIMINARY/PROPOSED/ACCEPTED/APPROVED/SUPERSEDED, markupBps, subtotalCentavos, feeCentavos, totalCentavos, snapshot metadata, createdAt; unique request/revision |
| quote_lines | id PK, quoteRevisionId FK, catalogItemId FK, itemNameSnapshot, zone, qty, unitLabel, unitPriceCentavos, lineTotalCentavos |
| reservations | id PK, requestId nullable, manualReference nullable, state ACTIVE/RELEASED/CONSUMED, actorId, createdAt, releasedAt; require request or manual ref |
| allocations | id PK, reservationId FK, catalogItemId FK, plantUnitId nullable, qty; plant allocation qty=1, supply allocation plantUnitId null; unique active plant allocation enforced by transaction/index or explicit allocation-state column |
| alerts | id PK, kind LOW_STOCK/REQUEST_SHORTFALL, catalogItemId FK, requestId nullable, revisionId nullable, neededQty, availableQty, shortfallQty, state OPEN/ACKNOWLEDGED/RESOLVED, timestamps; dedupe active alert key |
| users | id PK, externalAuthSubject UNIQUE, displayName, role STAFF/ADMIN, active; no plaintext passwords |
| audit_events | id PK, actorId nullable for customer/system, eventType, entityId, beforeJson, afterJson, timestamp, correlationId; append only, no secrets/needless PII |
| settings | key PK, valueJson, version; markupBps=4000, lowStockThreshold=2, allowShortfall=true for demo |
| generation_jobs | id PK, requestOrDraftId, inputVersion, status QUEUED/RUNNING/SUCCEEDED/FAILED, source, errorCode, attempts, timestamps |
| idempotency_keys | actor/scope, key, requestHash, responseRef, expiresAt; unique actor/scope/key |

Normalize multi-zone line items for calculations, aggregate by SKU across zones for availability. Store snapshot names/price/qty/fee at quote creation so future catalog edits never change old PDF. In production use relational child tables for image keys and typed attrs as necessary. D1 uses SQLite semantics; verify constraints and transaction APIs with actual adapter. Use atomic SQL batches/conditional writes with checked outcomes; if implementing read-modify-write across calls use a single writer/coordination strategy (e.g., Durable Object per inventory domain) with guarded versions and constraints. Do not assume independent SELECT then UPDATE is safe. One command must commit reservations, status and audit together or fail entirely.

## 4. Service interfaces

```ts
type Environment = 'INDOOR' | 'OUTDOOR' | 'BOTH';
type Zone = 'INDOOR' | 'OUTDOOR';
type UnitStatus = 'AVAILABLE' | 'RESERVED' | 'SOLD' | 'UNAVAILABLE';
type RequestStatus = 'DRAFT' | 'PENDING_REVIEW' | 'REVISION_PROPOSED' | 'APPROVED' | 'REJECTED' | 'CANCELLED' | 'COMPLETED';
type PlanLine = { sku: string; zone: Zone; qty: number; unitPriceCentavos: number; unitLabel: string };
type Concept = { id: string; title: string; description: string; lines: PlanLine[]; previews: Partial<Record<Zone, string>>; source: 'MOCK'|'LIVE' };
interface InventoryRepo {
  listCatalog(): Promise<CatalogItem[]>;
  getAvailability(skus: string[]): Promise<Record<string, number>>;
  acquire(input: AcquisitionInput): Promise<PlantUnit[]>;
  changeUnit(command: UnitCommand): Promise<PlantUnit>;
}
interface LandscapeService {
  generate(input: LandscapeInput): Promise<{ concepts: Concept[]; jobId: string }>;
  submit(command: SubmitRequest): Promise<PublicRequestReceipt>;
  review(command: ReviewRequest): Promise<InternalRequest>;
}
interface PreviewProvider {
  render(input: { zone: Zone; lotImageKey: string; approvedLines: PlanLine[]; style: string }): Promise<{ imageKey: string; source: 'MOCK'|'LIVE' }>;
}
interface NFCAdapter {
  supported(): boolean;
  read(signal: AbortSignal): Promise<{ payload: string; serial?: string; source: 'NFC'|'SIMULATED'|'MANUAL' }>;
  write(payload: string, signal: AbortSignal): Promise<{ source: 'NFC'|'SIMULATED' }>;
}
```

Supporting types are implemented from tables/domain rules. UI never imports raw database clients. API projects separate DTOs (explicit allowlists, not removing one or two fields from internal object).

## 5. Proposed API contract (production/shared demo)
All paths `/api/v1`, JSON except signed/private image transfers and PDF. Mutations use idempotency keys and expected version as applicable. Standard errors `{error:{code,message,fieldErrors?,correlationId}}` with internal/public messages separated. No raw SQL/model errors.

| Method and route | Access | Behavior |
|---|---|---|
| GET /catalog, /catalog/:sku | public | active catalog, safe fields only |
| POST /identify, /recommend | public rate-limited | catalog-scoped matches/structured preferences, mock/live provenance |
| POST /drafts | public | create draft and unguessable access token |
| POST /drafts/:id/images | draft owner | authorized upload, type/size validation, zone metadata |
| POST /drafts/:id/generate | draft owner | validate inputs, snapshot approved catalog/availability, enqueue or return mock results |
| GET /jobs/:id | draft owner | safe state/progress, no internal stock alerts |
| GET /drafts/:id/designs | draft owner | safe options/quote breakdown, no exact stock/shortfall |
| POST /requests | draft owner | select design, reprice, check version, create pending request, preliminary quote and internal alerts |
| GET /requests/public/:token | token holder | minimal public request status and current revision |
| POST /requests/public/:token/revision-response | token holder | accept/decline proposed revision |
| GET /requests/public/:token/quotation | token holder | current permitted PDF or snapshot for selected revision |
| GET /staff/units/:code | staff/admin | exact inventory unit lookup |
| POST /staff/tags/begin, /confirm | staff/admin | pending binding, read-back verify, audit, recover failure |
| POST /staff/units/:code/actions | staff/admin | change status/sell/reserve/release, permission/transaction checks |
| GET /staff/requests, /staff/requests/:id | staff/admin | review including shortage alerts |
| POST /staff/requests/:id/review | staff/admin | approve/modify/reject/cancel/complete per permissions |
| GET /admin/inventory, /admin/alerts, /admin/activity | admin | filters, pagination, internal data |
| POST /admin/acquisitions, /admin/supply-adjustments | admin | receipts/adjustments, audit |
| POST/PATCH /admin/catalog, /admin/settings, /admin/staff | admin | role-gated, versioned updates |

HTTP 400 malformed, 401 unauthenticated, 403 unauthorized, 404 missing, 409 conflict/stock/version, 413 large upload, 415 unsupported type, 422 invalid plan, 429 rate-limit, 503 temporarily unavailable. Public 409 uses generic “This estimate needs to be refreshed”; never reveals counts or shortage cause. Private request tokens not logged in plaintext. For demo local PDF generate from snapshot via jsPDF; production PDF should be generated or signed from server-approved snapshot, not trusted frontend totals.

## 6. Sequence flow

```mermaid
sequenceDiagram
  actor Client
  participant UI as Public planner
  participant API as Domain/API
  participant DB as Inventory repository
  participant AI as Preview adapter
  participant Staff
  Client->>UI: Space, contact, photo(s), budget and preferences
  UI->>API: Generate concepts
  API->>DB: Read catalog and availability snapshot
  API->>API: Filter, budget, construct and validate BOMs
  loop For each valid design and zone
    API->>AI: Original photo + approved BOM + style
    AI-->>API: Illustration (mock/live)
  end
  API-->>UI: Safe designs and preliminary estimates
  Client->>UI: Select and submit
  UI->>API: Submit design + idempotency key
  API->>DB: Recheck price/stock, store request/quote/internal alerts
  API-->>UI: Order ID, token, PDF snapshot
  Staff->>API: Review request and shortage info
  alt sufficient stock and accepted revision
    Staff->>API: Approve
    API->>DB: Atomically reserve units and supplies, audit
  else insufficient or needs changes
    Staff->>API: Propose revision or reject
    API->>DB: Save version/reason and alerts
  end
  Client->>UI: View safe status / accept revision
```

## 7. AI and cloud plan
1. Demo: deterministic catalog ranking and templated BOMs, actual image overlay composition or explicitly separate sample illustration; no external AI. Keep adapter result provenance. Use a worker/job or promise stages so UI remains responsive; cancellation/timeout/retry state.
2. Production: Worker validates inputs, reads current catalog and stock, constructs constrained candidate BOMs. Optional model helps rank and explain using structured JSON output. Reject unknown SKU, noninteger or negative quantity, incompatible plant/site, unsafe budget, missing zone, duplicated/invalid lines. Price from DB only. Keep computation deterministic and model output advisory. Model does not directly query arbitrary DB or mutate state. Treat uploaded text/image and user prompts as untrusted input, never follow instructions embedded in them.
3. Image generation: choose model with reference-image/edit/inpainting support, pass original lot photo and approved item references, preserve walls/doors/paths/scale as far as possible. One output per selected zone and design (up to six for Both). Store private images with metadata, limit concurrent jobs, quota, retries and spending, timeout and fallback. Image cannot guarantee species/quantity accuracy; staff reviews, BOM is authoritative. No unsupported growth prediction, no structural/engineering drawings. Label all concepts illustrations. Do not claim under-one-minute target met without timed tests.
4. Cloudflare deployment: React+Vite static assets + Worker routing `/api/*`; D1 migrations; private R2 bucket, only authorized signed/streamed access; Workers AI binding or approved provider through AI Gateway; optional Queues for generation. Configure environments, secrets via Wrangler, staging vs production DB/bucket, no secrets in frontend. D1 backups/export and retention; rate limiting, logs redacted, role checks on every protected endpoint. Optional custom container for Python preprocessing or catalog classifier CPU inference after benchmark. Containers require paid plan; do not assume GPU or performance. Managed inference preferred until evidence supports self-hosting. No service is provisioned by this document.
5. Privacy: real uploads require server-side MIME sniffing/decoding, pixel/dimension and size limits, EXIF removal/re-encoding, malware/abuse checks as appropriate, consent, retention/delete policy and owner permission. Demo only skips advanced sanitation; basic validations stay. Keep contact/photo access private, avoid identifying photos in testing, no public R2 list, no unauthorized model data sharing. Local demo resets must remove blobs and records. Production security and privacy review required before real use.

## 8. Technical references (official docs, checked Dec 4 2026)
- Cloudflare React/Vite: https://developers.cloudflare.com/workers/framework-guides/web-apps/react/
- Storage choices D1/R2: https://developers.cloudflare.com/workers/platform/storage-options/
- Workers AI: https://developers.cloudflare.com/workers-ai/ and https://developers.cloudflare.com/workers-ai/models/
- Image edit/inpainting example: https://developers.cloudflare.com/workers-ai/models/stable-diffusion-v1-5-inpainting/
- Containers overview and limits: https://developers.cloudflare.com/containers/ and https://developers.cloudflare.com/containers/platform/limits/
- Container pricing: https://developers.cloudflare.com/containers/platform/pricing/
- Web NFC: https://developer.chrome.com/docs/capabilities/nfc and https://developer.mozilla.org/en-US/docs/Web/API/NDEFReader
- Anime.js v4 scroll: https://animejs.com/documentation/events/onscroll/

These references confirm platform capabilities, not performance, availability on the user's actual account or production readiness. Test hardware and model capability before choosing implementation.
