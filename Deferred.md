# Deferred

Detailed specs for deferred requirements. See [Requirements](Requirements) for status and triage.

## REQ-002 -- Avery L7161 on A4

Blocked on REQ-001 (done). L7161 label dimensions: 63.5mm x 46.6mm, 3 cols x 6 rows = 18 labels per sheet.

**QR size constraint:** L7161 is 4.2mm shorter than 6572 (46.6mm vs 50.8mm). With 2mm padding top and bottom, usable height is 42.6mm. The current QR size of 1.5in (38.1mm) leaves only 4.5mm for text -- one line barely fits. Reduce QR to ~34mm to leave ~6mm for two text lines at 7pt.

Add when: ready to switch from letter to A4 stock. Steps:
1. Run calibration cycle on `templates/avery_l7161_a4_18.html` (see [radar article](https://github.com/dennislwm/playradar/wiki/PhysicalCollectionQRLabelPipeline), Path C Template Calibration)
2. `make run TEMPLATE=templates/avery_l7161_a4_18.html` -- no code changes required

## REQ-003 -- Coda CLI Integration

POC reads from plain CSV. The full pipeline adds two stages before the existing pipeline: a Coda table export and a conversion step.

Add when: moving from POC to production data.

### Stages

**Stage 1 -- Export**

```
coda export-table --doc <doc-id> --table <table-id> \
  --output ../13coda-cli/output/<table>_export.csv
```

Writes the raw Coda table to the CLI project's `output/` folder. Run once per table per session.

**Stage 2 -- Convert**

```
python convert.py \
  --input  ../13coda-cli/output/<table>_export.csv \
  --mapping mappings/<table>.json \
  --rows   <selection> \
  --output input/<date>_batch.csv
```

Reads the export CSV, renames columns via the mapping file, selects specified rows, and appends to the named output CSV. Repeat for additional tables targeting the same `--output` to build up a full sheet from multiple sources.

**Stage 3 -- Print (existing)**

```
python pipeline.py \
  --csv      input/<date>_batch.csv \
  --template templates/avery_l7161_a4_18.html \
  --printer  <printer-name>
```

No changes to `pipeline.py` required.

### convert.py interface

| Arg | Required | Notes |
|---|---|---|
| `--input` | yes | Path to Coda export CSV (external to 13pylabel) |
| `--mapping` | yes | Path to JSON mapping file in `mappings/` |
| `--rows` | yes, no default | 1-based data row indices; comma-separated or ranges (e.g. `1,3,5-8`) |
| `--output` | yes | Input CSV for pipeline; appended to if file exists |

### mappings/ folder

One JSON file per Coda table. Flat dict: Coda column name → pipeline column name. Only mapped columns appear in output; all other columns (including `printed`) are dropped.

```json
{ "Owner": "owner", "Card Set": "set", "Cost": "expense", ... }
```

### Idempotency

Each named input CSV maps to exactly one output PDF (CSV stem + template stem). The CSV is the audit trail; nothing deletes it. Re-printing is prevented by the user selecting rows explicitly via `--rows`, not by a `printed` flag in Coda.

## REQ-004 -- OFFSET in Makefile

`--offset` defaults to `0` in the pipeline. The Makefile omits it.

Add when: moving to real pricing data. The offset encodes margin data (cost, menu price) as integers offset by a personal constant. Document the constant privately; never commit it to the pipeline.
