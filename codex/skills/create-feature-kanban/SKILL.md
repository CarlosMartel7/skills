---
name: create-feature-kanban
description: Create or update a Notion Kanban for one accepted feature, with one concise card per implementation step, dependencies, validation details, and review stages; do not use commit names as card titles or create a separate commit plan.
---

# Create Feature Kanban

Turn one accepted feature implementation plan into a usable Notion Kanban. The plan is the source of truth for the feature's scope, decisions, requirements, validation, and implementation expectations. The board represents implementation steps, not commits.

## Input

Receive the Notion URL of the feature implementation plan. Accept a plain URL, a Markdown link, or the labeled form below.

```text
Feature[[FEATURE_PLAN_URL]]
```

Read the actual link destination when Markdown is pasted inside the brackets. Fetch the supplied page and any nested feature content through the Notion integration. Retrieve omitted content before treating the plan as complete.

Use this skill after the feature plan has been reviewed and accepted. If the page is only a feature idea, roadmap entry, or unfinished discovery document, stop and explain that the feature needs an implementation plan first. If material Open Decisions remain unresolved, identify which card boundaries or behaviors they affect and ask for confirmation before creating those cards. Do not invent implementation commitments to hide unresolved decisions.

## Step 1 — Map the implementation steps

Extract the feature's independently verifiable implementation steps from its requirements, decisions, acceptance criteria, and implementation expectations.

- Create one card per implementation step, not one card per commit.
- Use concise step titles such as `Add schema diff model`, `Implement protected-route policy`, or `Verify generated panel update`.
- Never use Conventional Commit messages, commit prefixes, commit numbers, or commit SHAs as the card title.
- Keep the card title focused on the work outcome, not the branch or commit operation.
- Give every card a stable plan key, such as `UPDATE-SCHEMA-S01`, derived from the feature identifier and step order.
- Preserve the plan's order and dependencies. A step cannot be Ready to start until its prerequisites are satisfied.
- Split a step when it has multiple independently reviewable outcomes. Keep related work together when splitting would leave a non-working or meaningless intermediate state.
- Include a final validation or integration step when the feature needs end-to-end verification.
- Use the plan's test choices and acceptance criteria. Do not create a separate commit-plan page or a card whose purpose is merely to name a commit.

For each step, capture:

- Step title.
- Short description of the intended outcome.
- Why the step exists or what it enables.
- Scope and important constraints.
- Files or areas expected to change, marked as proposed when not verified.
- Validation to perform.
- Dependencies on earlier steps.
- Source feature-plan link.
- Test type when the plan identifies one.

Keep the board card body concise. Preserve the full feature plan in its source page; use the card body for the implementation context needed to execute and review that one step.

Keep an expected inventory of plan keys, step count, dependency links, and feature identity for verification. Derive counts from the source instead of assuming a fixed project size.

## Step 2 — Choose or create the destination

Use an explicit destination supplied by the user when one exists. Otherwise, resolve the project home from the feature plan's ancestors and create or reuse the project's `Board` database there. The surrounding Notion page may be named `Kanban`, but the database itself is named `Board`. Do not create a separate `Commit breakdown` page, a private duplicate, or a wrapper page unless the user explicitly requests one.

Look for an existing `Board` for the same project and feature. Reuse the matching database and preserve its ID, cards, relations, views, progress, blockers, approvals, and other human-maintained values. Distinguish a matching board by its source-plan link and feature identity, not by the title `Board` alone. If the intended board is ambiguous, ask before writing to it.

For an existing board, fetch its schema and current records first. Match cards by stable plan key. Add new steps and update source-derived descriptions when the plan changed, but do not erase recorded progress or blockers. If a revised plan key points to different work, reconcile the match before changing the card.

Create a native Notion database named `Board` when no matching board exists. Place it at the resolved project home or at the explicit destination. Verify its title and parent after saving.

## Step 3 — Build the database

Use the connector's current database and property syntax. Read the current Notion-flavored Markdown and view-configuration specifications when needed. Fetch the created data source before populating it or configuring views.

For a new board, use these properties:

| Property | Type | Purpose |
| --- | --- | --- |
| Step | Title | Concise implementation-step title; never a commit name |
| Feature | Rich text or select | Feature identity when the board contains more than one feature |
| Stage | Status | Position in the review workflow |
| Step order | Number | Source-plan order |
| Type | Select | Setup, Implementation, Test, Docs, CI, or another type present in the plan |
| Test type | Multi-select | Test category stated in the plan, when applicable |
| Plan key | Rich text | Stable source identity used for matching and retries |
| Plan order | Number | Dependency-respecting display order |
| Depends on | Relation to this data source | Earlier steps required by this card |
| Blocked | Checkbox | A reported runtime blocker |
| Blocker | Rich text | Description of that blocker |
| Source plan | URL | Original feature implementation-plan page |

Do not add Commit, Commit message, Commit number, Branch, or Commit SHA as required card fields. If an existing legacy board contains such fields, preserve the schema and leave them unused for new feature-step cards rather than putting commit names into them.

Leave unknown blockers, owners, dates, and test types empty. Add them only when supplied by the user or the source plan. Waiting for dependencies and a reported runtime blocker have separate meanings.

### Workflow stages

Use this order from left to right:

1. **Backlog** — planned step awaiting selection.
2. **Ready to start** — selected step whose prerequisites are satisfied.
3. **In progress** — implementation is underway.
4. **Review** — implementation and validation are ready for human inspection.
5. **Awaiting commit** — reviewed work is ready for the human to commit, if the project's workflow uses manual commits.
6. **Awaiting approval** — the human-created change awaits explicit approval.
7. **Approved** — the step has received approval.

Map the first two stages to the to-do group, the active stages to in-progress, and Approved to complete. For a new feature whose steps are pending, initialize every card in Backlog. Carry over more advanced progress only when the source or existing board establishes it.

Set the actual board column order explicitly using supported view controls. If the connector cannot guarantee the order, use numbered status labels consistently and disclose that compatibility choice.

### Card body

Use a short body with this shape:

```markdown
## Outcome

<What this implementation step should make possible.>

## Description

<The concise work context and constraints.>

## Validation

<The command, test, inspection, or acceptance behavior that proves the step.>

## Dependencies

<Earlier step titles or “None”.>

## Source

<Native Notion reference to the feature plan when supported.>
```

Mark projected files and commands as proposed when the source plan does so. Planned validation remains future work until actual results are recorded.

## Step 4 — Configure views

Create or preserve these views over the same data source:

| View | Configuration |
| --- | --- |
| Feature Kanban | Board grouped by Stage, sorted by Plan order, showing Step, Feature, Type, Test type, Blocked, and dependencies |
| All steps | Table sorted by Plan order with Stage, Type, Test type, Depends on, Blocked, and Plan key visible |
| Review queue | Board filtered to Review, Awaiting commit, and Awaiting approval |
| Blocked | Table filtered to Blocked being checked, showing Blocker and Depends on |
| By feature | Table grouped by Feature when the board contains more than one feature |

Use compact cards, readable step-title widths, and quick filters for Feature, Stage, Type, and Blocked when useful. Read the view DSL before configuring grouping, filters, sorting, and display properties. A view name alone does not prove that its filter or grouping works; fetch representative views to verify the saved configuration.

## Step 5 — Populate and verify

1. Create or update cards in bounded batches and retain every returned page ID with its plan key.
2. Create dependency relations after the target cards exist. Use a second pass for forward references.
3. If a batch fails or times out, query by plan key before retrying. Resume only missing or incomplete work.
4. Read back enough records, with pagination, to verify every expected plan key. Check for duplicates, missing cards, incorrect order, and dependency cycles.
5. Inspect representative card bodies, including the first step, a step with dependencies, a test or validation step, and the final integration step.
6. Verify the saved view grouping, filters, sort order, displayed properties, and workflow column order.

The database represents the feature implementation plan and observed progress. It does not represent commits. Return the board link, destination, feature name, step count, available views, initial stage placement, and any incomplete import, unresolved dependency, ordering workaround, or connector warning.

### Completion marker

Change the source feature-plan page's asterisk icon from red to blue when the Kanban creation run is concluded successfully for that feature. Treat the run as concluded when every expected card has been created or synchronized, dependency links are resolved, the cards and views have been read back successfully, and there is no incomplete import or connector error. Cards do not need to be in **Approved**; their initial stage may be Backlog or Ready to start according to the project workflow.

When those conditions are met, update the source plan page icon to `icons/asterisk_blue`. Do not change the icon when card creation, dependency linking, or view verification is incomplete. If the source plan does not use the red-asterisk convention or its icon has been manually changed, preserve the unrelated icon and report that the completion marker was not changed.
