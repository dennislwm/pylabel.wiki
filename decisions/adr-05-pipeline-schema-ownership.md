---
status: Accepted
date: 2026-06-29
---

# ADR-005: User Wants the Pipeline to Own Its Data Schema Independently of the Data Source

## Context and Problem Statement

The pipeline reads from CSV files. The source of those CSV files (Coda tables, manual export, future systems) may change. How do we prevent the pipeline from becoming coupled to any particular data source's schema?

## Decision Drivers

- Coda table schemas vary by table and may change independently of the pipeline
- The pipeline should accept well-formed CSV regardless of where it came from
- Schema translation should happen before data reaches the pipeline, not inside it

## Considered Options

1. `convert.py` lives in the `13pylabel` project; per-table mapping files in `mappings/` translate source schema to pipeline schema before input
2. Schema mapping logic lives in the Coda CLI project (`13coda-cli`); pipeline receives pre-shaped CSV directly

## Decision Outcome

We chose option 1. `convert.py` and its `mappings/` folder live in `13pylabel` because the pipeline owns its input schema. Each Coda table gets a flat JSON mapping file that translates column names once. The pipeline itself never sees Coda column names.

### Consequences

- Good: pipeline is source-agnostic; any CSV with the correct column names is valid input.
- Good: adding a new Coda table requires only a new mapping file, no code change.
- Good: detection rules (graded prefixes, non-English prefixes) live in `lookups.json`; `convert.py` is a pure interpreter -- extending detection requires only a data file edit, no code change.
- Bad: `convert.py` must be maintained in `13pylabel` even though it reads Coda export output; the boundary is a convention, not enforced by the file system.

## More Information

Narrowed by [ADR-008](adr-08-coda-native-curation.md): row identity, `Owner`, and `Character` values are now sourced directly from a Coda-native curation table rather than derived by `convert.py`; schema *translation* (column renames) remains pipeline-owned in `mappings/` as decided here.
