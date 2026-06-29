# Deferred

Items out of scope for POC. Each has a trigger condition for when to add it.

## Coda CLI Integration

POC reads from plain CSV. The full pipeline reads from a Coda export filtered to rows where `printed = false`.

Add when: moving from POC to production data.

- Stage 1: `coda export` command filtered to `printed = false` rows
- Stage 4: `coda` CLI sets `printed = true` per card after successful print, making runs idempotent

See the radar article (Stage 1 and Stage 4) for the full pipeline design.

## Mark Printed

No printed-tracking flag exists in the POC. Without it the pipeline reprints every card on each run.

Add when: Coda CLI integration is added (the two are coupled).

## OFFSET in Makefile

`--offset` defaults to `0` in the pipeline. The Makefile omits it.

Add when: moving to real pricing data. The offset encodes margin data (cost, menu price) as integers offset by a personal constant. Document the constant privately; never commit it to the pipeline.

## Template Extraction

The Jinja2 HTML template is an inline string in `pipeline.py`. This is intentional for the POC (fewer files).

Extract to `templates/label_6572.html` when the template exceeds ~30 lines or requires independent editing.
