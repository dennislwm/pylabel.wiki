---
status: Rejected
date: 2026-07-22
deciders: dennislwm
---

# ADR-009: User Wants to Correct Their Own Printer's Registration Drift Without Editing the Label Template

## Context and Problem Statement

Every sheet-fed printer lays the page down a little off from where the PDF says
it should be -- typically 1-3mm, and different per printer. The user prints an
Avery sheet, sees the text sitting low and left of the die-cut, and has to fix
it. Today the only place to fix it is the label template's CSS, so the
correction ends up baked into the same file that carries the label stock's true
specification. `templates/avery_l7161_a4_18.html:4-25` states the Avery spec in
a comment (`margin 8.1mm 7.4mm, column-gap 2.4mm, row-gap 0`) and then ships
different numbers (`margin: 3.1mm 5.35mm 4.3mm 5.35mm`, `column-gap: 4.4mm`,
`row-gap: 2mm`) -- the difference is one HP LaserJet M211dw's drift, now
indistinguishable from the stock geometry. `Conventions.md:56` records this and
offers "re-measure if printing from a different printer" as the entire
migration path.

The cost is multiplicative: N printers x M label stocks means hand-editing every
template, and a template edited for printer A is silently wrong on printer B.

Evidence that this is a general pain, not a local one -- three unrelated peer
tools converged on the same shape, a global offset kept separate from the layout:

- https://github.com/shivamgkalla/COO-Automation-Print-System/blob/main/config.py
  -- `PRINTER_OFFSET_X` / `PRINTER_OFFSET_Y` in config, documented "Increase
  `PRINTER_OFFSET_X` to shift all text right".
- https://github.com/rjayswal-pythonista/chequeapp -- `printer_offset_x_mm` /
  `printer_offset_y_mm` stored per template, editable at runtime.
- https://github.com/dadodasyra/WeWillRackYou/blob/main/src/components/admin/QrLabelSticker.tsx
  -- a QR-label-sheet app shipping `PRINTER_OFFSET_CORRECTION_MM` applied as a
  translate, behind a `correctPrinterOffset` toggle.

And the measurement step has an established manual procedure this pipeline has
no target for:
https://foxylabels.com/blog/avery-labels-not-aligned-decision-tree-overlay-test-guide
(print on plain paper, same tray and settings, overlay against a light, check
all four corners). Drift is also observed to vary down a single sheet:
https://github.com/jordanbyron/prawn-labels/issues/30

## Decision Drivers

- A template should state the label stock's real geometry, so it stays correct
  for anyone who prints it.
- The printer is the variable; it should be set where other printer identity
  already lives (`PRINTER` in the `Makefile`).
- Calibration is a physical-world tuning knob -- it cannot be derived, only
  measured, so it must be adjustable without a code or template edit.
- 13pylabel is being matured for other users, who will have neither this
  printer nor these measured numbers.

## Considered Options

1. **Two `--offset-x-mm` / `--offset-y-mm` CLI flags on `pipeline.py`, applied
   as one CSS `translate` on the sheet, with `OFFSET_X`/`OFFSET_Y` Makefile
   variables defaulting to the current HP's measured values.** Templates are
   restored to the true Avery spec. Extension point (b) from CLAUDE.md: an
   argparse flag plus a small Jinja change; no new file, no new class.
2. **Status quo -- keep baking the offset into each template's CSS.** Zero
   work now; the cost lands on the second printer or the second user.
3. **A per-printer calibration config file** (e.g. `calibration.json` keyed by
   printer name) that the pipeline reads and merges. Handles many printers
   cleanly, at the price of a new file, a new format, and a lookup path.

## Decision Outcome

Proposed: option 1.

Option 2 is the honest baseline and loses only because the project's stated
direction is other users, who inherit numbers measured on a printer they do not
own -- silently, since the template does not distinguish spec from correction.

Option 3 is the same knob with a file, a schema and a merge step around it; it
buys multi-printer switching nobody has asked for. If a second printer is
actually in regular rotation, options 1 and 3 differ by moving two numbers out
of the `Makefile`, so option 1 does not foreclose it.

Option 1 also makes the templates correct on their own terms, which is what
lets a second user's offsets be *their* offsets rather than a diff against this
printer.

### Consequences

- Good: templates state the Avery spec and nothing else; the comment at
  `avery_l7161_a4_18.html:4-25` stops contradicting the file it sits in.
- Good: recalibrating is a `make` variable, not a template edit -- and the
  current HP's values survive as the default, so nothing regresses.
- Good: both shipped templates gain the correction at once, instead of the
  L7161 one being the only calibrated file.
- Bad: a uniform translate cannot model drift that varies down the sheet (the
  prawn-labels report above); that would need per-row correction, out of scope.
- Bad: two more CLI flags on `pipeline.py`.
- Neutral: the existing measured numbers must be decomposed once into "Avery
  spec" plus "HP offset", by hand, and confirmed with one calibration print.

## Gate A Findings

Rejected at Gate A (automated ponytail + ADR-format audit, 2026-07-22).
Findings verbatim, worst-first:

```
VERDICT: CONFIRMED
file: decisions/adr-09-printer-registration-drift.md
line: 59
category: ponytail-overbuild (mechanism does not fit the data it claims to replace)
summary: The chosen option models drift as one uniform CSS translate, but the current template's deviation from the Avery spec is a grid *pitch/scale* change, not a translation, so option 1 cannot express the calibration it promises to preserve.
failure_scenario: Today's L7161 template ships `column-gap: 4.4mm` (spec 2.4mm) and `row-gap: 2mm` (spec 0). Column geometry today: 3x63.5 + 2x4.4 + margins 2x5.35 = 210.0mm exactly; at the true spec it is 3x63.5 + 2x2.4 + 2x7.4 = 195.3 + 14.8 = 210.1mm with columns 2mm and 4mm narrower-pitched. Restore the template to spec and set OFFSET_X/OFFSET_Y to "the current HP's measured values": no single translate can simultaneously put column 1, column 2 and column 3 back where they print correctly today -- column 3 lands ~4mm off, and rows 2-6 land 2,4,6,8,10mm off cumulatively. The Decision Outcome's "the current HP's values survive as the default, so nothing regresses" (line 91-92) is therefore false, and the Consequences section only disclaims per-row drift as a future limitation (line 95-96) without noticing the shipped numbers already encode exactly that.
```

```
VERDICT: CONFIRMED
file: decisions/adr-09-printer-registration-drift.md
line: 16
category: adr-format (unverified claim about the existing artifact)
summary: Context asserts the whole spec-vs-shipped difference is "one HP LaserJet M211dw's drift", but the template's own comment says the values also include a deliberate in-label QR/text left-shift, which is not printer drift and is not carried by a sheet-level translate.
failure_scenario: `/Users/dennislwm/fx-git-pull/13pylabel/templates/avery_l7161_a4_18.html:6-9` reads "include a calibration offset ... plus a deliberate QR/text left-shift within each label", implemented as `.label { padding: 2mm 18mm 2mm 2mm; }` (line 25). The ADR's Consequences line 98-99 says the numbers "must be decomposed once into 'Avery spec' plus 'HP offset'" -- a two-way split that has no bucket for the intentional 18mm right-padding. Implementing as specified either drops the left-shift (QR/text recentres, content clips differently) or leaves it in the "restored to spec" template, contradicting the ADR's headline good ("templates state the Avery spec and nothing else").
```

```
VERDICT: PLAUSIBLE
file: decisions/adr-09-printer-registration-drift.md
line: 59
category: adr-format (naming collides with a recorded convention)
summary: Proposes `--offset-x-mm`/`--offset-y-mm` and Makefile `OFFSET_X`/`OFFSET_Y` without acknowledging that `--offset` and `OFFSET` already exist with an unrelated money meaning, a collision the wiki explicitly went out of its way to avoid once before.
failure_scenario: `Makefile:10` is `OFFSET ?= 0` (dollars, REQ-004) and `Conventions.md:55` records that `--start-label` was "named to avoid clashing with the existing `--offset` (a per-run cents value, unrelated concept)". A user running `make run-ledger OFFSET=5 OFFSET_X=1.2` now has two same-stem variables in different units and domains on one command line; `OFFSET=5` silently means dollars while `OFFSET_X=1.2` means millimetres. The ADR must name a non-colliding stem (e.g. `--registration-x-mm` / `REG_X`) or justify the reuse against Conventions.md:55.
```

```
VERDICT: PLAUSIBLE
file: decisions/adr-09-printer-registration-drift.md
line: 93
category: adr-format (asserted benefit is an untested change)
summary: "Both shipped templates gain the correction at once" is listed as Good, but applying the L7161-measured default offset to `avery_6572_letter_15.html` changes that template's currently-accepted output with no measurement behind it.
failure_scenario: `/Users/dennislwm/fx-git-pull/13pylabel/templates/avery_6572_letter_15.html` carries no calibration today. With `OFFSET_X`/`OFFSET_Y` defaulting to the HP-on-A4-L7161 numbers, the next `make run TEMPLATE=templates/avery_6572_letter_15.html` translates a Letter sheet by an offset measured on a different stock and paper path, misregistering a template that previously printed acceptably. The offset default belongs per-template or at zero, which the ADR does not address.
```

Note (not a finding against the ADR, but relevant to whoever implements it): the template comment at `/Users/dennislwm/fx-git-pull/13pylabel/templates/avery_l7161_a4_18.html:8` points at "Deferred.md's REQ-002 calibration cycle", and `/Users/dennislwm/fx-git-pull/13pylabel.wiki/Deferred.md` has no REQ-002 section -- the documented re-measure procedure the ADR leans on in Context does not exist.
