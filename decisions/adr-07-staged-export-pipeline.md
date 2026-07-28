---
status: Accepted
date: 2026-06-30
---

# ADR-007: User Wants to Review Exported Data Before Committing to a Print Run

## Context and Problem Statement

The pipeline reads from a Coda table export. If export and print run under a single make target, any Coda table update between invocations silently makes the user's row selection stale -- the user selects rows against data that no longer matches what the pipeline prints. How do we guarantee the user's row selection is always made against the same snapshot that feeds the printer?

## Decision Drivers

- Coda tables are live; rows can be added, edited, or deleted at any time
- Row selection (`--rows`) must be made against a stable, inspectable snapshot
- A single make target that exports and prints in sequence offers no inspection window
- The user may want to re-run the pipeline against the same export multiple times without re-exporting

## Considered Options

1. Two make targets: `make stage-ledger` owns Stage 1 (Coda export + convert); `make dry-ledger` / `make run-ledger` owns Stage 2 (pipeline + optional print); user inspects the converted CSV between the two
2. Single make target: export and pipeline run in sequence with no gap; row selection happens before the target is invoked
3. Single make target with a `--snapshot` flag: export is skipped if a named snapshot file already exists

## Decision Outcome

We chose option 1. `make stage-ledger` and `make dry-ledger` / `make run-ledger` are separate targets. The user runs `make stage-ledger`, inspects `input/ledger.csv`, curates the rows, then runs `make dry-ledger` or `make run-ledger`. If the Coda table changes after export, the snapshot on disk is unaffected; the user re-runs `make stage-ledger` explicitly only when they want a fresh snapshot.

Each `make stage-ledger` run overwrites `input/ledger.csv`. There is no append mode; re-running always produces a clean snapshot from the current Coda table state.

### Consequences

- Good: row selection is always made against a frozen, inspectable snapshot.
- Good: the pipeline can be re-run against the same export without hitting Coda again.
- Good: at the time of writing, composable with ADR-006's explicit row selection as an independent safety layer; ADR-006 was later superseded outright by ADR-008's `Printed`-flag curation, so this layering no longer exists.
- Good: overwrite-on-export prevents stale rows from accumulating across runs.
- Bad: user must remember to re-export when the Coda table changes; there is no automatic freshness check.
