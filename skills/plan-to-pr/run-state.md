# Run state

How [plan-to-pr](SKILL.md), [review-fix-loop](../review-fix-loop/SKILL.md),
and [copilot-review-loop](../copilot-review-loop/SKILL.md) record a run, so
that the same session can resume it after an interruption, such as a closed
laptop, a restart, or a stopped turn, without repeating or skipping a step.

## Contents

- Run directory and run identity
- The state file
- The ledger and finding progress
- Recording rules
- Resume

## Run directory and run identity

- A run keeps its records in `dev-loop/<branch>/` in the host's session
  artifact directory, never in the repository: `state.md`, `ledger.md`,
  `packets/`, `reviews/`, and files such as reply and summary bodies.
- The records are private to the session. To continue an interrupted run,
  reopen the same session and ask it to continue, or invoke the same skill
  again. Another session cannot see the records, so it would start a new run.
- A run's ID is its start time in UTC, as `YYYYMMDDTHHMMSSZ`. "Since the run
  began" means since that time. Get every UTC timestamp from
  `date -u +%Y-%m-%dT%H:%M:%SZ` (deriving the run ID from it); never estimate
  or round timestamps.
- When a loop starts, it reads `state.md` and takes the first matching row:

  | `state.md` | Action |
  | --- | --- |
  | Missing | Start a new run. |
  | The other loop is `running` | Stop and ask. |
  | This is review-fix-loop and the PR loop is `done` | Start a new run. |
  | This loop is `not started` | Continue the run, for example copilot-review-loop after review-fix-loop finished in the same run, or a loop that plan-to-pr starts. |
  | This loop is `running` | Resume it, as "Resume" describes. |
  | This loop is `done` | Start a new run. |

- To start a new run while a run directory exists, first rename it to
  `dev-loop/<branch>@<its run ID>/`. A new run numbers its findings from 1
  again. Earlier runs' ledgers still count as evidence when adjudicating, but
  never go to reviewers.
- plan-to-pr never invokes a loop that is already `done` in its own run. When
  resuming, it uses the loop's recorded exit reason and moves to the next
  phase. After a gate failure or a review failure, it instead sets the loop
  back to `not started`, clears `In flight`, and invokes it again.

## The state file

`state.md` is a living log in this shape. A loop run on its own leaves out the
`Lock` and `Path` lines, which belong to plan-to-pr.

```markdown
# dev-loop state: <branch>

- Run: <run ID> · started <UTC time> · repository <OWNER/REPO>
- Lock: <lock path>, owner=<session>, phase=<number and name, or done>, updated=<UTC time>
- Path: <full | light> (<reason>)
- Settings: reviewer effort <level>, Copilot review effort <level>, local fix cycles <N>, PR fix cycles <M>
- Base: <branch> @ <sha> · Head: <sha> · PR: <url or none>
- Checks: <commands> · Baseline failures: <list or none>
- Local loop: <not started | running | done: exit reason> · simplify <not run | skipped: reason | no change | committed <sha>> · reviews <n> · fix cycles <n>/<N>
- PR loop: <not started | running | done: exit reason> · reviews <n> · fix cycles <n>/<M> · last Copilot review <ID or none>
- Pushed by this run: <short SHAs, or none>
- Final review: <effort and head, or none>
- Final audit: <not run | skipped (<reason>) | done (head <sha>)>
- Summary comment: <ID, or none>
- In flight: <the step under way, or none>

## Progress
## Surprises & Discoveries
## Decision Log
## Outcomes
```

`Head` is the latest commit this run recorded. `In flight` names a step that
must not run twice, from just before it starts until its result is recorded:

- `simplify pass, head <sha>, touching <paths>`. Add each path before
  changing it. Cleared when the pass's commit, or `simplify no change`, is
  recorded.
- `round L2 launched, packets/L2.md, head <sha>`, then `round L2 saved` only
  once every participating slot has a saved raw result or recorded terminal
  failure, and any unavailable slots are recorded (and identically
  `round L2-triage launched, packets/L2-triage.md, head <sha>` /
  `round L2-triage saved` for Stage 2 triage in `review-fix-loop`). Account
  for all configured slots (A, B, and C by default); a missing output is not a
  recorded failure. Save these records as
  [adversarial-review](../adversarial-review/SKILL.md#3-launch-the-reviewers)
  describes. Cleared when the round's ledger rows are written.
- `final audit launched, packets/final-audit.md, head <sha>` for Phase 8's
  blind post-Simplify `surgical-refactoring` audit. Cleared once
  `reviews/final-audit-<slot>.md` and `reviews/final-audit.md` are recorded.
- `fix cycle 2 for L2.1, L2.3, touching <paths>`. Add each path before
  changing it. Cleared when the cycle's commit is recorded, or for
  copilot-review-loop, its push.
- `Copilot review 2: requesting for <head>, baseline <ID>`, then
  `Copilot review 2: requested <effort>, baseline <ID>, at <time>`, or
  `Copilot review 2: waiting out a pending review, baseline <ID>` after an
  HTTP 409. Cleared when the review is found and its ID is recorded. The
  final review that copilot-review-loop requests in step 3.8 is named
  `Copilot review <k> (final)`.

## The ledger and finding progress

`ledger.md` has one row per finding:

| ID | Round | Source | Sev | Location | Summary | Disposition | State | Evidence | Link |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

`State` is the last completed step for the finding. A row starts at `open`,
or at `done` when the finding needs no step. The steps depend on the kind of
finding and its disposition, and a finding is finished at its last step:

| Finding | Disposition | Steps after `open` |
| --- | --- | --- |
| Plan review (`P`) | any | `done` |
| Local (`L`) | fix | `committed <sha>` |
| Local | any other | `done` |
| Copilot (`C`) with a thread | fix | `committed <sha>`, `pushed <sha>`, `replied`, `resolved ADDRESSED` |
| Copilot with a thread | reject | `replied`, `resolved INVALID` |
| Copilot with a thread | defer | `replied`, `resolved WONT_FIX` |
| Copilot with a thread | escalate, or valid but not fixed | `replied` |
| Copilot with no thread | fix | `committed <sha>`, `pushed <sha>` |
| Copilot with no thread | any other | `done` |

When a stop condition holds back a push, a committed Copilot fix goes from
`committed <sha>` to `replied`, with the "fixed but not pushed" reply, and
stays unresolved.

## Recording rules

- Record a step right after it succeeds, never before.
- Before a step that must not run twice, set `In flight`; clear it once the
  result is recorded.
- Write a round's ledger rows all at once, after adjudicating every finding.
- A fix-cycle commit lists its finding IDs in the body, as
  `Findings: L1.1, L1.3`, and a Copilot thread reply ends with
  `<!-- copilot-review-loop:reply run=<run ID> id=<finding-id> -->`. These
  identify the step in git or on GitHub if the session stops before recording
  it. A reply marker with another run's ID belongs to that run, never this one.
- Set the loop's status to `running` when it starts, and to `done` with the
  exit reason when it reports.

## Resume

1. Read `state.md` and `ledger.md`. Confirm that the current branch is the
   run's branch, and that `HEAD` is the recorded head or follows it only
   through commits this run made, such as a `Simplify implementation` commit,
   a fix-cycle commit, or a `Fix gate failures` commit. When resuming a loop,
   also confirm that every modified or untracked path is on the list of the
   simplify pass or fix cycle in flight. Otherwise stop and ask.
2. Record steps that happened but were not recorded, in order: a step counts
   only once the finding's earlier steps are recorded.
   - `committed`: a commit after the recorded head whose body lists the
     finding ID.
   - `pushed`: after `git fetch`, the remote branch contains the commit.
   - `replied`: the thread has a reply whose marker carries this run's ID and
     the finding's ID, listed in `agent_replies` by copilot-review-loop's
     `review-threads.sh`.
   - `resolved`: the thread is resolved. A thread that someone else resolved
     before this run replied does not advance the State.
   - A finished simplify pass: a `Simplify implementation` commit after the
     recorded head. Record `simplify committed <sha>` and the new head.
   - A finished round: if the ledger has a round's rows that the loop has not
     recorded, record them as the loop does after a round: review-fix-loop
     updates the review count, and copilot-review-loop records
     `review <k> triaged`.
3. Finish the `In flight` step:
   - A simplify pass: if step 2 found its commit, clear `In flight`.
     Otherwise keep its work only if every modified or untracked path is on
     its list; if any is not, stop and ask, and never discard work. If
     `reviews/simplify.md` is missing, finish the analysis using the saved
     brief and slot results or failures as the loop describes; do not
     relaunch completed slots. Then finish the decisions in
     `reviews/simplify.md`, and run the gate and commit as the loop describes.
   - A round launched but not saved: run it again with fresh reviewers, using
     the saved packet if `HEAD` still matches its head, and otherwise a new
     packet. A round marked saved but not adjudicated: first verify that every
     participating slot has a saved result or recorded terminal failure, and
     that unavailable slots are recorded. If any slot is unaccounted for,
     treat the round as not saved, even if the marker says saved. Otherwise
     adjudicate the saved outputs, carrying failed or unavailable slots into
     the degraded report. If no slot returned a result, report a review failure
     without dispositions. Then record the round's outcome as the loop
     describes.
   - A fix cycle: if step 2 found its commit, record the cycle as the loop
     describes. Otherwise keep its work only if every modified or untracked
     path is on its list; if any is not, stop and ask, and never discard work.
     Then check each of the cycle's findings against the code, fix the ones
     not yet fixed, and run the gate and commit as the loop describes.
   - A final audit: if `reviews/final-audit.md` is missing, reuse the saved
     `packets/final-audit.md` and any saved `reviews/final-audit-<slot>.md`
     results or failures, launch only missing slots, then reconcile against
     code, callers, and `ledger.md` without editing code, record
     `Final audit: done (head <sha>)`, and clear `In flight`.
   - A Copilot review request: see copilot-review-loop's "Resume".
4. Continue as the loop's "Resume" section describes. Waits get a fresh time
   budget.
