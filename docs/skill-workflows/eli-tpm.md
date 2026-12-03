# Explain like I'm a technical PM (`eli-tpm`)

[Back to the code factory map](../skill-workflows.md) |
[Canonical skill source](../../skills/eli-tpm/SKILL.md)

This skill shapes technical intent before implementation planning. It works in
both directions: it distills a noisy or AI-generated spec, or elaborates a
short high-level business ask into a concrete issue, using one two-layer brief.

**Use it when:** a dense issue, spec, or RFC needs a PM-readable brief and
reusable engineering direction, or a short business ask needs elaborating into
a concrete, ready-to-plan issue.

**Result:** a compact two-layer brief (visible plain-STE PM layer plus
collapsed engineering handoff), reviewed once by `adversarial-review` unless
skipped, with an optional interactive decision-resolution pass.

> [!WARNING]
> Mermaid node links in this diagram are pinned to `main` because GitHub
> renders Mermaid in an isolated iframe and cannot resolve document-relative
> node links. Links to files new to `main` can return 404 before merge; use the
> ordinary relative Markdown links below the diagram for branch-safe
> navigation.

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#1a1b26","primaryColor":"#24283b","primaryTextColor":"#c0caf5","primaryBorderColor":"#7aa2f7","secondaryColor":"#1f2335","secondaryTextColor":"#c0caf5","secondaryBorderColor":"#bb9af7","tertiaryColor":"#16161e","tertiaryTextColor":"#c0caf5","tertiaryBorderColor":"#7dcfff","lineColor":"#7dcfff","textColor":"#c0caf5","mainBkg":"#24283b","nodeBorder":"#7aa2f7","clusterBkg":"#16161e","clusterBorder":"#565f89","defaultLinkColor":"#7dcfff","edgeLabelBackground":"#1a1b26","titleColor":"#bb9af7","fontFamily":"ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, Liberation Mono, monospace"},"flowchart":{"curve":"basis","htmlLabels":true,"nodeSpacing":30,"rankSpacing":34,"padding":10}}}%%
flowchart TD
    A("Resolve mode (distill or elaborate),<br/>settings, and source revision") --> B("Inspect current code and tests<br/>record spec drift when distilling")
    B --> C{{"Invoke <a href='https://github.com/dvo-dev/copilot-guidance/blob/main/docs/skill-workflows/surgical-refactoring.md'>surgical-refactoring</a><br/>analysis-only reuse opinion"}}
    C -->|reuse options and concessions| D("Triage guardrails as advisory<br/>keep mandatory controls required")
    D --> E{{"Invoke <a href='https://github.com/dvo-dev/copilot-guidance/blob/main/docs/skill-workflows/visual-explanations.md'>visual-explanations</a><br/>flows, tables, and alerts"}}
    E -->|diagrams and tables| F("Draft two-layer brief:<br/>plain Layer 1 + collapsed Layer 2")
    F --> G{"Adversarial review<br/>enabled?"}
    G -->|Yes: default| H("Save draft-v1.md in session artifacts")
    H --> I{{"Invoke <a href='https://github.com/dvo-dev/copilot-guidance/blob/main/docs/skill-workflows/adversarial-review.md'>adversarial-review</a><br/>topic mode, 1 round"}}
    I -->|adjudicated findings and escalations| J("Apply one bounded revision -> final.md<br/>code fixes in Layer 2, policy to Open decisions")
    G -->|No: skipped by request| K("Record review skipped")
    J --> L{"Interactive decision<br/>pass requested?"}
    K --> L
    L -.->|optional: walk through open decisions| M("Move resolved items to Decisions already made<br/>save separate revised artifact")
    L -->|No| N{"Tracker write<br/>explicitly authorized?"}
    M --> N
    N -->|Yes: comment or new issue| O(["Post verified comment or issue<br/>and return canonical URL"])
    N -->|No: default read-only| P(["Return brief and review summary<br/>no repo or tracker writes"])

    classDef stage fill:#24283b,stroke:#7aa2f7,stroke-width:1px,color:#c0caf5;
    classDef delegated fill:#1f2335,stroke:#bb9af7,stroke-width:1.5px,color:#c0caf5;
    classDef outcome fill:#1f2335,stroke:#9ece6a,stroke-width:1.5px,color:#c0caf5;
    classDef decision fill:#16161e,stroke:#7dcfff,stroke-width:1.5px,color:#c0caf5;
    class A,B,D,F,H,J,K,M stage;
    class C,E,I delegated;
    class O,P outcome;
    class G,L,N decision;
```

## Delegated skill boundaries

- [`surgical-refactoring`](surgical-refactoring.md) runs in read-only analysis
  mode and returns concrete reuse options (`Reuse, same requirements`,
  `Reuse, changed requirements`, `New implementation`). It never authorizes
  code edits or waiving mandatory security, authorization, or isolation
  controls.
- [`visual-explanations`](visual-explanations.md) owns the ASCII diagrams
  (both the plain Layer 1 flow and the high-level Layer 2 call graph showing
  where code changes live or insert), tables, and alert conventions. `eli-tpm`
  owns the two-layer layout, Layer 1 plain-language boundary, length budget,
  and collapsing rules.
- [`adversarial-review`](adversarial-review.md) runs one `topic`-mode round by
  default on the inlined `draft-v1.md` and named repository paths, returning
  verified dispositions (`fix`, `reject`, `defer`, `escalate`). `eli-tpm`
  applies one bounded revision and places code-level fixes inside Layer 2.

## Verified side effects and boundaries

| Actor and condition | Write or external effect |
| --- | --- |
| `eli-tpm` (default run) | Writes only session artifacts (`draft-v1.md`, `final.md`, review packet/ledger) inside the host session artifact directory. Strictly read-only on repository code, git state, builds, tests, and trackers. |
| `eli-tpm` (optional interactive decision pass) | Saves a separate revised artifact in session state; preserves earlier drafts and notes that post-review edits were not re-reviewed unless requested. |
| `eli-tpm` (only when explicitly authorized by the user) | Posts a **separate comment** on an existing issue (distill mode; never overwrites the issue body unless asked) or files a new issue (elaborate mode), after checking for duplicates and verifying read-back. |

## Synthetic example output

<details>
<summary>Open the synthetic eli-tpm brief</summary>

**Synthetic example:** The brief below is fictional and demonstrates `eli-tpm`
structure using the shared billing-ledger scenario. It is shown in a fenced
Markdown block so its collapsed Layer 2 `<details>` blocks remain visible for
inspection.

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
  calculator (`ledger/calc.go:18`), and `appendLedgerEntry` (`ledger/store.go:88`).
- New: a unique `(account_id, usage_event_id)` key on the ledger table and a
  conflict-reload branch inside `UsageChargeWorker.post`.
- Mandatory boundary: invoice preview (`ledger/preview.go:15`) must continue
  calling only the shared calculator—never `appendLedgerEntry`.

**Reuse opinion (`surgical-refactoring`):**

| Option | Class | Opinion and trade-off |
| --- | --- | --- |
| Add unique key + conflict reload in `UsageChargeWorker.post` | Reuse, changed requirements (defers Redis cache) | **Start here, pending owner approval.** Keeps one owner and preserves preview's read-only boundary. |
| New `UsageIdempotencyService` + Redis cache | New implementation | **Do not build yet.** Adds a second write path without proven load need. |

**Non-goals and proposed deferrals:**

- Non-goal: changes to invoice preview write permissions or negative-balance policy.
- Proposed deferral (pending owner approval): separate idempotency service and Redis balance cache.

</details>

<details>
<summary>Advisory guardrail notes, spec drift, and source snapshot</summary>

These guardrail notes are **advisory, not hard rules**, for the engineer and
implementation agent to weigh against production practicality.

| Proposed guard or risk | Failure scenario | Cheaper or non-code option | Advisory note |
| --- | --- | --- | --- |
| Redis cache for duplicate checks | Repeated retries hit primary storage | Measure duplicate rate in existing metrics first; DB unique key enforces correctness | **Defer** until load evidence shows DB contention. |
| Dead-letter table for malformed events | Bad payloads fail repeatedly | Use existing worker error metrics and caller dead-letter queue | **Defer**; avoid a second DLQ store. |

**Where the original spec is out of date:**

| Original spec says | Current code says |
| --- | --- |
| Update `RecordUsage` | Renamed to `UsageChargeWorker.post` (`ledger/worker.go:42`). |
| Build a new charge calculator | `ledger/calc.go:18` already serves both preview and posting. |

**Source snapshot, review status, and unknowns:**

- Inspected synthetic rev `abc1234` (tests inspected, not run).
- 1-round `topic` `adversarial-review` (`claude-opus-5.5`, `gpt-6.2-astra`,
  `gemini-4-neon` at `xhigh`): 1 P1 fix applied (concurrent unique-key reload),
  1 escalation added to Open decisions (fractional-cent rounding).
- Unknowns: live retry volume, current duplicate rate, and alerting thresholds.

</details>
````

</details>
