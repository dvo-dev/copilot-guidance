# Plan-to-PR code factory

[`plan-to-pr`](../skills/plan-to-pr/SKILL.md) is the factory coordinator. It
turns one approved software plan into tested, reviewed code and a draft pull
request, then hands the remaining judgment to a person.

The factory does not own product intent. Before `plan-to-pr` starts, a person
turns the business intent into a human-readable technical intent or plan,
prefers existing scaffolding where possible, and approves the scope. After the
handoff, a person uses the review surfaces to understand the generated code,
push back on specific segments, and decide readiness, merge, and release.

> [!IMPORTANT]
> `plan-to-pr` is the main pipeline. The other skills plug into its phases or
> support the manually orchestrated work around it; they do not replace the
> coordinator.

## The end-to-end workflow

All Mermaid diagrams in this documentation use a fixed Tokyo Night palette.
Hosts that ignore Mermaid init directives use their own diagram theme.

> [!WARNING]
> Mermaid node links are pinned to `main` because GitHub renders Mermaid in an
> isolated iframe and cannot resolve a node link from the current Markdown
> document, repository, and ref. New node links can return 404 in a draft PR
> until this change lands. Use the ordinary relative Markdown links in the
> tables for branch-safe navigation.

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#1a1b26","primaryColor":"#24283b","primaryTextColor":"#c0caf5","primaryBorderColor":"#7aa2f7","secondaryColor":"#1f2335","secondaryTextColor":"#c0caf5","secondaryBorderColor":"#bb9af7","tertiaryColor":"#16161e","tertiaryTextColor":"#c0caf5","tertiaryBorderColor":"#7dcfff","lineColor":"#7dcfff","textColor":"#c0caf5","mainBkg":"#24283b","nodeBorder":"#7aa2f7","clusterBkg":"#16161e","clusterBorder":"#565f89","defaultLinkColor":"#7dcfff","edgeLabelBackground":"#1a1b26","titleColor":"#bb9af7","fontFamily":"ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, Liberation Mono, monospace"},"flowchart":{"curve":"basis","htmlLabels":true,"nodeSpacing":30,"rankSpacing":34,"padding":10}}}%%
flowchart TD
    NEED(["Person: noisy spec or<br/>high-level business ask"])
    ELITPM{{"<a href='https://github.com/dvo-dev/copilot-guidance/blob/main/docs/skill-workflows/eli-tpm.md'>eli-tpm</a><br/>distill or elaborate into a layered brief<br/>(delegates visuals, reuse, and review)"}}
    DECIDE(["Meat proxy: resolve open decisions<br/>and form implementation plan"])

    NEED --> ELITPM --> DECIDE
    DECIDE -.->|optional: teaching pass| WALK{{"<a href='https://github.com/dvo-dev/copilot-guidance/blob/main/docs/skill-workflows/plan-walkthrough-quiz.md'>plan-walkthrough-quiz</a>"}}
    DECIDE --> APPROVE(["Person approves plan"])
    WALK --> APPROVE

    subgraph FACTORY["plan-to-pr: current automated factory"]
        INTAKE("1. Intake<br/>check branch, worktree,<br/>and run lock")
        REVIEW{{"2. Plan review<br/>invoke <a href='https://github.com/dvo-dev/copilot-guidance/blob/main/docs/skill-workflows/adversarial-review.md'>adversarial-review</a>"}}
        BUILD("3. Implement<br/>todos, tests, and commits")
        GATEA("4. Gate A<br/>run deterministic checks")
        LOCAL{{"5. Local review<br/>invoke <a href='https://github.com/dvo-dev/copilot-guidance/blob/main/docs/skill-workflows/review-fix-loop.md'>review-fix-loop</a>"}}
        GATEB("6. Gate B<br/>assess local review result")
        PR{{"7. Draft PR review<br/>invoke <a href='https://github.com/dvo-dev/copilot-guidance/blob/main/docs/skill-workflows/copilot-review-loop.md'>copilot-review-loop</a>"}}
        DESC{{"<a href='https://github.com/dvo-dev/copilot-guidance/blob/main/docs/skill-workflows/pr-descriptions.md'>pr-descriptions</a><br/>expose decisions, risks,<br/>tradeoffs, and required steps"}}
        FINALAUDIT{{"<a href='https://github.com/dvo-dev/copilot-guidance/blob/main/docs/skill-workflows/surgical-refactoring.md'>surgical-refactoring</a><br/>blind read-only audit<br/>(if post-Simplify fixes ran)"}}
        HANDOFF("8. Handoff<br/>draft PR and decision packet")

        PR -->|new draft: invoke| DESC
        INTAKE ==> REVIEW ==> BUILD ==> GATEA ==> LOCAL ==> GATEB ==> PR ==> HANDOFF
        HANDOFF -.->|conditional: post-Simplify fixes| FINALAUDIT
    end

    APPROVE ==>|start <a href='https://github.com/dvo-dev/copilot-guidance/blob/main/skills/plan-to-pr/SKILL.md'>plan-to-pr</a>| INTAKE

    subgraph REVIEWPR["Meat proxy: understand and judge the draft PR"]
        FLOW{{"<a href='https://github.com/dvo-dev/copilot-guidance/blob/main/docs/skill-workflows/code-flow-walkthrough.md'>code-flow-walkthrough</a><br/>trace generated-code intent by segment"}}
        ANNOTATE{{"<a href='https://github.com/dvo-dev/copilot-guidance/blob/main/docs/skill-workflows/pr-annotations.md'>pr-annotations</a><br/>help reviewers follow the diff<br/>with inline commentary"}}
        CHOICES("Decision choices exposed<br/>accept, adjust, defer, or enforce")
        HUMAN{"Human reviewer:<br/>ready, adjust in scope,<br/>or change scope/policy?"}
    end

    HANDOFF -.->|manual: walkthrough| FLOW
    FLOW -.->|human interpretation| HUMAN
    HANDOFF -.->|manual: annotation| ANNOTATE
    ANNOTATE -.->|data feed: review focus| CHOICES
    DESC -.->|data feed: decisions and risks| CHOICES
    CHOICES --> HUMAN
    HUMAN -->|ready| MERGED(["Person merges PR"])
    MERGED -.->|manual: guidance improvement| REFINE{{"Post-merge: <a href='https://github.com/dvo-dev/copilot-guidance/blob/main/docs/skill-workflows/refine-agent-guidance.md'>refine-agent-guidance</a><br/>manual evidence-driven improvement"}}
    HUMAN -->|in-scope adjustment| RERUN(["Rerun plan-to-pr"])
    HUMAN -->|scope or policy change| REAPPROVE(["Revise and reapprove plan"])

    classDef stage fill:#24283b,stroke:#7aa2f7,stroke-width:1px,color:#c0caf5;
    classDef delegated fill:#1f2335,stroke:#bb9af7,stroke-width:1.5px,color:#c0caf5;
    classDef human fill:#1f2335,stroke:#9ece6a,stroke-width:1.5px,color:#c0caf5;
    classDef outcome fill:#1f2335,stroke:#9ece6a,stroke-width:1.5px,color:#c0caf5;
    classDef terminal fill:#16161e,stroke:#565f89,stroke-width:1px,color:#c0caf5;
    classDef decision fill:#16161e,stroke:#7dcfff,stroke-width:1.5px,color:#c0caf5;
    classDef optional fill:#16161e,stroke:#565f89,stroke-width:1px,color:#a9b1d6,stroke-dasharray:4 3;
    class INTAKE,BUILD,GATEA,GATEB,HANDOFF,CHOICES stage;
    class ELITPM,WALK,REVIEW,LOCAL,PR,DESC,FINALAUDIT,FLOW,ANNOTATE,REFINE delegated;
    class NEED,DECIDE,APPROVE,MERGED,RERUN,REAPPROVE human;
    class HUMAN decision;

    style FACTORY fill:#16161e,stroke:#7aa2f7,stroke-width:1.5px,color:#c0caf5;
    style REVIEWPR fill:#14151f,stroke:#bb9af7,stroke-width:1px,color:#bb9af7;
```

The diagram shows the path that reaches a pull request. Intake, plan review,
implementation, Gate A, and Gate B can each stop the run first. Then the run
opens no pull request: it reports the blocker or asks to reapprove the plan.

Plan review and local hardening are delegation boundaries. Their own pages show
the branches and fix cycles used inside those calls.

Interactive runs can ask for a decision. Autopilot can record and continue with
small choices that stay inside the approved plan. A required scope or policy
change still stops or is reported, because it needs new approval. Local and PR
review loops separate defect recall from proportionality and refactoring triage
(`fix_as_is`, `fix_simpler`, or `opt_in_hardening`) so real bugs get small
scoped fixes while impractical or unrelated-caller hardening surfaces at
handoff (P0/P1 risks first under Needs human judgment, P2/P3 as opt-in choices).
When any fix commit lands after `Simplify once` on the full path, Phase 8 runs
a blind, read-only three-model `surgical-refactoring` audit on `base..HEAD`
without auto-editing code.

## What each phase produces

| Phase | Output | Detailed skill flow |
| --- | --- | --- |
| 1. Intake | Goal, acceptance criteria, scope, settings, baseline, check commands, branch lock, and run state | This page |
| 2. Plan review | Call boundary and returned adjudication for the plan | Delegate to [Adversarial review](skill-workflows/adversarial-review.md) |
| 3. Implement | Code, tests, and explicit-path commits for each approved todo | [`plan-to-pr` source](../skills/plan-to-pr/SKILL.md#3-implement) |
| 4. Gate A | A green deterministic gate, counting confirmed baseline failures | [Review-fix loop](skill-workflows/review-fix-loop.md) |
| 5. Local review | Call boundary and returned loop result (two-stage review and bounded fix cycles) | Delegate to [Review-fix loop](skill-workflows/review-fix-loop.md) |
| 6. Gate B | Go, stop, or a list of valid leftovers and escalations passed to the PR | [`plan-to-pr` source](../skills/plan-to-pr/SKILL.md#6-gate-b) |
| 7. Draft PR review | Call boundary and returned draft-PR result | Delegate to [Copilot review loop](skill-workflows/copilot-review-loop.md) |
| 8. Handoff | Conditional blind post-Simplify audit (read-only), PR link, phase status, Needs human judgment (P0/P1 risks first), opt-in hardening table, optional cleanups, post-Simplify diff stat, settings, usage counts, and run directory | Delegate to [Surgical refactoring](skill-workflows/surgical-refactoring.md) (when post-Simplify fixes ran); [`plan-to-pr` source](../skills/plan-to-pr/SKILL.md#8-handoff) |

## Synthetic factory handoff

<details>
<summary>Open the synthetic plan-to-PR handoff</summary>

**Synthetic example:** The plan, commits, reviews, PR, and decisions below are
fictional.

**Case:** Add idempotent usage posting to a billing ledger. Event `usage-731`
debits $60 from a $100 balance once. A repeated or concurrent request returns
the original entry and leaves the balance at $40.

| Factory phase | Human-readable outcome |
| --- | --- |
| Intake | Goal, $100-to-$40 scenario, no double charge, scope, checks, and non-goals recorded. |
| Plan review | One concurrency finding became a required fix. The fractional-cent policy question was recorded as a non-blocking deferral for human judgment. |
| Build and Gate A | Focused and full checks passed; the preview/posting boundary remained a local-review concern. |
| Local review | One fix cycle repaired a preview persistence leak and simplified duplicate entry construction; the confirmation review found no fix items. |
| PR review | One Copilot review cycle fixed conflict-result mapping and deferred balance caching. |
| Handoff | Draft PR remains open; the final push's review was requested but not awaited. |

**Needs human judgment**

1. Which rule rounds a fractional cent into the ledger amount?
2. May a usage debit take the account below zero?
3. When is the remaining draft PR review evidence enough to make the PR ready?

The handoff links the implementation, tests, and detailed skill reports without
repeating their internal workflows.

</details>

## Meat proxy steps around `plan-to-pr`

These are the meat proxy's steps around the observed workflow. `plan-to-pr`
does not invoke all of them.

| When | Meat proxy step and purpose |
| --- | --- |
| Before the implementation plan | [Explain like I'm a technical PM (`eli-tpm`)](skill-workflows/eli-tpm.md) distills noisy specs or elaborates short business asks into a two-layer brief: a plain-STE PM opening with a concrete business walkthrough and open decisions, plus collapsed engineering direction, reuse opinion, advisory guardrail triage, and a default one-round `adversarial-review`. It delegates to [Visual explanations](skill-workflows/visual-explanations.md) (compact flows, tables, and alerts) and [Surgical refactoring](skill-workflows/surgical-refactoring.md) (reusing existing scaffolding instead of rebuilding a wheel), which can also be invoked directly. |
| Before approval | [Plan walkthrough and quiz](skill-workflows/plan-walkthrough-quiz.md) can turn the technical intent into a code-verified teaching sequence. [Code flow walkthrough](skill-workflows/code-flow-walkthrough.md) and [Visual explanations](skill-workflows/visual-explanations.md) can fill a specific evidence gap. |
| Draft PR communication | [Pull request descriptions](skill-workflows/pr-descriptions.md) is delegated by [Copilot review loop](skill-workflows/copilot-review-loop.md) to expose the PR's decisions, open risks, tradeoffs, and required human steps in a scan-friendly body. |
| After the draft PR and handoff | [Code flow walkthrough](skill-workflows/code-flow-walkthrough.md) traces one real scenario through the generated code so a person can understand the implementation's intent and request adjustments in a specific segment. [Pull request annotations](skill-workflows/pr-annotations.md) exposes the behavior-changing choices and hardening concerns at changed locations. Together with the PR description, it gives the meat proxy explicit choices: accept, adjust, defer, or enforce. |
| After merge | [Refine agent guidance](skill-workflows/refine-agent-guidance.md) is manually dispatched against this repository with repeated gaps or decisions that felt improvable. It can test candidate guidance with fresh, isolated trial agents that start from a pinned point A, then produces bounded, evidence-based guidance proposals. True recursive self-improvement (RSI) is a potential next step, not current behavior. |

In this workflow, "meat proxy" means a human reviewer or decision maker. These
steps make the intent, generated implementation, and judgment points easier to
inspect and challenge.

## Current boundaries and improvement areas

The pipeline is intentionally bounded. It optimizes for safe forward progress,
not unlimited autonomous work.

| Area | Current boundary or improvement area |
| --- | --- |
| Intent | A person still defines product intent, scope, plan, and initial approval. |
| Environment | Missing credentials, unavailable tooling, and unsupported repository state can block intake or checks. |
| Decisions | In-scope choices can continue on autopilot when they are recorded. Scope and policy changes still require a new decision. |
| Manual QA | Add a hands-on check alongside unit tests: a person tries the changed workflow and compares what they see with the acceptance criteria. For a web UI, replay the same steps in a headless browser with Playwright, record a short video with FFmpeg, and link it from the draft PR so reviewers can see the behavior. |
| Generated-code comprehension | A post-draft walkthrough is currently manual. The walkthrough helps locate segment-level disagreement, but `plan-to-pr` does not automatically turn that feedback into a new implementation pass. |
| Review limits | Valid work can remain when a fix-cycle cap is reached. The factory needs a durable queue for unfinished work. |
| Delivery | The final review after the last push is not awaited. Readiness, merge, deployment, and rollback remain manual. |
| Improvement | Post-merge learning is manual today. `refine-agent-guidance` requires bounded trials and evidence before changes are accepted; guidance publication still requires separate authorization. A true RSI loop is a major future improvement area. |

> [!NOTE]
> The post-merge feedback loop is not autonomous RSI. It begins with human
> observations, uses controlled evidence, and does not publish or self-modify
> guidance without the required authorization.
