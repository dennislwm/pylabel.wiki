---
status: Accepted
date: 2026-06-29
---

# ADR-003: User Wants Label PDFs to Be Portable and Archivable Without File Dependencies

## Context and Problem Statement

Label PDFs need to be stored, shared, and reprinted without requiring access to intermediate files generated during the pipeline run. How do we ensure the output PDF is fully self-contained?

## Decision Drivers

- PDFs may be archived or shared outside the project directory
- Temporary files require cleanup logic and create orphan risk
- A self-contained PDF can be reprinted from the file alone

## Considered Options

1. Inline QR code images as base64 data URIs in the HTML before rendering to PDF
2. Write QR images to a temp directory; reference them as file paths in the HTML

## Decision Outcome

We chose option 1. QR images are base64-encoded and inlined directly into the HTML template before PDF rendering. The output PDF carries all visual content internally and has no dependency on external files.

### Consequences

- Good: output PDF is fully portable; no temp file cleanup required.
- Good: pipeline has no side effects beyond the output PDF itself.
- Bad: base64 encoding increases HTML size; negligible for QR codes at label scale.
