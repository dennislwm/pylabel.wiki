# CLAUDE.md

Project-level rules for all agents working in this wiki.

---

## Project context

13pylabel is a Python pipeline that reads a card catalog CSV, encodes identity and pricing data into QR codes per card, and renders an Avery label sheet PDF for printing on a CUPS-registered printer. This wiki tracks requirements, architectural decisions, conventions, and test cases for the project.

Background: [Physical Collection QR Label Pipeline](https://github.com/dennislwm/playradar/wiki/PhysicalCollectionQRLabelPipeline) covers the full technique including all four printer paths and design rationale.

Sibling repos this wiki depends on: `../13pylabel` (the pipeline code) and `../13coda-cli` (Coda.io export CLI it calls).

---

## Wiki structure

| File / Folder | Purpose |
|---|---|
| `Requirements.md` | Tracked requirements with ID, status, and notes |
| `Decisions.md` | Index of Architectural Decision Records (ADRs) |
| `decisions/` | Full ADR documents in format `adr-NN-short-title.md` |
| `Conventions.md` | Code-level and implementation decisions; flat reference table |
| `Tests.md` | Test cases with REQ traceability and status |
| `Deferred.md` | Detailed specs for deferred requirements; "Add when:" triggers |
| `Implementation.md` | CLI reference, CSV schema, QR payload, label layout, Avery specs |
| `Home.md` | Project overview and navigation |

---

## Conventions

### Requirement IDs (REQ-NNN)

Requirements are tracked in `Requirements.md` as a table with columns `ID | Description | Status | Notes`. Status is open; common values are `Open`, `In Progress`, `Done`, and `Deferred`. No fixed lifecycle is enforced.

When a requirement is `Deferred`, a corresponding `## REQ-NNN` section must exist in `Deferred.md` with a detailed spec and an "Add when:" trigger condition.

### Test IDs (TST-NNN)

Tests are tracked in `Tests.md` as a table with columns `ID | Test | File | REQ | Status`. Each test must link to at least one REQ. Default status for a new test is `Pending`.

---

## ADR format

ADRs follow the full format defined in [`../20playradar.wiki/ADR.md`](../20playradar.wiki/ADR.md):

- Frontmatter: `status`, `date`, `deciders`
- Sections: Context and Problem Statement, Decision Drivers, Considered Options (minimum two), Decision Outcome, Consequences
- Status values: `Proposed`, `Approved`, `Rejected`, `Accepted`, `Deprecated`, `Superseded`. `Rejected` = proposed but declined, never adopted (kept as a record of the decision). `Approved` = GATE B accepted it, not yet implemented. `Accepted` = GATE C passed after implementation -- these are two distinct states in the loop's own flow (`Proposed` -> GATE B accept -> `Approved` -> implement -> GATE C pass -> `Accepted`), not interchangeable words for the same thing. A `Proposed` record can also carry a `Held: <reason>` line (see `create loop`'s GATE B) -- this is a modifier on `Proposed`, not a seventh status value.
- Files: `decisions/adr-NN-short-title.md`; register in `Decisions.md` index after creating

ADR titles are framed from the user's perspective ("User wants X") not the implementation ("Use Y instead of Z").

Before writing any ADR title, ask: "what problem was the user trying to solve?" The answer is the title. Implementation details (chosen approach, rejected alternative) belong in Considered Options, Decision Outcome, and Consequences -- not the title or Problem Statement. Framing titles as implementation choices ("QR images base64-inlined", "convert.py location") produces edge-case descriptions, not architectural decisions.

Any claim about cited code's API, input/output contract, capability, or shape (line/statement count, method structure) must be verified against its actual documentation or source before it is written into an ADR's Decision Drivers, Considered Options, or Consequences -- never asserted from a name, a summary, or prior familiarity alone, whether the code is an external tool or a sibling repo. If a claim can't be verified, say so in the ADR rather than stating it as fact.

If a project's stated "usable by others" goal doesn't specify its audience shape (CLI-only, importable-as-a-library, or both), ask before drafting an ADR whose Considered Options depend on that scope -- don't assume the broadest or narrowest reading.

Ponytail rung 2 ("already in this codebase?") extends to sibling repos in the same developer's or org's portfolio: check those before reaching for an external tool's design as precedent.

---

## Design consultations

When presenting design options, apply the ponytail ladder first (YAGNI, stdlib, native, fewest files, shortest diff) and label the winner before asking the user to choose. Never list options as neutral alternatives -- pick one and present the others only for context. If the user disagrees, they will redirect.

For 13pylabel implementation specifically, ponytail's rung 2 ("already in this codebase?") means checking these three extension points, in order, before writing new Python: (a) manipulating the `cards` list in `pipeline.py`'s `main()` before render, (b) a CLI flag on `pipeline.py`'s argparse plus a small Jinja template change, (c) a Jinja/mapping-JSON change alone (`derived`/`filter` in `mappings/*.json`, `lookups.json`). Every feature added in the 2026-07-03 session (`--start-label`, url derivation, QR field additions, calibration, label-count sizing) was absorbed by one of these three without a new Python class or abstraction.

"Reuse what's already in the codebase" outranks reaching for a new file, even a clean single-purpose native config file (e.g. a project-local `pytest.ini` or `conftest.py`). Check whether an existing file the project already treats as its entry point (a `Makefile`, a config already in use) can take a one-line edit before adding a new file for the same purpose.

A frequently run Python command (test suite, a pipeline stage, a status check) gets a `Makefile` target, not a raw command repeated in a README or memorized. `make <target>` is the one door in; new scripts don't bypass it.

---

## Wiki artifact placement

Before writing anything to the wiki, place it at the first rung that fits:

1. Derivable from a single file by reading it? Don't write it anywhere. Derivable but only by cross-referencing several files, and something already reaches for that aggregation? `Implementation.md`. This applies inside an otherwise-legitimate entry too -- naming a mechanism ("`graded_prefixes` list in `lookups.json`") is fine; enumerating that file's current values in the same breath isn't, it'll drift the moment the file changes.
2. A capability the pipeline now has or lost? `Requirements.md` note on the relevant REQ.
3. An implementation choice with a reason someone could re-litigate? `Conventions.md` row.
4. A multi-option decision with a real rejected alternative that could recur? A new ADR.
5. Correct but not ready to build? `Deferred.md` entry with an "Add when" trigger.

- A consequence/limitation of an already-written ADR stays in that ADR's
  Consequences section. Only split it into a Conventions.md row if the
  workaround grows independent implementation detail someone would look up
  without reading the ADR.

---

## Agent workflows

### Session start

When `/wiki` is invoked without a recognized command, respond with:

> This is the **13pylabel** wiki -- requirements, decisions, and test triage for a Python pipeline that generates Avery label sheet PDFs with QR codes from a card catalog CSV.
>
> Commands: `triage` | `add req` | `add test` | `add-table` | `check-table` | `check-url` | `check-scaffold` | `create loop` | `check loop` | `land` | `sync`

Then stop. Do not run triage automatically.

**Every command's report ends with a wire-back check.** If the run surfaced a
lesson that would help a project sharing none of this code, put it to ponytail,
then wire what survives into
`../02claude-code/.claude/templates/wiki-project-CLAUDE.md` now, while the
failure is still on screen. Most runs surface nothing generic, and saying
nothing is the correct outcome.

### `triage`

Read-only scan of all wiki files. Report without editing:

| Artifact | What to surface |
|---|---|
| `Requirements.md` | Open or In Progress reqs; Deferred reqs whose "Add when:" trigger in `Deferred.md` may now be met |
| `Decisions.md` / `decisions/` | ADRs in `Proposed` status; Accepted ADRs linked to a REQ that has since moved to Deferred |
| `Tests.md` | REQs with no TST coverage; tests with `Fail` status |
| `Conventions.md` | No triage -- static reference |
| `Deferred.md` | Sections for REQs no longer `Deferred` status (moved to `Done` or back to `In Progress`) -- should be removed, with any non-duplicate rationale migrated to `Conventions.md` first |
| `Implementation.md` | No triage -- static reference |

Output: a short grouped report. No file edits.

### `add req`

1. Prompt for: description, initial status, notes (optional).
2. Append a new row to `Requirements.md` using the next available REQ-NNN.
3. If status is `Deferred`: also create a `## REQ-NNN` stub in `Deferred.md` with placeholder spec and "Add when:" line.

### `add test`

1. Prompt for: test description, linked REQ-NNN, file path.
2. Append a new row to `Tests.md` using the next available TST-NNN with status `Pending`.

### `add-table <doc> <table>`

Onboard a new Coda table into the pipeline: match or draft its mapping, check or draft its QR template, and wire dedicated Makefile targets so `make stage-<table>` / `dry-<table>` / `run-<table>` work.

1. Prompt for `<doc>` and `<table>` (name or ID) if not given as arguments.
2. Resolve schema: run `coda list-columns --doc <doc> --table <table>` to get the new table's source column names.
3. Match against existing mappings: for each `mappings/*.json` in 13pylabel, compare its `columns` keys plus any source columns referenced in `derived`/`filter` against the new table's column list.
   - Exact match -> reuse that mapping file, skip to step 5.
   - No match -> continue.
4. Draft a new mapping: propose `mappings/<table-slug>.json`, mapping source columns to the pipeline's fixed output schema (`refid, owner, set, date, type, platform, vendor, qty, price, expense, price_menu, url` -- see Implementation.md) via `columns` (renames) and `derived` (Jinja2 expressions, reusing `lookups.json` globals/filters: `graded_prefixes`, `non_english_prefixes`, `type_slug`, `slugify`, `split_card_number`, `money`). State the exact JSON; wait for confirmation before writing.
5. Check QR template fit: compute the mapping's output fields (`columns.values() + derived.keys()`) and compare against the fields `templates/qr_payload.txt` references.
   - Same field set -> reuse existing template, skip to step 6.
   - Mismatch -> propose `templates/<table-slug>_qr_payload.txt`. State the exact template; wait for confirmation before writing.
6. Add Makefile targets: append `stage-<table-slug>`, `dry-<table-slug>`, `run-<table-slug>` to `13pylabel/Makefile`, mirroring `stage-ledger`/`dry-ledger`/`run-ledger` -- hardcoded `--doc`, `--table`, `--mapping mappings/<table-slug>.json`, `--qr-template` (only if step 5 drafted a new one), `--csv input/<table-slug>.csv`. Add matching lines to the `help` target. State the exact diff; wait for confirmation before writing.

Steps 4/5/6 each write a distinct file -- confirm before each. No auto-registration in `Requirements.md`/`Tests.md`; use `add req` by hand if a specific table's onboarding needs traceability.

### `check-table <table>`

Read-only diagnostic for an already-onboarded table's mapping. Report without editing:

1. Resolve `<table>`'s mapping file (`mappings/<table-slug>.json`); error if none exists.
2. Re-export the table via `coda export-table`, run it through `convert.py` with the mapping to a temp file (not `input/`).
3. For each blank `derived` field the `[WARN]` output flags, judge whether it's expected or a bug -- stop at the first rung that resolves it:
   1. **Documented as legitimately-always-blank?** (Conventions.md, e.g. `price_menu` -- no source column exists.) If yes, not a finding, stop.
   2. **Key present in the relevant `lookups.json` table** (`type_slugs`/`snkrdunk_ids`), exact match? If yes, the blank isn't a lookup gap -- continue to rung 4. If no, continue to rung 3.
   3. **Near-match key exists** (casing/spacing variant, e.g. `PSA10` vs `PSA 10`)? First compare `casefold()` with spaces stripped against the lookup table's keys. A match flags likely typo and skips the next step. On no match, ask `/jev choice` (judging rules: Conventions.md "Jev at `check-table` rungs 3 and 6"): options are the table's keys plus "none", state is this row's key. A top option that is a key, at or above the threshold, flags likely typo. Otherwise flag missing-lookup bug. Either way, continue to rung 6.
   4. **Sibling row shares the same key data but resolves non-blank?** If yes, flag as a bug elsewhere (blank source field, misrouted branch) -- the lookup exists, something else in this row's path is wrong.
   5. **Still unclear?** Report "blank, undetermined."
   6. **Chase history first** (SnkrDunk rows only). `grep ../13pyholostaticmcp.wiki/output/score_history.csv` for the card: `/wiki chase` records the apparel ID in `market_price_url` and always runs before the purchase reaches the Ledger, so the ID is often already there (`722239` sat there 10 days before being WebSearched by hand). For each matching history row, ask `/jev noul`: same card as this row (card number *and* `set_code`)? Never regex the join -- `set_code` casing drifts (`s12a`/`S12a`) and keys can be composite (`098/SV-P`). A wrong id is worse than a blank one: it renders a valid URL to the wrong card and rung 4 of `check-url` will confirm it resolves. At or above the threshold -> report the id as a proposed `lookups.json` entry, naming the probability, stop; the human confirms before it lands. Otherwise (or no history row) continue to rung 7.
   7. **Find the product page.** SnkrDunk rows: fetch `https://snkrdunk.com/search?keywords=<Character> <Card No>` (WebSearch's `site:` operator returned no `apparels` pages in testing; a generic search surfaces `trading-cards/<id>` pages, a different id-space that won't resolve as the derived URL). PriceCharting rows: WebSearch `pricecharting.com` for the row's `Set`+`Type` (or `Character`+`Card No`). Verify each candidate by fetching `apparels/<id>` directly -- don't stop at a search-result title or a failed fetch of a different URL shape. The fetched title shows the row's set code and card number -> report the derived slug/id as a proposed `lookups.json` entry, stop -- this is a report, not a write; the fix still goes in by hand. Candidates fetched but none matching -> report "no plausible URL exists," stop. Nothing found -> report "unresolved," naming what was tried, stop. No Jev call here: it scored the same correct pages anywhere from 0.56 to 0.93 depending on how the state was worded.

### `check-url <table>`

Read-only diagnostic for whether *non-blank* derived `url` values actually resolve. `check-table` only distinguishes blank vs. non-blank -- it cannot catch a URL that renders fine but points nowhere (e.g. a guessed PriceCharting slug that doesn't match the site's real convention). No site-specific validation rules get encoded anywhere (in code, in `lookups.json`, or here) -- a rule set per site (PriceCharting, SnkrDunk, any future site) is exactly the maintenance burden this command exists to avoid. Instead, verify by fetching, stopping at the first rung that answers the question for a given URL:

1. **Blank?** Apply `check-table`'s step-3 ladder here, inline, before continuing -- don't skip it and don't require a separate `check-table` run to get a complete picture.
2. **Malformed?** Does the string match one of the known shapes (shape recognition only, not slug-correctness -- that's rung 3's job): PriceCharting sealed `https://www.pricecharting.com/game/pokemon-<set-slug>/<type-slug>`, PriceCharting singles/graded search `https://www.pricecharting.com/search-products?type=prices&q=<query>`, or SnkrDunk `https://snkrdunk.com/apparels/<numeric-id>`. No network call needed; catches an empty `urlencode()` or a broken f-string before spending a fetch. A URL matching neither shape (new site not yet listed here) isn't necessarily wrong -- flag as unrecognized shape and continue to rung 3 rather than assuming malformed.
3. **Known PriceCharting sealed-URL flaw.** Does the original `Set` value start with a set-code token (`^[A-Z]{1,4}\d+(\.\d+)?`, e.g. `SV08`, `SV08.5`, `ME02`)? PriceCharting's real slug drops this prefix (confirmed: `surging-sparks`, `prismatic-evolutions` -- neither carries the code), but `set_to_slug()` keeps it verbatim. If the URL is a PriceCharting sealed link (`/game/pokemon-<set-slug>/...`) and this pattern matches, the derived URL is already known-suspect -- skip the fetch, go straight to rung 6 (WebSearch) for the corrected slug -- rung 5 is SnkrDunk-only and cannot help a PriceCharting slug.
4. **Live fetch (WebFetch), deduped.** Many rows share one `Set`+`Type` URL -- fetch each *unique* URL once. Resolves to a real product/listing page -> confirmed, stop. Fetch blocked (403/bot-wall) *or* fetch succeeds but shows a 404/wrong/empty-search page -> continue to rung 5 either way; both mean rung 4 didn't confirm correctness.
5. **Chase history first** (SnkrDunk rows only). `grep ../13pyholostaticmcp.wiki/output/score_history.csv` for the card -- same rung as `check-table`'s rung 6, same eyeball-the-join rule and same reason. A PriceCharting URL skips this rung entirely. Found a matching apparel ID that differs from the derived one? Report it as a proposed fix, stop. Not found? Continue to rung 6.
6. **Same as `check-table` rung 7** (search-page fetch, verify by title), entered directly from rung 3 or as a fallback from rung 4 or 5. Confirmed match -> report the corrected URL/slug as a proposed fix, stop -- this is a report, not a write. Otherwise continue to rung 7.
7. **Still inconclusive?** Report as "unverified," never silently assume correct.

Resolve `<table>`'s mapping file, run it through `convert.py` to a temp file (same as `check-table` step 1-2), then apply the ladder to each unique non-blank `url`. Report which URLs are confirmed, which are broken, and which are unverified -- no file edits.

### `check-scaffold`

Read-only scaffold audit of `../13pylabel`. Report without editing:

| Check | What to surface |
|---|---|
| Layout | `app/`, `input/`, `mappings/`, `templates/`, `tests/`, `output/`, `Makefile`, `make.sh`, `Pipfile` present (Implementation.md's File Structure) |
| Root Python files | Any `.py` or Python config (`conftest.py`, `pytest.ini`) at repo root -- per Design consultations, belongs behind the Makefile, not a new root file |
| Untracked artifacts | Files matching build/output patterns (`*.pdf`, `.DS_Store`, `__pycache__/`) not covered by `.gitignore` |
| Makefile targets | Any CLI entry point (`__main__` block) in `app/` without a corresponding Makefile target |
| Dependency pins | Every package in `Pipfile` is version-pinned (`==x.y.z` or a bounded range); a bare `"*"` is a gap -- an unconstrained package can silently resolve to a breaking new major/pre-release version on a fresh `pipenv install`, with no code change to point to. Give it a `make check-pins` target per Design consultations' entry-point rule, not a raw command. This also becomes part of GATE C automatically once the target exists, since GATE C already names `check-scaffold` as one of its components |

### `create loop`

Scaffolds an autonomous-loop setup for `../13pylabel`, generated from
`../02claude-code/.claude/templates/wiki-project-CLAUDE.md` alone -- never by
copying another wiki's `.claude/`, which is unavailable on a fresh machine.

Follow the template's `create loop` section verbatim, substituting: repo
`../13pylabel`, this wiki, and a work step defining what a unit of work is here
(see `Implementation.md` for the pipeline stages, `Requirements.md` for open
REQs). Emit `loop.md` with Bash discipline ABOVE dispatch, the 3-way dispatch,
the defect gate, GATE A/B/C, gitignored state, cadence, and boundaries that
forbid pushing; plus `agents/<verifier>.md` and the allow-list.

The verifier's rubric must name `check-scaffold` -- this wiki's hyphenated
spelling -- not `check scaffold`. A rubric naming a command this file does not
define sends the verifier after something undefined on every diff, silently.

### `check loop`

> **Config loads at session start.** `settings*.json` and subagent definitions
> are read when a session begins, so a running loop executes the copy it loaded
> and no later edit reaches it. Fixing a misbehaving loop means *stop it and
> relaunch*. Check this first: if the loop's session predates the config, every
> other finding below is unreliable.

Runs `sync`'s own procedure (applicability check, gap table against canonical,
ponytail, confirm before writing), retargeted from `CLAUDE.md` onto
`.claude/loop.md` and every `.claude/agents/*.md`, diffed against canonical's
`create loop` section instead of the whole template. Not additive-only like
`sync` -- a loop file can also need something removed if canonical dropped a
requirement, since these are generated artifacts, not this wiki's own prose.

**After a run, audit the prompts.** Well-formed and still prompted -> CONFIG
GAP, add the pattern. Malformed (chained, banned tool) -> AGENT ERROR, fix
loop.md. **Never allow-list around an agent error.**

Output: a short report. No file edits without explicit confirmation on each
proposed change.

### `land`

Lands verified loop work: merges `../13pylabel`'s work branch into its default
branch and pushes. Human-triggered -- loop.md Boundaries forbid the loop doing
this.

**Refuse to start if the loop may still be running.** Either signal is enough:
- this wiki or `../13pylabel` has an unclean working tree
- `.claude/loop-state.json` modified more recently than the wake cadence:
  `find /Users/dennislwm/fx-git-pull/13pylabel.wiki/.claude/loop-state.json -mmin -<cadence>`
  Use `-mmin`, not `-newermt` -- macOS `find` rejects a relative offset there.

1. `git -C /Users/dennislwm/fx-git-pull/13pylabel merge --ff-only <work-branch>`

   `--ff-only` IS the check. A diverged history is a human decision -- stop and
   report. `not something we can merge` means the work branch does not exist,
   the NORMAL state after a previous `land` and before the first tick: report
   "nothing to land" and stop.

2. Run the suite on the default branch. On failure, re-run on the pre-merge
   commit and report only the NEW failures. Do not keep a list of known-failing
   tests here -- it rots, and a stale list hides the regression it excuses.

3. Push. If the output mentions bypassing a rule, record it in the report.

4. Assert clean: working trees clean in both repos, default branch not ahead of
   its remote. Do NOT delete the work branch -- after a fast-forward it equals
   the default branch, and the next tick commits onto it again.

Output: a short report. No file edits.

### `sync`

Audits THIS wiki's `CLAUDE.md` against
`../02claude-code/.claude/templates/wiki-project-CLAUDE.md` and extends it.
Additive only.

1. **Applicability first.** This wiki has a sibling pipeline and a live artifact
   set, so the template applies. A wiki with no implementation surface is a
   personal wiki by design: report "not applicable" and stop.
2. **Compare, allowing for functional equivalents.** A document or command doing
   a canonical job under a different name is NOT a gap -- `check-scaffold` here
   is canonical's `check scaffold`.
3. **Present a gap table**, then put the proposed additions to ponytail. The
   gate is NARROW: reject only what this project can never run (`create
   scaffold`, since `../13pylabel` already exists), never what is not needed
   yet. These commands exist so a project can ADOPT them.
4. **NEVER remove.** Lines absent from canonical are this project's own, and a
   longer CLAUDE.md than canonical is expected, not drift. Adapt canonical
   wording to this project's paths and vocabulary.
5. **Writes `CLAUDE.md` only.**

Output: a short report.
