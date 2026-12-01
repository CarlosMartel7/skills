---
name: implement-feature-step
description: Implement the next planned step for a Git branch using its Notion Feature report and Kanban cards, with human acceptance before coding and a concise nested Review page before handoff. Use after feature commit planning and Kanban creation are complete.
---

# Implement Feature Step

Implement one planned commit at a time. The user accepts the proposed implementation, reviews the result, and creates the actual commit. Each invocation or continuation handles one card through `Backlog → Ready → In progress → Review`.

## 1. Resolve the branch and project

Accept an optional branch name and project teamspace name, in ordinary text or this form:

```text
Branch[[feature/example]] | Teamspace[[Leme]]
```

Accept explicit links to `Feature report`, `Kanban`, or the `Review` parent page as well. Reuse an unambiguous project context already established in the conversation; otherwise resolve it from the repository and linked project pages. Ask only for missing information that prevents selecting the correct project or branch.

Read the repository instructions, current branch, worktree location, HEAD, and staged, unstaged, and untracked changes. Without a branch argument, use the checked-out branch. An argument selects the branch to work on; it does not authorize editing a different checkout. If it differs from the current branch, locate its existing worktree. If no suitable checkout exists, resolve the mismatch with the user before editing. For detached HEAD without an explicit branch, ask which branch to use. Preserve unrelated work and record the starting state so the review describes only this step's changes.

Resolve the project's Notion pages through the available integration:

- `Git → Feature report`: read the matching branch's full description, implementation points, completion check, and dependencies, including relevant parent features.
- `Kanban`: the existing database at the project root. Fetch its data source and property schema before querying or updating records.
- `Review`: the parent page in the project's teamspace. An explicitly supplied Review destination takes precedence, including a destination in another teamspace. Do not assume that a page and a teamspace with the same name are the same object.

Use `Project Summary` for context and `Git → Commit breakdown` to resolve the source plan when needed. Keep the existing pages and database; do not create replacement plans, boards, or teamspaces. If the intended Review parent is missing or ambiguous, resolve its destination before publishing.

## 2. Select the next step

Query the actual database records, with pagination as needed, for an exact match on the `Branch` property. Support its existing select or multi-select type. Do not match a branch by a substring in a card title, and do not rely on a board view that may hide records.

Read the branch's cards across all stages before choosing new work. Among its `Backlog` cards, select the smallest numeric `Step`. Use the `Step` property, not `Plan order`, title text, or lexical sorting. Missing or duplicate step numbers that make selection ambiguous must be resolved before changing a card.

Before preparing that card, check earlier steps, `Depends on` relations, and recorded blockers. A prerequisite is complete only when its recorded approval establishes that. Do not skip an unfinished or blocked earlier step to implement a later one. Explain the specific dependency or blocker instead.

Handle existing work before advancing:

- A `Ready` card is a proposal awaiting acceptance; its status alone is not permission to implement it. Reuse it instead of selecting the next Backlog card.
- An `In progress` card requires reconciling its existing changes and recorded acceptance before resuming. Do not duplicate another agent's work or claim ownership from its status alone.
- A card in `Review`, `Awaiting commit`, or `Awaiting approval` remains pending human action. Report its link and wait before starting a dependent step.
- If no Backlog card remains, distinguish pending review or approval from a fully approved branch. Do not recreate cards or mark the branch complete merely because Backlog is empty.

Fetch the selected card's complete page body and its relevant source-plan entry. Reconcile its scope with `Feature report` and the actual code. Identify material contradictions before implementation; do not silently rewrite the plan.

## 3. Propose the implementation and wait

Inspect the code needed to explain how this specific step will work. Present the card link, branch, step number, intended behavior, concrete implementation points, likely affected files, and verification approach. Keep this explanation focused on the selected step.

Move that card from `Backlog` to `Ready`, verify the saved value, and ask for the user's acceptance. Use the board's existing equivalent label, such as `Ready to start` or a numbered label, if necessary; do not rename stages or change the schema.

Wait for an explicit acceptance of this card's proposal. Invoking the skill, an existing Ready status, or approval of a previous step is not acceptance of the next implementation. Do not edit product code or run commands that change the repository while waiting. Read-only inspection is allowed.

If the user requests a revised approach, update the proposal and keep the card Ready until accepted. Follow the active collaboration mode's permissions; a skill does not enable implementation in a mode that prohibits it.

## 4. Implement the accepted step

After acceptance, recheck the checkout, selected card, dependencies, and approved scope. If another actor changed the step or its state, reconcile that before proceeding. Set the card to `In progress` and verify the transition before editing.

Implement only the accepted card. Respect the existing project test policy and commit boundaries: an implementation card does not absorb a later test card, and a test card does not become an unrelated product refactor. Run the meaningful verification applicable to this change and the project's required checks. Record commands and actual results, including failures or checks that could not run.

Resolve problems within the accepted scope. If a material discovery changes that scope or approach, explain it and obtain acceptance of the revision before expanding the work. Keep actual blockers visible in the existing `Blocked` and `Blocker` properties when available. Do not move unfinished work or work with unresolved required failures to Review.

Leave the changes uncommitted. Do not create commits, push, open a PR, merge, or advance later cards automatically. Preserve the user's existing index and unrelated changes.

## 5. Publish the step summary

Inspect the final step-specific changes, including new files and any relevant staged changes, against the recorded starting state. Do not summarize the entire branch diff as if it belonged to this step. Check the result against the accepted card and feature requirements.

Publish using real child pages in this hierarchy:

```text
<project teamspace>
└── Review
    └── <exact branch name>
        └── <Step number>
```

Reuse the branch page if it already exists under the chosen Review parent. Its title is the full branch name, including `feature/`; the slash does not create another nesting level. Create a child page titled with the decimal Step value, for example `1`. Match an existing report by its card link or plan key as well as its parent and step before updating it. Preserve human review notes and avoid duplicate pages when retrying or continuing a step.

Write a quick-read summary using the template below. Cover every material change in the planned commit with concise bullets grouped by behavior or responsibility. Include relevant files and the reason or observable effect; do not add one bullet for every trivial edit. A reviewer should understand the whole step without opening a full PR audit.

```markdown
Planned commit: <card title>
Card: <Notion card link> | Feature: <Feature report link>
Base HEAD: <SHA before this step> | Changes: uncommitted

## Changes
- `<file or component>`: <what changed and what it enables or fixes>.
- <Next distinct change, including relevant tests, docs, configuration, or dependencies>.

## Verification
- `<command or manual check>` — <actual result and behavior covered>.
- <Required check not run or failing, with the specific reason, if any>.

## Review notes
- <Material correctness, regression, compatibility, security, or data-handling impact, when applicable>.
- <Concrete finding or limitation: file:line, impact, and required follow-up>.
```

Omit inapplicable bullets and the Review notes section when there is nothing material to report. Separate demonstrated results from code-inspection conclusions and unverified assumptions. Do not claim a commit SHA exists for uncommitted work, or that this step constitutes merge approval. Refresh the report if follow-up changes alter its evidence.

The reporting inspiration is [pr-audit](https://github.com/akitaonrails/my-skills/blob/master/pr-audit/SKILL.md): evidence-backed verification, concrete findings, and relevant compatibility or risk notes. This skill does not invoke that audit or reproduce its full PR-wide checklist. The user runs the full audit separately when the feature PR is ready for merge.

## 6. Hand off for review

Read back the saved report to verify its contents, title, and parents. Add a link to it in the card body without replacing the card's implementation plan. Then change the card to `Review` and verify the saved state. Publishing first ensures the Review card points to its summary.

If a Notion write fails or times out, read back the affected page or card before retrying. Reuse any objects already created. If the report or final transition cannot be confirmed, preserve the implemented code, state exactly what remains unsynced, and do not claim the handoff is complete.

Return the card and report links, a brief result, and any material verification limitation. Stop for human review and the manual commit; do not mark the card Approved or select the next step. On a later request to continue, re-read the current branch and board rather than assuming the previous step has been committed or approved.
