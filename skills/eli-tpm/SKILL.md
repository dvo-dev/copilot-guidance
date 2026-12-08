---
name: eli-tpm
description: >-
  Distill a dense, noisy, or AI-generated issue, spec, or RFC—or elaborate a
  short, high-level business ask into a concrete issue—using one compact,
  two-layer brief: a short plain-STE executive summary, one concrete business
  walkthrough example, plain-language visual-explanations flows, and visible
  open decisions for a non-technical or technical PM; plus digestible
  high-level technical direction, an opinionated surgical-refactoring reuse
  assessment, advisory (non-mandatory) guardrail triage, spec-vs-code drift
  (when distilling), and evidence limits in bullets and collapsed blocks for a
  human engineer and implementation agent. Runs one topic-mode
  adversarial-review pass by default unless skipped, and supports an optional
  interactive decision-resolution pass. Read-only unless creating an issue or
  posting a comment is explicitly requested.
---

# Explain like I'm a technical PM

Produce one clear, compact, two-layer brief in either direction:

- **Distill:** turn an overloaded, unclear, or AI-generated issue, spec, or RFC
  into a scannable brief without walls of text or speculative hardening.
- **Elaborate:** turn a short, high-level business ask into a concrete,
  ready-to-plan issue grounded in current code, under the exact same
  readability, verbosity, reuse, and advisory-guardrail rules.

Every brief serves two distinct readers without mixing their layers:

- **Layer 1 (visible) — non-technical or technical product manager:** scans the
  visible top section in under a minute to grasp the goal, a concrete business
  walkthrough, the main flow in plain domain language, and the open decisions.
- **Layer 2 (collapsed details) — human engineer ("meat proxy") and
  implementation agent:** opens the named `<details>` blocks below for exact
  code entry points, a `surgical-refactoring` reuse opinion, advisory guardrail
  trade-offs, spec drift (in distill mode), and evidence limits—enough
  architectural direction to form an execution plan, without turning into a
  per-file coding or unit-test checklist.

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
Drafting a brief is strictly read-only: inspect source and tests only. Do not
edit code, run tests, execute throwaway verification scripts, edit an issue
body, create an issue, post a comment, or start implementation unless
separately authorized.

## Inputs and scope

- **The source ask:** either a dense/noisy issue, epic, PRD, RFC, or ADR
  (**distill mode**) or a short, high-level business request (**elaborate
  mode**), plus any linked decisions or comments.
- **The codebase:** the relevant repository or repositories at the current
  revision (or a revision the user names). Always verify claims against real
  source rather than trusting old symbols, line numbers, or merge states.
- **Mode behavior:**
  - In **distill mode**, include **Where the original spec is out of date**
    when claims differ from current code, and triage speculative guardrails
    proposed in the spec.
  - In **elaborate mode**, ground the short ask in current code to define
    concrete user-visible outcomes and high-level acceptance criteria. Surface
    every unstated product or policy rule in **Open decisions for people**
    instead of silently inventing rules. Omit the spec-drift block when there
    is no prior spec. Keep the same compact size and advisory-guardrail rules
    so elaboration never produces word salad or premature hardening.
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
service, endpoint, table, framework, package, module, or parallel input type
from the spec.

Classify concrete small options honestly:

- **Reuse, same requirements:** uses as-is or extends an existing branch,
  helper, type, or private core already in the repository at the inspected
  revision (cite its `file:line`) and satisfies every stated requirement.
- **Reuse, changed requirements:** uses as-is or extends existing code in the
  repository at the inspected revision (cite its `file:line`) and is materially
  simpler, but drops or weakens one or more stated requirements. List every
  concession explicitly for human decision.
- **New implementation:** introduces a new component rather than using or
  extending an existing repo path (unmerged or closed draft PRs and
  unimplemented sibling issues do not count as existing code); justified only
  when no existing path can meet a core requirement or mandatory safety
  boundary. List any requirement concessions separately.

Give a clear opinion ("Start here", "Do not rebuild", or "Requires owner
approval for concession X") backed by real `file:line` pointers. When grounding
finds sibling predicates or helpers on an existing domain owner, include an
option that extends that owner.

**Never treat reuse as permission to waive mandatory controls.** Security,
authorization, tenant-isolation, and core data-integrity invariants stay
mandatory even when reusing an older path that lacks them.

## 3. Triage guardrails as advisory, not hard rules

Separate three things that noisy specs mix together:

- **Core business requirements and mandatory controls** (what users or security
  policies genuinely require).
- **Implementation prescriptions** (specific new layers, packages, types,
  flags, or code shapes suggested by the spec author). Route unmandated
  prescriptions into the §2 reuse opinion as candidate options, never as
  mandatory invariants; preserve binding interfaces required by existing
  callers, accepted ADRs, repository policy, or explicit user confirmation.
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
diagrams, tables, or alerts. Keep the opening tight and strictly readable for a
non-technical PM.

### Layer 1 rules: visible PM layer (always unfolded)

- **Plain product language only:** Keep function signatures, `file:line`
  citations, error variable names, library types, and raw config or environment
  variable names **out of Layer 1**. Put every exact code symbol and
  `file:line` pointer in Layer 2 (`<details>`).
- **Absolute size budget (not just a percentage):** Keep the entire visible
  Layer 1 compact enough to scan in one minute:
  - Dense spec (distill): roughly **1,500 to 3,800 visible characters** (at
    most 45% of total length, and strictly shorter than the source spec).
  - Small spec or short business ask (including elaborate mode): **under about
    2,500 visible characters**, with total brief length proportionally compact
    (**under about 8,000 characters**).
- Put Layer 1 sections in this order:

1. **Executive summary.** Put it right after the title—never put an alert,
   table, or `<details>` block above it. Write **2 to 4 short plain-STE
   sentences** (at most about 85 words) stating the problem, the intended
   effect, and who or what changes. A ticket number or subsystem name alone is
   not a summary.
2. **Business walkthrough example.** Almost always include one concrete,
   clearly labelled illustrative scenario (named user or account with concrete
   numbers) showing **before vs. after** in a short table or 3–5 bullet steps.
   Omit it only for pure internal refactors that have zero user-visible or
   caller-visible behavior change.
3. **Main flow and outcomes.** One compact ASCII flow diagram in a fenced
   `text` block using plain business/behavioral steps (not code pseudocode)
   and/or a short outcome table. In **elaborate mode**, you may add 3–5 short
   bulleted acceptance criteria right below the flow.
4. **Open decisions for people.** Always visible table of genuine product,
   policy, scope-cut, or ownership choices that a meat proxy must resolve:

   | Decision needed | Why it matters (with example) | Suggested default / options |
   | --- | --- | --- |

   Illustrate each row's `Why it matters` cell with a brief, concrete business
   example (an account, amount, or user-visible outcome) rather than abstract
   stakes alone. Keep every cell to **1 to 2 short plain sentences** (roughly
   25–40 words max per cell); put code evidence and deep edge cases in Layer 2.
   Never hide open decisions inside `<details>`. When no decisions are open,
   state that in one line instead of leaving an empty table.

### Layer 2 rules: digestible eng + agent handoff layer

Keep technical direction at **architectural seam and contract level**—enough
for another agent and a meat proxy to draft an execution plan, **not** a
per-file coding checklist, loop pseudocode, build/lint command list,
enumerated unit-test matrix, or step-by-step release runbook.

- **Collapsing rule:** For a dense spec, collapse Layer 2 subsections into
  named `<details>` blocks. For a small spec or short ask, use **at most 2**
  `<details>` blocks (up to 3 in elaborate mode); combine short related
  subsections rather than creating tiny blocks, and never collapse a section of
  5 lines or fewer just to add markup.
- **Markup hygiene:** Give every `<summary>` a descriptive title. Put a blank
  line right after `</summary>` and right before `</details>`. Never put GitHub
  alert syntax (`> [!NOTE]`, `> [!WARNING]`, etc.) inside `<details>`—use a
  bold lead-in there instead. Use at most 3 top-level alerts, never
  back-to-back, and keep top-level alerts free of `file:line` paths.
- **Proposed deferrals vs. Out of scope:** Never declare an explicit spec
  requirement "Out of scope" as settled fact while also asking in Open
  decisions whether to defer it. Keep the option's step 2 class unchanged,
  list the deferral in Open decisions as a proposed scope cut (a requirement
  concession), and label it *proposed deferral pending owner approval* in
  Layer 2.
- **Rollout dependencies, not deploy runbooks:** When external sequencing or
  rollout prerequisites matter, list them in **at most 3 to 5 short bullets**
  naming the dependency or deploy-safety invariant (for example, preserving
  group indexes or required permissions). Never write a numbered step-by-step
  deploy script, pod-restart procedure, or telemetry tag list, and never move
  speculative guardrails or alert rules out of the advisory table into
  "release gates."

Include these Layer 2 topics (grouped cleanly into named `<details>` blocks):

5. **High-level technical direction and reuse opinion.**
   - **High-level ASCII call graph:** one compact fenced `text` diagram
     (following `visual-explanations`) showing real entry points, existing call
     edges, where proposed changes live or insert (`[existing]`, `[change]`,
     `[new]`), and any untouched boundary. Keep it at function and seam
     level—never line-by-line loop pseudocode.
   - Concise bullets of what already exists vs. what changes, with exact entry
     points (`file:line` pointers) and mandatory invariants that reuse cannot
     waive. Express invariants as neutral behavioral, safety, or side-effect
     contracts—never name an unmandated change-proposed package or type inside
     an invariant (for example, state that gates must be callable from an
     existing package without an import cycle rather than locking in a new
     package), except where a public interface is binding under existing
     callers, an accepted ADR, repository policy, or explicit user
     confirmation (cite that source). Do not list unit test cases or
     step-by-step code loops.
   - Compact **Reuse opinion** table (`Option | Class | Opinion and trade-off`)
     from step 2.
   - Short **Non-goals and proposed deferrals** bullet list distinguishing true
     out-of-scope items from proposed scope cuts awaiting owner approval.
6. **Advisory guardrail and hardening notes.**
   - Table (`Proposed guard or risk | Failure scenario | Cheaper or non-code
     option | Advisory note`) with a one-line header stating these are advisory
     options for the meat proxy and implementation agent, not hard rules. Keep
     mandatory security, authorization, and isolation controls out of this
     table.
7. **Where the original spec is out of date** (distill mode only; omit if none
   or in elaborate mode).
   - Two-column table (`Original spec says | Current code says`).
8. **Decisions already made** (include when prior decisions or step 6 resolved
   choices).
   - Table (`Question | Status | Decision | Why accepted or deferred`), naming
     the topics in `<summary>`, adding a brief business example where it
     clarifies the trade-off, and stating when to revisit any deferral.
9. **Source snapshot, review status, and unknowns.**
   - Exact inspected commit SHA(s), key references, whether tests were
     inspected (not run), `adversarial-review` coverage (or `skipped`), and
     explicit unknowns (live flags, production volume, uninspected consumers).

## 5. Run one adversarial review pass (default on)

When `Adversarial review` is `on`:

1. Save the unreviewed brief as `draft-v1.md` in the session artifact folder.
2. Invoke [adversarial-review](../adversarial-review/SKILL.md) in **`topic`
   mode**, passing the resolved reviewer effort and a single round (`round 1`,
   prefix `E`). Inline `draft-v1.md` verbatim in the review packet and list the
   inspected repository and key file paths under `Related repository paths`.
   Never pass session-state file paths in the packet. All reviewer subagents
   run read-only through the host's own authorized subagent tool within the
   same configured environment; never send code to external third-party
   services outside the host's subagent tool.
3. Adjudicate every finding (`fix`, `reject`, `defer`, `escalate`) against
   actual source following `adversarial-review`'s verification and validator
   rules. Save the ledger in the session artifact folder.
4. Apply **one bounded revision** to write `final.md`:
   - Fix verified factual, contract, or reuse errors.
   - **Keep Layer 1 clean during revision:** put code-level details, technical
     edge cases, and `file:line` pointers from review findings into Layer 2
     (`<details>`), never into the visible PM summary, flow, or decision cells.
     Do not turn rollout review findings into a step-by-step deploy runbook or
     smuggle advisory guardrails and telemetry lists into mandatory "release
     gates."
   - Move unresolved product, policy, or ownership escalations into the visible
     **Open decisions for people** table in 1–2 short plain sentences each—never
     silently decide them.
   - Re-check visible character budget, PM-plain language, bullet-list
     formatting, and `<details>` hygiene before finishing.
5. Record the compact review summary (models, efforts, degraded or blocked
   status if any, counts by disposition, and evidence limits) in the collapsed
   snapshot block and in the chat handoff.

If the user skipped review, note `Adversarial review: skipped by request` in
the snapshot block and handoff. If a host or provider policy genuinely blocks
launching reviewers, record `review blocked` honestly and never claim a clean
review. Do not loop beyond one revision unless the user explicitly asks for
another round.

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

- Drafting a brief never authorizes creating an issue, editing an issue body,
  or posting a comment.
- When explicitly asked to post on an existing issue (**distill mode**), post
  as a **separate comment** rather than overwriting the original issue body
  (unless the user explicitly asks to edit the body). Re-read comments first to
  avoid duplicates.
- When explicitly asked to file a new issue (**elaborate mode**), follow the
  repository's issue template if one exists and create the issue only after
  explicit authorization.
- Verify exact read-back after posting and return the canonical URL.

## Boundaries

- Strictly read-only for repository code, git state, builds, tests, throwaway
  verification code, feature flags, and production unless separately
  authorized.
- Never fabricate metrics, incident counts, flag states, or owners; mark
  missing facts as unknown.
- In elaborate mode, never invent unapproved business rules to fill gaps—turn
  every unstated policy choice into a visible Open decision.
- Do not turn the brief into a per-file implementation plan, unit-test list,
  step-by-step deploy runbook, or mandatory hardening checklist.
- Never waive mandatory security, authorization, or isolation controls in the
  name of simplification or reuse.

## Synthetic example

This example describes no real system. A noisy 9,000-character issue asks to
add idempotent usage posting to a billing ledger, mentions an old method name
`RecordUsage`, and prescribes a brand-new `UsageIdempotencyService` plus a
Redis cache.

````markdown
# Brief: Post each billing usage event once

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
Incoming usage event
  |-- already posted for this account -> return original entry (no write)
  |-- concurrent duplicate arrives    -> reload winner's entry (no second write)
  `-- new event -> check balance policy -> post $60 debit ($100 -> $40)
```

## Open decisions for people

| Decision needed | Why it matters (with example) | Suggested default / options |
| --- | --- | --- |
| How should fractional cents round? | A `$10.005` charge could preview as `$10.01` and post as `$10.00`, causing invoice mismatches. | Keep the current half-up rule until Billing Policy sets a new one. |
| May a usage debit take a balance below zero? | An account with `$40` left could be debited `$60` to `-$20`, creating unpaid credit exposure. | Keep rejecting negative balances under the existing rule. |
| Approve deferring the Redis cache and separate idempotency service? | Without a cache, 50 retries of `usage-731` hit primary storage instead of memory, while shipping sooner. | Start with the ledger key and revisit caching if load metrics require it. |

<details>
<summary>High-level technical direction and reuse opinion</summary>

**Where the changes fit** (high-level call graph at synthetic rev `abc1234`):

```text
UsageChargeWorker.post()          [ledger/worker.go:42 — change: lookup + conflict reload]
  |-- calcCharge()                [ledger/calc.go:18   — existing]
  `-- appendLedgerEntry()         [ledger/store.go:88  — change: unique (account_id, usage_event_id)]

InvoicePreview.render()           [ledger/preview.go:15 — unchanged]
  `-- calcCharge()                [ledger/calc.go:18   — existing; no ledger write]
```

**What exists vs. what is new:**

- Existing: `UsageChargeWorker.post` (`ledger/worker.go:42`), the shared charge
  calculator (`ledger/calc.go:18`), and the ledger transaction helper
  `appendLedgerEntry` (`ledger/store.go:88`).
- New: a unique `(account_id, usage_event_id)` key on the ledger table and a
  conflict-reload branch inside `UsageChargeWorker.post`.
- Mandatory boundary: invoice preview (`ledger/preview.go:15`) must continue
  calling only the shared calculator—never `appendLedgerEntry`.

**Reuse opinion (`surgical-refactoring`):**

| Option | Class | Opinion and trade-off |
| --- | --- | --- |
| Add unique key + conflict reload in `UsageChargeWorker.post` | Reuse, changed requirements (defers Redis cache) | **Start here, pending owner approval.** Keeps one owner, preserves preview's read-only boundary, and needs no new service. |
| New `UsageIdempotencyService` + Redis cache | New implementation | **Do not build yet.** Adds a second write path and cache invalidation without proven load need. |

**Non-goals and proposed deferrals:**

- Non-goal: changes to invoice preview write permissions or negative-balance policy.
- Proposed deferral (pending owner approval): separate idempotency service and Redis balance cache.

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
| Dense AI-generated issue with stale symbol names and speculative guards (**distill**) | Ground against current code, keep Layer 1 plain-English with business walkthrough and open decisions, collapse code pointers/drift/guardrails/direction into named `<details>` blocks, and run 1-round `topic` `adversarial-review` before finalizing. |
| Short 2-sentence business ask to turn into a concrete issue (**elaborate**) | Ground against current code, produce the same compact two-layer brief with business walkthrough, plain flow, high-level acceptance criteria, reuse opinion, and advisory guardrails; put every unstated business rule in visible Open decisions instead of guessing; omit the spec-drift block. |
| User says "eli-tpm this spec, skip review" | Skip `adversarial-review`, record `skipped by request` in the snapshot block, and deliver the brief. |
| Spec prescribes a new parallel service when an existing endpoint already handles most of the flow | `surgical-refactoring` compares reuse-same, reuse-changed, and new options, recommends the smallest credible reuse path with `file:line` pointers in Layer 2, and puts any deferred spec requirement in Open decisions for approval. |
| Spec mixes a mandatory tenant-authorization check with a speculative Redis cache | Keep tenant authorization as a mandatory requirement; put only the speculative cache in the advisory guardrail table. |
| Small, already-short spec with 1 open question | Keep the whole brief compact (under ~2,200 visible chars and at most 2 `<details>` blocks); keep Layer 1 free of code jargon and do not turn Layer 2 into a unit-test checklist. |
| Pure internal refactor with no user- or caller-visible change | Omit the business walkthrough example instead of inventing a forced story; keep the executive summary, flow/reuse opinion, and open decisions crisp. |
| `adversarial-review` finds a code-level bug and an open product policy question | Fix the code-level detail inside Layer 2 (`<details>`) without leaking code jargon into Layer 1; add the policy question to visible Open decisions in 1–2 plain sentences. |
| User asks to post the brief on issue #42 (or file a new issue in elaborate mode) | Post as a separate comment (never overwrite the issue body unless asked) or file the new issue per template, verify exact read-back, and return the canonical URL. |
| User does not mention posting | Return the brief in chat (and save in session artifacts); make zero tracker or repository writes. |
| User asks to walk through open decisions interactively after seeing the brief | Walk through decisions one topic at a time, move resolved choices to collapsed **Decisions already made** with rationale and revisit triggers, save a separate revised file, and note post-review edits were not re-reviewed. |
| Downstream consumer repository or live flags are unavailable | Bound every affected claim and list the missing sources explicitly under Unknowns. |
