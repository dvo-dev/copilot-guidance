# copilot-guidance

Reusable agent skills for intent briefs, code explanations, reviews, pull
request descriptions, implementation planning, and an agentic development
pipeline.

## Workflow documentation

See [Code factory workflows](docs/skill-workflows.md) for Mermaid diagrams of
the current factory loop, its manual boundaries, and each individual skill. The
factory diagram links back to the relevant skill breakdowns.

## Install

With a GitHub CLI version that includes `gh skill`, install all skills for GitHub
Copilot at user scope:

```bash
gh skill install dvo-dev/copilot-guidance --all --agent github-copilot --scope user
```

## Update

```bash
gh skill update --dry-run
gh skill update --all
```

These commands check or update all installed skills, not just this repository's.
To update one skill, use its name, for example
`gh skill update visual-explanations`.

If you installed from the previous `.github/skills/` layout, reinstall once after
the new layout is available on the default branch to refresh the source metadata:

```bash
gh skill install dvo-dev/copilot-guidance --all --agent github-copilot --scope user --force
```

`--force` overwrites local edits to these skills; save any changes first. Start a
new agent session to load the updated skills.

## Optional global instructions

The [global instructions](.copilot/copilot-instructions.md) include writing
preferences, first-plan and kickoff rules, and PR description guidance.
`gh skill install` and `gh skill update` do not install or update this file.

For Copilot CLI, copy its text into `~/.copilot/copilot-instructions.md`, keeping
any existing instructions. Start a new CLI session to load the change.

For the GitHub Copilot app, copy the text into
**Settings > Sessions > App instructions**.

Apply this setup step on each new machine, and repeat it when you change the
global instructions.

Repository-specific workflow documentation rules live in
`.github/copilot-instructions.md`; do not copy that file into global
instructions.

## Development pipeline

Four skills turn an approved plan into a reviewed draft pull request and leave
the final decision to a human:

| Skill | What it does |
| --- | --- |
| `adversarial-review` | Has three isolated reviewers, the top Anthropic and top OpenAI models and Google Gemini 4 Neon, independently review a change (high-recall Stage 1), a plan, or a batch of review findings (Stage 2 proportionality and refactoring tribunal, including inline ADRs/RFCs) at the reasoning effort you choose. The agent verifies each finding before acting on it. |
| `review-fix-loop` | Runs the unit tests and fast checks, then one three-model simplification pass with `surgical-refactoring`, then iterates two-stage `adversarial-review` (Stage 1 recall followed by anonymized Stage 2 triage into `fix_as_is`, `fix_simpler`, or `opt_in_hardening`) and test-first fixes for 1 to 3 fix cycles. Every fix is re-reviewed. |
| `copilot-review-loop` | Opens a draft pull request and iterates with Copilot code review for 1 to 3 fix cycles. It triages findings with Stage 2 `adversarial-review`, fixes CI failures, replies to and resolves threads, requests a review of the final push without waiting for it, and posts a summary for human reviewers. |
| `plan-to-pr` | Chains the others: plan review, implementation, the local loop, a draft pull request, the Copilot loop, a conditional blind post-Simplify read-only audit (when post-Simplify fixes ran), and a handoff. It passes your settings to each skill. |

### Settings

| Setting | Values | Default |
| --- | --- | --- |
| Reviewer effort (`adversarial-review`) | high, xhigh, max | xhigh |
| Copilot review effort (`copilot-review-loop`) | max, balanced (also called medium) | max |
| Fix cycles (each loop) | 1, 2, 3 | 3 |

Set them in your request, for example "run plan-to-pr with max reviewers and 2
fix cycles". For `plan-to-pr`, you can also add a line like
`Dev loop: reviewer effort max; fix cycles 2` to the plan, and you can keep
standing defaults in your personal or repository instructions. In an
interactive session, a skill you start yourself asks once whether to use the
defaults. Unattended runs, and skills called by other skills, never ask. Each
skill passes its settings to the skills it calls.

### Resuming a run

The loops record each finding's progress (committed, pushed, replied,
resolved) and any step under way in the session's own artifact folder. If your
machine sleeps or restarts mid-run, reopen the same session and ask it to
continue: the run picks up where it stopped, without repeating replies or
review requests. A different session cannot see those records and starts a new
run.

Requirements:

- An agent host that can launch subagents on Anthropic, OpenAI, and Google
  Gemini models, with per-subagent model and reasoning-effort settings, such
  as GitHub Copilot CLI or the GitHub Copilot app. Without one of these
  providers, reviews still run but are labeled degraded.
- GitHub CLI authenticated with permission to push, open pull requests, request
  reviews, comment, resolve review threads, and rerun failed workflow runs.
- Copilot code review available for the repository. Max effort is in public
  preview. When the selected level is unavailable, the loop falls back to the
  highest available level below it and says so in its summary.

`plan-to-pr` starts when you ask for it, and when the session that owns an
approved, code-changing plan begins implementing it. To make the automatic
start reliable, add a line like this to your personal Copilot instructions:

```text
When a top-level session starts implementing an approved plan that changes code, invoke the plan-to-pr skill if it is available, unless I say "without plan-to-pr". For adversarial-review, I require the reviewer slots to use the top Anthropic model, the top OpenAI model, and Gemini 4 Neon at the reasoning effort the skill resolves; always pass the model and effort explicitly.
```

## Repository layout

The canonical sources live in `skills/<name>/SKILL.md`, where `gh skill` can
discover them without `--allow-hidden-dirs`. `.github/skills` is a relative symlink
to `../skills`, preserving repository-local discovery without duplicate files.
Edit the files under `skills/`.

If your checkout cannot materialize symlinks, install from the local sources
instead:

```bash
gh skill install . --from-local --all --agent github-copilot --scope user
```

Validate the skill layout and frontmatter without publishing:

```bash
gh skill publish --dry-run
```
