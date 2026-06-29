# Requirements

| ID | Description | Status | Notes |
|---|---|---|---|
| REQ-000 | POC pipeline: CSV to Avery 6572 PDF via CUPS | Done | Covers all pre-REQ-001 decisions |
| REQ-001 | Separate template from code; switching label templates requires no code edit | Done | Template filename encodes media and batch-min (`_<media>_<count>.html`) |
| REQ-002 | Support Avery L7161 on A4 paper | Deferred | Blocked on REQ-001; printer defaults to A4; see [Deferred](Deferred) |
| REQ-003 | Coda CLI integration: Stage 1 export + Stage 4 mark printed | Deferred | Coupled -- implement together; see [Deferred](Deferred) |
| REQ-004 | OFFSET in Makefile for real pricing data | Deferred | See [Deferred](Deferred) |
