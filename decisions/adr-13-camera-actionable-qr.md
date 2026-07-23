---
status: Rejected
date: 2026-07-23
deciders: dennislwm
---

# ADR-013: User Wants a Printed Label's QR Code to Open Directly in a Stock Phone Camera App

## Context and Problem Statement

A label's QR code is only as useful as what happens when a user points their
everyday phone camera at it. Today `templates/qr_payload.txt` emits a
multi-line key-value payload with `url` last (`{% if url %}{{ url }}{% endif
%}` on line 13). REQ-016 (Rejected, disproven 2026-07-22) already established
on a printed sheet that this is not scannable *as a link* by iOS's native
Camera app: text-only and url-last payloads both report "no usable data
found", and moving `url` to the front does not fix it either -- iOS treats the
whole payload as one URL and percent-encodes everything after the scheme,
producing a working link that 404s with no visible key-value text. A dedicated
QR-reader app reads every variant correctly, which is why this was invisible
until someone tried the stock Camera app.

ADR-010 (Rejected, same date) hit the identical wall from the UTF-8-encoding
angle: its ASCII control row also failed on Camera, proving the failure is not
encoding-dependent. Its Consequences section explicitly flagged this as a
separate, live pain point expected to surface as its own ADR, and required
that ADR to establish *why* Camera refuses these codes before picking a fix --
naming iOS Live Text on a photo of the label as "the cheapest unexplored
lead first: costs nothing to try."

Evidence this is a general pain, not a local one:

- https://developer.apple.com/forums/thread/98406 -- unanswered (2018): iOS
  Camera treats a QR payload lacking an explicit `http://`/`https://` scheme
  as inert plain text; third-party scanners auto-linkify the same code.
- https://github.com/kamilkabir9/LDrop/issues/2 -- unanswered: QR codes from
  that tool fail to scan on iOS with "No usable data" in native Camera.
- https://discussions.apple.com/thread/252433019 ,
  https://discussions.apple.com/thread/252912155 ,
  https://discussions.apple.com/thread/253625101 -- convergent: independent
  Apple Community threads reporting the identical "No usable data found"
  error for QR content not recognized as an actionable type (URL/vCard/etc),
  none resolved by Apple staff beyond generic troubleshooting.
- https://umatechnology.org/3-ways-to-fix-cant-scan-qr-codes-with-iphone-ipad-camera/
  -- workaround (weakest tier): prefix content with `https://` so Camera
  treats it as a link. This is exactly what REQ-016 tried and had to revert,
  since it swallows the rest of the payload into the URL.

## Decision Drivers

- The pipeline is being matured for other people (per this wiki's project
  context), whose phones carry only the stock Camera app, not a dedicated QR
  reader -- REQ-016's fix-tried-and-reverted history shows this population is
  not hypothetical.
- WHY Camera refuses these codes is unestablished. REQ-016's leading
  hypothesis is that Camera previews only payloads it recognizes as an
  actionable type (URL, vCard, coupon, ticket), but this is unverified: no
  Apple documentation states the rule either way.
- Any fix that reshapes the payload around a URL is unproven, per ADR-010's
  Consequences: REQ-016 already falsified the specific url-first reshape
  (percent-encoding swallows the rest of the payload into a 404 link).
- A dedicated QR-reader app already reads every payload variant correctly
  today -- the gap is Camera-app convenience, not a hard scan failure.
- 34mm label symbols do not have room for a second, url-only QR code
  alongside the existing one (established in REQ-016's investigation).

## Considered Options

### Option 1: Do nothing; document the limitation

Leave `templates/qr_payload.txt` as-is. Record in `Conventions.md` that
printed labels require a dedicated QR-reader app, not the stock Camera app,
and why (REQ-016's finding).

Pro: zero risk, zero cost, and matches the current evidence that no reshape
of the payload has fixed this without destroying data (audit payload) or
breaking (percent-encoded 404). Directs the user cost to a one-time app
install, not a per-scan failure.
Con: does not solve the user's actual want -- open the label with whatever
camera app they already have.

### Option 2: Ship a second, url-only QR code alongside the data QR

Add a second, smaller QR symbol encoding only `url` (or omit it if the row has
none), leaving the existing multi-line QR unchanged.

Pro: Camera opens the second QR as a real link, no percent-encoding trap,
and the first QR's audit payload (ADR-001) is untouched.
Con: REQ-016 already established 34mm labels have no room for a second
symbol; this option requires a larger label stock or a smaller existing QR,
which is a label-layout change with its own printer/Avery-stock
implications, not a template tweak.

### Option 3: Investigate root cause with iOS Live Text before choosing a fix

Per ADR-010's Consequences, test whether the iOS Photos app's Live Text
feature (photograph the label, let Live Text OCR the plain multi-line text)
gives users the actionable-text experience they want, with zero pipeline
change.

Pro: costs nothing to try, requires no code or template change, and directly
answers whether the user's real want ("act on the label content without a
dedicated app") is already satisfied by an iOS feature most target users
already have.
Con: does not fix the QR-scan experience itself (Camera still reports "no
usable data" on the code); relies on the user knowing to use Live Text
instead of Camera's QR scanner, which is not discoverable without being
told; iOS-only, no equivalent verified for Android.

## Decision Outcome

**Rejected at Gate A (2026-07-23).** See Gate A Findings below: the ADR
deferred a zero-cost root-cause test (iOS Live Text) to Gate B as an
"Option" instead of running it before writing the ADR, so no option here can
yet be chosen on evidence.

## Consequences

Rejected at Gate A (2026-07-23): the ADR skipped a free root-cause test its
own Context required, then presented that untested option as an
Option pending a human Gate B call instead of running it first.

## Gate A Findings

VERDICT: CONFIRMED
file: decisions/adr-13-camera-actionable-qr.md
line: 94
category: adr-format / ponytail-overbuild
summary: The ADR frames the free, zero-cost Live Text investigation as one of three co-equal Options pending a Gate B decision, instead of actually running it before writing the ADR, even though the ADR's own Context (lines 26-29, quoting ADR-010's Consequences verbatim) states this investigation "costs nothing to try" and that the follow-up ADR "must establish WHY the Camera app refuses these codes before choosing a fix."
failure_scenario: ADR-013 reaches Gate B with Decision Drivers still stating "WHY Camera refuses these codes is unestablished" (line 55) and Decision Outcome "Not yet decided -- pending GATE B" (line 112). A decider now has to choose among Options 1/2/3 without the one fact (root cause) ADR-010 said was a prerequisite to choosing correctly -- exactly the failure mode ADR-010 warned about: "two of the candidate fixes (reshaping the payload around a URL) are worthless if the real cause turns out to be scan quality or a decoder quirk" (adr-10-qr-encoding-declaration.md:198-199). Running the Live Text test (rung 4, native platform feature, zero code) is strictly cheaper than convening Gate B on an unresolved root cause, and should have been done first, with its result folded into this ADR's Context/Decision Drivers rather than deferred as an "Option."

VERDICT: PLAUSIBLE
file: decisions/adr-13-camera-actionable-qr.md
line: 49
category: adr-format
summary: Decision Drivers (lines 49-65) restate REQ-016/ADR-010 findings in prose but do not carry the cited evidence's URLs or their one-line "shape" (unanswered/convergent/workaround tier) into the Decision Drivers section itself -- that classification only appears under Context's "Evidence" bullet list (lines 33-47).
failure_scenario: A future reader auditing only Decision Drivers (the section CLAUDE.md's ADR-format treats as carrying the justification) cannot tell, without cross-referencing Context, which driver rests on convergent evidence (three independent Apple Community threads) versus a single unanswered 2018 forum post -- weakening the driver-to-evidence traceability the rubric expects, though this mirrors ADR-010's own precedent (also Evidence-in-Context, not in Drivers), so it may be this wiki's established convention rather than a defect unique to this ADR.
