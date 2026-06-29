# Tests

| ID | Test | File | REQ | Status |
|---|---|---|---|---|
| TST-001 | `build_payload` encodes dollars to cents and applies offset | `tests/test_pipeline.py` | REQ-000 | Pass |
| TST-002 | `build_payload` omits `Out` line when `price_menu` is blank | `tests/test_pipeline.py` | REQ-000 | Pass |
| TST-003 | `parse_template_meta` extracts media and batch-min from valid filenames | `tests/test_pipeline.py` | REQ-001 | Pass |
| TST-004 | `parse_template_meta` raises `ValueError` for non-conforming filenames | `tests/test_pipeline.py` | REQ-001 | Pass |

Run with: `make test`
