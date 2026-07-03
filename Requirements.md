# Requirements

| ID | Description | Status | Notes |
|---|---|---|---|
| REQ-000 | POC pipeline: CSV to Avery 6572 PDF via CUPS | Done | Covers all pre-REQ-001 decisions |
| REQ-001 | Separate template from code; switching label templates requires no code edit | Done | Both the HTML label template (filename encodes media and batch-min, `_<media>_<count>.html`) and the QR payload template (`templates/qr_payload.txt`, selected via `--qr-template`) are fully externalized; switching either needs no code edit |
| REQ-002 | Support Avery L7161 on A4 paper | Done | L7161 ~3x cheaper per label (SGD $0.039 vs $0.074) and available locally, unlike 6572 (import only). Calibrated for the HP LaserJet M211dw and confirmed printing on real L7161 stock; see Conventions.md for calibration values |
| REQ-003 | Coda CLI integration: Stage 1 export + Stage 4 mark printed | In Progress | Coda export (Stage 1) works for both `Pylabel-Ledger` and `Pylabel-Graded` tables (ADR-008's Coda-native curation); `RefId` carries through to the QR payload's `Ref:` line for provenance. Url derivation resolved for English (PriceCharting search) and Japanese (SnkrDunk lookup) across both mappings -- see Conventions.md. Open: `Printed` write-back after printing is manual by design (see Conventions.md for the automation trigger); English-single PriceCharting formula not yet wired into the Ledger mapping |
| REQ-004 | OFFSET in Makefile for real pricing data | Done | `OFFSET ?= 0` added; pass `--offset $(OFFSET)` to all four pipeline targets; no TST -- Makefile plumbing, offset logic covered by TST-001 |
