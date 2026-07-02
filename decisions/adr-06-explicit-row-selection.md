---
status: Superseded
date: 2026-06-29
---

# ADR-006: User Wants Every Print Job to Be an Explicit, Deliberate Row Selection

**Superseded by [ADR-008](adr-08-coda-native-curation.md)**: curation moved from CSV row deletion to a Coda-native table with a `Printed` flag; row presence no longer signals "to print."

## Context and Problem Statement

A Coda table export may contain many rows. How do we prevent the pipeline from silently printing more labels than the user intended, while keeping idempotency without a printed-status flag in Coda?

## Decision Drivers

- A Coda export may contain 50+ rows; bulk silent printing wastes label stock and time
- Idempotency should not depend on external state (e.g. a `printed` flag in Coda)
- The user is the authoritative source of which rows belong in each batch

## Considered Options

1. User curates `input/<table>.csv` by deleting unwanted rows before each print run; pipeline prints whatever rows remain
2. Auto-select all unprinted rows using a `printed` flag written back to Coda after each run

## Decision Outcome

We chose option 1. The user explicitly curates `input/<table>.csv` after `make stage-ledger` -- deleting rows not intended for this batch. The pipeline prints whatever rows are present; there is no flag or filter at print time. Stage 4 (mark printed) was dropped because CSV curation makes it unnecessary.

### Consequences

- Good: no Coda write-back required; pipeline remains read-only with respect to the data source.
- Good: accidental bulk printing is structurally prevented -- the user must take positive action to include a row.
- Good: user can also edit cell values in the CSV (e.g. correct a price) before printing; more flexible than a row-selection flag.
- Bad: there is no automatic "print everything new" mode; the user must curate on every run.
