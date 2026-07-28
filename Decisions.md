# Decisions

Architectural Decision Records for the 13pylabel project. Each ADR captures a high-level, user-facing decision and its rationale. For format reference see [`../20playradar.wiki/ADR.md`](../20playradar.wiki/ADR.md).

Code-level and implementation conventions are tracked separately in [Conventions](Conventions).

| ID | Title | Status | Date |
|---|---|---|---|
| [ADR-001](decisions/adr-01-audit-trail.md) | User Wants an Auditable, Immutable Record from Source Data to Printed Output | Accepted | 2026-06-29 |
| [ADR-002](decisions/adr-02-label-stock-safety.md) | User Wants Protection Against Wasting Label Stock on Partial Sheets | Accepted | 2026-06-29 |
| [ADR-003](decisions/adr-03-self-contained-pdf.md) | User Wants Label PDFs to Be Portable and Archivable Without File Dependencies | Accepted | 2026-06-29 |
| [ADR-004](decisions/adr-04-template-switching.md) | User Wants to Switch Label Formats Without Touching Code | Accepted | 2026-06-29 |
| [ADR-005](decisions/adr-05-pipeline-schema-ownership.md) | User Wants the Pipeline to Own Its Data Schema Independently of the Data Source | Accepted | 2026-06-29 |
| [ADR-006](decisions/adr-06-explicit-row-selection.md) | User Wants Every Print Job to Be an Explicit, Deliberate Row Selection | Superseded | 2026-06-29 |
| [ADR-007](decisions/adr-07-staged-export-pipeline.md) | User Wants to Review Exported Data Before Committing to a Print Run | Accepted | 2026-06-30 |
| [ADR-008](decisions/adr-08-coda-native-curation.md) | User Wants to Curate Print Batches Directly in Coda Instead of Local CSV Files | Accepted | 2026-07-02 |
| [ADR-009](decisions/adr-09-printer-registration-drift.md) | User Wants to Correct Their Own Printer's Registration Drift Without Editing the Label Template | Rejected | 2026-07-22 |
| [ADR-010](decisions/adr-10-qr-encoding-declaration.md) | User Wants QR Codes to Decode Correctly on Any Scanner, Including Rows With Japanese Vendor Names | Rejected | 2026-07-22 |
| [ADR-011](decisions/adr-11-printer-specific-print-options.md) | User Wants Their Own Printer's Settings Applied to the Print Job | Rejected | 2026-07-22 |
| [ADR-012](decisions/adr-12-long-text-readability.md) | User Wants a Long Card Description to Stay Readable on the Printed Label Instead of Being Silently Cut Off | Rejected | 2026-07-22 |
| [ADR-013](decisions/adr-13-camera-actionable-qr.md) | User Wants a Printed Label's QR Code to Open Directly in a Stock Phone Camera App | Rejected | 2026-07-23 |
| [ADR-014](decisions/adr-14-cross-platform-install.md) | User Wants the Pipeline to Install Without Opaque Native-Library Failures on Windows and Mac | Rejected | 2026-07-23 |
| [ADR-015](decisions/adr-15-linear-barcode-symbology.md) | User Wants Labels Scannable by Linear-Barcode-Only Hardware, Not Only QR Scanners | Rejected | 2026-07-23 |
| [ADR-016](decisions/adr-16-importable-library.md) | User Wants 13pylabel Importable as a Library, Not Only Runnable as a CLI | Accepted | 2026-07-23 |
| [ADR-017](decisions/adr-17-qr-scan-reliability-at-fixed-size.md) | User Wants a Printed Label's QR Code to Scan Reliably on Ordinary Scanners as Its Payload Grows | Rejected | 2026-07-23 |
| [ADR-018](decisions/adr-18-visible-fallback-identifier.md) | User Wants a Damaged or Occluded QR Code to Still Be Matched Back to the Correct Card by Eye | Rejected | 2026-07-28 |
| [ADR-019](decisions/adr-19-derived-label-grid-geometry.md) | User Wants a New Avery Label Sheet's Grid Geometry Derived From Its Spec, Not Hand-Typed CSS | Rejected | 2026-07-28 |
| [ADR-020](decisions/adr-20-non-latin-label-font.md) | User Wants Non-Latin-Script Card Text to Render Correctly on the Printed Label, Not as Blank Boxes | Rejected | 2026-07-28 |
