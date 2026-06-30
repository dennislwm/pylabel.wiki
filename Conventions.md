# Conventions

Key choices, with rationale and requirement traceability.

| Decision | Choice | Reason | REQ |
|---|---|---|---|
| Coda CLI | deferred | POC uses plain CSV input | REQ-000 |
| Column mapping | direct `row["field"]` access | CSV columns named to match pipeline; no mapping dict needed | REQ-000 |
| QR images | base64-inlined in HTML | PDF is self-contained; no temp file cleanup | REQ-000 |
| URL | pre-composed in CSV | No slug logic in pipeline | REQ-000 |
| price_menu derivation | pre-calculated in CSV (1.5x if blank) | Pipeline just reads and encodes | REQ-000 |
| Mark printed | deferred | No Coda CLI in POC | REQ-000 |
| Template | inline string in `pipeline.py` | Fewer files; extract when template exceeds ~30 lines | REQ-000 |
| OFFSET in Makefile | omitted | Python defaults to 0; add when moving to real data | REQ-000 |
| Output naming (POC) | input filename + `.pdf` | Idempotent per input file | REQ-000 |
| Batch minimum | hard error at sheet count | Avoids wasting label stock; `--force` bypasses | REQ-000 |
| Output folder | created silently if missing | Least friction for POC | REQ-000 |
| Printer default (Makefile) | `HP_LaserJet_M211dw__XXXXXX__XXXXXXXXXXXXXXXX` | Only laser printer on device | REQ-000 |
| Payload delimiter | each field on its own line | `\|` reserved for `type` field structure; no collision | REQ-000 |
| expense / price_menu units | dollars in CSV, cents in QR | Matches Coda export format; pipeline converts | REQ-000 |
| `--dry-run` flag | removed | Printer presence drives behaviour implicitly | REQ-000 |
| `--csv` default | removed (required) | Output filename derives from input; must be explicit | REQ-000 |
| Output naming | CSV stem + template stem + `.pdf` | Template switching made CSV-only naming ambiguous; full stem preserves idempotency per input pair | REQ-001 |
| Template location | `templates/` at project root | Consistent with `input/` and `output/` layout | REQ-001 |
| Template filename convention | `_<media>_<count>.html` suffix | Encodes media and batch-min without sidecar config; one regex parse | REQ-001 |
| No `--media` flag | Media derived from filename only | Override flag creates two conflicting sources of truth | REQ-001 |
| CWD-relative template path | Relative path, no `__file__` resolution | Makefile enforces project root; no code needed | REQ-001 |
| convert.py location | `app/convert.py` | Lives alongside `pipeline.py`; pipeline concern, not Coda CLI concern | REQ-003 |
| Column mapping format | Per-table JSON in `mappings/<doc>_<table>.json`; `columns` section for direct renames, `derived` section for transformation source columns | `derived` tells convert.py which source columns to retain for owner/type/url derivation | REQ-003 |
| Lookup table location | `mappings/lookups.json`; shared across tables | Owner codes and type slugs are global, not table-specific; one file avoids duplication | REQ-003 |
| Input CSV naming | Fixed per table: `input/<table>.csv` (e.g. `input/ledger.csv`) | One table, one file; user curates by deleting rows before print | REQ-003 |
| Row selection mechanism | User deletes unwanted rows from `input/<table>.csv` before running `make run-*` | CSV curation replaces `--rows` flag; more flexible (user can also edit data) | REQ-003 |
| `--tail` flag | Optional; default = all rows | Outputs N most recent rows by date descending | REQ-003 |
| Export output path | Coda CLI writes to `../13coda-cli/app/output/`; convert.py reads via `--input` | Keeps CLI project self-contained; path is a convert.py argument | REQ-003 |
| Stage 4 (mark printed) | Dropped | Row selection via CSV curation makes print-status bookkeeping YAGNI | REQ-003 |
| Per-table make targets | `stage-<table>`, `dry-<table>`, `run-<table>` per Coda table | Encodes doc/table IDs and paths; no CSV variable needed | REQ-003 |
| URL derivation | `convert.py` derives from set slug + type slug for sealed English sets; blank for Raw, graded, and non-English prefixed sets | Removes pre-composition burden from user; warns on unknown type or non-English set | REQ-003 |
| owner derivation | First token of `Player` column matched against `owner_codes` in `lookups.json`; default `dennislwm` | Owner code is a prefix convention (BG, IL, SL); DL maps to default | REQ-003 |
| type derivation (sealed) | Raw `Type` value from Ledger passed through; blank for Raw and graded rows | Singles/graded type derivation blocked on Order column split | REQ-003 |
| graded detection | `graded_prefixes` list in `lookups.json` (PSA, BGS, CGC, SGC); type_val matched via `startswith` | Externalised so new grading companies (e.g. ACE) require only a data file edit | REQ-003 |
| non-English detection | `non_english_prefixes` list in `lookups.json` (JP, KR, ME); set_val matched via `startswith` | Externalised so new regional prefixes require only a data file edit | REQ-003 |
