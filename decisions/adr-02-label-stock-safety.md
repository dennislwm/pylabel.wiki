---
status: Accepted
date: 2026-06-29
---

# ADR-002: User Wants Protection Against Wasting Label Stock on Partial Sheets

## Context and Problem Statement

Label sheets are sold in fixed counts and cost money. How do we prevent the pipeline from printing a partial sheet and wasting unused labels?

## Decision Drivers

- Label stock costs money; partial sheets cannot be reused cleanly
- Pipeline should fail loudly rather than silently waste stock
- Power users occasionally need to override the guard (e.g. testing, end-of-roll)

## Considered Options

1. Hard error when row count falls below the sheet minimum; provide `--force` to bypass
2. Warn but proceed; print whatever rows are supplied regardless of sheet fill

## Decision Outcome

We chose option 1. The pipeline raises a hard error when the batch does not meet the sheet minimum. The `--force` flag bypasses this check for intentional short runs. Failing loudly makes the cost of under-filling explicit.

### Consequences

- Good: accidental partial-sheet prints are blocked by default.
- Good: `--force` preserves full user control without removing the guard.
- Bad: users must always supply enough rows or explicitly acknowledge the waste via `--force`.
