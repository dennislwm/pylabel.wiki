# CLAUDE.md

Project-level rules for all agents working in this wiki.

---

## Project context

13pylabel is a Python pipeline that reads a card catalog CSV, encodes identity and pricing data into QR codes per card, and renders an Avery label sheet PDF for printing on a CUPS-registered printer. This wiki tracks requirements, architectural decisions, conventions, and test cases for the project.

Background: [Physical Collection QR Label Pipeline](https://github.com/dennislwm/playradar/wiki/PhysicalCollectionQRLabelPipeline) covers the full technique including all four printer paths and design rationale.

Sibling repos this wiki depends on: `../13pylabel` (the pipeline code) and `../13coda-cli` (Coda.io export CLI it calls).

---

## Wiki structure

| File / Folder | Purpose |
|---|---|
| `Requirements.md` | Tracked requirements with ID, status, and notes |
| `Decisions.md` | Index of Architectural Decision Records (ADRs) |
| `decisions/` | Full ADR documents in format `adr-NN-short-title.md` |
| `Conventions.md` | Code-level and implementation decisions; flat reference table |
| `Tests.md` | Test cases with REQ traceability and status |
| `Deferred.md` | Detailed specs for deferred requirements; "Add when:" triggers |
| `Implementation.md` | CLI reference, CSV schema, QR payload, label layout, Avery specs |
| `Home.md` | Project overview and navigation |

---

## Conventions

### Requirement IDs (REQ-NNN)

Requirements are tracked in `Requirements.md` as a table with columns `ID | Description | Status | Notes`. Status is open; common values are `Open`, `In Progress`, `Done`, and `Deferred`. No fixed lifecycle is enforced.

When a requirement is `Deferred`, a corresponding `## REQ-NNN` section must exist in `Deferred.md` with a detailed spec and an "Add when:" trigger condition.

### Test IDs (TST-NNN)

Tests are tracked in `Tests.md` as a table with columns `ID | Test | File | REQ | Status`. Each test must link to at least one REQ. Default status for a new test is `Pending`.

---

## ADR format

ADRs follow the full format defined in [`../20playradar.wiki/ADR.md`](../20playradar.wiki/ADR.md):

- Frontmatter: `status`, `date`, `deciders`
- Sections: Context and Problem Statement, Decision Drivers, Considered Options (minimum two), Decision Outcome, Consequences
- Status values: `Proposed`, `Accepted`, `Deprecated`, `Superseded`
- Files: `decisions/adr-NN-short-title.md`; register in `Decisions.md` index after creating

ADR titles are framed from the user's perspective ("User wants X") not the implementation ("Use Y instead of Z").

Before writing any ADR title, ask: "what problem was the user trying to solve?" The answer is the title. Implementation details (chosen approach, rejected alternative) belong in Considered Options, Decision Outcome, and Consequences -- not the title or Problem Statement. Framing titles as implementation choices ("QR images base64-inlined", "convert.py location") produces edge-case descriptions, not architectural decisions.

---

## Design consultations

When presenting design options, apply the ponytail ladder first (YAGNI, stdlib, native, fewest files, shortest diff) and label the winner before asking the user to choose. Never list options as neutral alternatives -- pick one and present the others only for context. If the user disagrees, they will redirect.

For 13pylabel implementation specifically, ponytail's rung 2 ("already in this codebase?") means checking these three extension points, in order, before writing new Python: (a) manipulating the `cards` list in `pipeline.py`'s `main()` before render, (b) a CLI flag on `pipeline.py`'s argparse plus a small Jinja template change, (c) a Jinja/mapping-JSON change alone (`derived`/`filter` in `mappings/*.json`, `lookups.json`). Every feature added in the 2026-07-03 session (`--start-label`, url derivation, QR field additions, calibration, label-count sizing) was absorbed by one of these three without a new Python class or abstraction.

---

## Wiki artifact placement

Before writing anything to the wiki, place it at the first rung that fits:

1. Derivable from a single file by reading it? Don't write it anywhere. Derivable but only by cross-referencing several files, and something already reaches for that aggregation? `Implementation.md`.
2. A capability the pipeline now has or lost? `Requirements.md` note on the relevant REQ.
3. An implementation choice with a reason someone could re-litigate? `Conventions.md` row.
4. A multi-option decision with a real rejected alternative that could recur? A new ADR.
5. Correct but not ready to build? `Deferred.md` entry with an "Add when" trigger.

---

## Agent workflows

### Session start

When `/wiki` is invoked without a recognized command, respond with:

> This is the **13pylabel** wiki -- requirements, decisions, and test triage for a Python pipeline that generates Avery label sheet PDFs with QR codes from a card catalog CSV.
>
> Commands: `triage` | `add req` | `add test` | `add-table` | `check-table`

Then stop. Do not run triage automatically.

### `triage`

Read-only scan of all wiki files. Report without editing:

| Artifact | What to surface |
|---|---|
| `Requirements.md` | Open or In Progress reqs; Deferred reqs whose "Add when:" trigger in `Deferred.md` may now be met |
| `Decisions.md` / `decisions/` | ADRs in `Proposed` status; Accepted ADRs linked to a REQ that has since moved to Deferred |
| `Tests.md` | REQs with no TST coverage; tests with `Fail` status |
| `Conventions.md` | No triage -- static reference |
| `Deferred.md` | Sections for REQs no longer `Deferred` status (moved to `Done` or back to `In Progress`) -- should be removed, with any non-duplicate rationale migrated to `Conventions.md` first |
| `Implementation.md` | No triage -- static reference |

Output: a short grouped report. No file edits.

### `add req`

1. Prompt for: description, initial status, notes (optional).
2. Append a new row to `Requirements.md` using the next available REQ-NNN.
3. If status is `Deferred`: also create a `## REQ-NNN` stub in `Deferred.md` with placeholder spec and "Add when:" line.

### `add test`

1. Prompt for: test description, linked REQ-NNN, file path.
2. Append a new row to `Tests.md` using the next available TST-NNN with status `Pending`.

### `add-table <doc> <table>`

Onboard a new Coda table into the pipeline: match or draft its mapping, check or draft its QR template, and wire dedicated Makefile targets so `make stage-<table>` / `dry-<table>` / `run-<table>` work.

1. Prompt for `<doc>` and `<table>` (name or ID) if not given as arguments.
2. Resolve schema: run `coda list-columns --doc <doc> --table <table>` to get the new table's source column names.
3. Match against existing mappings: for each `mappings/*.json` in 13pylabel, compare its `columns` keys plus any source columns referenced in `derived`/`filter` against the new table's column list.
   - Exact match -> reuse that mapping file, skip to step 5.
   - No match -> continue.
4. Draft a new mapping: propose `mappings/<table-slug>.json`, mapping source columns to the pipeline's fixed output schema (`refid, owner, set, date, type, platform, vendor, qty, price, expense, price_menu, url` -- see Implementation.md) via `columns` (renames) and `derived` (Jinja2 expressions, reusing `lookups.json` globals/filters: `graded_prefixes`, `non_english_prefixes`, `type_slug`, `slugify`, `split_card_number`, `money`). State the exact JSON; wait for confirmation before writing.
5. Check QR template fit: compute the mapping's output fields (`columns.values() + derived.keys()`) and compare against the fields `templates/qr_payload.txt` references.
   - Same field set -> reuse existing template, skip to step 6.
   - Mismatch -> propose `templates/<table-slug>_qr_payload.txt`. State the exact template; wait for confirmation before writing.
6. Add Makefile targets: append `stage-<table-slug>`, `dry-<table-slug>`, `run-<table-slug>` to `13pylabel/Makefile`, mirroring `stage-ledger`/`dry-ledger`/`run-ledger` -- hardcoded `--doc`, `--table`, `--mapping mappings/<table-slug>.json`, `--qr-template` (only if step 5 drafted a new one), `--csv input/<table-slug>.csv`. Add matching lines to the `help` target. State the exact diff; wait for confirmation before writing.

Steps 4/5/6 each write a distinct file -- confirm before each. No auto-registration in `Requirements.md`/`Tests.md`; use `add req` by hand if a specific table's onboarding needs traceability.

### `check-table <table>`

Read-only diagnostic for an already-onboarded table's mapping. Report without editing:

1. Resolve `<table>`'s mapping file (`mappings/<table-slug>.json`); error if none exists.
2. Re-export the table via `coda export-table`, run it through `convert.py` with the mapping to a temp file (not `input/`).
3. Report any row where a `derived` field renders blank where it plausibly shouldn't (e.g. `url` blank on a row whose `Set` has a `snkrdunk_ids` entry for other rows but not this `Card No`).
