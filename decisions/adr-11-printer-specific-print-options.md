---
status: Rejected
date: 2026-07-22
deciders: dennislwm
---

# ADR-011: User wants their own printer's settings applied to the print job

## Context and Problem Statement

The pipeline sends the finished PDF with exactly one printer option:

```python
subprocess.run(["lp", "-d", args.printer, "-o", f"media={media}", out_path])
```

(`app/pipeline.py:99`; `media` is derived from the template filename by
`parse_template_meta`, `app/pipeline.py:67`.) There is no way for a user to add
any other `lp` option: `parse_args` (`app/pipeline.py:19-31`) has no `-o`
passthrough, and the Makefile exposes only `CSV`, `PRINTER`, `OUT`, `TEMPLATE`,
`TAIL`, `FORCE`, `OFFSET`, `START_LABEL`, `PRINT_QTY` (`Makefile:4-16`).

Avery's own published guidance for printing their label stock names three
settings the pipeline cannot currently send:

- media type set to "Labels, Heavyweight, Matte Photo or Cardstock", and use of
  "the manual feed tray or a tray on the printer with the most straight feed
  path"
  ([recommended printer settings](https://www.avery.com/help/article/recommended-printer-settings-specific-printer-settings))
- scaling at "100% or Actual Size", named as the fix for prints that come out
  shrunk or misaligned
  ([misalignment guidance](https://www.avery.com/help/article/not-printing-correctly-print-is-shrunk-misalignment-too-low-on-page-too-high))
- manual feed documented as the recommended path for label sheets
  ([print using a manual feed](https://www.avery.com/help/article/print-using-a-manual-feed))

The reason this is a decision rather than a defect is that the correct values
cannot be hardcoded. CUPS documents that "the available printer options vary
depending on the printer" and that the supported options are "defined in the
printer's PPD file in the `PageSize`, `InputSlot`, and `MediaType` options",
discoverable per-queue via `lpoptions -p printer -l`
([CUPS options](https://www.cups.org/doc/options.html)). The names and values
are therefore per-user, not a constant this project can pick.

Scaling in particular is contested rather than settled: `-o print-scaling=none`
is reported as not honoured, with "fit" applied instead
([cups-filters#362](https://github.com/OpenPrinting/cups-filters/issues/362),
open, no maintainer reply). Whatever this project does, it cannot assume one
scaling flag works everywhere -- which is itself an argument for letting the
user supply what their stack honours.

Today the only printer-side choice on record is `Conventions.md:18`
("Printer default (Makefile) | `PRINTER` variable hardcoded | Only laser printer
on device") -- it fixes which printer, and says nothing about how the job is fed
or scaled.

## Decision Drivers

- The correct option set is per-printer and per-PPD; the project cannot know it.
- Wrong feed path or non-100% scaling wastes physical label stock -- the same
  driver ADR-002 already accepted.
- Adding a knob must not add a second place where calibration lives
  (`Conventions.md:56` forbids duplicating those values).
- The project's own extension ladder (CLAUDE.md, Design consultations) puts a
  CLI flag plus a Makefile variable well above a new abstraction.

## Considered Options

1. **Repeatable `-o` passthrough on `pipeline.py`, plumbed as one Makefile
   variable.** Add `-o/--lp-option` with `action="append"`, splice the values
   into the existing `lp` argv next to `media=`, and add an `LP_OPTIONS ?=`
   variable wired into the two `run-*` targets the same way `FORCE`/`PRINT_QTY`
   already are. The pipeline learns nothing about what any option means.
2. **Named flags for the three Avery settings** (`--media-type`, `--input-slot`,
   `--scaling`), translated to `-o` internally. Discoverable and self-documenting,
   but bakes three PPD option names into Python that CUPS documents as
   printer-dependent, and leaves any fourth setting still unreachable.
3. **Do nothing; document `lp -o` as a manual post-step.** The user prints the
   PDF themselves when they need non-default options. Zero code, but abandons
   `make run-*` as the one door in, which this project's conventions require for
   a frequently-run command.
4. **Read `lpoptions -p <printer> -l` and offer/validate the real option set.**
   Correct per-queue by construction, but is a discovery-and-validation feature
   on top of a passthrough that would already work.

## Decision Outcome

**Rejected at GATE A** -- see Gate A Findings below. Two CONFIRMED findings: the
laziest option (CUPS queue defaults via `lpoptions -d`) was never considered and
satisfies every Decision Driver with zero code, and no artifact in either repo
records an actual print-options failure, so the demand is speculative.

The proposal below is kept verbatim as the record of what was rejected.

~~Awaiting GATE B. Option 1 is the one this ADR proposes: it is the smallest diff
that makes every printer-dependent option reachable, keeps `make run-*` the
single entry point, and stores no printer knowledge in the project.~~

## Consequences

- Good: any `lp` option becomes reachable without a further code change; the
  three Avery settings are covered without naming them in Python.
- Good: nothing about a specific printer enters the repo, so no second
  calibration location is created.
- Bad: unvalidated passthrough -- a typo'd option name surfaces as an `lp`
  error, not a pipeline one. Acceptable, since `lp`'s own message names the
  offending option.
- Bad: `media=` remains separately derived from the template filename, so a user
  who passes `-o media=...` sets it twice. The precedence of the duplicate is
  not currently known and would need checking before implementation.
- Neutral: option 4 stays available later as pure addition if discovery is ever
  wanted.

## Gate A Findings

Traces all verified accurate: `app/pipeline.py:99` (the `lp` argv), `:67` (`parse_template_meta`), `:19-31` (`parse_args`, no `-o`), `Makefile:4-16` (exactly those nine variables), `Conventions.md:18` and `:56`. Format is compliant: frontmatter, user-perspective title, 4 Considered Options, all required sections.

Findings, worst-first:

```
VERDICT: CONFIRMED
file: decisions/adr-11-printer-specific-print-options.md
line: 66
category: ponytail-overbuild (missing native-platform option that defeats the ADR)
summary: The Considered Options omit the laziest thing that works -- setting the options once as CUPS queue defaults with `lpoptions -d <printer> -o key=value` -- which is zero code, keeps `make run-*` the one door in, and stores no printer knowledge in the repo, i.e. it satisfies every stated Decision Driver better than option 1.
failure_scenario: The ADR itself cites `lpoptions -p printer -l` at line 40 for discovering the per-queue option names, then never notices the same tool's write side. CUPS stores per-destination defaults in `~/.cups/lpoptions` and applies them to every subsequent job for that destination, so `lpoptions -d HP_LaserJet_M211dw... -o MediaType=Labels -o InputSlot=Manual` makes all three Avery settings take effect through the existing `subprocess.run(["lp", "-d", ..., "-o", f"media={media}", out_path])` at `app/pipeline.py:99` with no diff to pipeline.py, no diff to the Makefile, and no new CLI surface. Option 3 ("do nothing; document `lp -o` as a manual post-step") is rejected at line 79-80 solely because it "abandons `make run-*` as the one door in" -- a rejection that does not apply to queue defaults, since `make run-*` remains unchanged and still prints. With this option on the table, option 1 is an argparse flag, an argv splice, a Makefile variable and a Conventions row bought to replace a one-time shell command. Ponytail rung 4 (native platform feature) beats rung 7.
```

```
VERDICT: CONFIRMED
file: decisions/adr-11-printer-specific-print-options.md
line: 22
category: ponytail-overbuild (YAGNI -- speculative demand)
summary: No artifact in either repo records a print-options problem; the entire Context is generic Avery vendor guidance, not an observed failure of this pipeline on this printer.
failure_scenario: The wiki's own record says the opposite of a problem: REQ-002 is Done with "Calibrated for the HP LaserJet M211dw and confirmed printing on real L7161 stock", produced under exactly the current single-`-o media=` invocation. Grepping both repos for "manual feed", "print-scaling", "lpoptions", "InputSlot" and "MediaType" returns hits in this ADR file and nowhere else -- no REQ, no Conventions row, no Deferred entry, no prior ADR mentions feed path or scaling. There is exactly one printer on record (`Makefile:5`, sanctioned by `Conventions.md:18` "Only laser printer on device"), and the ADR does not report running `lpoptions -p <printer> -l` against it, so it does not establish that this queue even exposes an `InputSlot` or `MediaType` choice to pass. Ponytail rung 1: a knob added for a failure nobody has hit, on a printer whose option set was never inspected.
```

```
VERDICT: PLAUSIBLE
file: decisions/adr-11-printer-specific-print-options.md
line: 30
category: adr-format (unverified claim; collides with an accepted calibration)
summary: The ADR treats "scaling at 100% or Actual Size" as a setting this pipeline is missing, without checking that the L7161 grid was measured under the current scaling behaviour -- so supplying a scaling option is a change to, not a fix for, accepted output.
failure_scenario: `Conventions.md:56` records the L7161 template as a printer-compensated grid measured empirically on this HP ("the gaps change the grid *pitch*, not just its origin"), and REQ-011 re-confirmed that framing this week. Those millimetre values were measured from sheets printed via `app/pipeline.py:99` with whatever scaling the queue applies by default. If a user then sets `LP_OPTIONS="-o print-scaling=none"` per option 1, the printed pitch shifts and the recorded calibration -- the one the project spent ADR-009 and REQ-011 getting straight -- is silently invalidated. The ADR's Consequences names only the `media=` duplication (lines 100-102) and never this interaction. Any revision must state the scaling/calibration coupling, and ideally verify against one print whether default scaling is already 100% here, which would delete a third of the Context.
```

Reject at Gate A. If the user does have a real, unrecorded demand, the revision path is: state the observed failure, run `lpoptions -p <printer> -l` and record what this queue actually offers, then compare option 1 against CUPS queue defaults rather than against a straw-man manual post-step.
