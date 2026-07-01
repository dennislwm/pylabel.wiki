---
status: Proposed
date: 2026-07-01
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

We chose option 1 as the default. Row selection and character/card-number identity move to a single Coda table that the user maintains directly, rather than being split across a Coda export and a local CSV edit. `13coda-cli` requires no code changes — `export_table`/`list_rows` already accept any `table_id`. `13pylabel`'s `convert.py` mapping shrinks to column renames only; no free-text parsing is needed since character and card number are typed directly by the user at curation time. Deletion-as-signal means no `Printed` column, no filter mechanism, and no write-back risk to resolve.

Option 2 (a `Printed` column) remains available if an audit trail of printed rows is wanted later, but its two sub-decisions (filter location, write-back mechanism) are deliberately left open and are not required to adopt option 1.

This narrows ADR-005: schema *translation* (column renames) stays pipeline-owned in `mappings/`, but row identity and character/card-number values are now sourced from Coda, not derived by `convert.py`. Owner-code extraction and sealed-product URL derivation are unaffected and remain in `lookups.json`.

This supersedes ADR-006's row-selection mechanism: curation still happens as an explicit, deliberate user action, just relocated from CSV deletion to Coda table row deletion.

### Consequences

- Good: resolves REQ-003's singles/graded blocker without any change to Coda's `Player` column or any parsing code.
- Good: pipeline remains read-only under option 1 — no write-back call is needed, so the untested `upsert_row` risk never has to be resolved.
- Good: one curation surface (the Coda table) instead of two (Coda export + local CSV edit).
- Good: Lookup columns provide provenance back to the source Ledger row.
- Bad: curation now requires Coda UI access for every batch; there is no offline/local CSV editing fallback.
- Bad: option 1 keeps no history of what was printed — same limitation ADR-006 already accepted for the CSV approach.
- Open: URL derivation for singles/graded rows is unresolved by this ADR (see REQ-003 / Deferred.md) and is left for a follow-up decision.
- Open: if an audit trail is wanted later (option 2), filter location and write-back mechanism still need deciding, and `upsert_row` needs testing against a row with `Lookup()` columns before pipeline write-back can be ruled in or out.

## More Information

Related: ADR-005 (pipeline schema ownership, narrowed by this decision), ADR-006 (explicit row selection, superseded by this decision's mechanism), REQ-003 (Coda CLI integration, singles/graded blocker).
