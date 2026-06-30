---
status: Accepted
date: 2026-06-29
---

# ADR-004: User Wants to Switch Label Formats Without Touching Code

## Context and Problem Statement

Different label stocks (Avery 6572, L7161, others) have different dimensions and grid layouts. How do we allow the user to switch between label formats without modifying the pipeline code?

## Decision Drivers

- Multiple label formats are in scope across POC and production
- Code changes for layout switching introduce regression risk
- Template metadata (media type, batch minimum) must be co-located with the template itself

## Considered Options

1. External HTML template files with metadata encoded in the filename (`_<media>_<count>.html`); selected via `--template` flag
2. Inline template string in `pipeline.py`; layout constants as code-level variables

## Decision Outcome

We chose option 1. Templates live in `templates/` as standalone HTML files. The filename encodes the media type and batch minimum so the pipeline can derive both without a sidecar config file. Switching label formats requires only a different `--template` argument.

### Consequences

- Good: new label formats are added by dropping a file into `templates/`; no code change required.
- Good: filename convention is self-documenting and machine-parseable with one regex.
- Bad: filename convention must be followed exactly; a non-conforming filename raises a `ValueError` at runtime.
