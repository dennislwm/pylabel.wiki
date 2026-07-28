---
status: Rejected
date: 2026-07-28
deciders: dennislwm
---

# ADR-020: User Wants Non-Latin-Script Card Text to Render Correctly on the Printed Label, Not as Blank Boxes

## Context and Problem Statement

Neither shipped Avery template (`templates/avery_l7161_a4_18.html`, `avery_6572_letter_15.html`) declares a `font-family`; both `.info` blocks fall back to whatever default font WeasyPrint's font stack resolves to. `Pipfile.lock` pins `weasyprint==69.0`, the exact rendering engine both cited reports below describe failing to render non-Latin glyphs without an explicit font declaration. `owner`/`set`/`type` are ordinary CSV-sourced fields with no restriction to Latin script -- the project's Coda source already ingests non-Latin text (`input/ledger.csv:3` carries a Japanese `vendor` value, `レモン (TradeOut $638)`), and 13pylabel's stated direction is other people who may catalog collectibles by native-language name. Today that live Japanese text reaches only the QR payload (font-independent, since QR encodes raw UTF-8 bytes into pixels), not yet the visible `.info` block -- but nothing in the templates prevents `owner`/`set`/`type` from carrying the same text, at which point it would render as blank boxes with no font declared to draw it.

## Decision Drivers

- https://github.com/Kozea/WeasyPrint/issues/435 -- complaint (WeasyPrint, 13pylabel's own pinned rendering engine, renders Japanese/non-ASCII text as boxes; workaround required a Pango >=1.38 upgrade)
- https://github.com/Kozea/WeasyPrint/issues/1844 -- convergent (independent report, same engine: Japanese text via an explicitly-declared `@font-face` still fails to render correctly in some PDF viewers, while other HTML-to-PDF tools using explicit font embedding render the same text fine -- confirms the failure mode is WeasyPrint's font handling generally, not one isolated report)
- `templates/avery_6572_letter_15.html` and `avery_l7161_a4_18.html` -- neither declares any `font-family`/`@font-face` rule (confirmed: grepping both files for "font" returns only `font-size` declarations)
- `input/ledger.csv:3` -- confirmed live non-Latin text (`vendor` column) already flows through the pipeline from its Japanese-market source (SnkrDunk)

## Considered Options

1. Declare an explicit `font-family` stack in both templates' `.info` rule, naming a font known to carry CJK coverage (e.g. a system Noto Sans CJK font, if present on the printing machine) as a fallback after the current default -- template-only CSS change, no new dependency.
2. Embed a CJK-capable font file via `@font-face` with a `data:` URI in both templates, guaranteeing rendering regardless of what fonts are installed on the machine running the pipeline -- consistent with ADR-003's self-contained-PDF precedent, at the cost of a larger template file and one bundled font asset.
3. Do nothing; rely on whatever font WeasyPrint's default stack happens to resolve to on the machine running the pipeline (status quo -- works today only because no non-Latin text currently reaches the visible `.info` block).

## Decision Outcome

Rejected at Gate A -- see Gate A Findings below.

## Consequences

None -- rejected before implementation.

## Gate A Findings

VERDICT: CONFIRMED
file: decisions/adr-20-non-latin-label-font.md
line: 11
category: ponytail-overbuild
summary: The ADR's trigger condition -- non-Latin script reaching the visible owner/set/type fields -- has zero evidence anywhere in the live data or pipeline design, unlike ADR-010's vendor-in-QR case which had 211 live rows of the exact failure condition.
failure_scenario: Checked all live/sample data: `input/ledger.csv` (owner "DL"/"BG", set "JP SM11 Miracle Twin"/"JP SV Promo" -- romanized, not Japanese script), `input/cards.csv` (all-ASCII, and Implementation.md:207 explicitly notes "No Japanese products"), and `input/pylabel-graded.csv` (header only, no data rows). `mappings/lookups.json`'s `non_english_prefixes` ("JP ", "KR ") and every keyed Set name (e.g. "JP SM11 Miracle Twin") are Latin-alphabet transliterations by construction -- the pipeline's whole Japanese-market routing (REQ-003, SnkrDunk lookup) operates on romanized set/type identifiers, never actual non-Latin glyphs. The only live non-Latin text found anywhere (`input/ledger.csv:3`, `vendor` = "レモン (TradeOut $638)") is confirmed by `templates/qr_payload.txt:5` to reach only the QR payload, and `templates/avery_l7161_a4_18.html:52-53` confirms the `.info` block renders only `card.owner`, `card.set`, `card.type` -- never `vendor`. The ADR's Decision Driver "13pylabel's stated direction is other people who may catalog collectibles by native-language name" is asserted with no citation to any REQ, user report, or peer-tool convergence establishing that demand -- it is the author's own speculation about future input, not evidenced current pain, and is structurally different from ADR-010 which had a live reproducing case before Gate B even ran. The two WeasyPrint GitHub issues establish the underlying rendering defect is real but do not establish that a user has ever, or will ever, put actual non-Latin script into owner/set/type given every existing onboarding path romanizes it.

VERDICT: PLAUSIBLE
file: decisions/adr-20-non-latin-label-font.md
line: 16
category: adr-format
summary: The characterization of GitHub issue #1844 as "convergent... confirms the failure mode is WeasyPrint's font handling generally" could not be independently re-verified by the Gate A subagent (no fetch tool available), so the claim was taken on the ADR's word rather than confirmed per this wiki's rule that cited-code/site claims must be verified before being written into Decision Drivers.
failure_scenario: If #1844 actually describes a Pango-version bug already fixed upstream, or a PDF-viewer-side rendering quirk unrelated to font-family declaration, the "convergent" framing overstates independent corroboration for issue #435 and the Decision Drivers section rests on one verified report plus one uninspected one, not two.

Everything else checked out: no font-family declared in either template, title is user-framed, three Considered Options are genuinely distinct, and no direct conflict with ADR-010 (QR byte-encoding), ADR-012 (line-length truncation), or ADR-003 (self-contained-PDF precedent for Option 2's embedding approach).
