# Deferred

Detailed specs for deferred requirements. See [Requirements](Requirements) for status and triage.

## REQ-002 -- Avery L7161 on A4

Done as of 2026-07-03 -- calibrated and confirmed printed on real L7161 stock. See Requirements.md REQ-002 and Conventions.md for details.

Blocked on REQ-001 (done). L7161 label dimensions: 63.5mm x 46.6mm, 3 cols x 6 rows = 18 labels per sheet.

**QR size constraint:** L7161 is 4.2mm shorter than 6572 (46.6mm vs 50.8mm). With 2mm padding top and bottom, usable height is 42.6mm. The current QR size of 1.5in (38.1mm) leaves only 4.5mm for text -- one line barely fits. Reduce QR to ~34mm to leave ~6mm for two text lines at 7pt.

Add when: ready to switch from letter to A4 stock. Steps:
1. Run calibration cycle on `templates/avery_l7161_a4_18.html` (see [radar article](https://github.com/dennislwm/playradar/wiki/PhysicalCollectionQRLabelPipeline), Path C Template Calibration)
2. `make run TEMPLATE=templates/avery_l7161_a4_18.html` -- no code changes required

## REQ-004 -- OFFSET in Makefile

Done. `OFFSET ?= 0` added to Makefile; `--offset $(OFFSET)` passed to `dry-ledger`, `run-ledger`, `dry-run`, and `run`. Override with `make run-ledger OFFSET=<n>`.
