---
name: eli-tpm
description: >-
  Turn a dense, noisy, or AI-generated issue, spec, RFC, or rough ask into a
  two-layer brief: a short plain-STE executive summary, one concrete business
  walkthrough example, compact visual-explanations flows, and visible open
  decisions for a non-technical or technical PM; plus digestible high-level
  technical direction, an opinionated surgical-refactoring reuse assessment,
  advisory (non-mandatory) guardrail triage, spec-vs-code drift, and evidence
  limits in bullets and collapsed blocks for a human engineer and
  implementation agent. Runs one topic-mode adversarial-review pass by default
  unless skipped, and supports an optional interactive decision-resolution pass.
  Read-only unless posting a comment is explicitly requested.
---

# Explain like I'm a technical PM

Turn an overloaded, unclear, or AI-generated spec into one clear, layered brief
for two readers:

- **A non-technical or technical product manager** who scans the visible top
  section to grasp the goal, a concrete business walkthrough, the main flow,
  and the open decisions in under a minute.
- **A human engineer ("meat proxy") and an implementation agent** who open the
  digestible details below to see what already exists, what scaffolding to
  reuse, which speculative guards are optional, where the original spec has
  drifted, and what is out of scope—enough to form an execution plan without
  drowning in word salad or premature hardening.

Write in plain, active English with approximately 80% adherence to ASD-STE100
Simplified Technical English (plain-STE): short sentences, one idea per
sentence, concrete verbs, and acronyms defined on first use. Avoid long
horizontal inline lists; use bullet points for distinct items and keep short,
simple lists inline when they read naturally.

Always invoke [visual-explanations](../visual-explanations/SKILL.md) before
writing diagrams, tables, or alerts, and
[surgical-refactoring](../surgical-refactoring/SKILL.md) in read-only analysis
mode to form the reuse opinion.

Respect the host repository's instructions, safety rules, and approval gates.
Drafting a brief is read-only: it does not authorize editing code, running
mutating commands, editing an issue body, posting a comment, or starting
implementation.

## Inputs and scope

- **The source ask:** an issue, epic, PRD, RFC, ADR, or rough request, plus any
  linked decisions or comments.
- **The codebase:** the relevant repository or repositories at the current
  revision (or a revision the user names). Always verify claims against real
  source rather than trusting old symbols, line numbers, or merge states in the
  spec.
- **Artifact storage:** save drafts, review packets, and review ledgers under
  `eli-tpm/<slug-or-timestamp>/` in the host's session artifact directory,
  never in the repository. When producing a revised version, save it as a
  separate file (`draft-v1.md`, `final.md`, `final-after-decisions.md`) so
  earlier drafts stay intact.

## Settings

| Setting | Values | Default |
| --- | --- | --- |
| Adversarial review | `on` or `skip` | `on` |
| Reviewer effort | `high`, `xhigh`, or `max` | `xhigh` |

Resolve settings once at the start from the first source that sets them:

1. The user's request (for example, "skip review", "fast draft", or "review at
   max").
2. The user's standing instructions, personal or for the repository.
3. The defaults above.

Ask only when the user started this skill directly in an interactive session
and no source before the default sets any setting. Offer "Use defaults
(Recommended)" and "Customize" once with the host's question tool. Never ask in
unattended runs, in a subagent, when another skill called this one, or mid-run.
Pass the resolved reviewer effort to `adversarial-review` so it does not ask
again.

## 1. Ground the ask in current code

- Read the source spec and inspect the real entry points, helpers, types,
  flags, and focused tests (inspect tests without running them unless tests are
  authorized). Record the inspected commit SHA(s).
- Separate evidence clearly: source-observed code, inspected test, proposed
  behavior, illustrative business example, and unknown (live flags, production
  traffic, uninspected downstream services).
- Record every place where the original spec is out of date: renamed symbols,
  already-merged work, superseded constraints, or inconsistent numbers in
  examples.

## 2. Form an opinionated reuse view

Invoke [surgical-refactoring](../surgical-refactoring/SKILL.md) in read-only
analysis mode to evaluate existing scaffolding before accepting any new
service, endpoint, table, or framework from the spec.

Classify concrete small options honestly:

- **Reuse, same requirements:** extends an existing branch, helper, or private
  core and satisfies every stated requirement.
- **Reuse, changed requirements:** materially simpler, but drops or weakens one
  or more stated requirements. List every concession explicitly for human
  decision.
- **New implementation:** justified only when no existing path can meet a core
  requirement or mandatory safety boundary.

Give a clear opinion ("Start here", "Do not rebuild", or "Requires owner
approval for concession X") backed by real `file:line` pointers.

**Never treat reuse as permission to waive mandatory controls.** Security,
authorization, tenant-isolation, and core data-integrity invariants stay
mandatory even when reusing an older path that lacks them.

## 3. Triage guardrails as advisory, not hard rules

Separate three things that noisy specs mix together:

- **Core business requirements and mandatory controls** (what users or security
  policies genuinely require).
- **Implementation prescriptions** (specific new layers, flags, or code shapes
  suggested by the spec author).
- **Speculative or optional guardrails** (defensive normalizers, dead-letter
  tables, extra caches, registries, or guards for unverified production edge
  cases).

For each speculative or optional guardrail—including ones written into the
original spec—evaluate:

- the concrete failure scenario it prevents;
- the practical consequence if omitted;
- whether a cheaper or non-code measure can cover it (rollout order, backfill,
  monitoring, existing framework guarantees, or named operational ownership);
- an **advisory note** (`keep`, `simplify`, `defer`, or `owner decision`).

State explicitly that these guardrail notes are **advisory, not hard rules**.
The human engineer and implementation agent decide which guards are practical
in production during execution planning.

## 4. Write the layered brief

Invoke [visual-explanations](../visual-explanations/SKILL.md) before writing
diagrams, tables, or alerts. Keep the opening tight so a PM can read the
visible portion without hitting a wall of text.

### Layout and visibility rules

Put sections in this order:

#### Visible PM layer (always unfolded)

1. **Executive summary.** Put it right after the title—never put an alert,
   table, or `<details>` block above it. Write **2 to 4 short plain-STE
   sentences** (at most about 90 words) stating the problem, the intended
   effect, and who or what changes. A ticket number or subsystem name alone is
   not a summary.
2. **Business walkthrough example.** Almost always include one concrete,
   clearly labelled illustrative scenario (named user or account with concrete
   numbers) showing **before vs. after**. Omit it only for pure internal
   refactors that have zero user-visible or caller-visible behavior change.
3. **Main flow and outcomes.** One compact ASCII flow diagram in a fenced
   `text` block and/or a short outcome table (keep cells to one or two short
   sentences). Collapse extra edge cases if the table grows long.
4. **Open decisions for people.** Always visible table of genuine product,
   policy, or ownership choices that a meat proxy must resolve:

   | Decision needed | Why it matters | Suggested default / options |
   | --- | --- | --- |

   Never hide open decisions inside `<details>`. When no decisions are open,
   state that in one line instead of leaving an empty table.

#### Digestible eng + agent handoff layer

Keep technical direction high-level—enough for another agent and a meat proxy
to draft an execution plan, **not** a line-by-line coding checklist.

- **Length and collapsing rule:** For a long or noisy spec, collapse supporting
  technical detail into named `<details>` blocks so the visible part outside
  `<details>` stays concise (roughly 45% or less of total length and shorter
  than the original spec). For a small, clean spec, keep the entire brief short
  and use at most 1 or 2 `<details>` blocks; never collapse a block of 5 lines
  or fewer just to add markup.
- **Markup hygiene:** Give every `<summary>` a descriptive title. Put a blank
  line right after `</summary>` and right before `</details>`. Never put GitHub
  alert syntax (`> [!NOTE]`, `> [!WARNING]`, etc.) inside `<details>`—use a
  bold lead-in there instead. Use at most 3 top-level alerts, never
  back-to-back.

Include these subsections (folding long sections into named `<details>` blocks):

5. **High-level technical direction and reuse opinion.**
   - Bulleted summary of what already exists vs. what is new, with key entry
     points (`file:line` pointers).
   - Compact **Reuse opinion** table (`Option | Class | Opinion and trade-off`)
     from step 2.
   - Short **Do not build / Out of scope** bullet list to prevent speculative
     frameworks and scope creep.
6. **Advisory guardrail and hardening notes** (in `<details>` when > 5 lines).
   - Table (`Proposed guard or risk | Failure scenario | Cheaper or non-code
     option | Advisory note`) with a one-line header stating these are advisory
     options for the meat proxy and implementation agent, not hard rules.
7. **Where the original spec is out of date** (in `<details>`, omit if none).
   - Two-column table (`Original spec says | Current code says`).
8. **Decisions already made** (in `<details>`, include when prior decisions or
   step 6 resolved choices).
   - Table (`Question | Status | Decision | Why accepted or deferred`), naming
     the topics in `<summary>` and stating when to revisit any deferral.
9. **Source snapshot, review status, and unknowns** (in `<details>`).
   - Exact inspected commit SHA(s), key references, whether tests were
     inspected vs. run, `adversarial-review` coverage (or `skipped`), and
     explicit unknowns (live flags, production volume, uninspected consumers).

## 5. Run one adversarial review pass (default on)

When `Adversarial review` is `on`:

1. Save the unreviewed brief as `draft-v1.md` in the session artifact folder.
2. Invoke [adversarial-review](../adversarial-review/SKILL.md) in **`topic`
   mode**, passing the resolved reviewer effort and a single round (`round 1`,
   prefix `E`). Inline `draft-v1.md` verbatim in the review packet and list the
   inspected repository and key file paths under `Related repository paths`.
   Never pass session-state file paths in the packet.
3. Adjudicate every finding (`fix`, `reject`, `defer`, `escalate`) against
   actual source following `adversarial-review`'s verification and validator
   rules. Save the ledger in the session artifact folder.
4. Apply **one bounded revision** to write `final.md`:
   - Fix verified factual, contract, or reuse errors.
   - Move unresolved product, policy, or ownership escalations into the visible
     **Open decisions for people** table—never silently decide them.
   - Re-check visible density, plain-STE clarity, bullet-list formatting, and
     `<details>` hygiene so the revision does not re-bloat the PM opening.
5. Record the compact review summary (models, efforts, degraded status if any,
   counts by disposition, and evidence limits) in the collapsed snapshot block
   and in the chat handoff.

If the user skipped review, note `Adversarial review: skipped by request` in
the snapshot block and handoff. Do not loop beyond one revision unless the user
explicitly asks for another round.

## 6. Optional interactive decision walkthrough

When the user asks to walk through the open decisions interactively (or after
presenting a brief with open decisions, if they choose to resolve them now):

1. Step through the open decisions one topic at a time using the host's
   question tool (or direct turns), framing each with a short business scenario
   and concrete trade-offs in plain-STE.
2. Never assume risk acceptances from unrelated tasks apply here.
3. For each resolved choice:
   - Remove its row from **Open decisions for people**.
   - Add it to the collapsed **Decisions already made** table with status,
     decision, reason accepted or deferred, and revisit trigger (for deferrals).
   - Update affected summary, flow, or direction lines so the brief stays
     internally consistent.
4. Save the updated brief as a new separate file (preserving `final.md`) and
   note in the snapshot block that post-review human edits were not re-reviewed
   unless the user requests another review pass.

## Posting to a tracker (only when authorized)

- Drafting a brief never authorizes posting to GitHub or another issue tracker.
- When the user explicitly asks to post the brief on an issue, post it as a
  **separate comment** rather than overwriting the original issue body (unless
  they explicitly ask to edit the body).
- Re-read the issue comments before posting to avoid duplicates, verify exact
  read-back after posting, and return the canonical comment URL.

## Boundaries

- Read-only for repository code, git state, builds, tests, feature flags, and
  production unless separately authorized.
- Never fabricate metrics, incident counts, flag states, or owners; mark
  missing facts as unknown.
- Do not turn the brief into a per-file implementation plan or prescribe
  speculative hardening as mandatory rules.
- Never waive mandatory security, authorization, or isolation controls in the
  name of simplification or reuse.

## Synthetic example

This example describes no real system. A noisy 9,000-character issue asks to
add idempotent usage posting to a billing ledger, mentions an old method name
`RecordUsage`, and prescribes a brand-new `UsageIdempotencyService` plus a
Redis cache.

````markdown
# Brief: Idempotent usage posting in the billing ledger

Usage events can arrive twice or at the same time during retries. This change
ensures each usage event debits an account once and returns the original ledger
entry on duplicate delivery. Invoice previews stay read-only and never write to
the ledger.

## Business walkthrough (illustrative)

Account A starts the month with a **$100** balance. Event `usage-731` posts a
**$60** charge, and a network timeout causes the caller to retry the same event.

| Step | Today | With this change |
| --- | --- | --- |
| First delivery of `usage-731` | Debits $60; balance is $40 | Debits $60; balance is $40 |
| Retry of `usage-731` | Debits $60 again; balance drops to -$20 | Returns original $60 entry; balance stays $40 |
| Invoice preview for `usage-731` | Returns $60, no write | Returns $60, no write |

## Main flow

```text
UsageChargeWorker.post(usage-731)
  |-- entry exists for (account_id, event_id) -> return original entry (no write)
  |-- concurrent insert hits unique key       -> reload winner's entry (no second write)
  `-- new event -> check balance policy -> append $60 debit ($100 -> $40)
```

## Open decisions for people

| Decision needed | Why it matters | Suggested default / options |
| --- | --- | --- |
| How should fractional cents (for example `$10.005`) round? | Preview and posting must agree on the invoice total. | Keep the existing half-up calculator until Billing Policy sets a new rule. |
| May a usage debit take a balance below zero? | Changes credit and collections policy. | Keep rejecting negative balances under the existing rule. |

<details>
<summary>High-level technical direction and reuse opinion</summary>

**What exists vs. what is new** (at synthetic rev `abc1234`):

- Existing: `UsageChargeWorker.post` (`ledger/worker.go:42`), the shared charge
  calculator (`ledger/calc.go:18`), and the ledger transaction helper
  `appendLedgerEntry` (`ledger/store.go:88`).
- New: a unique `(account_id, usage_event_id)` key on the ledger table and a
  conflict-reload branch inside `UsageChargeWorker.post`.
- Keep invoice preview (`ledger/preview.go:15`) calling only the shared
  calculator—never `appendLedgerEntry`.

**Reuse opinion (`surgical-refactoring`):**

| Option | Class | Opinion and trade-off |
| --- | --- | --- |
| Add unique key + conflict reload in `UsageChargeWorker.post` | Reuse, same requirements | **Start here.** Keeps one owner, preserves preview's read-only boundary, and needs no new service. |
| New `UsageIdempotencyService` + Redis cache | New implementation | **Do not build.** Adds a second write path and cache invalidation complexity without proven load need. |

**Do not build / Out of scope:**

- No new idempotency microservice or Redis balance cache.
- No changes to invoice preview write permissions or negative-balance policy.

</details>

<details>
<summary>Advisory guardrail and hardening notes (not hard rules)</summary>

These notes are advisory for the engineer and implementation agent to weigh
against production practicality.

| Proposed guard or risk | Failure scenario | Cheaper or non-code option | Advisory note |
| --- | --- | --- | --- |
| Redis cache for duplicate checks | Repeated retries hit primary storage | Measure duplicate rate in existing metrics first; DB unique key already enforces correctness | **Defer** until load evidence shows DB contention. |
| Dead-letter table for malformed events | Bad payloads fail repeatedly | Use existing worker error metrics and caller dead-letter queue | **Defer**; avoid a second DLQ store. |

</details>

<details>
<summary>Where the original spec is out of date</summary>

| Original spec says | Current code says |
| --- | --- |
| Update `RecordUsage` | Renamed to `UsageChargeWorker.post` (`ledger/worker.go:42`). |
| Build a new charge calculator | `ledger/calc.go:18` already serves both preview and posting. |

</details>

<details>
<summary>Source snapshot, review status, and unknowns</summary>

- **Source inspected:** synthetic rev `abc1234` (tests inspected, not run).
- **Adversarial review:** 1-round `topic` review (`claude-opus-5.5`,
  `gpt-6.2-astra`, `gemini-4-neon` at `xhigh`): 1 P1 fix applied (added
  concurrent unique-key conflict reload), 1 escalation added to Open decisions
  (fractional-cent rounding).
- **Unknowns:** live retry volume, current duplicate rate, and downstream
  alerting thresholds were not queried.

</details>
````

## Walkthrough cases

| Input | Expected behavior |
| --- | --- |
| Dense AI-generated issue with stale symbol names and speculative guards | Ground against current code, invoke `visual-explanations` and `surgical-refactoring`, write compact visible PM layer with business walkthrough and open decisions, collapse drift/guardrails/direction into named `<details>` blocks, and run 1-round `topic` `adversarial-review` before finalizing. |
| User says "eli-tpm this spec, skip review" | Skip `adversarial-review`, record `skipped by request` in the snapshot block, and deliver the reviewed-skipped brief. |
| Spec prescribes a new parallel service when an existing endpoint already handles most of the flow | `surgical-refactoring` compares reuse-same, reuse-changed, and new options and recommends the smallest credible reuse path with `file:line` pointers. |
| Spec mixes a mandatory tenant-authorization check with a speculative Redis cache | Keep tenant authorization as a mandatory requirement; put only the speculative cache in the advisory guardrail table. |
| Small, already-short spec with 1 open question | Keep the whole brief compact and use at most 1–2 `<details>` blocks; do not pad or force collapsing on short sections. |
| Pure internal refactor with no user- or caller-visible change | Omit the business walkthrough example instead of inventing a forced story; keep the executive summary, flow/reuse opinion, and open decisions crisp. |
| `adversarial-review` finds one verified factual bug and one open product policy question | Fix the factual bug in one bounded revision without re-bloating the visible PM layer; add the policy question to visible Open decisions. |
| User asks to post the brief on issue #42 | Re-read comments to avoid duplicates, post as a separate comment (do not overwrite the issue body), verify exact read-back, and return the comment URL. |
| User does not mention posting | Return the brief in chat (and save in session artifacts); make zero tracker or repository writes. |
| User asks to walk through open decisions interactively after seeing the brief | Walk through decisions one topic at a time, move resolved choices to collapsed **Decisions already made** with rationale and revisit triggers, save a separate revised file, and note post-review edits were not re-reviewed. |
| Downstream consumer repository or live flags are unavailable | Bound every affected claim and list the missing sources explicitly under Unknowns. |
