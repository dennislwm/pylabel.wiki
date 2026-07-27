<!-- Launch ritual: session /model opus, /effort low before /loop.
     The verifier subagent pins its own model + effort in its .md.

     Bare `/loop` runs this file. Any prompt argument makes /loop ignore it
     entirely, so to supply your own candidates the prompt has to point back:

       /loop follow .claude/loop.md, but use these candidate pain points
       instead of spawning pain-discovery: <candidates>
     -->

# Loop: close one unit of work per attempt for 13pylabel -- a decision proposed
# as an ADR, else a confirmed mapping/lookup defect fixed

13pylabel is being matured into a tool other people can use, so pain reported by
people generating labels, barcodes and sheet-fed PDFs is real demand evidence.
The pipeline's own bug list is maintenance, not direction.

Code: ../13pylabel. Authoritative: `Implementation.md`, `Conventions.md`,
`Requirements.md`.

## Bash discipline (read this before running anything)
ONE command per Bash call. No `cd`, no `&&`, no `||`, no `;`, no pipe, no
`$(...)`, no `2>/dev/null`. Any of those makes the call prompt for approval
however ordinary the programs in it are, and `2>/dev/null` additionally hides
the error that explains the failure.

CROSSING INTO ../13pylabel CHANGES NOTHING. Use `git -C <absolute path>` and
absolute paths, never `cd`. For git, ONE verb per Bash call -- never string
`status`, `log` and `diff` together.

NEVER edit with `sed -i`. Use the Edit tool. A blind in-place regex rewrites
every match at once with no diff; one such call elsewhere widened a fix across
a whole file and cost three more calls to undo, the last computing line ranges
from a file the earlier two had already rewritten.

NEVER write files from Bash (`cat >>`, `>`, `tee`) -- `Edit(**)` does not gate
writes, so each one prompts and lands unreviewed text with no diff. Read with
the Read tool, not `cat`/`tail`/`head`, for the same reason.

Dependency source is at
/Users/dennislwm/.local/share/virtualenvs/13pylabel-Cwm-epru/lib/python3.10/site-packages/
Read it with the Read tool. Do not derive the path with `pipenv --venv`.

To run tests, use exactly this single command -- no `cd`, no pipe:

    PIPENV_PIPFILE=/Users/dennislwm/fx-git-pull/13pylabel/Pipfile PYTHONPATH=/Users/dennislwm/fx-git-pull/13pylabel pipenv run pytest --rootdir /Users/dennislwm/fx-git-pull/13pylabel /Users/dennislwm/fx-git-pull/13pylabel/tests/ -q

Append `-k <expr>` to narrow to one test. `PIPENV_PIPFILE` is what replaces the
`cd` -- pipenv resolves the virtualenv from the Pipfile it is pointed at, not
from `--rootdir`. Omitting it creates a stray virtualenv in the wrong project
and the run fails with "pytest could not be found".

`check-table`/`check-url` re-export internally. When one of them needs a fresh
export, use the project's own Makefile target as ONE command -- never
reconstruct the export by hand:

    make -C /Users/dennislwm/fx-git-pull/13pylabel stage-<table>

The recipe chains `cd ../13coda-cli/app && pipenv run python coda.py
export-table` internally, but that chain is inside make, so nothing prompts.
NOTE this target writes `input/<table-slug>.csv`, while `check-table` step 2
requires a TEMP file. Restore afterwards as a separate command:
`git -C /Users/dennislwm/fx-git-pull/13pylabel checkout input/`.

Running this export on its own is NOT discovery. Its row count is not a finding
and not a stop reason -- see step 1.

## Setup (idempotent, safe to repeat each wake)
THE TWO REPOS USE DIFFERENT BRANCHES. This is deliberate.

- ../13pylabel (code): work on claude/label-loop. Run
  `git -C /Users/dennislwm/fx-git-pull/13pylabel checkout claude/label-loop` as
  its own command; only if that fails because the branch does not exist, run
  the same command with `-b` as a second, separate command. Never join them
  with `||` or `;`. Automated code edits stay off main until a human merges.
- this wiki (docs + loop config): commit straight to master. No work branch.
  Every write here is a reviewed artifact -- a REQ row, an ADR, a config
  change -- not generated code, so a branch protects nothing and would force
  every config fix through a merge-forward.

## Each iteration (one unit of work)
0. BEFORE dispatch: if any ADR is status Proposed, print its title, its
   Considered Options and the trade-off awaiting a call. Then dispatch as
   normal -- printing is not a unit of work and never consumes the tick.
   Proposed means GATE B is INCOMPLETE, not resolved. An unprinted Proposed ADR
   is invisible to dispatch forever while silently excluding its problem space
   from every future discovery.

   Dispatch -- do exactly ONE of these, in order. Fix what is known before
   hunting for more.
   a. Any ADR with status Approved -> implement it (step 5), lowest number
      first.
   b. Else any Open LOOP-SURFACED REQ -> fix it (step 7). Loop-surfaced means
      its Notes carry a confirming rung from check-table/check-url or a defect
      gate verdict. Skip any whose Notes say `blocked:`. Take the LAZIEST first
      -- fewest lines and files changed, not the oldest.
      A pre-loop backlog REQ is NEVER loop-surfaced, whatever evidence it
      carries -- provenance, not evidence quality, is what bars it, or any
      backlog item becomes eligible simply by being annotated later. The
      operator hands one over by adding `loop: take` to its Notes; treat that
      marker, and nothing else, as the trigger. Never hand-write a gate verdict
      the gate did not issue.
   c. Else -> discover (step 1), UNLESS a decision record is already parked as
      Proposed. Never manufacture a second decision while the first awaits a
      call: each Proposed ADR excludes its problem space from future discovery,
      so an unanswered queue silently narrows the search space. Parked decision
      and nothing at (b)? Self-stop, print
      "decision parked: <title> awaits GATE B".

1. Discover ONE decision candidate. Check `.claude/loop-inbox.md` FIRST.
   Missing or empty -> fall through to the normal source below, same as any
   other tick. This is a human drop box for one ephemeral idea, instruction,
   or research note -- not a queue, holds at most one pending note. ALWAYS
   truncate it to empty (never delete) immediately after reading, whichever
   shape below, so a second tick can never consume it again.

   Non-empty content is one of two shapes, by a `RESEARCH:` prefix on its
   first line (reusing this loop's own `blocked:`/`loop: take` bare-marker
   convention):
   - No `RESEARCH:` prefix -> a finished candidate. Content IS this tick's
     candidate verbatim -- skip `pain-discovery` entirely, proceed straight
     to whichever gate it still needs (a fully-drafted ADR dropped here with
     an instruction naming the gate skips step 1-2 outright).
   - `RESEARCH:` prefix -> a brief, not a finished candidate. Spawn
     `pain-discovery` as normal, substituting this brief for its own source
     ladder/ranking step; its eligibility gate still applies unchanged. A
     NOTHING verdict ends the tick same as any other NOTHING.

   Otherwise: spawn the `pain-discovery` subagent. It owns the search, the
   source ladder, the eligibility gate and the ranking; do not duplicate them
   here. If candidates were supplied at invocation, pass them through to it.

   DECISION SOURCE (primary): other people's pain with comparable label/QR/PDF
   tools. FALLBACK 1: upstream 13coda-cli -- its wiki's Requirements.md,
   Deferred.md and decisions/, plus the SHAPE of exported data against
   mappings/*.json. FALLBACK 2: ../20playradar.wiki blips, reframed from
   solution into the problem they would solve here, judged by GATE A.

   NOT a decision source: check-table, check-url (defect diagnostics only), and
   the pre-loop REQ backlog.

   - Returns NOTHING -> self-stop, print "no candidate: nothing to do".
   - Returns a CANDIDATE -> put every entry in its DEFECTS list through the
     DEFECT GATE below first, then carry CANDIDATE, EVIDENCE, LOCAL and SOURCE
     into step 2.

   An empty print queue is NOT a stop condition. Zero exported rows silences
   check-table/check-url only; the decision sources above do not read row
   counts. A tick that finds zero rows continues to step 2 with its candidate.

   DEFECT GATE (spawn `label-verifier` with the DEFECT rubric -- NOT the ADR
   rubric. A defect is VERIFIED, never decided, so it has no human gate):
   `check-table`/`check-url` (this wiki's CLAUDE.md) ARE the gate
   for pipeline defects -- do not write a second one. Their ladders end in
   "unverified, never silently assume correct" and they never write files, so a
   finding they CONFIRMED is already verified against live data. For a defect
   reported by pain-discovery with a file:line trace, apply three checks: the
   trace verifies against the code; nothing sanctions the behaviour or forbids
   the obvious fix; not already covered by a REQ.
     - CONFIRMED -> append a REQ row (status Open) naming the affected table and
       rows or the file:line, the proposed fix, and WHICH RUNG confirmed it.
     - "unverified" / "no plausible URL exists" / DISCARD -> NOT a defect.
       Record the row as Rejected with that reason; do NOT delete it, or the
       same non-finding is re-filed next run.
     - REFRAME -> correct the framing, then record.
   - Never treat a pre-existing backlog REQ as a discovery candidate.
   - EXIT: recording a defect does NOT end the iteration. The candidate still
     carries into step 2; dispatch picks the defect up at (b) on a later tick.
     The tick ends at steps 2-4 or step 7.

2. Propose: write decisions/adr-NN-*.md, status Proposed. Problem Statement =
   the pain point, citing the evidence URLs so the human can check them at
   GATE B; user-perspective title; >= 2 Considered Options. Register in
   `Decisions.md`.
   Decision Drivers must carry `pain-discovery`'s EVIDENCE block VERBATIM -- one
   line per url with its shape (workaround|convergent|unanswered|complaint). A
   driver GATE A cannot check reads as unevidenced, and unevidenced is what
   ponytail's rung 1 discards.

3. GATE A (ponytail, automated): spawn the `label-verifier` subagent on the
   Proposed ADR. Rubric = ponytail + ADR-format rules.
   - CONFIRMED -> set the ADR's status to Rejected, append the findings
     VERBATIM under a `## Gate A Findings` heading, leave it registered in
     `Decisions.md`, then STOP. Do NOT erase it: the Rejected record is what
     stops the same idea being re-proposed on a later run, and for a radar-
     sourced candidate it is what retires that blip permanently.
   - PLAUSIBLE -> revise once.
   - Pass -> proceed.

4. GATE B (human): print the ADR's title, its Considered Options and the
   trade-off, then park it as Proposed and continue. Do NOT branch on whether a
   human is present -- there is no signal for that, and guessing wrong costs a
   decision the operator was sitting there ready to make. A present operator
   answers from what was printed; an absent one loses nothing, since step 0
   reprints it every tick until it is decided. The decision arrives as an ADR
   status edit.
   - Accept -> status Approved; proceed to implement.
   - Edit -> apply the changes; re-run GATE A; pass -> Approved.
   - Defer -> add a `Deferred.md` entry with an "Add when" trigger and erase
     the ADR; the deferral entry is the record.
   - Reject -> status Rejected, ADR kept as the decision record.
   - Hold -> stays Proposed, but add a `Held: <reason>` line to the ADR. For
     "right decision, wrong timing" -- agrees with the mechanism but isn't
     ready yet, and none of Accept/Reject/Defer fit. Does NOT block dispatch
     rung (c) -- unlike a bare unanswered Proposed record, a Held one has
     been answered, just not with a green light.
   - No answer -> stays Proposed; never auto-implemented. DOES block
     dispatch rung (c) until answered.
   Whichever outcome above, state one of: `ScheduleWakeup: re-armed` (the
   record was answered after the loop had already self-stopped waiting on
   it -- an answer is new work the moment it lands, re-arm now rather than
   wait for the next scheduled wake) / `ScheduleWakeup: already armed, no
   action needed` / `ScheduleWakeup: N/A -- answered inside a scheduled
   tick`.
   Commit after Accept, and ALSO commit a Rejected ADR with its findings.

5. Implement (only an Approved ADR from this loop's gates) on
   claude/label-loop.

6. GATE C (automated): spawn `label-verifier` on the diff. Rubric = ponytail +
   the test command above + `check-scaffold`. CONFIRMED -> leave the ADR
   Approved, STOP and surface the findings. PLAUSIBLE -> fix once. Pass -> flip
   the ADR to Accepted and update `Decisions.md`.

7. Fix a defect REQ. Reached only from dispatch (0b). One REQ per iteration.
   BEFORE touching code apply the DECISION TEST: if you can name a second
   plausible approach, STOP -- this is a decision, not a defect. Mark the REQ
   `blocked: is a decision, not a defect -- <the approaches you named>` and end
   the iteration. Dispatch skips blocked REQs, so the queue cannot livelock on
   an item that fails the same test every tick. A human reading the named
   approaches can reopen it as an ADR.
   A `lookups.json` entry, a missing `type_slugs` key, or a slug-derivation fix
   is one obvious change. "Handle non-English sets better" is not -- a prefix
   table, a per-site rule set, and a routing rewrite are three approaches, and
   naming even one disqualifies it.
   - Write a test that FAILS against the current code, for any change to CODE.
     Lookup and slug fixes are testable WITHOUT network: assert the derived
     value for one fixed input row. No failing test, no fix -- a green suite
     proves nothing about a path it never exercised.
     A DOC-ONLY fix (a comment, a Conventions.md row, a cross-reference) ships
     WITHOUT one: the diff is the check, and GATE C still grades it. Ponytail is
     GATE C's rubric and already says trivial one-liners need no test. Without
     this scoping, a doc-only REQ can neither be fixed nor honestly marked
     `blocked:`, and dispatch reselects it every tick.
   - Make the smallest change that turns that test green.
   - GATE C on the diff. Pass -> set the REQ to Done with the commit reference,
     and commit.
   - Cannot fix it? Record `blocked: cannot fix -- <reason>` in the REQ's Notes
     and stop. Same marker as the decision-test exit above: dispatch only needs
     "skip this, reason follows".

## State
.claude/loop-state.json holds progress (GITIGNORED -- scratch, not history:
every durable fact belongs in a REQ, an ADR or a commit, and tracking a
wipeable file only produces merge noise). Append each gate outcome (gate,
pass/CONFIRMED/PLAUSIBLE) and any stop or escalation reason, so a separate
session can inspect the run out of band. Verbatim verifier findings go in the
ADR itself, not here.

Any defect noticed while investigating -- even one unrelated to the candidate --
goes through the DEFECT GATE in step 1 and is recorded by its verdict. These
incidental findings are often worth more than the ADR that surfaced them, and
they are lost if only mentioned in conversation.

## Cadence
Schedule the next wakeup at 1200 seconds (20 minutes), via `ScheduleWakeup`.

## Boundaries
Work only on claude/label-loop in ../13pylabel; this wiki commits to master.

NEVER push to any remote. Merging and pushing are human actions -- see the
`land` command in this wiki's CLAUDE.md.

Never write to Coda (the `Printed` write-back is manual by design), never send
anything to a printer, and never read secrets.

Read-only fetches to pricecharting.com and snkrdunk.com ARE permitted -- they
are how `check-url` works. Web research into comparable tools is permitted and
is the loop's primary decision source. Any other external network call:
escalate.
