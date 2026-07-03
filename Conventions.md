# Conventions

Key choices, with rationale and requirement traceability.

| Decision | Choice | Reason | REQ |
|---|---|---|---|
| Coda CLI | deferred | POC uses plain CSV input | REQ-000 |
| Column mapping (POC only, superseded) | direct `row["field"]` access | CSV columns named to match pipeline; no mapping dict needed. Superseded by per-table JSON mapping files, REQ-003 | REQ-000 |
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
| Column mapping format | Per-table JSON in `mappings/<doc>_<table>.json`; `columns` section for direct renames, `derived` section for Jinja2 expression strings | `derived` expressions are rendered against the raw row plus `lookups.json` globals/filters; formula changes need only a mapping file edit, no code change (ADR-008) | REQ-003 |
| Output schema (`OUTPUT_FIELDS`) | Computed as `columns.values() + derived.keys()` from the mapping file, not hardcoded in `convert.py` | Avoids declaring the output schema twice; `pipeline.py` reads optional fields via `.get(field, "")` so a mapping omitting a field (e.g. `price_menu`) doesn't crash it | REQ-003 |
| Lookup table location | `mappings/lookups.json`; shared across tables | Type slugs and detection prefixes are global, not table-specific; one file avoids duplication | REQ-003 |
| Input CSV naming | Fixed per table: `input/<table>.csv` (e.g. `input/ledger.csv`) | One table, one file | REQ-003 |
| Row selection mechanism | `Printed` boolean column on the Coda curation table (`Pylabel-Ledger`); rows with `Printed=True` are filtered out in `convert.py` before conversion | Supersedes CSV-deletion curation (ADR-006); preserves a printed-row history instead of destroying it (ADR-008) | REQ-003 |
| `--tail` flag | Optional; default = all rows | Outputs N most recent rows by date descending | REQ-003 |
| Export output path | Coda CLI writes to `../13coda-cli/app/output/`; convert.py reads via `--input` | Keeps CLI project self-contained; path is a convert.py argument | REQ-003 |
| Stage 4 (mark printed) | `Printed` column write-back, via Coda UI (manual) for now | CSV-deletion approach reversed by ADR-008; write-back mechanism (pipeline vs. manual) still open | REQ-003 |
| Per-table make targets | `stage-<table>`, `dry-<table>`, `run-<table>` per Coda table | Encodes doc/table IDs and paths; no CSV variable needed | REQ-003 |
| URL derivation (English sealed) | `convert.py` derives from set slug + type slug (`lookups.json`'s `type_slugs`) | Never sourced from Coda -- too hard for the user to maintain by hand (ADR-008) | REQ-003 |
| URL derivation (English single/graded) | PriceCharting *search* URL (`search-products?type=prices&q=<Character> <Card No>`, urlencoded), not a guessed direct-product link | Coda's curated `Character`/`Set` values are typed by the user for pipeline parsing, not to match PriceCharting's internal naming (e.g. abbreviated `Mega Charizard` vs PriceCharting's `mega-charizard-x-ex`) -- expecting curation to also match an external site's naming moves the guessing burden to the user instead of the pipeline. A search URL never 404s and needs no exact slug, sidestepping the mismatch entirely; a PSA-cert-URL fallback was considered and dropped once this covered the case, since the `Cert:` QR line already covers authentication | REQ-003 |
| URL derivation (Japanese, all types) | `snkrdunk_ids` dict in `lookups.json`, keyed `Set -> Card No -> snkrdunk_id`; hand-researched and entered once per card, exposed as a Jinja global in `convert.py` | SnkrDunk listing/product IDs are opaque catalog numbers with no derivable relationship to card data (verified against live SnkrDunk listings); `Character` alone collides within a set (e.g. M2a has both `Mega Gengar ex SAR {240/193}` and `Mega Gengar ex MA {230/193}`), so `Card No` is required as the key -- rows with a blank `Card No` get a blank `url` rather than a fallback key, since a wrong link is worse than no link | REQ-003 |
| URL derivation (routing, general) | Each mapping's own `derived.url` Jinja expression owns its type/language branching and fallback chain; no shared routing code across mappings | Jinja conditionals already suffice per row; a shared "url router" would be an abstraction for two call sites | REQ-003 |
| owner mapping | Direct passthrough of the `Owner` column | User types owner directly in the Coda curation table; no more `Player`-prefix parsing or `owner_codes` lookup (ADR-008) | REQ-003 |
| type/character derivation | Sealed: `Type` passthrough. Singles/graded: `Character` column split into `character \| card_number` via `split_card_number` (trailing numeric token); graded prepends raw `Type` (`PSA10`, not reformatted) | `Character` is now typed directly by the user in Coda, unblocking singles/graded (ADR-008, REQ-003) | REQ-003 |
| graded detection | `graded_prefixes` list in `lookups.json` (PSA, BGS, CGC, SGC); type_val matched via `startswith` | Externalised so new grading companies (e.g. ACE) require only a data file edit | REQ-003 |
| non-English detection | `non_english_prefixes` list in `lookups.json` (JP, KR, ME); set_val matched via `startswith` | Externalised so new regional prefixes require only a data file edit | REQ-003 |
| RefId / QR provenance | `RefId` column passed through as `refid`; rendered as the first QR payload line (`Ref: <id>`) when present | Lets the printed QR code trace back to its source Coda row (ADR-008) | REQ-003 |
| Row filtering | Mapping's `filter` key: a bare Jinja2 boolean expression, evaluated per row via `Environment.compile_expression()`; defaults to `"true"` (keep all) if absent | Same rendering machinery as `derived`, avoids inventing a second declarative shape (e.g. `{"column":..., "exclude_if":...}`) for a simpler predicate | REQ-003 |
| QR payload line gating | `Qty:`/`Price:` lines shown only when `qty > 1` | Avoids duplicating `In:` for the common single-item case, matching existing conditional-omission pattern for `Type:`/`Out:` | REQ-001 |
| Cents/offset arithmetic location | Computed in `pipeline.py` (Python), never in the QR Jinja template | `--offset` is a per-print-run CLI value, not per-table schema data -- doesn't belong in a mapping file. Jinja's `round()` semantics differ from Python's; rounding bugs are harder to trace inside a template string | REQ-001 |
| QR payload templating | `templates/qr_payload.txt` (Jinja2), selected via `--qr-template`, independent of the HTML label template and its filename convention | Same "separate template from code" principle as `--template` (ADR-004), applied to a second artifact; QR payload changed twice in one session, so churn justified externalizing it | REQ-001 |
