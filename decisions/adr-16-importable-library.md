---
status: Rejected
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
    `self.objBiblia = Pybiblia(self.API_KEY)` and whose methods are each one
    line: call the library method, print/format the result.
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
`Biblia.content()`'s one-line "call the library method, print the result"
shape.

Pro: reuses a pattern this operator has already built and proven three
times (`Pybiblia`/`Biblia`, `../13pydocker-cli`'s copy, `Pycoda`/`Coda`),
so the design cost is zero -- only the wrapping is new, not the shape. Gives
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

**Rejected at Gate A (2026-07-23), second pass.** See Gate A Findings below:
the Option 4 driver misstated its own cited precedent -- `Biblia`/`Coda`'s
wrapper methods are 2-4 lines each (call plus print), not the "one line"
claimed, which overstated how free Option 4's "design cost is zero" claim
actually is.

## Consequences

- No code change. `app/pipeline.py`/`app/convert.py` remain flat scripts.
- The underlying want (library-importability) is NOT retired by this
  rejection -- both Gate A passes found only wording/framing defects, never
  a merits objection to the goal itself. Re-propose with the wrapper-method
  line-count claim corrected (2-4 lines, call-then-print, not one line) and
  the "design cost is zero" claim in Option 4's Pro section scoped down to
  match -- the SHAPE (pure class + thin CLI wrapper) is still a valid,
  well-evidenced precedent, only the ergonomic-cost claim about it was
  wrong.
- Pattern for future ADRs in this loop: this is the third of three drafted
  in this session to fail Gate A each on a distinct kind of unverified
  claim (ADR-014: evidence not verbatim; ADR-015: unrelated tool
  mischaracterized as comparable; ADR-016 pass 1: operator's own statement
  framed as primary rung-1 evidence; ADR-016 pass 2: a real precedent's
  code misquoted on line-count). Every quoted code shape in a Decision
  Driver needs the same verification as an external tool's API before being
  asserted, not just the tool's existence/dependency.

## Gate A Findings

VERDICT: CONFIRMED
file: decisions/adr-16-importable-library.md
line: 68-70
category: adr-format
summary: The Decision Driver misstates the cited evidence -- it claims Biblia's wrapper methods "are each one line" but the actual code in ../13pybiblia/src/pybiblia/cli.py shows every method is two or more statements (a call plus a separate print/print_result call, and votd is four lines: two calls, two prints).
failure_scenario: A reader trusts the driver's claim that this operator's established pattern produces one-line wrapper methods and picks Option 4 partly on that ergonomic promise; when Option 4 is implemented, pipeline.py's main() wrapper methods turn out to need the same two-statement (call-then-print) shape as Biblia/Coda, not the single line the ADR promised as precedent, so the "design cost is zero" claim in Option 4's Pro section (line 145-147) is overstated on this specific point.

Supporting verification (from the re-run, not separate findings):
- `../13pybiblia/src/pybiblia/pybiblia.py:16` `class Pybiblia()` confirmed: zero click/sys.exit calls, constructor takes only the API key.
- `../13pybiblia/src/pybiblia/cli.py:15` `class Biblia(object)` confirmed, wraps a `Pybiblia` instance, but methods are 2 (content, search, toc) to 4 (votd) lines, not one line.
- `../13pydocker-cli/biblia/pybiblia.py` and `biblia.py` confirmed as an identical copy of the split, same multi-line wrapper shape.
- `../13coda-cli/app/common/pycoda.py:5`/`app/coda.py:9` confirmed matching split; `Pycoda` returns `json.dumps({"error": str(e)})` on failure as claimed; `Coda`'s wrapper methods are also 2-4 lines, not one line.
- `../13pyaction` and `../13pynlb` confirmed zero `^class ` matches (flat scripts).
- The first-pass OPERATOR DIRECTIVE finding is fixed: now framed as "SCOPE CONFIRMATION (corroborating, not the deciding fact)", with blabel's CONVERGENT evidence restored as primary.
- Option 4 vs Option 2 is not left ambiguous: Decision Outcome correctly states "pending GATE B", and each option's Pro/Con is internally consistent.
