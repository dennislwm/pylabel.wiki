---
status: Rejected
date: 2026-07-22
deciders: dennislwm
---

# ADR-012: User Wants a Long Card Description to Stay Readable on the Printed Label Instead of Being Silently Cut Off

## Context and Problem Statement

A label's human-readable block is one line of `owner · set` and one line of
`type`. Both are rendered with `white-space: nowrap` and `text-overflow:
ellipsis` inside a fixed-width container, so any string wider than the label is
truncated -- on paper, after the stock is consumed. The truncation is silent:
nothing in the pipeline warns, and the PDF looks fine at a glance.

This has already recurred twice on physical stock. `Conventions.md:58` and `:59`
each record a character-count threshold added *after* a bad print
(`PSA10 | Detective Pikachu | 098/SV-P`, 37 chars; `DL BG · ME02.5 Ascended
Heroes`, 30 chars), each dropping the offending span to `.small-type`
(8pt). 8pt still truncates -- a threshold postpones the cut-off, it does not
remove it -- and the next long string produces a third hand-tuned number.

The thresholds live only in `templates/avery_l7161_a4_18.html:52-53`. The
pipeline's DEFAULT template (`app/pipeline.py:22` -> `avery_6572_letter_15.html`)
carries the same `nowrap` + `ellipsis` at `:29-30` with no mitigation at all.

`Conventions.md:58` states that "a character-count threshold is the only
available mechanism". That claim is what this ADR re-litigates.

## Decision Drivers

- https://www.w3tutorials.net/blog/reportlab-how-to-auto-resize-text-to-fit-block/ -- workaround (measure string width, iterate font size down until it fits; published because ReportLab, the other Python label stack, has no built-in fit)
- https://edinburgh-genome-foundry.github.io/blabel/_modules/blabel/label_tools.html -- convergent (blabel is the same architecture as 13pylabel -- Jinja HTML + WeasyPrint labels -- and its only text utility is `wrap()`, "Breaks the text into lines with at maximum 'col_width' characters", i.e. peers wrap rather than truncate)
- https://github.com/Kozea/WeasyPrint/issues/1057 -- unanswered-turned-implemented (opener: "With very limited space or fixed layouts the possibilities to handle too long text are not enough (overflow)"; notes `text-overflow: ellipsis` needs a fixed height; closed by PR #1300 adding block-overflow/line-clamp, so the native alternative to nowrap+ellipsis exists in the pinned WeasyPrint 69.0)
- https://github.com/w3c/csswg-drafts/issues/2528 -- convergent (8-year, 93-comment standing request "Feature for making text always fit the width of its parent"; opener: "This thread shows that it's a widely required feature", plus a JS workaround; closed 2026-04-28)
- https://github.com/sanalabs/auto-text-size -- convergent (a whole JS library exists only to do fit-to-container text sizing; WeasyPrint has no JS, so this route is closed here)

Local drivers:

- The failure is only ever discovered on printed stock, which ADR-002 exists to stop wasting.
- Two thresholds already exist for one problem, and neither reaches the default template.

## Considered Options

### Option 1: Keep the character-count thresholds (status quo)

Add a third hand-tuned number the next time a string overflows, and port the
existing two to the 6572 template.

- Cheap per incident, no new mechanism.
- Every number is discovered by wasting a sheet, and 8pt still truncates -- the
  thresholds bound nothing.

### Option 2: Wrap instead of truncate (native CSS)

Set `white-space: normal` on `.info` and bound the block with `line-clamp` /
`block-ellipsis`, which the pinned WeasyPrint 69.0 supports (Kozea/WeasyPrint
PR #1300). A long string takes a second line rather than losing its tail; the
clamp keeps it inside the label. Delete both `small-type` thresholds and the
class.

- One template edit per template, no Python, no new dependency, no tuned
  constants. Uses an already-installed capability. This is what peer tools
  (blabel) do.
- Costs vertical space: the L7161 label is 38.1mm with a 34mm QR, so a second
  text line may not fit without shrinking the QR -- this is the trade-off to
  measure.

### Option 3: Compute a fitting font size in Python per row

Measure each string and emit a per-row `font-size`, as the ReportLab workaround
above does.

- Exact fit, no wasted space.
- Requires font metrics in the pipeline for a problem the renderer already
  solves; new code on a path that currently has none. Fails ponytail rungs 4-5.

## Decision Outcome

Rejected at GATE A -- see `## Gate A Findings` below. The proposal's stated
trade-off rested on a wrong label dimension, and the verifier's own arithmetic
against `Conventions.md:57` makes Option 2 predictably fail without a print run:
the `.info` block already renders two lines into a ~6mm budget, so wrapping adds
a third that does not fit. The pain is real and recorded; the mechanism proposed
here is not the answer.

Superseded reasoning (kept as the record): Proposed Option 2 -- it is the only option that removes the
tuned constants rather than adding to them, needs no new code, and uses a
capability the pinned dependency already ships. Its cost (vertical space) is
measurable on one calibration sheet before anything is committed to real stock.

## Consequences

- Positive: no per-incident threshold tuning; the default 6572 template gets the
  same protection without porting anything; `Conventions.md:58-59` collapse to
  one row stating the wrap rule.
- Positive: a wrapped label is fully readable, which is the actual user need --
  the thresholds only ever made the cut-off later.
- Negative: two-line text may force a smaller QR on L7161. If measurement shows
  it does not fit, Option 2 fails and the decision returns to Option 1.
- Negative: verification is physical (a real print run), as REQ-002 records for
  the L7161 calibration -- a synthetic full-grid sheet is the check.

## Gate A Findings

CONFIRMED. Findings worst-first.

```
VERDICT: CONFIRMED
file: decisions/adr-12-long-text-readability.md
line: 66
category: adr-format
summary: The stated cost of the proposed option rests on a wrong dimension -- "the L7161 label is 38.1mm with a 34mm QR" contradicts the template and Conventions.md it cites (the L7161 label is 46.6mm tall; 38.1mm is the 6572 template's QR size).
failure_scenario: /Users/dennislwm/fx-git-pull/13pylabel/templates/avery_l7161_a4_18.html:20 sets `grid-template-rows: repeat(6, 46.6mm)` and :32 `.label img { width: 34mm }`; /Users/dennislwm/fx-git-pull/13pylabel.wiki/Conventions.md:57 already records "L7161's label is 4.2mm shorter than 6572 (46.6mm vs 50.8mm); with 2mm padding top/bottom, usable height is 42.6mm ... 34mm leaves ~6mm, enough for the `.info` block at 7-9pt". The ADR's "a second text line may not fit" is therefore mis-framed twice over: the block ALREADY renders two lines (owner·set and type, template :52-53), so wrapping adds a THIRD line into a ~6mm budget that Conventions.md:57 sized for exactly two. Gate B decides the wrap-vs-threshold trade-off on 38.1mm arithmetic that does not describe this label, and the "measure on one calibration sheet" step is set up against the wrong question (second line vs third line). Conventions.md:57's numbers make the answer predictable without a print run: two 9pt lines at line-height 1.3 already consume ~8.3mm of a ~6mm budget once a wrap occurs.
```

```
VERDICT: PLAUSIBLE
file: decisions/adr-12-long-text-readability.md
line: 42
category: ponytail-overbuild
summary: The driver "neither reaches the default template" and the Consequence "the default 6572 template gets the same protection" extend the fix to a template where no truncation has ever been evidenced, contradicting the already-settled REQ-008.
failure_scenario: /Users/dennislwm/fx-git-pull/13pylabel.wiki/Requirements.md:13 (REQ-008, Done) records the resolution "Do NOT port the class -- 6572's `.info` is 7pt in a 2.625in label, not 9pt in 63.5mm ... no truncation has been observed there, and REQ-002 records 6572 as import-only", and Conventions.md:58 was edited to scope the rule to L7161 for that reason. ADR-012 re-opens the 6572 half as a driver and books it as a positive without new evidence -- ponytail rung 1 (unevidenced need) applies to that half specifically, and if accepted as written it edits a template whose stock the user does not buy. The L7161 half is properly evidenced (two recorded production failures at Conventions.md:58-59); only the 6572 extension is unevidenced.
```

```
VERDICT: PLAUSIBLE
file: decisions/adr-12-long-text-readability.md
line: 44
category: ponytail-overbuild
summary: A lazier candidate the wiki itself already scripted -- widen the text box by cutting the L7161 `.label` right padding -- is absent from Considered Options and never rejected.
failure_scenario: Requirements.md:23 (REQ-018) records the exact arithmetic (`padding: 2mm 18mm 2mm 2mm` at template :28, `box-sizing: border-box` :29, 63.5mm column :19, so text gets 43.5mm of a 63.5mm label) and prescribes the cheap experiment verbatim: "measure first (render with `padding: 2mm`, see whether it still ellipses)". That is a single CSS value change -- ponytail rung 6 -- versus Option 2's wrap-plus-clamp restructuring, and it buys ~16mm of width against a 37-char failure. It may well be ruled out by Conventions.md:56 (the padding is a deliberate printer-compensating left-shift, so it cannot simply be reduced without re-calibrating), but the ADR never names it, so Gate B cannot see that the lazier rung was checked and why it fails.
```

Checks that passed, for the record:
- WeasyPrint claim VERIFIED, not asserted: `Pipfile.lock:531-538` pins `weasyprint==69.0`, and the installed tree at `/Users/dennislwm/.local/share/virtualenvs/13pylabel-Cwm-epru/lib/python3.13/site-packages/weasyprint/` implements it -- `css/properties.py:272` (`'block_ellipsis': 'none'`), `:273` (`'continue': 'auto'`), and `css/validation/expanders.py:1083-1085` (`@expander('line-clamp')` expanding to `max-lines`/`continue`/`block-ellipsis`). `continue` is `unstable=True` (`css/validation/properties.py:348`) but `css/validation/__init__.py:198-210` accepts the unprefixed name and deprecates the prefix, so unprefixed CSS works. Note the Pipfile itself says `weasyprint = "*"` -- only the lock pins 69.0; "pinned" is true today.
- Title frames the user's problem, not the mechanism. Registered at `Decisions.md:20`.
- Three Considered Options, genuinely distinct, with a real rejected alternative (status quo thresholds) and a reasoned rejection of the Python-metrics route.
- Local citations verify: `Conventions.md:58` and `:59` carry the two thresholds and the "only available mechanism" claim; `templates/avery_l7161_a4_18.html:52-53` implement them; `templates/avery_6572_letter_15.html:29-30` carry `text-overflow: ellipsis` / `white-space: nowrap`; `app/pipeline.py:22` defaults to `avery_6572_letter_15.html`.
- Not a re-file of REQ-018: that row rejected recording an unmeasured padding-causation claim; this ADR proposes a different mechanism and makes no padding-causation claim. No conflict with the Rejected ADR-009/010/011.
