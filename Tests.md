# Tests

| ID | Test | File | REQ | Status |
|---|---|---|---|---|
| TST-001 | `build_payload` encodes dollars (default display) and applies offset | `tests/test_pipeline.py` | REQ-000 | Pass |
| TST-002 | `build_payload` omits `Out` line when `price_menu` is blank | `tests/test_pipeline.py` | REQ-000 | Pass |
| TST-003 | `parse_template_meta` extracts media and batch-min from valid filenames | `tests/test_pipeline.py` | REQ-001 | Pass |
| TST-004 | `parse_template_meta` raises `ValueError` for non-conforming filenames | `tests/test_pipeline.py` | REQ-001 | Pass |
| TST-005 | `build_payload` omits `Type:` line when type is blank | `tests/test_pipeline.py` | REQ-003 | Pass |
| TST-006 | `build_payload` omits URL line when url is blank | `tests/test_pipeline.py` | REQ-003 | Pass |
| TST-007 | Sealed English row derives correct PriceCharting URL and passes type through | `tests/test_convert.py` | REQ-003 | Pass |
| TST-008 | Graded row composes `grade \| character \| card_number` from `Type`+`Character`; url stays blank | `tests/test_convert.py` | REQ-003 | Pass |
| TST-009 | Non-English set blanks url but passes type through | `tests/test_convert.py` | REQ-003 | Pass |
| TST-010 | Singles row (`Type == Raw`) composes `character \| card_number` from `Character` | `tests/test_convert.py` | REQ-003 | Pass |
| TST-011 | `expense` computed as `Qty * Price` when both present | `tests/test_convert.py` | REQ-003 | Pass |
| TST-012 | `expense` falls back to flat `Expense` when `Qty`/`Price` blank | `tests/test_convert.py` | REQ-003 | Pass |
| TST-013 | Rows with `Printed == "True"` are filtered out before conversion | `tests/test_convert.py` | REQ-003 | Pass |
| TST-014 | Mapping with no `filter` key keeps all rows (default `"true"`) | `tests/test_convert.py` | REQ-003 | Pass |
| TST-015 | `RefId` passes through to `refid` in output CSV | `tests/test_convert.py` | REQ-003 | Pass |
| TST-016 | QR `Ref:` line precedes `Owner:` when `refid` present | `tests/test_pipeline.py` | REQ-001 | Pass |
| TST-017 | QR `Ref:` line omitted when `refid` absent | `tests/test_pipeline.py` | REQ-001 | Pass |
| TST-018 | QR `Qty:`/`Price:` lines omitted for single-item (`qty == 1`) rows | `tests/test_pipeline.py` | REQ-001 | Pass |
| TST-019 | QR `Qty:`/`Price:` lines shown, dollars by default and cents-encoded with `--show-cents`, for bulk (`qty > 1`) rows | `tests/test_pipeline.py` | REQ-001 | Pass |
| TST-020 | `convert.py`'s real bulk-purchase output feeds `build_payload` correctly (cross-module seam, not hand-typed fixtures) | `tests/test_pipeline.py` | REQ-003 | Pass |
| TST-021 | `--start-label N` pads `N-1` blank grid cells before the real cards | `tests/test_pipeline.py` | REQ-001 | Pass |
| TST-022 | Real `pylabel-graded.json`: `snkrdunk_ids` lookup keyed by `Card No` for graded rows | `tests/test_convert.py` | REQ-003 | Pass |
| TST-023 | Real Ledger mapping: `snkrdunk_ids` lookup keyed by `Type` for sealed rows (no `Card No` exists) | `tests/test_convert.py` | REQ-003 | Pass |
| TST-024 | Real `pylabel-graded.json`: non-Japanese graded row derives a PriceCharting search URL, not a guessed slug | `tests/test_convert.py` | REQ-003 | Pass |
| TST-025 | `dateformat` filter formats an ISO timestamp as `dd-mmm-yy` | `tests/test_pipeline.py` | REQ-003 | Pass |
| TST-026 | Label `type` text over 30 chars gets `small-type` (8pt) class to avoid horizontal truncation | `tests/test_pipeline.py` | REQ-001 | Pass |
| TST-027 | `build_payload` with `--show-cents` still applies a dollars-denominated `--offset` (no unit coupling to display mode) | `tests/test_pipeline.py` | REQ-004 | Pass |
| TST-028 | Label owner/set combined text over 30 chars gets `small-type` (8pt) class to avoid horizontal truncation | `tests/test_pipeline.py` | REQ-001 | Pass |
| TST-029 | `expand_by_qty` repeats each row `qty` times (blank/missing `qty` defaults to 1) | `tests/test_pipeline.py` | REQ-005 | Pass |
| TST-030 | Real Ledger mapping: English Raw/graded row derives a PriceCharting search URL (not blank) | `tests/test_convert.py` | REQ-003 | Pass |
| TST-031 | `find_blank_derived_fields` lists row identifiers per `derived` field that renders blank; omits fields with no blanks | `tests/test_convert.py` | REQ-003 | Pass |
| TST-032 | `set_to_slug` strips a `.5`-variant set-code prefix (e.g. `SV08.5`) in addition to the plain-integer case already covered by TST-007 | `tests/test_convert.py` | REQ-003 | Pass |
| TST-033 | `build_payload` exits with a row-naming `[ERROR]` on a blank or missing `expense` instead of raising `ValueError`/`KeyError` mid-loop | `tests/test_pipeline.py` | REQ-006 | Pass |
| TST-034 | ~~Rendered QR payload's FIRST line is the row's `url`~~ | `tests/test_pipeline.py` | REQ-016 | Removed |
| TST-035 | `check_printer` reports `[ERROR]` for a present-but-disabled CUPS queue instead of `[OK] ... is available` | `tests/test_make_sh.py` | REQ-017 | Pass |
| TST-036 | `Pylabel` class methods (`build_payload`, `card_to_qr_b64`, `convert`) return the same results as the underlying module-level functions, importable without going through the CLI | `tests/test_pipeline.py` | REQ-023 | Pass |
| TST-037 | `Cert:` line renders `#<serial_no> \| <psacard.com cert url>` for a `PSA` type, plain `#<serial_no>` for a non-PSA type, and does not raise when `type` is absent | `tests/test_pipeline.py` | REQ-028 | Pass |

Run with: `make test`
