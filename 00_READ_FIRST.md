# PlantWise emergency demo pack

Use this pack to build the demo in one repo. Start with `01_MASTER_AGENT_PROMPT.md` as the coding-agent instruction, and put all files in `docs/plantwise/` (or another existing docs folder). Read the master plus UI/domain/architecture files before editing. Use `05_DEMO_QA_AND_SCOPE.md` for agent sub-prompts, tests, walkthrough and thesis alignment.

| File | Purpose |
|---|---|
| 01_MASTER_AGENT_PROMPT.md | Copy/paste into your coding agent; includes non-destructive implementation protocol |
| 02_UI_UX_SPEC.md | Landing art direction, animation, public planner, mobile sketch, full admin screens |
| 03_ARCHITECTURE_AND_API.md | Mermaid architecture, ERD, sequence, repo tree, contracts, Cloudflare migration |
| 04_DOMAIN_RULES_AND_SEED.md | NFC format, stock lifecycle, shortage rules, exact fee formula, seed BOMs |
| 05_DEMO_QA_AND_SCOPE.md | Separate agent assignments, sprint priorities, defense walkthrough, acceptance and Chapter 1 amendments |

## Key decisions (provisional)
- One React+TypeScript+Vite SPA with separate public/staff/admin layouts, shared data adapter. Mock inference for now. All functionality must be honest about simulation. Use real photos or attributed illustrations; assets are not supplied here. True 3D requires suitable assets; a static/2.5D fallback must work.
- Stock shortage is requested quantity **greater than** available (not less). Previously sold catalog types may be used in conditional plans per revised brief; sold individual units never count as inventory. Strict mode preserves Chapter 1 in-stock requirement. Internal alerts only; uniformly state preliminary subject-to-availability terms.
- Plant code final segment is individual sequence, not quantity. NFC stores only a reference. Android Chrome HTTPS NDEF is the practical web target; simulate/manual on unsupported devices.
- All-in budget; temporary labor & other fee 40% of catalog price subtotal. Checkout submits a request, not payment; preliminary PDF then staff review and atomic stock reservation. All illustrative seed data, not actual records.
- Local browser DB shares tabs, not separate devices. For real phone/desktop demo use shared API backed by D1 and R2; local demo is not production-secure. Cloudflare Workers AI before custom container. No deployment or code implementation has been done in this pack.
- Original Chapter 1 excludes quotation preparation, contains conflicting counts (700 vs 10,000), and requires in-stock recommendations/plant identification. Amend documentation only with team/panel approval. Original research targets remain unverified.

## Fast start prompt
“Read `docs/plantwise/01_MASTER_AGENT_PROMPT.md` and every accompanying Markdown file. Inspect the current repository without deleting existing work. Implement the P0 end-to-end vertical slice first, then the landing page art direction and animations. Keep mock and live adapters separate, run the defined tests/build, and report actual limitations. Do not deploy or provision paid resources.”
