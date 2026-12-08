---
name: pr-descriptions
description: >-
  Write or restructure a pull request description that people can scan: a
  short summary of the change's effect, then the main flow diagram, with the
  business cases collapsed right after it, then the approach and key changes,
  a table of open decisions with why each matters, required steps, and
  testing categories and gaps. Supporting detail and a table of decisions
  already made, with why each was accepted or deferred, go in named collapsed
  blocks. Questions for a named person go in a PR comment, not the body.
  Builds on the repository's PR template when one exists, and always uses
  visual-explanations for diagrams, tables, and alerts. Use when writing,
  updating, or restructuring a pull request description, including the draft
  PR body that copilot-review-loop writes.
---

# Pull request descriptions

People scan a pull request (PR) description before they read it. The first
screen tells them what the change does and what they must decide. All other
detail stays in the description, one click away.

Always invoke [visual-explanations](../visual-explanations/SKILL.md) as well,
before you write. It sets how diagrams, tables, and alerts look and when they
help. This skill sets the layout and what stays visible.

Respect the host repository's instructions and PR template. Writing a
description does not authorize posting it: open, edit, or update a PR only
when the task asks for it.

## Inputs and scope

- **The change:** the diff or commits, and the plan, issue, or request that
  explains why.
- **Facts to report:** which testing categories ran and what was not tested,
  open questions with their owners, recorded decisions, and steps that a
  person must do. Use only facts from these sources.
- **The repository's PR template**, if there is one; see
  [PR template](#pr-template).
- **Sections that another skill requires**, such as copilot-review-loop's
  Needs human judgment and hidden marker. That skill decides what they
  contain; this skill decides where they go and what stays visible.

## Order

Without a PR template, use this order. With one, the template's sections set
the order; see [PR template](#pr-template).

1. **Summary.** State what the change does and its effect: which inputs now
   give which results, for users or callers. A topic, event name, or ticket
   number alone is not a summary. Put nothing above it: no heading, alert, or
   table. The only exception is the first heading of a PR template.
   - For a single-effect change, write one or two short, plain sentences.
   - When a change has distinct effects, key exclusions, or a rollout or
     no-op boundary, break it up with short paragraphs or a one-sentence lead
     and 2–4 short bullets rather than packing clauses, parentheticals, or
     long inline symbol lists into one paragraph. Keep internal helper and
     metric names out of the summary.
   - Topic only: "Handle webhook retry events. This is task 2.1."
   - Effect: "Failed webhook deliveries now retry up to three times with
     backoff. Deliveries that fail with a 4xx status still fail at once."
2. **Main flow diagram**, when the change adds or alters a flow, such as a
   request, event, or code path: one diagram that shows the flow and where
   the change acts.
3. **Business cases**, when the change gives different results for different
   inputs: one table of examples, such as users, plans, or requests, with the
   result for each. Put it right after the flow diagram, in a collapsed block
   unless it is about five lines or shorter.
4. **What changed and why.** Lead with one or two short sentences on the
   approach when helpful, then 3–5 short bullets (fewer for small PRs),
   grouped by architectural responsibility — not a file-by-file inventory or
   multi-file bundle.
   - Anchor each bullet on one key entry point, type, flag, setting, or
     dependency (link to the code when helpful) and state one high-level
     responsibility, boundary, or design reason in a single short sentence.
     Do not chain 3–4 separate changes into one long bullet.
   - Leave diff-level mechanics to Files changed: internal helper calls,
     helper deduplications, nil guards, cancellation checks, metric or log
     names, raw enum or constant literals, exact version hashes, and
     transitive dependency bumps (in manifests or lockfiles). Mention a
     meaningful dependency bump in one plain line (the capability it adds or
     why it is needed).
   - Do not repeat branches or outcomes the flow diagram or business-cases
     table already shows, and do not list test files here.
5. **Open decisions** that need a person, such as Needs human judgment, as a
   visible table with one row for each: the decision needed, why it matters
   (what is at stake, and why a person must decide it), and what the PR does
   until then. Collapse the evidence. An item that already has a recorded
   decision, such as an accepted risk or a deferred fix, goes in the table of
   decisions already made instead; see
   [Visible and collapsed](#visible-and-collapsed). When a named person must
   answer, leave their name out of the row and ask them in a PR comment; see
   [Questions for a person](#questions-for-a-person).
6. **Testing.** List the top-level testing categories used (such as unit
   tests, integration or CI suites, and manual or staging QA) and end with
   one short line for what was not tested.
   - Treat **unit tests** as a top-level category (for example, `Unit tests:
     added and passing`). Do not expound on individual unit-test cases or
     repeat scenarios from the flow diagram or business-cases table; at most
     note a key boundary or isolation guarantee in a brief clause if it
     matters to reviewers.
   - Give brief concrete detail for higher-signal verification (integration,
     end-to-end, manual QA, or staging checks) and clearly name what was not
     tested (such as live dependencies, soak, or CI-only suites).
   - Omit routine local commands (formatters, linters, type checks, standard
     test invocations), local tool paths, versions, and commit SHAs. Include a
     command only when it is non-obvious (such as a manual verification step)
     or when the repository's PR template asks for commands.
   - Omit agent pipeline details, reviewer models, effort or fix-cycle
     settings, and local review-loop play-by-play (round counts, line-count
     deltas, rejected finding IDs, intermediate commit lists). Those belong in
     the author's run logs and chat handoff, not the PR body; open or decided
     review items already belong in the decision tables.

Items 1 to 3 are the opening. Do not add empty sections of your own.

## Questions for a person

Do not ask a named person a question in the body, and do not @mention them
there. Write the question in a PR comment that mentions them, one line for
each question, with what the PR does until they answer. Post the comment only
when the task allows writes to the PR, such as when copilot-review-loop opens
it. Otherwise, give the comment text next to the description.

## PR template

Look for the repository's PR template before you write. GitHub reads
`pull_request_template.md` from the repository root, `.github/`, or `docs/`
(in any letter case, as `.md` or `.txt`), and several templates from a
`PULL_REQUEST_TEMPLATE/` folder in one of those places. If the repository has
none, the owner's `.github` repository can supply a default. With several
templates, use the one that fits the change, and say which one you used.

When a template exists, build the body on it:

- Keep its headings, with the same text and level, in their order. Do not
  rename, merge, or reorder them.
- Put the opening at the start of the first section when that section asks
  what the change does or why, such as "Summary", "Description", or "What
  are you trying to accomplish?". Otherwise, put it above the first heading.
- Put each other item under the section that matches it best, and open
  decisions under the section for reviewer attention, if there is one. Put
  items that match no section after the template.
- Treat the template's HTML comments as instructions to the author. Follow
  them, for example by deleting a section that the template says to delete
  when it does not apply. Keep the other comments.
- Keep checklists. Check an item only when the inputs show that it is true.
- When a section does not apply and the template does not say to delete it,
  keep the heading and write "N/A" with a short reason.
- Apply the visible and collapsed rules inside each section.

## Visible and collapsed

- **Keep visible** what a reviewer needs on the first read: the summary, the
  main flow diagram, what changed, the table of open decisions and open risks,
  steps that a person must do (such as a deploy order), and which testing
  categories ran (plus what was not tested). Apart from the main flow diagram,
  keep each point and table cell to one or two short sentences.
- **Collapse supporting detail** into `<details>` blocks: the business cases,
  the reasons and evidence for a point, decisions already made (including
  accepted risks and deferred fixes), secondary diagrams and case tables, and
  long verification output when a PR template or non-obvious manual check
  calls for it. Collapse a part only when it is longer than about five lines;
  leave shorter parts visible, so a small PR often has no collapsed blocks.
  Leave file-by-file inventories, routine CLI commands, and local review-loop
  history out of the PR body rather than collapsing them.
- Put each block under the heading that it supports, and give its
  `<summary>` a name that tells what is inside, such as "Retry timing: delay
  before each attempt".
- **Decisions already made** go in one block, right after the open
  decisions, that holds only their table. Its `<summary>` lists their topics,
  not only their IDs, such as "Decisions already made: retry limit, backoff,
  4xx handling". Give each decision one row: the question, its status (such
  as accepted, deferred, or confirmed), the decision, and why it was accepted
  or deferred. That why is the reason the outcome is acceptable now, such as
  a constraint, evidence, cost, or who confirmed it; it does not restate the
  outcome or its effect. For a deferral, also say when to revisit it.
- **Never collapse** the main flow diagram, an open decision, an open risk, a
  required step, or an alert, at any length. Shorten each list item or table
  cell to one or two short sentences, and collapse only the supporting
  detail.

Put a blank line after `</summary>` and before `</details>`, or the Markdown
inside does not render:

```markdown
<details>
<summary>Retry timing: delay before each attempt</summary>

(diagram or table)

</details>
```

## Boundaries

- Do not invent facts, owners, severities, or results. When the inputs do not
  give a fact, say that it is unknown.
- Keep every fact that a reviewer needs. Collapsing moves detail; it does not
  delete it.
- Writing a description does not authorize pushing, opening, editing, or
  marking a PR ready.

## Synthetic example

This example describes no real system. A draft PR adds retries to a webhook
sender, and one question is open:

````markdown
Failed webhook deliveries now retry up to three times with backoff.
Deliveries that fail with a 4xx status still fail at once.

```text
Deliver(payload)
  |-- 2xx             -> done
  |-- 4xx             -> fail at once
  `-- timeout or 5xx  -> retry with backoff, at most 3 times -> then fail
```

<details>
<summary>Business cases: the result for each delivery outcome</summary>

| Delivery result | Before | After |
| --- | --- | --- |
| 2xx | Done | Done |
| 4xx | Fails at once | Fails at once |
| Timeout | Fails at once | Retries up to 3 times |
| 5xx | Fails at once | Retries up to 3 times |

</details>

## What changed and why

Retries run inside `sender.Deliver`, reusing the existing HTTP client's backoff helper rather than adding a separate retry queue.

- `sender.Deliver` wraps delivery in the retry loop and tracks retry metrics, leaving 4xx responses immediate.
- `webhooks.max_retries` (default `3`) sets the global attempt cap until per-endpoint limits are decided.

## Needs human judgment

| Decision needed | Why it matters | Until decided |
| --- | --- | --- |
| Set the retry limit per endpoint? | Slow receivers may need fewer retries, and the API owners own that trade-off. | One global limit of 3 applies. |

<details>
<summary>Decisions already made: backoff, 4xx handling, per-endpoint metrics</summary>

| Question | Status | Decision | Why accepted or deferred |
| --- | --- | --- | --- |
| Backoff shape? | Accepted | Jittered exponential | It spreads retries after an outage, and the HTTP client already supports it. |
| Retry a 4xx? | Accepted | No | The receiver rejected the request, so a retry gives the same result. |
| Per-endpoint retry metrics? | Deferred | Not in this PR | They help only once per-endpoint limits exist. Revisit with that decision. |

</details>

## Testing

- **Unit tests:** Added and passing.
- **Not tested:** Delivery against a live staging receiver.
````

## Walkthrough cases

| Input | Expected behavior |
| --- | --- |
| Any PR description | Invoke visual-explanations as well, before writing. |
| Large multi-file PR with flows, case tables, many unit tests, and pipeline settings | Break the summary with short paragraphs or a lead and 2–4 bullets when it has distinct effects or exclusions. Keep the main flow diagram, 3–5 single-sentence change bullets anchored on one entry point or setting each (no multi-file bundles, 3–4-clause chains, nil guards, helper deduplications, or test files), open decisions, required steps, and top-level testing categories (unit tests on one line without listing individual cases, plus higher-level suites and what was not tested) visible; collapse business cases and decisions already made; omit routine CLI commands, version hashes, transitive dependency bumps, reviewer settings, and local review-loop play-by-play. |
| Single-effect bug fix with no PR template | Keep the summary to one or two short plain sentences without forcing bullets; add no collapsed blocks or empty sections. |
| Many decisions already made and one open question | The open question is one row in the visible open-decisions table: the decision needed, why it matters, and what the PR does until then. The decisions go in one collapsed block that lists their topics, as a table: question, status, decision, and why it was accepted or deferred. |
| During the run, the user accepted a risk or deferred a fix | Put it only in the table of decisions already made, with why it was accepted or deferred and when to revisit it. |
| An open question names the person who must answer it | Keep its row in the open-decisions table, without the name or an @mention, and say it was asked in a PR comment. Post that comment only when writes to the PR are allowed. |
| The repository has a PR template, and one question is open | Put the opening at the start of the template's first section when it asks what the change does or why. Keep every heading in order, and put the open question under the section for reviewer attention. |
| The PR template explicitly asks for verification commands or manual steps | Include the requested commands or steps in that section alongside what they verify; still omit routine linter/formatter noise and reviewer settings. |
| The template's first section is a checklist | Put the opening above the first heading. Keep the checklist, and check only the items that the inputs confirm. |
| A template comment says to delete a section that does not apply | If the section does not apply, delete it and its comment as told. If it applies, fill it. |
| A template section does not apply, and the template gives no instruction | Keep the heading and write "N/A" with a short reason. |
| The repository has several templates in `PULL_REQUEST_TEMPLATE/` | Use the one that fits the change, and say which one you used. |
| Small documentation-only PR | Write a short summary and a few lines. Add a flow diagram or business cases only when the change has them; add no collapsed blocks or empty sections. |
| The inputs give no owner for an open item | Say that no owner is recorded; do not invent one. |
