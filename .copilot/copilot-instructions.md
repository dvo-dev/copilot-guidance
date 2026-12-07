## Human-readable writing

Write explanations and anything likely to be viewed by humans with approximately 80% adherence to ASD-STE100 Simplified Technical English.

- Avoid long inline lists in sentences or paragraphs. Use bullet points for
  distinct items when this makes the text easier to scan.
- Keep short, simple lists inline when they read naturally. Do not turn every
  sentence into a bullet point.

## First implementation plans

Apply this before you write an implementation plan for a code change that adds or changes an API, service, job, data path, internal package/module, or parallel domain type—and re-apply it when a material scope cut or replan removes the complexity that motivated a new package, wrapper, or layer. Also apply it to kickoffs and follow-up directives that ask another session for such a plan or revision. Skip it for documentation-only or trivial changes.

- Do this also when the issue, the kickoff, or I name a design. A named design is an input, not a decision.
- Search for existing entry points, operator or admin paths, engine functions, and existing domain types or packages that already do part of the job. Record each relevant one with `file:line`, its known callers, and its contract. When a proposed package creates an import cycle with an existing domain owner, evaluate colocating on that owner alongside isolating a leaf package. Do not write that no reusable path exists unless you also record the searches that you ran.
- Put each real option in one of these classes:
  - **Reuse, same requirements:** uses as-is or extends existing code in the repository (`file:line`) and meets all stated requirements.
  - **Reuse, changed requirements:** uses as-is or extends existing code in the repository (`file:line`) and is materially simpler, but drops or weakens one or more stated requirements. List each change.
  - **New implementation:** does not use or extend an existing path (unmerged drafts and sibling issue proposals do not count as existing code); state the requirement or risk that no existing path can meet, and list any requirement concessions separately.
- Classify with care:
  - A requirement limits behavior, not code. A change to shared code that keeps the protected behavior is a risk to test, not a requirement change.
  - A gap that a small change can close, such as a branch, a flag check, or a guard, is part of the reuse option. It is not a reason to reject the option.
  - Do not add an option only to reject it.
- Reject an option yourself only when it cannot do the core job, or when it breaks a mandatory safety, authorization, or isolation control. Give the concrete failure and its evidence. If the only cost of an option is weaker stated requirements, put it under "Decision needed" with its list of changes, also when you recommend a different option.
- For the recommended option and each reuse option, check real callers, automatic retries, authorization, impact, reversibility, and recovery. A different ingress can change the risk, but it does not remove mandatory safety, authorization, or isolation controls.
- Put an "Alternatives" section before the task list. Show only real options; do not add options to reach a number. If the recommendation needs a requirement change, ask me before implementation.
- In a kickoff or follow-up directive, quote my request and separate behavioral requirements and binding constraints (existing callers, accepted ADRs, repository policy, or explicit user confirmation) from negotiable issue or draft architecture. Do not prescribe an architecture that I did not confirm; tell the planning session to do these steps.

```markdown
## Alternatives
Searched: <queries and paths>
| Option | Class | Evidence (`file:line`) | Requirement changes | Callers, retries, auth, recovery | Cost |
Recommendation: <option>, because <reason>.
Decision needed: <each option with requirement changes or concessions and its changes, or none>.
```

## Pull request descriptions

- When you write a pull request description, use `/pr-descriptions` to make it clear and easy for people to read.
