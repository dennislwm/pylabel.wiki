# Decisions

Key choices made during POC, with rationale.

| Decision | Choice | Reason |
|---|---|---|
| Coda CLI | deferred | POC uses plain CSV input |
| Column mapping | direct `row["field"]` access | CSV columns named to match pipeline; no mapping dict needed |
| QR images | base64-inlined in HTML | PDF is self-contained; no temp file cleanup |
| URL | pre-composed in CSV | No slug logic in pipeline |
| price_menu derivation | pre-calculated in CSV (1.5x if blank) | Pipeline just reads and encodes |
| Mark printed | deferred | No Coda CLI in POC |
| Template | inline string in `pipeline.py` | Fewer files; extract when template exceeds ~30 lines |
| OFFSET in Makefile | omitted | Python defaults to 0; add when moving to real data |
| Output naming | input filename + `.pdf` | Idempotent per input file |
| Batch minimum | 15 cards (hard error) | Avoids wasting label stock; `--force` bypasses |
| Output folder | created silently if missing | Least friction for POC |
| Printer default (Makefile) | `HP_LaserJet_M211dw__486E30__20221016133708` | Only laser printer on device |
| Payload delimiter | each field on its own line | `\|` reserved for `type` field structure; no collision |
| expense / price_menu units | dollars in CSV, cents in QR | Matches Coda export format; pipeline converts |
| `--dry-run` flag | removed | Printer presence drives behaviour implicitly |
| `--csv` default | removed (required) | Output filename derives from input; must be explicit |
