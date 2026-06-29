# Decisions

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
| Printer default (Makefile) | `HP_LaserJet_M211dw__486E30__20221016133708` | Only laser printer on device | REQ-000 |
| Payload delimiter | each field on its own line | `\|` reserved for `type` field structure; no collision | REQ-000 |
| expense / price_menu units | dollars in CSV, cents in QR | Matches Coda export format; pipeline converts | REQ-000 |
| `--dry-run` flag | removed | Printer presence drives behaviour implicitly | REQ-000 |
| `--csv` default | removed (required) | Output filename derives from input; must be explicit | REQ-000 |
| Output naming | CSV stem + template stem + `.pdf` | Template switching made CSV-only naming ambiguous; full stem preserves idempotency per input pair | REQ-001 |
| Template location | `templates/` at project root | Consistent with `input/` and `output/` layout | REQ-001 |
| Template filename convention | `_<media>_<count>.html` suffix | Encodes media and batch-min without sidecar config; one regex parse | REQ-001 |
| No `--media` flag | Media derived from filename only | Override flag creates two conflicting sources of truth | REQ-001 |
| CWD-relative template path | Relative path, no `__file__` resolution | Makefile enforces project root; no code needed | REQ-001 |
| convert.py location | `13pylabel` project root | Knows both Coda export schema and pipeline schema; pipeline concern, not CLI concern | REQ-003 |
| Column mapping format | Per-table JSON file in `mappings/`; selected via `--mapping` flag | Schema varies by Coda table; mirrors `--template` pattern; user edits once per table | REQ-003 |
| Input CSV naming | User-named (e.g. `input/2026-06-29_batch1.csv`); no fixed filename | Each CSV maps to exactly one PDF; named file is the audit trail | REQ-003 |
| convert.py append model | Appends to existing output CSV; does not overwrite | Multiple convert runs (different tables) accumulate rows into one sheet; idempotency per CSV/PDF pair | REQ-003 |
| `--rows` flag | Required; no default | Export may have 50+ rows; silent bulk append would exceed sheet cap with no error; selection is always intentional | REQ-003 |
| Export output path | Coda CLI writes to its own `output/`; convert reads via external path argument | Keeps CLI project self-contained; path is a convert.py argument | REQ-003 |
| Stage 4 (mark printed) | Dropped | User prevents re-printing via explicit `--rows` selection; Coda print-status bookkeeping is YAGNI | REQ-003 |
