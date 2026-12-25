# PlantWise demo

## Cloudflare Pages deployment

Live demo: https://plantwise.pages.dev/

Pages project: `plantwise`; production branch: `main`. This is a Direct Upload deployment of the existing static demo. Hosting does not add authentication, a shared database, or cross-device synchronization. Data stored on localhost does not transfer to the hosted origin.

To publish a later version with an authenticated Wrangler session:

```sh
npm run build
npx wrangler pages deploy dist --project-name plantwise --branch main
```

Verified deployment: https://a591a941.plantwise.pages.dev/ . The homepage, `/landscape`, `/staff/requests`, and `/admin/inventory` returned HTTP 200 with the deployed SPA entry point; the entry JavaScript and CSS also returned HTTP 200. The live homepage rendered successfully in the browser.

An emergency, UI first PlantWise prototype for Adelina’s Garden. The repository began with the six blueprint documents only; the application is a single React + TypeScript + Vite SPA with public, staff and admin views.

## Run locally

```sh
npm install
npm run dev
```

The production build is `npm run build`. Copy `.env.example` to `.env` if you want the documented mode labels; this demo currently uses the local mock adapter unconditionally.

## Demo walkthrough

1. Open `/`, browse Plants, then choose Plan your garden.
2. Select Outdoor, enter fictional customer details, choose an all in budget of ₱20,000, and continue to the three deterministic concepts. Seed fixture estimates are ₱6,020, ₱11,298 and ₱18,326.
3. Submit a request and download its preliminary quotation. No payment is collected.
4. Open `/staff/requests` in the same browser profile. Lush retreat shows internal Croton and Dwarf bamboo shortfalls and cannot be approved. Propose a revision; accept it from the request status link before staff approval.
5. Open `/admin/inventory`, `/admin/alerts` and `/admin/activity` to see shared local records. `/staff/tags/*` has manual lookup and a clearly labeled simulator; hardware writing and confirmation are not implemented.

## Data and trust boundaries

Catalog, units, requests and activity share one state model. The demo persists to IndexedDB with a localStorage fallback and broadcasts updates between same origin tabs. Records are local to one browser profile and do not synchronize across devices. All seeded prices, plant details, stock counts and operational identities are illustrative. The role labels are demo navigation only, not authentication or authorization.

The concept generator is deterministic and catalog constrained. Botanical concept previews are authored CSS illustrations; selected photo filenames are stored in the active browser tab, but image data is not retained or transformed into a design. Estimates use integer centavos and the configured bundled fee; quote line names, unit prices, and fee rate are snapshotted with the concept. Staff approval reserves plant units and supplies together, and refuses insufficient stock. Cancellation releases allocations; completion consumes them once in the demo state. Production infrastructure is not configured.

## Incomplete scope

- Customer photo bytes are not retained or composed into previews. Both mode accepts separate indoor/outdoor files but concepts do not yet provide distinct zone previews.
- Admin catalog editing, supply adjustments, and supply threshold settings are incomplete.
- NFC read is feature detected, but physical NDEF write/read back and binding reconciliation are simulated/not implemented.
- Staff/admin use a session-scoped demo role gate, not authentication or authorization. There is no Cloudflare Worker, D1, R2, Workers AI, multi-device sync, or production privacy processing.
- The 3D enhancement is omitted because the supplied pack contains no licensed 3D or photography assets. CSS botanical artwork is the static fallback.
- The small seed catalog is a demonstration fixture and does not satisfy the thesis objective for a 50 plant catalog or validate care guidance.

See the six supplied blueprint documents for the intended full architecture and QA acceptance criteria.
