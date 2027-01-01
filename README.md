# TEA — AI Product Finder — Demo & User Guides

Demo portal for the TEA (AI Product Finder) platform. Live stack runs on `talktohaya.com`; this repo hosts the full documentation, the stakeholder presentation, the demo script, and role-based user guides (web + mobile).

**Live URLs:** Web `https://talktohaya.com` · Dashboard `https://dash.talktohaya.com` · API `https://app.talktohaya.com/api/v1/health`

## Contents

| Section                                             | Path                                                                                                   |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Full Documentation — Master                         | [demo/docs/00-full-documentation.html](demo/docs/00-full-documentation.html)                           |
| Full Documentation — Technical Manual               | [demo/docs/01-technical-manual.html](demo/docs/01-technical-manual.html)                               |
| Roadmap — Haya AI Future Features & Product Roadmap | [demo/docs/02-product-roadmap.html](demo/docs/02-product-roadmap.html)                                 |
| Commerce — Haya Commerce System Guide               | [demo/docs/03-commerce-system.html](demo/docs/03-commerce-system.html)                                 |
| Commerce — Visual Workflows                         | [demo/docs/04-commerce-workflows.html](demo/docs/04-commerce-workflows.html)                            |
| Product Data Enrichment — Autonomous workflow       | [demo/docs/05-product-data-enrichment.html](demo/docs/05-product-data-enrichment.html)                  |
| Hermes Profile Learning — Async personalization + customer memory | [demo/docs/06-hermes-profile-learning.html](demo/docs/06-hermes-profile-learning.html)                  |
| Presentation — Executive Summary                    | [demo/presentation/00-executive-summary.html](demo/presentation/00-executive-summary.html)             |
| Presentation — Overview                             | [demo/presentation/01-overview.html](demo/presentation/01-overview.html)                               |
| Presentation — Architecture                         | [demo/presentation/02-architecture.html](demo/presentation/02-architecture.html)                       |
| Presentation — AI Pipeline                          | [demo/presentation/03-ai-pipeline.html](demo/presentation/03-ai-pipeline.html)                         |
| Presentation — Roles & Roadmap                      | [demo/presentation/04-roles-and-roadmap.html](demo/presentation/04-roles-and-roadmap.html)             |
| Presentation — Investor: Business Model             | [demo/presentation/05-investor-business-model.html](demo/presentation/05-investor-business-model.html) |
| Prototype — Demo Script                             | [demo/prototype/demo-script.html](demo/prototype/demo-script.html)                                     |
| User Guides                                         | [demo/user-guides/](demo/user-guides/)                                                                 |
| └ Admin (dash)                                      | [web-admin.html](demo/user-guides/web-admin.html)                                                      |
| └ Store Owner (dash)                                | [web-store-owner.html](demo/user-guides/web-store-owner.html)                                          |
| └ Shopper (web)                                     | [web-user.html](demo/user-guides/web-user.html)                                                        |
| └ Shopper (mobile)                                  | [demo/user-guides/mobile-app.html](demo/user-guides/mobile-app.html)                                   |

All pages are plain HTML under `demo/` — open directly or via the portal [`index.html`](index.html). Workflow and profile-learning flowcharts use editable Mermaid sources under `demo/docs/diagrams/` and are checked with `npm run validate:mermaid`.

## How to demo

1. Smoke check: `curl -s https://app.talktohaya.com/api/v1/health | jq` (expect `status ok` + `git_sha`).
2. Present the deck in order 00 → 04, starting at [00-executive-summary.html](demo/presentation/00-executive-summary.html).
3. Drive the live click-paths (admin → seller → shopper web → shopper mobile) from [demo/prototype/demo-script.html](demo/prototype/demo-script.html).
4. Hand over role guides + [Full Documentation](demo/docs/00-full-documentation.html). For catalog/AI operations, use [Product Data Enrichment](demo/docs/05-product-data-enrichment.html). For asynchronous personalization, Hermes profile learning, customer memory, shopping-search recall, greeting/anonymous guards, and homepage refresh reuse, use [Hermes Profile Learning](demo/docs/06-hermes-profile-learning.html). For product, operations, and finance discussions, use the [Commerce System Guide](demo/docs/03-commerce-system.html) and [Commerce Visual Workflows](demo/docs/04-commerce-workflows.html).

Screenshots live in [`demo/assets/screenshots/`](demo/assets/screenshots/) — captured against production with Playwright (1280×800, checked against `/api/v1/health` git_sha).

## Documentation

- [System Overview](docs/system-overview.md)

## Developer note

The API and AI Engine repositories support configurable local test parallelism
for developer CLI runs. Each developer chooses worker settings in the relevant
repository's local `.env`. This is local-only, and GitHub Actions continues to
run its existing serial test commands. No developer-specific values are
published here.

## Visual workflow preview

The workflow page loads its editable Mermaid sources over HTTP. After `npm install`, run `npm run validate:mermaid`; for a local preview, run `python3 -m http.server 8000` from the repository root and open `http://localhost:8000/demo/docs/04-commerce-workflows.html`.
