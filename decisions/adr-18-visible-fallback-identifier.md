---
status: Rejected
date: 2026-07-28
deciders: dennislwm
---

# ADR-018: User Wants a Damaged or Occluded QR Code to Still Be Matched Back to the Correct Card by Eye

## Context and Problem Statement

Each label's `.info` block shows only descriptive text (`owner`, `set`, `type`) alongside the QR code. If the QR is damaged, smudged, occluded, or simply fails to scan, there is no unique visible fallback to look the card up by -- the descriptive text alone can collide across near-duplicate cards (same set, same type, different copy), and the pipeline's own unique identifier (`refid`, the audit-trail key per ADR-001) is currently rendered only inside the QR payload, never on the visible label surface.

## Decision Drivers

- https://github.com/grokability/snipe-it/issues/18280 -- convergent (established, actively-used asset-management project; reporter explicitly frames "Optional Asset Tag Text Beneath 1D Barcode" as "standard practice in most barcoding systems" for "visual confirmation" and "manual entry if the barcode is damaged")
- https://github.com/bcbnz/pylabels/issues/19 -- unanswered (peer label-generation library, open request to add a worked QR-label example, reflecting unmet demand for QR+human-text label patterns in the same tool category)
- `/Users/dennislwm/fx-git-pull/13pylabel/templates/avery_l7161_a4_18.html:52-53` and `avery_6572_letter_15.html:41` -- both `.info` blocks render only `card.owner`, `card.set`, `card.type`; `card.refid` (already carried on every card dict, per ADR-001) never appears in either template's visible print surface

## Considered Options

1. Add `card.refid` as one small visible text line in both Avery templates (e.g. `Ref: {{ card.refid }}`), reusing the field the pipeline already computes and already renders inside the QR payload -- template-only change, no new pipeline code
2. Also surface `card.serial_no` (Cert number) visibly for graded cards, in addition to `refid`
3. Do nothing; rely on the existing descriptive text (`owner`/`set`/`type`) as the only fallback when the QR fails

## Decision Outcome

Rejected at Gate A -- see Gate A Findings below.

## Consequences

None -- rejected before implementation.

## Gate A Findings

VERDICT: CONFIRMED
file: decisions/adr-18-visible-fallback-identifier.md
line: 15
category: ponytail-rung1-speculative
summary: The "convergent" evidence tag rests on a single GitHub issue's own unverified self-report ("standard practice in most barcoding systems"), not on independently confirmed behaviour across multiple peer tools, and the second citation (pylabels open example request) is only tangentially about the same need.
failure_scenario: Per this wiki's established Gate A precedent (ADR-017, CONFIRMED-rejected on 2026-07-23 for materially the same evidence shape), "convergent" requires the ADR author to have independently verified the same behaviour across multiple peer tools -- not to relabel a single reporter's own unverified claim inside one unresolved GitHub issue as if it were that verification. snkrdunk#18280 [sic: snipe-it#18280] is one open feature request whose "standard practice" framing is the reporter's own assertion, never checked by this ADR against any second actual barcoding/label tool. bcbnz/pylabels#19 is a request for a worked QR-label *example*, not a report of demand for visible-fallback text specifically -- citing it as evidence of "unmet demand for QR+human-text label patterns" stretches an unrelated ask into supporting evidence. Net evidence base: one single-source unverified claim (mislabeled convergent) + one weakly-relevant unanswered request + a local code citation (which only confirms current template state, not user demand). This is the same "one weak-tier complaint + one generic/tangential doc, no verified cross-tool convergence, no 13pylabel operator report" pattern ADR-017's Gate A finding rejected outright. A Gate B decider reading "convergent" here would reasonably believe stronger, independently-verified evidence exists than actually does.

VERDICT: PLAUSIBLE
file: decisions/adr-18-visible-fallback-identifier.md
line: 11
category: adr-format
summary: The claim "refid, the audit-trail key per ADR-001" misattributes refid's role to ADR-001, which never mentions `refid` anywhere.
failure_scenario: decisions/adr-01-audit-trail.md contains no occurrence of "refid" -- its audit trail is about CSV/PDF filename-and-snapshot lifecycle (curated `input/<table>.csv` + output PDF naming), not a per-row `refid` field. `refid` is in fact a mapped Coda "RefId" column (`mappings/pylabel-graded.json:5`), unrelated to ADR-001's decision. Per CLAUDE.md's ADR-format rule, this citation should be corrected or dropped -- it is a small but real inaccuracy in an otherwise-verifiable claim (the underlying fact that `card.refid` is present on every card dict and rendered only inside the QR payload IS independently verified against `app/pipeline.py:47`, `mappings/pylabel-graded.json:5`, and `templates/qr_payload.txt:1`).

Findings that held up (no defect): Option 1 is genuinely template-only -- `card.refid` is confirmed present on every card dict at render time via the mapping's `RefId -> refid` column rename and already read in `app/pipeline.py:47`'s error path and `templates/qr_payload.txt:1`, so no new pipeline plumbing is needed, consistent with ponytail rung 2 (reuse an existing field). The two template line citations (`avery_l7161_a4_18.html:52-53`, `avery_6572_letter_15.html:41`) are accurate -- both render only owner/set/type today. Title is user-framed ("User Wants..."), not implementation-framed. Three Considered Options given (>=2 required), with a real do-nothing alternative and a distinct scope-creep alternative (serial_no). No overlap or conflict found with Rejected ADR-012 (long-text readability/truncation), ADR-013 (Camera-app link-actionability), or ADR-017 (QR scan-density reliability) -- all three address different mechanisms than a human-readable fallback identifier line. Layout/truncation risk under REQ-008/REQ-020 (adding a third visible line) is real but correctly left as a GATE C/implementation concern, not a Gate A blocker.
