<!-- Launch ritual: session /model opus, /effort low before /loop.
     The verifier subagent pins its own model + effort in its .md.

     Bare `/loop` runs this file. Any prompt argument makes /loop ignore it
     entirely, so to supply your own candidates the prompt has to point back:

       /loop follow .claude/loop.md, but use these candidate findings
       instead of running check-table/check-url: <candidates>
     -->

# Loop: close one unit of work per attempt for 13pylabel -- a confirmed
# mapping/lookup defect fixed, else a decision proposed as an ADR

13pylabel is a personal pipeline; nobody else runs it, so there is no external
pain to research. Do NOT search the web for user pain points -- that source is
empty here, and the first instantiation of this loop shape burned five runs
discovering the equivalent mistake.

Demand comes from the pipeline's own output checked against reality:
`check-table` and `check-url` (this wiki's CLAUDE.md) have already found three
real silent bugs this way -- a set-code slug flaw that made every English
sealed URL wrong, a `non_english_prefixes` routing collision, and a missing
`type_slugs` entry.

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

Dependency source is at
/Users/dennislwm/.local/share/virtualenvs/13pylabel-Cwm-epru/lib/python3.10/site-packages/
Read it with the Read tool. Do not derive the path with `pipenv --venv`.

To run tests, use exactly this single command -- no `cd`, no pipe:

    PIPENV_PIPFILE=/Users/dennislwm/fx-git-pull/13pylabel/Pipfile PYTHONPATH=/Users/dennislwm/fx-git-pull/13pylabel pipenv run pytest --rootdir /Users/dennislwm/fx-git-pull/13pylabel /Users/dennislwm/fx-git-pull/13pylabel/tests/ -q

To re-export a table (what `check-table` step 2 needs), use the project's own
Makefile target as ONE command -- never reconstruct the export by hand:

    make -C /Users/dennislwm/fx-git-pull/13pylabel stage-<table>

The recipe chains `cd ../13coda-cli/app && pipenv run python coda.py
export-table` internally, but that chain is inside make, so the agent runs a
single command and nothing prompts. Reconstructing it as Bash would chain, and
would also duplicate the doc/table IDs the Makefile already holds.

Append `-k <expr>` to narrow to one test. `PIPENV_PIPFILE` is what replaces the
`cd` -- pipenv resolves the virtualenv from the Pipfile it is pointed at, not
from `--rootdir`. Omitting it creates a stray virtualenv in the wrong project
and the run fails with "pytest could not be found".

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
0. Dispatch -- do exactly ONE of these, in order. Fix what is known before
   hunting for more.
   a. Any ADR with status Approved -> implement it (step 5), lowest number
      first.
   b. Else any Open LOOP-SURFACED REQ -> fix it (step 7). Loop-surfaced means
      its Notes carry a confirming rung from check-table/check-url. Skip any
      whose Notes say `blocked:`. Take the LAZIEST first -- fewest lines and
      files changed, not the oldest.
   c. Else -> discover (step 1).

1. Discover: pick one onboarded table and run `check-table <table>`, then
   `check-url <table>`, per this wiki's CLAUDE.md. Every finding they report is
   a candidate.
   - Nothing reported -> self-stop, print "no findings: nothing to do". This is
     a CORRECT outcome, not a failure. The catalog refills as cards are bought,
     so the source is event-driven, not exhausted.
   - DEFECT GATE: those two commands ARE the gate. Do not write a second one.
     Their ladders end in "unverified, never silently assume correct" and they
     never write files, so a finding they CONFIRMED (a URL that resolved to a
     404 or the wrong page, a missing lookup key with a proposed entry, a blank
     derived field traced to a real gap) is already verified against live data.
     - CONFIRMED -> append a REQ row (status Open) naming the affected table
       and rows, the proposed fix, and WHICH RUNG confirmed it.
     - "unverified" or "no plausible URL exists" -> NOT a defect. Record the
       row as Rejected with that reason; do NOT delete it, or the same
       non-finding is re-filed next run.
   - Never treat a pre-existing backlog REQ as a discovery candidate.
   - EXIT: recording a finding ENDS the iteration. The next tick's dispatch
     picks it up at (b). Do not fall through to step 2 in the same iteration.

2. Propose (only when the fix has a second plausible approach): write
   decisions/adr-NN-*.md, status Proposed. Problem Statement = the observed
   failure, citing the rows and rungs; user-perspective title; >= 2 Considered
   Options. Register in `Decisions.md`.

3. GATE A (ponytail, automated): spawn the `label-verifier` subagent on the
   Proposed ADR. Rubric = ponytail + ADR-format rules.
   - CONFIRMED -> set the ADR's status to Rejected, append the findings
     VERBATIM under a `## Gate A Findings` heading, leave it registered in
     `Decisions.md`, then STOP. Do NOT erase it: the Rejected record is what
     stops the same idea being re-proposed on a later run.
   - PLAUSIBLE -> revise once.
   - Pass -> proceed.

4. GATE B (human): request a decision on the Proposed ADR. In-session: ask now.
   Out-of-band: park, escalate, self-stop; the decision arrives via an ADR
   status edit on relaunch.
   - Accept -> status Approved; proceed to implement.
   - Edit -> apply the changes; re-run GATE A; pass -> Approved.
   - Defer -> add a `Deferred.md` entry with an "Add when" trigger and erase
     the ADR; the deferral entry is the record.
   - Reject -> status Rejected, ADR kept as the decision record.
   - No answer -> stays Proposed; never auto-implemented.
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
   - Write a test that FAILS against the current code. Lookup and slug fixes
     are testable WITHOUT network: assert the derived value for one fixed input
     row. No failing test, no fix -- a green suite proves nothing about a path
     it never exercised.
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

## Cadence
Schedule the next wakeup at 600 seconds (10 minutes).

## Boundaries
Work only on claude/label-loop in ../13pylabel; this wiki commits to master.

NEVER push to any remote. Merging and pushing are human actions -- see the
`land` command in this wiki's CLAUDE.md.

Never write to Coda (the `Printed` write-back is manual by design), never send
anything to a printer, and never read secrets.

Read-only fetches to pricecharting.com and snkrdunk.com ARE permitted -- they
are how `check-url` works. Any other external network call: escalate.
