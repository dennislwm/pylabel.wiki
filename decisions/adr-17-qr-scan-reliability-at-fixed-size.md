---
status: Rejected
date: 2026-07-23
deciders: dennislwm
---

# ADR-017: User Wants a Printed Label's QR Code to Scan Reliably on Ordinary Scanners as Its Payload Grows, Not Only on Flagship Phones or a Dedicated Reader App

## Context and Problem Statement

`app/pipeline.py:58` calls `segno.make(payload, error="M")` -- a fixed error-
correction level, no cap on payload length or QR version, for every row.
`templates/qr_payload.txt:1-13` can render up to 12 conditional lines (Ref,
Date, Owner, Platform, Vendor, Set, Type, Cert, Qty, Price, In, Out, url) into
one payload for a bulk graded-purchase row. The printed symbol's physical size
is fixed by the label template (34mm on L7161, 38.1mm x 38.1mm on 6572, per
Implementation.md's Available Templates table) and does not grow with the
payload. A longer payload forces segno to a higher QR version (more modules)
to fit the same physical footprint, so the module pitch shrinks as fields
accumulate -- exactly the direction that makes a symbol harder for an ordinary
scanner (a PC webcam, an older phone camera) to resolve, as opposed to a
flagship phone camera or a dedicated QR-reader app.

## Decision Drivers

- COMPLAINT (weakest evidence tier, but real and unresolved):
  https://github.com/Edinburgh-Genome-Foundry/blabel/issues/16 -- a
  WeasyPrint+QR label pipeline nearly identical in shape to 13pylabel; the
  reporter's QR scanned fine on a phone camera but not on a PC webcam. The
  maintainer's own resolution was "we will be buying scanners" -- i.e.
  abandoning software-side readability entirely rather than changing the
  code, which is a workaround at the hardware layer, not evidence a code fix
  was tried and failed.
- WORKAROUND (published, but generic, not 13pylabel-specific):
  https://segno.readthedocs.io/en/latest/boost-error-correction-level.html --
  Segno's own documentation recommends boosting the error-correction level
  because "a better error correction level improves the probability that the
  QR Code can be read by average QR Code decoders under all circumstances" --
  the library's own maintainers treat decode reliability under real-world
  scan conditions as a live, addressable concern.
- LOCAL (verified): `app/pipeline.py:58` fixes `error="M"` unconditionally,
  with no version cap or payload-length awareness. `templates/qr_payload.txt`
  can render up to 12 lines for a bulk graded row (Ref/Date/Owner/Platform/
  Vendor/Set/Type/Cert/Qty/Price/In/Out/url), and the printed symbol size is
  fixed per template (Implementation.md), so a bulk graded row's QR is
  necessarily denser at the same physical size than a plain single-item row's.
- The evidence above is thin: one complaint from an architecturally similar
  but distinct tool whose own fix abandoned software entirely, plus a generic
  library doc recommending a setting whose actual trade-off (see below) cuts
  both ways. No 13pylabel user or this repo's own scan history has reported a
  decode failure. This ADR is proposed on the strength of the evidence above
  and is explicitly a candidate for Gate A to judge on ponytail rung 1
  (is the need evidenced or speculative), not a settled case.
- The naive fix (raise error correction) is NOT free: `segno`'s own encoder
  increases redundant data proportionally to the ECC level, which can force
  a LARGER QR version (more modules) for the same payload -- shrinking the
  module pitch further at a fixed physical size, the opposite of what higher
  ECC is meant to buy on an unscaled symbol. Any option here is a real
  trade-off, not a one-directional improvement.

## Considered Options

### Option 1: Status quo -- fixed `error="M"`, no payload-length awareness

Leave `app/pipeline.py:58` exactly as-is.

Pro: zero risk, zero cost, matches the thin evidence above (no confirmed
13pylabel decode failure).
Con: as more fields accumulate (bulk purchase, graded cert, populated `url`),
symbol density silently increases with no visibility or mitigation, and the
one comparable-tool report found gives up on software fixes entirely once
this bites.

### Option 2: Raise the default error-correction level unconditionally (e.g. `error="Q"` or `"H"`)

Change `segno.make(payload, error="M")` to a higher fixed level for every row.

Pro: matches Segno's own published guidance; better resistance to print
defects and partial occlusion on every label.
Con: per the Decision Drivers, higher ECC increases the data segno must
encode, which can force a larger QR version at the SAME physical print size --
making already-dense bulk/graded rows scan-harder, not easier. This is
genuinely two-directional and unproven without physical testing (mirrors
REQ-016's own lesson: a QR/scanning claim here needs a printed-sheet test,
not an on-screen assumption).

### Option 3: Warn when a row's payload pushes the QR to a high version, no code change to the symbol itself

Add a `[WARN]` (mirroring `find_blank_derived_fields`'s existing pattern in
`convert.py`) when `segno.make(...)`'s resulting QR version exceeds a
threshold, naming the row, so the operator can judge per-row whether a bulk/
graded row's QR is likely to scan poorly -- no change to what gets encoded or
printed.

Pro: reuses the pipeline's established per-row warning pattern (ponytail
rung 2: already in this codebase), zero risk to any existing label's
symbol, and directly answers the "silent as payload grows" driver without
guessing at a scan-reliability fix this ADR's own evidence cannot yet prove.
Con: does not fix anything -- a row that scans poorly still scans poorly; it
converts an invisible risk into a visible one, which only helps if the
operator can act on it (e.g. by trimming a field), and REQ-016's own history
shows a warning can still leave the underlying issue unaddressed for a long
time if nobody reads stderr.

### Option 4: Trim the payload for bulk/graded rows (drop a lower-priority field) so QR version does not grow with row complexity

Identify a field (e.g. `Platform`, `Vendor`) to omit from the QR payload
specifically when `Qty`/`Cert` pushes the row into a higher tier, keeping
version/module-count roughly constant across row types.

Pro: directly keeps physical module density stable regardless of row
complexity, the actual mechanism behind the driver.
Con: silently drops audit-relevant data (violates ADR-001's payload
completeness) for exactly the rows (bulk, graded) where provenance matters
most; needs a printed-sheet scan test to prove it actually helps (segno
version steps are not necessarily fine-grained enough for one field's
removal to matter), and introduces per-row-type field selection logic where
none exists today.

## Decision Outcome

**Rejected at Gate A (2026-07-23).** See Gate A Findings below: the cited
evidence (one weak-tier complaint from an architecturally-similar-but-
distinct tool, plus a generic Segno doc any user would encounter regardless
of demand) does not clear ponytail rung 1 -- it is unevidenced, not merely
unfelt locally, and the ADR's own concession documents that rather than
excusing it.

## Consequences

- No code change. `app/pipeline.py:58` keeps `segno.make(payload,
  error="M")` unconditionally.
- The underlying concern (module density rising with payload length at a
  fixed physical print size) is a real, verified property of QR encoding
  (Gate A confirmed this), but is NOT evidenced as live pain for 13pylabel
  or any genuinely comparable tool. Re-propose only if either a second,
  architecturally comparable tool's users report the same failure, or a
  13pylabel operator observes an actual decode failure on a printed sheet.
- Gate A also flagged a smaller accuracy defect worth carrying into any
  re-proposal: the "up to 12 conditional lines" LOCAL driver miscounted --
  4 of the 13 listed fields (Date, Owner, Set, In) are unconditional in
  `templates/qr_payload.txt`, so only 9 lines are actually conditional.

## Gate A Findings

VERDICT: CONFIRMED
file: /Users/dennislwm/fx-git-pull/13pylabel.wiki/decisions/adr-17-qr-scan-reliability-at-fixed-size.md
line: 26-53
category: ponytail-rung1-speculative
summary: The Decision Drivers do not clear ponytail rung 1 -- the cited demand evidence is a single weak-tier complaint from one architecturally-similar-but-distinct tool (whose own resolution abandoned software fixes entirely) plus a generic library doc recommending a setting that is universally true regardless of demand, not evidence convergent across multiple peer tools as this rubric requires to settle rung 1 affirmatively.
failure_scenario: Per this wiki's rubric, "a single weak-tier complaint plus a generic library doc is much thinner than convergent evidence across multiple peer tools" -- that is precisely this ADR's evidence base (one blabel GitHub issue + Segno's own generic ECC-boosting doc, which any Segno user would encounter regardless of whether QR-density problems exist). No second peer tool, no 13pylabel operator report, no printed-sheet scan failure is cited. The ADR's own paragraph concedes "the evidence above is thin... No 13pylabel user or this repo's own scan history has reported a decode failure" -- this concession does not rescue rung 1, it documents the failure of rung 1 directly: the need is unevidenced, not merely unfelt locally. Gate A should reject or send back for stronger (or admittedly absent) evidence rather than advance to Gate B on this basis.

VERDICT: PLAUSIBLE
file: /Users/dennislwm/fx-git-pull/13pylabel.wiki/decisions/adr-17-qr-scan-reliability-at-fixed-size.md
line: 13-14, 41-46
category: adr-format
summary: The "LOCAL (verified)" Decision Driver and the Context section both claim `templates/qr_payload.txt` renders "up to 12 conditional lines," then list 13 fields (Ref, Date, Owner, Platform, Vendor, Set, Type, Cert, Qty, Price, In, Out, url) -- four of which (Date, Owner, Set, In) are unconditional (no `{% if %}` guard) per the actual template.
failure_scenario: A reader trusts the "verified" label and takes the payload as having 12 conditional (variable) lines; in fact only 9 lines are conditional (Ref, Platform, Vendor, Type, Cert, Qty, Price, Out, url) and the count doesn't even match the 13 items listed. This is evidence explicitly tagged "LOCAL (verified)" in Decision Drivers, which this wiki's ADR-format rules hold to a verified-not-asserted standard; the miscount/mislabeling is a small but real accuracy defect in that verified bullet.

Cross-checks that held up (no findings): `app/pipeline.py:58` confirms `segno.make(payload, error="M")` exactly as cited; Implementation.md's Available Templates table confirms the 34mm (L7161) / 38.1mm (6572) QR image sizes cited in Context, correctly attributed per template; Option 3's claim that a version-threshold `[WARN]` would mirror `find_blank_derived_fields`'s existing pattern is accurate; the title is properly user-framed; frontmatter and all required ADR sections are present with 4 Considered Options; the general QR-encoding claim that raising error-correction level can force a larger QR version at a fixed data payload size is a real, verified property of QR encoding, not invented.
