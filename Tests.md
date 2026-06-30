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
| TST-008 | Graded row (PSA/BGS, any case) blanks type and url | `tests/test_convert.py` | REQ-003 | Pass |
| TST-009 | Non-English set blanks url but passes type through | `tests/test_convert.py` | REQ-003 | Pass |

Run with: `make test`
