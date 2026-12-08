# Plan: import from supplier B

| Status | Approved by the owner, 2026-03-16 |
|---|---|
| Project | Sample |
| Lead bee | Comb Builder |
| Label | `plan-supplier-b` |

## Outcome for users

The owner sees supplier B's products in the catalogue next to supplier A's, refreshed every night, and can filter the catalogue list by supplier.

## Decided

- Supplier B drops a CSV file in the shared SFTP folder each night. Its columns differ from supplier A's (mapping in the appendix).
- The products table gets a `source` column, "A" or "B"; existing rows get "A".
- The catalogue list and its API get a supplier filter.
- The nightly job imports B after A; a failure in B doesn't stop A.
- Feature flag `supplier-b`, off in production until the owner's go.

## Open: for the owner at slicing

- Whether a CSV export of supplier B's products is part of this feature or a later one. The Forager wants it now; the Comb Builder says it adds about two days.

## Out of scope

- Supplier C.
- Editing imported products by hand.

## Delivery notes (Comb Builder)

The work by layer, as I see it:

1. Database: add `source` to products, backfill "A".
2. Importer: a parser for B's CSV with the column mapping; reject rows without a SKU.
3. Job: run B after A in the nightly job, each with its own log line.
4. API: a `source` filter on `GET /products`.
5. UI: a supplier dropdown on the catalogue list (the Shape Builder's sketch is approved).
6. The `supplier-b` flag around the B import and the filter.

Code review by my twin on Codex; QA by the Taste Guard.

## Appendix: supplier B's columns

| B column | Our field |
|---|---|
| item_no | sku |
| title | name |
| price_jpy | price |
| stock | stock |
