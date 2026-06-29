# Deferred

Detailed specs for deferred requirements. See [Requirements](Requirements) for status and triage.

## REQ-002 -- Avery L7161 on A4

Blocked on REQ-001 (done). L7161 label dimensions: 63.5mm x 46.6mm, 3 cols x 6 rows = 18 labels per sheet.

Add when: ready to switch from letter to A4 stock. Steps:
1. Create `templates/avery_l7161_a4_18.html` with A4 `@page` dimensions and 3x6 grid
2. Run calibration cycle (see radar article, Path C Template Calibration)
3. `make run TEMPLATE=templates/avery_l7161_a4_18.html` -- no code changes required

## REQ-003 -- Coda CLI Integration

POC reads from plain CSV. The full pipeline reads from a Coda export filtered to rows where `printed = false`.

Add when: moving from POC to production data.

- Stage 1: `coda export` command filtered to `printed = false` rows
- Stage 4: `coda` CLI sets `printed = true` per card after successful print, making runs idempotent

Note: Stage 1 and Stage 4 are coupled -- implement together. See the radar article for the full pipeline design.

## REQ-004 -- OFFSET in Makefile

`--offset` defaults to `0` in the pipeline. The Makefile omits it.

Add when: moving to real pricing data. The offset encodes margin data (cost, menu price) as integers offset by a personal constant. Document the constant privately; never commit it to the pipeline.
