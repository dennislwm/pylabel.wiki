---
status: Rejected
date: 2026-07-22
deciders: dennislwm
---

# User Wants QR Codes to Decode Correctly on Any Scanner, Including Rows With Japanese Vendor Names

## Context and Problem Statement

A label's QR code is only useful if the scanner in the user's hand renders the
same text the pipeline encoded. Today the character encoding of each payload is
chosen implicitly, per row, and is never declared inside the QR code itself.

`app/pipeline.py:56` calls `segno.make(payload, error="M")` with neither
`encoding=` nor `eci=`. Segno's own documentation for that call (verified in
`segno/__init__.py`, where the signature carries `eci=False`) states that the
implementation "tries to use the standard conform ISO/IEC 8859-1 encoding and if
it does not fit, it will use UTF-8", and that "no ECI mode indicator is inserted
by default". The consequence is that an all-ASCII row is encoded Latin-1 while a
row whose text does not fit Latin-1 is encoded as bare UTF-8 bytes carrying no
declaration of that fact, and nothing in the pipeline reports which happened.

This is reachable with live data, not hypothetical. `templates/qr_payload.txt:5`
emits `Vendor: {{ vendor }}`, and both mappings
(`mappings/trackmycollection_pylabel_ledger.json:9`,
`mappings/pylabel-graded.json:9`) map the free-text Coda `Vendor` column into it.
The live export at `../13coda-cli/app/output/ledger_live.csv` has 211 lines
containing non-ASCII, all in `Vendor`, e.g. `紅葉@プロフにお値引き情報あり Lvl8`.
Those rows encode as undeclared UTF-8.

Undeclared UTF-8 is a documented interoperability failure, not a theoretical
one: a reader cannot know the bytes are UTF-8 and must guess, and readers
disagree. The mitigation the standard provides is the ECI designator 000026,
which tells the reader the bytes are UTF-8.

The tension is that turning ECI on is not free. Segno disables it by default
precisely because, in its words, "a lot of QR code readers do not support the
ECI mode" -- so declaring the encoding can break readers that today happen to
guess right. Every option below is a one-line change (verified:
`segno/encoder.py:299` writes the ECI header only when `is_eci and mode ==
MODE_BYTE and segment.encoding != DEFAULT_BYTE_ENCODING`, so the options differ
only by kwargs). What makes this a decision is not implementation cost but that
the trade-off is between two populations of scanner, and the pipeline cannot
test the user's.

Evidence:

- https://github.com/juliansteenbakker/mobile_scanner/issues/1679 -- open issue:
  a UTF-8 byte-mode QR without ECI returns mojibake / U+FFFD on Web and Linux
  while Android decodes the same code correctly.
- https://www.barcodefaq.com/2d/eci/ -- the published fix shape: insert ECI
  designator 000026 so the reader is told the bytes are UTF-8 rather than
  guessing ISO-8859-1.
- https://www.bardecode.com/en1/qr-codes-and-utf-8-encoding/ -- states plainly
  that a reader cannot know data is UTF-8 without ECI and must heuristically
  guess; gives the `C3 A6` collision example.
- https://supportcommunity.zebra.com/s/article/000022879 -- a hardware
  label-printer vendor documents a dedicated procedure for getting UTF-8
  Japanese into a printed QR, i.e. the problem is treated as real in the
  adjacent commercial tooling.

## Decision Drivers

- A scanned label that shows mojibake is indistinguishable from a mis-encoded
  one; the user cannot tell whether the pipeline or their scanner is at fault.
- The failure is silent at generation time. The sheet prints fine and the defect
  surfaces only at the point of use, potentially after the stock is consumed.
- The encoding currently varies per row, so two labels from the same run can
  behave differently in the same scanner.
- Segno's own maintainers report that ECI support in readers is uneven, so the
  fix carries its own compatibility risk.
- 13pylabel is being matured for other people, whose scanners are unknown. The
  current implicit behaviour is tuned to nobody in particular.

## Considered Options

### Option 1: Leave the encoding implicit (status quo)

Change nothing. Rows fit in Latin-1 encode as Latin-1; rows that do not encode
as undeclared UTF-8.

Pro: no compatibility risk introduced, and the Android-class readers that guess
UTF-8 correctly keep working. Con: the failure documented in the evidence above
remains live for every Japanese-vendor row, is invisible until scan time, and is
not even reported to the user.

### Option 2: Declare UTF-8 unconditionally (`encoding="utf-8", eci=True`)

Force every payload to UTF-8 and emit the ECI 000026 designator on every code.

Pro: one behaviour for every row, standards-conformant, and the mojibake class
of failure is closed. Con: by segno's own documentation this may break readers
without ECI support -- including, potentially, readers that handle the current
codes fine. It also slightly increases symbol density on rows that previously
fit Latin-1.

### Option 3: Declare UTF-8 only when the payload needs it

Encode Latin-1 where the payload fits and switch to UTF-8 with ECI only where it
does not -- i.e. keep segno's existing switch point but declare the result.

Pro: ASCII rows are byte-identical to today, so no regression is possible for
the majority of labels; only the rows that are currently broken change. Con: the
per-row encoding variance the drivers object to is preserved, and the ECI-reader
risk still lands on exactly the Japanese rows, which are the ones the user most
needs to scan.

### Option 4: Keep encoding implicit but transliterate the payload to ASCII

Strip or romanize non-Latin-1 vendor text before it reaches the QR.

Pro: no encoding question arises at all and every reader works. Con: it destroys
data the audit trail exists to preserve (ADR-001), and a romanized Japanese
vendor name is not reliably reversible back to the seller.

### Option 5: Change no encoding; warn when a row leaves Latin-1

Keep the status quo bytes exactly, but detect the switch and report it -- try
`payload.encode("latin-1")` and print a `[WARN]` naming the row when it fails,
alongside the existing blank-derived-field warnings.

Pro: zero reader-compatibility risk, zero byte change for every existing label,
and it is the only option that answers the "silent at generation time" driver;
it also reuses the pipeline's established habit of warning per row rather than
failing. Con: it does not fix anything -- the affected rows still carry
undeclared UTF-8 and still scan as mojibake on the readers cited above. It
converts an invisible defect into a visible one, which may be enough if the user
can act on the warning by editing the vendor name, and is not if they cannot.

## Decision Outcome

**Rejected at Gate B (2026-07-22): the failure this ADR exists to fix did not
reproduce under a direct test.**

The ADR was written from published evidence, not from an observed failure here.
A controlled test was then run. `input/enctest.csv` (scratch, since deleted)
carried two rows identical in every field except `vendor` -- one ASCII
(`Buyandship Lvl5`), one Japanese (`ラッシュガード Lvl5`, taken verbatim from
`../13coda-cli/app/output/ledger_live.csv`) -- rendered to one L7161 sheet so
both QRs shared a symbol size, template and render path.

Result: a dedicated QR reader app decoded **both** labels correctly, Japanese
text included. The iPhone Camera app decoded **neither**, reporting "no usable
data found" for the ASCII row as well.

The ASCII row is the control, and it failed identically. Whatever the Camera app
is refusing, it is not the encoding -- an all-ASCII payload is byte-identical
under Latin-1 and UTF-8 and raises no ECI question at all. Why the Camera app refuses both is NOT established. The leading hypothesis is
that iOS Camera surfaces only payloads it recognises as actionable data types
(Apple's own documentation describes it as previewing "where it leads" -- URL,
app, coupon, ticket) and that a plain multi-line text payload is not actionable,
while a QR reader app applies no such filter. This is UNVERIFIED: a web search
of Apple's documentation, its developer forums and its community threads found
no statement of the rule either way, and the many "no usable data found" reports
resolve to no documented cause. Two other candidates remain open -- on-screen
scan quality, and Apple's decoder silently rejecting something about the symbol
(it regressed on Shift_JIS in iOS 17.1, detecting the code but failing to decode
it, with no error and no Apple reply:
https://developer.apple.com/forums/thread/741228).

What the test DOES establish is narrower and sufficient for this ADR: the
failure is not encoding-dependent, because the ASCII control failed identically.
Diagnosing it further belongs to the separate payload-shape decision, not here.

No mojibake was observed on any reader, so every option here was answering a
question the data does not ask:

- Options 2 and 3 (declare UTF-8 via ECI) would trade a real, if uneven, reader
  compatibility risk against a failure with no local instance.
- Option 4 (transliterate) would destroy audit data to fix nothing.
- Option 5 (warn on leaving Latin-1) would emit a warning on all 211 non-ASCII
  rows describing a condition that has harmed no scan. A warning nobody can act
  on is trained-away noise, and it would sit next to the blank-derived-field
  warnings that do mean something.

Option 1 (leave the encoding implicit) stands, by evidence rather than by
default.

This rejection is scoped to the evidence, not to the physics. Segno still emits
undeclared UTF-8 on those 211 rows and the cited interoperability reports remain
real. Re-open this if a reader is ever observed rendering mojibake from a
13pylabel label -- at that point there is a reproducing case, and Option 3
(declare only where needed) is the natural starting point, since the rows that
work today provably cannot regress under it.

## Consequences

- No code change. `app/pipeline.py:56` keeps `segno.make(payload, error="M")`.
- The 211 Japanese-vendor rows continue to encode as undeclared UTF-8. Accepted
  knowingly: no reader available here misreads them.
- The Rejected record is what prevents this being re-proposed from the same
  published evidence on a later loop run. The reproducing case named above is
  the only thing that should reopen it.
- The iPhone Camera finding is NOT retired by this rejection. It is a separate,
  live pain point and is expected to surface as its own ADR. That ADR must
  establish WHY the Camera app refuses these codes before choosing a fix -- the
  cause above is a hypothesis, and two of the candidate fixes (reshaping the
  payload around a URL) are worthless if the real cause turns out to be scan
  quality or a decoder quirk. Cheapest unexplored lead first: iOS Live Text on a
  photo of the label is the documented route to plain-text QR content and costs
  nothing to try.
