---
status: Accepted
date: 2026-07-23
deciders: dennislwm
---

# ADR-016: User Wants 13pylabel Importable as a Library, Not Only Runnable as a CLI

## Context and Problem Statement

`app/pipeline.py` and `app/convert.py` are each a flat script of module-level
functions called once from a `main()` guarded by `if __name__ ==
"__main__":`. Neither file lives inside a package: there is no `__init__.py`
anywhere under `app/` (verified: `find app -maxdepth 1 -type f` lists only
`convert.py` and `pipeline.py`), and nothing exposes a stable public API --
a second Python project cannot `import` a card-to-QR-payload function or a
CSV-to-label-PDF writer without reaching into these scripts' internals.

The operator confirmed directly (2026-07-23, this conversation) that
13pylabel's stated maturation goal -- "being matured into a tool other people
can use" (this wiki's CLAUDE.md project context) -- covers BOTH end users
running it as a CLI and other projects importing it as a library, and that
"the audience is as broad as possible." This is a primary, first-party
signal, not inferred from external pain.

## Decision Drivers

- CONVERGENT (verified directly against source, not asserted): blabel
  (Edinburgh Genome Foundry), the one peer tool sharing 13pylabel's exact
  rendering stack (Jinja2 templating + WeasyPrint PDF conversion, confirmed
  via `pyproject.toml`), ships a real `LabelWriter` class inside an
  installable package with `__init__.py` exposing a public API
  (constructor: `item_template_path`, `default_stylesheets`,
  `items_per_page`, `**default_context`; methods: `record_to_html`,
  `records_to_html`, `write_labels`) -- confirmed by reading
  `blabel/Blabel.py`'s actual class definition and `blabel/__init__.py`'s
  existence via the GitHub API content listing, not by name or reputation
  alone. 204 stars, 41 forks, MIT license, latest release v0.1.7 (April
  2025) -- small but real, stable, currently-maintained package, not
  abandoned.
- SCOPE CONFIRMATION (corroborating, not the deciding fact on its own,
  2026-07-23, this conversation): the operator confirmed 13pylabel's
  maturation goal covers both CLI end users and library importers -- this
  rules out the objection that packaging work would be speculative
  (nobody asked), but the demand evidence a rung-1 check actually weighs is
  the blabel precedent above, not the operator's own statement about their
  own project's scope.
- LOCAL (verified): `app/pipeline.py:39-59` (`build_payload`,
  `card_to_qr_b64`) and `app/convert.py:46-85` (`convert`) are the two
  functions a would-be importer would actually want -- both already take
  plain arguments (no hidden global state beyond the module-level
  `QR_ENV`/`Environment` construction), so wrapping them for import is a
  packaging change, not a rewrite of their logic.
- Every existing Makefile target (`stage-ledger`, `dry-ledger`, `run-ledger`,
  etc.) invokes these scripts via `pipenv run python app/pipeline.py ...`,
  i.e. as a CLI -- any packaging change must not break that path, since it
  is the only interface end users (the other half of "as broad as
  possible") have today.
- CONVERGENT, FIRST-PARTY (verified directly against source, 2026-07-23):
  the same operator's own other repos already use one consistent pattern
  for "library plus CLI" -- a pure `Py<Name>` class with zero CLI-framework
  dependency, wrapped by a thin `<Name>` CLI class that holds an instance of
  it and only adds printing/click/config-loading:
  - `../13pybiblia/src/pybiblia/pybiblia.py:16` `class Pybiblia()` --
    constructor takes only an API key; methods (`content`, `search`, `toc`,
    `votd`) return plain values; no `click`, `print`, or `sys.exit` anywhere
    in the file. Wrapped by `../13pybiblia/src/pybiblia/cli.py:15`
    `class Biblia(object)`, whose constructor does
    `self.objBiblia = Pybiblia(self.API_KEY)` and whose methods are each a
    short call-then-print pair -- 2 statements for `content`/`search`/`toc`
    (call the library method, then `print`/`self.print_result` the result),
    4 for `votd` (`../13pybiblia/src/pybiblia/cli.py:49-53`, which calls the
    library twice before printing) -- not one line, but a small, fixed
    two-statement shape per method.
  - `../13pydocker-cli/biblia/pybiblia.py:16` and
    `../13pydocker-cli/biblia/biblia.py:15` -- the identical
    `Pybiblia`/`Biblia` split, copied into a second repo.
  - `../13coda-cli/app/common/pycoda.py:5` `class Pycoda()` /
    `../13coda-cli/app/coda.py:9` `class Coda(object)` -- the same split a
    third time: `Pycoda` returns `json.dumps({"error": ...})` on failure
    instead of raising (its own documented `CON-01` convention) and has no
    CLI dependency; `Coda` wraps it, adding `resolve_doc_id`/`print_result`
    and click-facing dispatch.
  - By contrast, `../13pyaction` and `../13pynlb` (grepped for `^class `,
    zero matches in either) are flat scripts with no classes at all -- the
    same shape 13pylabel is in today, confirming this operator only reaches
    for the `Py<Name>`/`<Name>` split once a project needs to be both a
    library and a CLI, not by default.
  This is a stronger precedent than blabel's `LabelWriter` for what shape to
  copy: it is this operator's own established convention, proven in three
  separate repos, not a single external tool's design choice.

## Considered Options

### Option 1: Status quo -- flat scripts, CLI-only

Leave `app/pipeline.py`/`app/convert.py` exactly as they are.

Pro: zero risk, zero migration cost.
Con: directly contradicts the operator's confirmed scope -- a second project
cannot `import` 13pylabel's card-to-QR or CSV-conversion logic at all today.

### Option 2: Add a package with `__init__.py` exposing the existing functions, CLI unchanged

Move `app/` (or a new `pylabel/` alongside it) to a proper package: add
`__init__.py` that imports and re-exports `build_payload`, `card_to_qr_b64`,
`convert`, etc. from their current modules. `main()`/`argparse` stay exactly
as-is and keep working via the Makefile. No new classes.

Pro: smallest change that satisfies the driver -- reuses every existing
function body untouched (ponytail rung 2: already in this codebase), adds
one new file (`__init__.py`) rather than a rewrite, and the CLI path is
provably unaffected since nothing in `main()` changes.
Con: exposes functions with CLI-shaped signatures (e.g. `card_to_qr_b64`
takes a raw `qr_template` Jinja object the caller must construct via
`load_qr_template`) rather than an ergonomic object-oriented API -- an
importer still has to know pipeline-internal setup steps, unlike blabel's
one-call `LabelWriter(...).write_labels(...)`.

### Option 3: Introduce a `LabelWriter`-style class matching blabel's shape

Wrap the existing functions in a class (e.g. `Pipeline` or `LabelPipeline`)
with a constructor taking template/mapping paths and a `run(cards)` or
`write_labels(cards)` method, mirroring blabel's `LabelWriter` ergonomics.

Pro: closest match to blabel's proven, importable API shape; a second
project gets a genuinely convenient one-object interface rather than raw
functions.
Con: a real rewrite, not a wrap -- `main()`'s argparse-driven flow
(`parse_template_meta`, batch-size validation, `--force`, `--print-qty`,
optional `lp` printing) would need to be re-expressed as class behavior,
touching every line of `pipeline.py`'s `main()` and risking the CLI path
Option 2 leaves untouched. Larger diff for the same driver Option 2 already
satisfies at the "can be imported" level. Also invents a new shape for this
codebase rather than reusing the operator's own established one (Option 4).

### Option 4: Split into a pure `Pylabel` class plus a thin `main()` CLI wrapper, per this operator's own `Py<Name>`/`<Name>` convention

Add a `Pylabel` class (constructor takes the template/mapping paths;
methods `build_payload`, `card_to_qr_b64`, `convert` wrap the existing
module-level functions' logic, returning plain values, raising plain
exceptions, no `click`/`argparse`/`sys.exit`/`print` anywhere in the class).
`pipeline.py`'s existing `main()` becomes the thin CLI layer: parse args,
construct a `Pylabel`, call its methods, and keep doing its own
`sys.exit`/print/`lp` side effects exactly as today -- mirroring
`Biblia.content()`'s call-then-print shape (call the library method, then
print/format the result in a short, fixed second statement).

Pro: reuses a pattern this operator has already built and proven three
times (`Pybiblia`/`Biblia`, `../13pydocker-cli`'s copy, `Pycoda`/`Coda`),
so the design cost is low, not zero -- the wrapping in `main()` still needs
the same short call-then-print (or call-then-exit) statement per site
`Biblia`/`Coda` use, not a free rename. Gives
importers a genuinely ergonomic single-object API (Option 2's gap) without
inventing new architecture (Option 3's gap) or rewriting `main()`'s
argparse/exit/print behavior (Option 3's risk) -- `main()` keeps its exact
current side-effecting code, just calling into `Pylabel` methods instead of
the bare functions directly.
Con: still touches `pipeline.py`'s body (functions move into a class), more
diff than Option 2's pure-addition `__init__.py`; the constructor needs to
decide what state to hold (template paths, mapping) versus what stays a
per-call argument (`card`, `offset`), a design decision Option 2 avoids
entirely by not wrapping anything.

## Decision Outcome

**Accepted (2026-07-23): Option 4.** Add a `Pylabel` class (constructor
takes template/mapping paths; methods wrap `build_payload`,
`card_to_qr_b64`, `convert`, returning plain values, raising plain
exceptions, no CLI-framework code inside the class). `pipeline.py`'s
`main()` becomes the thin CLI layer, calling into `Pylabel` and keeping its
existing `sys.exit`/print/`lp` side effects. Implemented on
`claude/label-loop`, commit `c1ec825`. Gate C: PASS (38/38 tests, including
3 new `Pylabel` tests that failed against pre-change code and pass after;
check-scaffold clean; `main()`'s validation/exit/print/lp behavior
unchanged).

## Consequences

- `app/pipeline.py` gains a `Pylabel` class; `main()` is rewired to
  construct one and call its methods instead of calling the bare functions
  directly, but keeps its exact current argparse/validation/exit/print/`lp`
  behavior.
- A second Python project can now `import` `Pylabel` from `app/pipeline.py`
  and call `build_payload`/`card_to_qr_b64`/`convert` without going through
  the CLI, satisfying the confirmed audience scope (CLI users and library
  importers).
- Establishes this operator's `Py<Name>`/`<Name>` convention (already used
  in `13pybiblia`, `13pydocker-cli`, `13coda-cli`) in 13pylabel for the
  first time -- future importable additions here should follow the same
  shape rather than reinventing one.

## Gate A History

- Pass 1: PLAUSIBLE. Finding: "OPERATOR DIRECTIVE" was framed as the
  primary rung-1-settling Decision Driver instead of the independently
  verified blabel evidence. Fixed: demoted to "SCOPE CONFIRMATION,
  corroborating, not the deciding fact"; blabel's CONVERGENT evidence
  restored as primary.
- Pass 2: CONFIRMED (rejected, then reopened for this fix). Finding:
  Option 4's driver claimed `Biblia`/`Coda` wrapper methods "are each one
  line," but the actual code (`../13pybiblia/src/pybiblia/cli.py:37-53`) is
  a call-then-print pair -- 2 statements for `content`/`search`/`toc`, 4 for
  `votd`. Fixed: driver and Option 4's Pro section now state the correct
  2-4-statement, call-then-print/exit shape and describe the design-cost
  saving as "low, not zero."
