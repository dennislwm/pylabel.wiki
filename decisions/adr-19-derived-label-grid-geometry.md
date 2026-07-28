---
status: Rejected
date: 2026-07-28
deciders: dennislwm
---

# ADR-019: User Wants a New Avery Label Sheet's Grid Geometry Derived From Its Spec, Not Hand-Typed CSS

## Context and Problem Statement

Onboarding a new physical Avery sheet today means hand-typing `grid-template-columns`/`rows`, `column-gap`, `row-gap`, and `@page margin` into a new template file, computed by hand from the sheet's spec sheet. This has already gone wrong once: `templates/avery_l7161_a4_18.html`'s shipped values silently diverge from the vendor spec in a way nobody noticed until REQ-011 and ADR-009's Gate A findings re-derived the sums by hand and caught it (3x63.5+2x4.4+2x5.35 = 210.0mm vs spec's 195.3+14.8 = 210.1mm). `CLAUDE.md`'s `add-table` workflow onboards a new Coda *table* (mapping, QR template) but has no equivalent step for onboarding a new physical *sheet* -- that path stays fully manual, and only two sheet templates exist today.

## Decision Drivers

- https://github.com/gitolicious/avery-asn -- convergent (confirmed by fetch: README states "Other Avery (or competitor's) label sizes can be added to `labelInfo` in `AveryLabels.py`" -- a product-code-keyed geometry table, not hand-authored per-sheet CSS)
- https://github.com/bcbnz/pylabels/issues/16 -- convergent (issue body reproduces the library's own documented usage: `labels.Specification(210, 297, 2, 8, 90, 25, corner_radius=2)` computes the full sheet grid from page size, row/column counts, and one label's width/height -- geometry is generated from a handful of spec numbers, not hand-written per template)
- `templates/avery_l7161_a4_18.html:19-22` -- hand-computed `column-gap: 4.4mm`/`row-gap: 2mm` already diverge from the vendor spec (`margin 8.1mm 7.4mm, column-gap 2.4mm, row-gap 0` per the file's own comment), confirmed arithmetically wrong by ADR-009's Gate A findings (`decisions/adr-09-printer-registration-drift.md:111-112`)
- Only 2 templates exist (`ls templates/` -> `avery_6572_letter_15.html`, `avery_l7161_a4_18.html`), each hand-authored the same error-prone way

## Considered Options

1. A small pure-arithmetic helper (e.g. `derive_grid(page_w, page_h, cols, rows, label_w, label_h, margin_top, margin_left)` -> `gap_x, gap_y`) that computes gaps from the sheet's published spec numbers (page size = 2*margin + cols*label_w + (cols-1)*gap_x, solved for gap_x/gap_y), used once when authoring a new template's CSS and checked with one `assert`-based self-test against the L7161 spec numbers. No new dependency, no new file beyond the helper and its test.
2. Adopt the `pylabels` library as a dependency, replacing the current hand-written Jinja/CSS grid templates with its generated PDF layout.
3. Do nothing; continue hand-deriving each new template's CSS by hand and relying on careful review to catch arithmetic errors (status quo -- the exact path that already produced the L7161 divergence).

## Decision Outcome

Rejected at Gate A -- see Gate A Findings below.

## Consequences

None -- rejected before implementation.

## Gate A Findings

VERDICT: CONFIRMED
file: decisions/adr-19-derived-label-grid-geometry.md
line: 11
category: adr-format (unverified/mischaracterized claim about a cited artifact)
summary: The Context section's sole evidence for the "already gone wrong once" claim misdescribes the L7161 history -- the shipped `column-gap`/`row-gap` values were never an accidental arithmetic error caught by review; they are deliberate per-printer calibration values, and the template's own comment (`templates/avery_l7161_a4_18.html:6-10`) has said so since before ADR-009 or REQ-011 existed ("measured 2026-07-03 for this HP LaserJet M211dw... NOT the spec plus a uniform offset").
failure_scenario: REQ-011 (Done, Requirements.md:16) records what was actually fixed: the template's *comment wording* wrongly called the deviation "an offset" instead of "a pitch change" -- a doc-only fix, and explicitly states "Do NOT restore the template to spec and re-measure -- that is the decision ADR-009 was already rejected for." So the L7161 grid values are *supposed* to stay non-spec (printer-specific calibration), permanently. ADR-019's proposed `derive_grid()` helper computes spec-correct gaps from page/row/col/label numbers -- applying it to "fix" L7161 the way the ADR frames the problem would produce the wrong (non-calibrated) geometry for this exact printer, contradicting the settled REQ-011/ADR-009 resolution. The one concrete precedent cited to justify rung 1 (YAGNI) doesn't actually demonstrate the failure mode the helper claims to prevent (hand-arithmetic error when deriving grid geometry from a vendor spec) -- it demonstrates a documentation-wording bug about an intentionally non-spec, printer-calibrated template. Decision Driver 3 repeats the same mischaracterization, citing ADR-009's Gate A finding (`adr-09-printer-registration-drift.md:111-112`) as proof of "arithmetically wrong" values, when that finding is actually about a *different* defect (a uniform CSS translate cannot model a pitch/scale change) and never asserts the L7161 numbers were an unintentional authoring mistake.

VERDICT: PLAUSIBLE
file: decisions/adr-19-derived-label-grid-geometry.md
line: 22
category: ponytail-overbuild
summary: Option 1's scope conflates two distinct problems the CONFIRMED finding shows are not the same: (a) deriving a brand-new sheet's grid geometry purely from its published spec (no calibration involved, genuinely YAGNI-relevant only if/when a third template is onboarded), and (b) correcting a printer's registration drift (ADR-009's rejected territory). If a revision keeps only case (a) -- a fresh, uncalibrated template -- the helper is plausibly the minimal choice, but as framed via the L7161 example it invites exactly the conflation the finding above flags.
failure_scenario: A future author reads this ADR, sees the L7161 example as the motivating precedent, and uses `derive_grid()` to "correct" a calibrated template's gaps back to spec-derived values, silently reintroducing the printer registration drift ADR-009/REQ-011 already resolved.
