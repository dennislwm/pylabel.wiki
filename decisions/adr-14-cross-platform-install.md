---
status: Rejected
date: 2026-07-23
deciders: dennislwm
---

# ADR-014: User Wants the Pipeline to Install Without Opaque Native-Library Failures on Windows and Mac

## Context and Problem Statement

13pylabel is being matured into a tool other people can use (per this wiki's
project context), and rendering the label PDF depends on WeasyPrint
(`Pipfile:8`, `weasyprint = "*"`), which in turn requires the native GTK
libraries cairo and pango to be installed on the host OS -- `pip install` alone
does not provide them. Today the only dependency check the pipeline ships is
macOS-specific: `Implementation.md:82-83` documents `make status` checking
`brew list cairo` and `brew list pango`, with no Windows or Linux equivalent
anywhere in the repo. A user on Windows who runs `pipenv install` and then the
pipeline hits WeasyPrint's own import-time failure with no pipeline-level
guidance at all.

Evidence this is a real, general pain for WeasyPrint-based tools, not
hypothetical:

- https://github.com/Kozea/WeasyPrint/issues/2105 -- workaround: WeasyPrint's
  own maintainers now steer Windows users to install MSYS2 instead of the
  deprecated GTK3 Windows installer.
- https://github.com/Kozea/WeasyPrint/issues/2198 -- workaround: a user
  resorts to the `WEASYPRINT_DLL_DIRECTORIES` env var after hitting the same
  library-load failure on Windows.
- https://github.com/Edinburgh-Genome-Foundry/blabel/issues/10 -- convergent:
  Blabel (a comparable Python label/QR/PDF tool built on WeasyPrint) user
  hits corrupted-PDF/font failures traced to a Windows GTK/cairo version
  mismatch, resolved only by manually installing an older GTK3-Runtime.
- https://github.com/Edinburgh-Genome-Foundry/blabel/issues/13 -- convergent:
  a second, independent Blabel user fails at `from weasyprint import HTML`
  with `OSError: cannot load library 'gobject-2.0-0'` on Windows -- same
  root cause as issue #10, different user.
- https://github.com/Kozea/WeasyPrint/issues/2071, /1556, /2011, /1526,
  /2272, /1448 -- convergent, high-volume: at least a dozen independently
  filed issues against WeasyPrint itself, all the same
  `gobject-2.0-0`/pango load failure across Windows and Mac M1, spanning
  several years.

## Decision Drivers

- 13pylabel is explicitly being matured for other people, whose OS is
  unknown and very likely not macOS-with-Homebrew, the pipeline's only
  currently-checked environment.
- The failure a new user hits (`OSError: cannot load library
  'gobject-2.0-0'`) comes from WeasyPrint's import machinery, not from
  13pylabel -- so it carries no pipeline-specific guidance and looks like a
  broken install rather than a missing system package.
- `make status` (`Implementation.md:76-86`) is already the pipeline's
  established entry point for "is my environment ready", so a fix here
  should extend that check rather than invent a second one.
- WeasyPrint is deeply load-bearing: ADR-002 (label stock safety) and the
  CSS-Grid pagination convention (`Conventions.md:55`) both depend on
  WeasyPrint-specific rendering behaviour already verified in production.
  Replacing it is a much larger, higher-risk change than fixing the
  install-time check.

## Considered Options

### Option 1: Status quo -- macOS/Homebrew-only `make status` check

Leave `Implementation.md:82-83` as-is. Windows/Linux users get no
pipeline-level signal; they hit WeasyPrint's own opaque `OSError` and must
independently discover and follow one of the GitHub workarounds cited above.

Pro: zero effort, zero risk of a wrong instruction for an OS nobody here has
tested against.
Con: leaves the exact pain this ADR exists to close; a new non-macOS user's
first experience of the pipeline is an unexplained native-library crash.

### Option 2: Extend `make status` with per-OS native-library checks and guidance

Detect the host OS in the Makefile (`uname` already distinguishes
Linux/Darwin; Windows users are expected to be on WSL, matching how `lp`/CUPS
already assumes a POSIX printing stack elsewhere in this pipeline) and run
the OS-appropriate check -- `brew list cairo`/`pango` on macOS (unchanged),
`ldconfig -p | grep libpango` or equivalent on Linux, pointing WSL/Windows
users at the MSYS2 route WeasyPrint's own maintainers now recommend
(evidence above). On failure, print the install command for that OS instead
of a bare pass/fail.

Pro: reuses the existing `make status` check pattern exactly (ponytail rung
2 -- already in this codebase), no new file, no new dependency, and turns an
opaque WeasyPrint crash into a pipeline-level message before the user ever
runs the pipeline itself.
Con: the Linux/WSL branches are unverified against a real machine here (this
project only has a macOS host to test against), so the added checks carry
some risk of giving wrong guidance on an environment nobody has run them on.

### Option 3: Replace WeasyPrint with a renderer that has no native dependencies

Switch the PDF-rendering engine to a pure-Python (or vendored-binary)
alternative that does not require system-level cairo/pango.

Pro: eliminates the entire class of native-library install failure at the
root, for every OS at once.
Con: WeasyPrint's CSS Grid + pagination behaviour is what ADR-002's label
stock safety guarantee and the `--start-label` convention
(`Conventions.md:55`) are built and verified on; swapping the renderer risks
silently breaking both and would need the same from-scratch verification
ADR-002/ADR-003 already did, for no evidenced problem with WeasyPrint's
*output* -- only with its *install*.

### Option 4: Document a Docker-based install path

Ship a `Dockerfile` pinning a known-good OS image with cairo/pango
preinstalled, so the native dependency question is answered once, in one
place, for every host OS.

Pro: fully isolates the native-library version from the host OS; the
GitHub evidence above shows the failures are version-mismatch-shaped, which
a pinned image forecloses entirely.
Con: adds Docker as a new project dependency and a second install path to
maintain alongside the existing pipenv one; every Makefile target
(`stage-*`, `dry-*`, `run-*`) would need a containerized equivalent to
actually help a new user, which is a much larger surface than a `make
status` check.

## Decision Outcome

**Rejected at Gate A (2026-07-23).** See Gate A Findings below: Decision
Drivers restated the pain in prose but did not carry the pain-discovery
evidence's URLs and shape classification verbatim, as this wiki's ADR rubric
requires, so the drivers read as asserted rather than verified in isolation
from Context.

## Consequences

- No code change. `Implementation.md:82-83` and `make.sh`'s
  `check_brew_dep cairo`/`check_brew_dep pango` remain macOS-only and
  unconditional.
- The underlying pain (opaque WeasyPrint native-library failure on
  non-macOS hosts) is NOT retired by this rejection -- it is a format defect
  in how this ADR presented its evidence, not a finding that the pain is
  unreal. Re-propose with the evidence block reproduced verbatim in Decision
  Drivers, not only in Context.
- Gate A's secondary (PLAUSIBLE) finding is also worth carrying into any
  re-proposal: Option 2's "reuses the existing pattern exactly" claim
  overstated the case -- no `uname`/OS-branching precedent exists anywhere
  in `Makefile`/`make.sh` today; only the CUPS/`lp` precedent is real. A
  re-proposal should frame Option 2 as extending, not reusing, the existing
  `make status` check.

## Gate A Findings

VERDICT: CONFIRMED
file: decisions/adr-14-cross-platform-install.md
line: 45-61
category: adr-format
summary: Decision Drivers section carries only paraphrased claims and cross-references (`Implementation.md:76-86`, `Conventions.md:55`) but reproduces none of the pain-discovery evidence's URLs or its url/workaround/convergent shape, even though six such citations exist a few lines above in Context and Problem Statement (lines 25-43).
failure_scenario: A reader auditing only the Decision Drivers bullets (the section this rubric requires to carry the evidence verbatim) sees driver 2 assert "The failure a new user hits (`OSError: cannot load library 'gobject-2.0-0'`) comes from WeasyPrint's import machinery" with no linked GitHub issue backing that specific error string -- the claim reads as asserted, not verified, unless the reader also cross-checks Context. If Context is later trimmed or the ADR is split, Decision Drivers loses its evidentiary support silently.

VERDICT: PLAUSIBLE
file: decisions/adr-14-cross-platform-install.md
line: 78-80
summary: Option 2 states "uname already distinguishes Linux/Darwin ... matching how lp/CUPS already assumes a POSIX printing stack elsewhere in this pipeline" as justification that the fix reuses an existing pattern, but a repo-wide grep found no existing `uname` usage anywhere in the Makefile, make.sh, or docs -- only the CUPS/`lp` precedent is real (verified in make.sh's `check_lp`/`check_printer`).
failure_scenario: A reviewer accepting Option 2 as "ponytail rung 2 (already in this codebase)" on the strength of this sentence would be surprised to find the OS-detection branch itself is new code, not reused code -- the Makefile/make.sh has zero conditional-OS logic today, so the "already in this codebase" framing overstates how much of Option 2 is truly free.

Cross-checks performed: Pipfile:8 confirms `weasyprint = "*"` as cited. Implementation.md:82-83 confirms the macOS-only `brew list cairo`/`brew list pango` checks as cited, and matches make.sh's `check_brew_dep cairo`/`check_brew_dep pango` (make.sh:44-45), called unconditionally with no OS gate today. Makefile has a `status` target (line 67-68) delegating to `make.sh`'s `show_status`; no `uname` or per-OS branching exists anywhere in the repo currently, so Option 2's "extend" framing is accurate in direction but the "reuses the existing pattern exactly" claim slightly overstates how much is already there. Title is user-framed ("User Wants the Pipeline to Install Without Opaque Native-Library Failures"), not implementation-framed -- passes. Four Considered Options exceed the minimum of two -- passes. Frontmatter (status/date/deciders) present -- passes. No over-engineering finding: Option 2 (favored) is the leanest option that fits the problem and correctly rejects Option 3 (renderer swap, unjustified risk to ADR-002/003) and Option 4 (Docker, new dependency + parallel install path) on ponytail grounds already in the ADR's own text.
