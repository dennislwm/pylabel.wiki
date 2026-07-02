# Tests

| ID | Test | File | REQ | Status |
|---|---|---|---|---|
| TST-001 | `build_payload` encodes dollars to cents and applies offset | `tests/test_pipeline.py` | REQ-000 | Pass |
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
| TST-019 | QR `Qty:`/`Price:` lines shown, cents-encoded, for bulk (`qty > 1`) rows | `tests/test_pipeline.py` | REQ-001 | Pass |
| TST-020 | `convert.py`'s real bulk-purchase output feeds `build_payload` correctly (cross-module seam, not hand-typed fixtures) | `tests/test_pipeline.py` | REQ-003 | Pass |

Run with: `make test`
