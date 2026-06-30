# Requirements

| ID | Description | Status | Notes |
|---|---|---|---|
| REQ-000 | POC pipeline: CSV to Avery 6572 PDF via CUPS | Done | Covers all pre-REQ-001 decisions |
| REQ-001 | Separate template from code; switching label templates requires no code edit | Done | Template filename encodes media and batch-min (`_<media>_<count>.html`) |
| REQ-002 | Support Avery L7161 on A4 paper | Deferred | L7161 ~3x cheaper per label (SGD $0.039 vs $0.074 as of June 2026); available locally at averyonline.com.sg -- 6572 import only; see [Deferred](Deferred) |
| REQ-003 | Coda CLI integration: Stage 1 export + Stage 4 mark printed | Open | Sealed path done: `make stage-ledger` / `dry-ledger` / `run-ledger`; singles/graded blocked on Ledger `Card` column split; see [Deferred](Deferred) |
| REQ-004 | OFFSET in Makefile for real pricing data | Done | `OFFSET ?= 0` added; pass `--offset $(OFFSET)` to all four pipeline targets; no TST -- Makefile plumbing, offset logic covered by TST-001 |
