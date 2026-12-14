# Review-fix loop

[Back to the code factory map](../skill-workflows.md) |
[Canonical skill source](../../skills/review-fix-loop/SKILL.md)

This skill is the factory's local quality gate. It reduces the cost of later
PR fixes and records any valid work that remains at the cycle cap.

**Use it when:** a local code change needs deterministic checks, simplification,
review, and bounded fixes before a PR.

**Result:** clean, capped, escalated, or failed local review state.

> [!WARNING]
> Mermaid links in this diagram are pinned to `main` because GitHub cannot
> resolve document-relative node links inside its Mermaid iframe. A new target
> can return 404 before merge; use the relative Markdown links below the
> diagram for same-ref navigation.

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#1a1b26","primaryColor":"#24283b","primaryTextColor":"#c0caf5","primaryBorderColor":"#7aa2f7","secondaryColor":"#1f2335","secondaryTextColor":"#c0caf5","secondaryBorderColor":"#bb9af7","tertiaryColor":"#16161e","tertiaryTextColor":"#c0caf5","tertiaryBorderColor":"#7dcfff","lineColor":"#7dcfff","textColor":"#c0caf5","mainBkg":"#24283b","nodeBorder":"#7aa2f7","clusterBkg":"#16161e","clusterBorder":"#565f89","defaultLinkColor":"#7dcfff","edgeLabelBackground":"#1a1b26","titleColor":"#bb9af7","fontFamily":"ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, Liberation Mono, monospace"},"flowchart":{"curve":"basis","htmlLabels":true,"nodeSpacing":30,"rankSpacing":34,"padding":10}}}%%
flowchart TD
    A("Preflight branch,<br/>scope, and worktree") --> B("Run format, lint,<br/>types, and tests")
    B -->|Fail outside baseline| REPAIRDEC{"Can repair<br/>in scope?"}
    REPAIRDEC -->|Yes| REPAIR("Repair, commit,<br/>and rerun gate")
    REPAIR --> B
    REPAIRDEC -->|No| STOP(["Stop and report"])
    B -->|Pass| E{{"Invoke <a href='https://github.com/dvo-dev/copilot-guidance/blob/main/docs/skill-workflows/surgical-refactoring.md'>surgical-refactoring</a><br/>and consume candidates"}}
    E --> F("Verify candidates, decide<br/>apply, keep, or approve;<br/>rerun gate and commit")
    F --> G1{{"Stage 1: Invoke <a href='https://github.com/dvo-dev/copilot-guidance/blob/main/docs/skill-workflows/adversarial-review.md'>adversarial-review</a><br/>(change: high-recall finder)"}}
    G1 --> PREP("Parent prep: deduplicate,<br/>drop unchanged prior rejects/defers/escalates,<br/>strip slots, severities, and votes")
    PREP --> S1DEC{"Surviving<br/>candidates?"}
    S1DEC -->|Review failure| J(["Stop and report"])
    S1DEC -->|0 surviving| I(["Done"])
    S1DEC -->|1+ surviving| G2{{"Stage 2: Invoke <a href='https://github.com/dvo-dev/copilot-guidance/blob/main/docs/skill-workflows/adversarial-review.md'>adversarial-review</a><br/>(findings: refactor tribunal)"}}
    G2 --> H{"Adjudicated<br/>outcome"}
    H -->|No fix items| I
    H -->|Failure or approach escalation| J
    H -->|Fix items and cycle left| K("Reproduce with a test,<br/>minimal fix, drop superseded code")
    K --> L("Run gate<br/>and commit explicit paths")
    L --> G1
    H -->|Fix-cycle cap reached| M(["Report valid findings<br/>that remain unfixed"])

    classDef stage fill:#24283b,stroke:#7aa2f7,stroke-width:1px,color:#c0caf5;
    classDef delegated fill:#1f2335,stroke:#bb9af7,stroke-width:1.5px,color:#c0caf5;
    classDef outcome fill:#1f2335,stroke:#9ece6a,stroke-width:1.5px,color:#c0caf5;
    classDef terminal fill:#16161e,stroke:#565f89,stroke-width:1px,color:#c0caf5;
    classDef decision fill:#16161e,stroke:#7dcfff,stroke-width:1.5px,color:#c0caf5;
    class A,B,F,PREP,K,L,REPAIR stage;
    class E,G1,G2 delegated;
    class I outcome;
    class STOP,J,M terminal;
    class REPAIRDEC,S1DEC,H decision;

```

Every fix is followed by a fresh Stage 1 review. The simplification pass runs
once, before the initial review, using the same three reviewer slots. Each
review round splits high-recall defect discovery (Stage 1 `change` mode) from
proportionality and refactoring triage (Stage 2 `findings` mode on anonymized
candidates; skipped when 0 candidates survive). Parent adjudication keeps
user-confirmed Intent constraints immutable across rounds, verifies
`suggested_fix` semantics rather than blindly counting labels, implements only
complete in-scope `fix_as_is` and `fix_simpler` items (removing superseded
branch workarounds in the same commit), weighs backtracking earlier fix commits
when confirmation rounds flag cycle-introduced code (including at the cap),
leaves `opt_in_hardening` items unimplemented for handoff, and reports a
deterministic **Post-Simplify growth** line whenever post-Simplify fixes land.

## Delegated skill flows

This page stops at each delegation boundary. The delegated page owns the
internal decisions for that call.

| When | Delegate to | Return used by this loop |
| --- | --- | --- |
| Simplification | [Surgical refactoring](surgical-refactoring.md) | Candidates and caller-contract evidence; the parent loop decides apply, keep, or needs approval |
| Stage 1 (initial and confirmation reviews) | [Adversarial review](adversarial-review.md) (`change` mode) | High-recall defects and operational risks (clustered and anonymized by parent prep) |
| Stage 2 (when 1+ candidates survive) | [Adversarial review](adversarial-review.md) (`findings` mode) | `fix_as_is`, `fix_simpler`, `opt_in_hardening`, `escalate`, or `reject` resolutions, verified into final dispositions |

## Synthetic example output

<details>
<summary>Open the synthetic review-fix-loop handoff</summary>

**Synthetic example:** The commands, commit, and findings below are fictional.

**Case:** A billing ledger worker posts a $60 usage charge exactly once for event
`usage-731`. The opening balance is $100; the retry must keep the balance at
$40.

**Local loop handoff**

- **Result:** clean
- **Gate:** format, lint, type check, and unit tests passed
- **Simplify:** one option wrapper was removed; separate caller error mapping
  was kept
- **Reviews:** 2 three-model rounds at xhigh
- **Fix cycles:** 1

| Finding | Before fix | Result |
| --- | --- | --- |
| L1.1 | The invoice preview called the same adapter as the final posting path and could persist a debit. | Split the preview from persistence while reusing the existing amount calculator and ledger entry builder. |
| L1.2 | A duplicate charge constructor existed in preview and worker code. | Reused the private entry builder while preserving the worker-only transaction boundary. |

**Commit:** `abc1234 Address review findings (cycle 1)`

**Fresh confirmation review:** no fix items

**Needs human judgment:** define the rounding rule for a fractional cent

</details>
