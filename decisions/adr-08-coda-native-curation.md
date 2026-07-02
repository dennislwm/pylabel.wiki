---
status: Accepted
date: 2026-07-02
deciders: dennislwm
---

# ADR-008: User Wants to Curate Print Batches Directly in Coda Instead of Local CSV Files

## Context and Problem Statement

Today, batch curation happens in two disconnected places: Coda holds the source data, and the user curates which rows print by deleting unwanted rows from `input/<table>.csv` after `make stage-<table>` (ADR-006). Singles and graded rows are further blocked because `type` (character + card number) can't be reliably parsed from the free-text `Player` column (REQ-003). How should row selection, character identity, and print-status tracking be curated going forward?

## Decision Drivers

- The user is the authoritative source of which rows belong in each batch (carried over from ADR-006)
- Singles/graded `type` extraction is blocked on unreliable free-text parsing (REQ-003)
- Provenance (traceability back to the source Ledger row) should be preserved
- Avoid duplicating curation effort across two systems (Coda export + local CSV edit)
- Whether the pipeline can safely write back to Coda (`upsert_row`/`update_row`) against a row that also carries `Lookup()` columns is untested; treat as an open risk, not a settled constraint

## Considered Options

1. A user-maintained Coda table: first column is a manually-typed row ID, `Lookup()` formula columns pull provenance fields from the source Ledger table, and additional plain columns (character, card number) are typed directly by the user. No print-status tracking: once a row is printed, the user deletes it from the table, mirroring ADR-006's CSV-deletion mechanism exactly, just relocated to Coda.
2. Same table as option 1, plus a `Printed` column. This requires two further sub-decisions: where unprinted rows get filtered before export (a native Coda View vs. a filter in `convert.py`), and where the flag gets written (user ticks it manually vs. pipeline writes it via `upsert_row`, pending a test of that call against this table shape).
3. Keep local CSV curation (status quo, ADR-006) and solve REQ-003 separately by asking Coda to add a structured `Card` column to the base Ledger table.

## Decision Outcome

Superseded from option 1 to **option 2**. The live curation table (`Pylabel-Ledger`, doc `ytHmIeSU62`, table `grid-vl71OA93BQ`) carries a `Printed` boolean column: rows are never deleted on print, they're flagged. `Owner` and `Character` are typed directly by the user at curation time, resolving REQ-003's singles/graded blocker without any change to the source `Ledger` table or any free-text parsing code. `RefId` is a plain provenance number (not a live `Lookup()` formula as originally sketched).

Option 2's two open sub-decisions from the original outcome are resolved and open as follows:
- **Write-back mechanism**: resolved. `update_row` (via `13coda-cli`) was tested live against a `Pylabel-Ledger` row and succeeds -- the untested-`upsert_row`-against-`Lookup()`-columns risk is retired. (This also surfaced and fixed an unrelated pre-existing bug in `13coda-cli`'s `update_row`: it sent a flat cell dict instead of codaio's required `{"row": {"cells": [...]}}` shape.)
- **Filter location**: resolved. `convert.py` filters out `Printed=True` rows before conversion, not a Coda View.

`13pylabel`'s mapping work following this table's real shape (not the abstract "column renames" originally assumed):
- `mappings/trackmycollection_ledger.json` (targeting the old `Ledger` table) is retired outright; a new mapping file targets `Pylabel-Ledger` directly.
- `Owner` is a direct column mapping now -- no more parsing the first token of `Player` against `owner_codes`. `owner_codes` is removed from `lookups.json` as dead data.
- `Qty` and `Price` are new input columns. `expense` becomes a conditional derived field: `Qty * Price` when both are present, otherwise the flat `Expense` column value (with `qty=1`, `price=expense` in that fallback case). `qty` and `price` are also emitted as their own output columns.
- `url` will **not** be sourced from the Coda table -- too hard for the user to maintain by hand. It remains unset for now; a future derivation (language EN/JP, set, type, character) is deferred, not designed here.
- `price_menu` (previously sourced from a `Sale` column that no longer exists) is left unset and open.

Derivation formulas (the `expense` conditional, `type`/`url` classification) stay written in `convert.py` code, not encoded in the mapping JSON. This matches ADR-005's existing pattern, where `lookups.json` holds *data* (prefixes, slugs) and `convert.py` stays "a pure interpreter." A JSON-based formula language was considered and rejected: the two derived fields have no shared shape (arithmetic vs. string classification), and safely evaluating arbitrary formulas from config is disproportionate engineering for one active mapping file. If a second mapping file later needs genuinely different derivation logic, the fallback is a named-function registry (mapping JSON selects a function name, code holds the implementation) -- not a formula DSL. Add that when it's actually needed, not now.

This narrows ADR-005: schema *translation* (column renames) stays pipeline-owned in `mappings/`, but row identity, `Owner`, and `Character` values are now sourced from Coda, not derived by `convert.py`.

This supersedes ADR-006's row-selection mechanism outright: curation is no longer deletion-based. A row's presence no longer signals "to print" -- its `Printed` flag does.

### Consequences

- Good: resolves REQ-003's singles/graded blocker without any change to Coda's `Player` column or any parsing code.
- Good: write-back safety is now proven, not assumed -- `update_row` works against this table's shape.
- Good: one curation surface (the Coda table) instead of two (Coda export + local CSV edit).
- Good: `Printed` preserves a history of what was printed, unlike option 1's silent deletion.
- Good: derivation logic stays centralized in `convert.py`, consistent with ADR-005's existing config-vs-code boundary -- no new formula language to maintain.
- Bad: curation now requires Coda UI access for every batch; there is no offline/local CSV editing fallback.
- Bad: `RefId` and provenance are weaker than originally designed -- a plain value, not a live `Lookup()` back to the source Ledger row.
- Good: `RefId` is passed through to the output CSV and rendered as the first QR payload line, giving the printed label traceability back to its source Coda row.
- Open: URL derivation for singles/graded rows is still unresolved (see REQ-003 / Deferred.md); explicitly out of scope for the Coda table itself.
- Open: `price_menu` has no source column since `Sale` was dropped from the live table; left unset.
- Open: `Printed` write-back after a print run is manual (via Coda UI) for now; whether the pipeline should write it automatically via `upsert_row`/`update_row` is undecided.

## More Information

Related: ADR-005 (pipeline schema ownership, narrowed by this decision), ADR-006 (explicit row selection, superseded by this decision), REQ-003 (Coda CLI integration, singles/graded blocker, partially resolved by this decision).
