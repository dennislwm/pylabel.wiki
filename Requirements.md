# Requirements

| ID | Description | Status | Notes |
|---|---|---|---|
| REQ-000 | POC pipeline: CSV to Avery 6572 PDF via CUPS | Done | Covers all pre-REQ-001 decisions |
| REQ-001 | Separate template from code; switching label templates requires no code edit | In Progress | Template filename encodes media and batch-min (`_<media>_<count>.html`). Note 2026-07-02: same principle extended to the QR plaintext payload -- `templates/qr_payload.txt` (Jinja2), selected via `--qr-template`, independent of the HTML label template's filename convention (ADR-004's decision applied to a second artifact, not a new ADR) |
| REQ-002 | Support Avery L7161 on A4 paper | Deferred | L7161 ~3x cheaper per label (SGD $0.039 vs $0.074 as of June 2026); available locally at averyonline.com.sg -- 6572 import only; see [Deferred](Deferred) |
| REQ-003 | Coda CLI integration: Stage 1 export + Stage 4 mark printed | In Progress | Singles/graded blocker resolved 2026-07-02 via ADR-008's `Pylabel-Ledger` curation table (`Owner`/`Character` typed directly, no `Card`-column parsing needed); `stage-ledger` Makefile target and mapping file repointed to the new table 2026-07-02. Note: `RefId` is now carried through to the output CSV and rendered as the QR payload's first line (`Ref: <id>`), so a printed label's QR code traces back to its source Coda row -- new scope beyond the original export/mark-printed description, tracked here rather than as a separate REQ. `Printed` write-back after printing is still manual; URL derivation for singles/graded still open; see [Deferred](Deferred) |
| REQ-004 | OFFSET in Makefile for real pricing data | Done | `OFFSET ?= 0` added; pass `--offset $(OFFSET)` to all four pipeline targets; no TST -- Makefile plumbing, offset logic covered by TST-001 |
