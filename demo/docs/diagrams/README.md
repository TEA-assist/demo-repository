# Haya Workflow Diagram Sources

These `.mmd` files are the editable source of truth for the diagrams in [Commerce Workflows](../04-commerce-workflows.html), [Product Data Enrichment](../05-product-data-enrichment.html), and [Hermes Profile Learning](../06-hermes-profile-learning.html). The HTML pages fetch and render the sources with Mermaid; they do not embed a second copy of the diagram syntax.

## Files

| File | Diagram |
| --- | --- |
| `01-commerce-overview.mmd` | Commerce domains and their boundaries |
| `02-store-integration.mmd` | Store onboarding and readiness |
| `03-inventory-synchronization.mmd` | Catalog and inventory-data synchronization |
| `04-sales-models.mmd` | Catalog Only, Haya Checkout, Store Referral, and Assisted Lead / Order |
| `05-checkout-payment.mmd` | Checkout and current mock-payment sequence |
| `06-supplier-procurement.mmd` | Supplier response and procurement states |
| `07-fulfillment-shipping.mmd` | Direct and warehouse fulfillment routes |
| `08-returns-refunds.mmd` | Returns, refunds, and recovery |
| `09-financial-settlement.mmd` | Supplier settlement and commission ledgers |
| `10-exception-handling.mmd` | Buyer-safe exception handling |
| `11-product-enrichment-flow.mmd` | End-to-end Full enrichment, including the text-only path |
| `12-enrichment-acceptance-policy.mmd` | Confidence, evidence, conflict, auto-apply, and auto-skip decisions |
| `13-enrichment-reset-and-reprocess.mmd` | Pending-review reset, bounded batches, aggregate gap analysis, and reprocessing loop |
| `14-profile-learning-flow.mmd` | End-to-end asynchronous Hermes profile-learning flow (style + customer memory), validation, and monitoring |
| `15-profile-learning-validation.mmd` | Response validation, invalid-option rejection, and no-change behavior |
| `16-homepage-conversation-reuse.mmd` | Homepage refresh reuse for signed-in/guest chats and explicit-close fresh sessions |

## Status language

- **Implemented**: behavior described by the commerce guide and current implementation-plan evidence.
- **Simulated**: the mock payment or demo carrier path; it does not move money or ship real parcels.
- **Reported Implemented**: product-owner progress not independently established by the repository documents.
- **Awaiting Credentials**: an account, API key, or commercial approval is still required.
- **Awaiting Verification**: configuration or an adapter exists, but a store/provider sandbox or live test is still required.
- **Planned**: future operational capability.
- **Live Verified**: use only when evidence explicitly confirms live operation.
- **Auto-applied**: accepted AI output was applied with provenance and a change log.
- **Auto-skipped**: the current result failed evidence/validation/confidence or remained ambiguous; it is recorded with a reason and can be reprocessed after system improvements.

## Edit and preview

1. Edit the relevant `.mmd` file.
2. Run `npm install` once, then `npm run validate:mermaid` from the repository root to validate all workflow pages and all 16 Mermaid sources.
3. Serve the repository over HTTP, for example `python3 -m http.server 8000`, and open `http://localhost:8000/demo/docs/04-commerce-workflows.html`, `http://localhost:8000/demo/docs/05-product-data-enrichment.html`, or `http://localhost:8000/demo/docs/06-hermes-profile-learning.html`.

Opening the HTML file directly with `file://` is not supported because browsers block the page from fetching neighboring `.mmd` source files.
