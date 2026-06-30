---
status: Accepted
date: 2026-06-29
---

# ADR-001: User Wants an Auditable, Immutable Record from Source Data to Printed Output

## Context and Problem Statement

How do we ensure a user can trace any printed label sheet back to its source data, and prevent accidental re-printing or data loss between pipeline runs?

## Decision Drivers

- User needs to know what was printed in each batch and when
- Input data must not be silently overwritten between pipeline runs
- Each print job must map to exactly one reproducible output

## Considered Options

1. Name output PDF from input CSV stem + template stem; user curates `input/<table>.csv` before each print run; the curated CSV is the audit trail
2. Track print status via a `printed` flag in Coda; overwrite input CSV on each run

## Decision Outcome

We chose option 1. Output naming encodes both the source data and the label format, making each PDF uniquely traceable. The curated `input/<table>.csv` is the audit trail for each print job -- it records exactly which rows were printed. `convert.py` overwrites the input CSV on each `make stage-ledger` run (see ADR-007 for snapshot lifecycle).

### Consequences

- Good: any PDF can be reproduced by re-running with the same CSV and template.
- Good: no external state (no `printed` flag, no Coda dependency) required for idempotency.
- Bad: the curated input CSV is overwritten by the next `make stage-ledger` run; user must archive it before re-exporting if the audit trail matters.
