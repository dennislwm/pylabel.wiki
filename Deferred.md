# Deferred

Detailed specs for deferred requirements. See [Requirements](Requirements) for status and triage.

## REQ-002 -- Avery L7161 on A4

Blocked on REQ-001 (done). L7161 label dimensions: 63.5mm x 46.6mm, 3 cols x 6 rows = 18 labels per sheet.

**QR size constraint:** L7161 is 4.2mm shorter than 6572 (46.6mm vs 50.8mm). With 2mm padding top and bottom, usable height is 42.6mm. The current QR size of 1.5in (38.1mm) leaves only 4.5mm for text -- one line barely fits. Reduce QR to ~34mm to leave ~6mm for two text lines at 7pt.

Add when: ready to switch from letter to A4 stock. Steps:
1. Run calibration cycle on `templates/avery_l7161_a4_18.html` (see [radar article](https://github.com/dennislwm/playradar/wiki/PhysicalCollectionQRLabelPipeline), Path C Template Calibration)
2. `make run TEMPLATE=templates/avery_l7161_a4_18.html` -- no code changes required

## REQ-003 -- Coda CLI Integration

Sealed product path implemented via `make stage-ledger`. Singles and graded rows are exported but `type` and `url` are left blank pending Order column split (see below).

Add when (remaining): user splits the Ledger `Player` column into a structured `Card` column containing character name and card number for singles and graded rows.

### What is implemented

- `app/convert.py` -- column renames, owner prefix extraction, sealed type pass-through, sealed URL derivation, `--tail` flag
- `mappings/trackmycollection_ledger.json` -- doc/table IDs, direct column renames, derived column sources
- `mappings/lookups.json` -- owner codes (BG/IL/SL) and type slugs (Booster Box, ETB, PC ETB, Booster Bundle)
- `make stage-ledger`, `make dry-ledger`, `make run-ledger` targets

### What is blocked -- singles and graded rows

The Ledger `Player` column is a free-text notes field (e.g. "BG Pikachu & Cramorant seq", "Pikachu 227 Psa-149124340"). Reliable extraction of character name and card number requires a dedicated structured column.

**Unblocking step:** Add a `Card` column to the Ledger in Coda for singles and graded rows. Format: `<character> <number>` (e.g. `Charizard 212`).

Once `Card` exists:
1. Add `"Card": "card"` to `columns` in `trackmycollection_ledger.json`
2. Update `derived` to reference `Card` for `type` and `url` construction
3. Update `convert.py` to split `card` into `character | number` for `type` and derive URL slug

## REQ-004 -- OFFSET in Makefile

Done. `OFFSET ?= 0` added to Makefile; `--offset $(OFFSET)` passed to `dry-ledger`, `run-ledger`, `dry-run`, and `run`. Override with `make run-ledger OFFSET=<n>`.
