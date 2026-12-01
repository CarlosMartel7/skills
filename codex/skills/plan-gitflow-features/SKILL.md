---
name: plan-gitflow-features
description: Turn an agreed project specification into a GitFlow feature tree with a minimal MASTER bootstrap, a library-purpose table, detailed branch descriptions, and nested dependencies. Publish the plan in Notion or Markdown.
---

# Plan GitFlow Features

Use this skill to turn an agreed project plan into a branch-by-branch implementation document. Write for a developer who already knows GitFlow and needs to decide what belongs in the next branch. Use the language requested for the deliverable. Preserve existing branch names, IDs, commands, and paths when revising a plan.

## 1. Map the work before writing

Read the current specification and any later decisions that change it. Identify the user journeys, chosen stack, data owners, integration boundaries, and deferred work. Trace every in-scope requirement to a branch. Mark an unresolved decision only where it affects what someone can build or verify.

Give each branch one outcome that can be demonstrated and integrated on its own. Name new branches after that outcome, such as `feature/restore-agent-tabs`. Nest a feature beneath the one whose completed behavior it consumes. For a feature that consumes several earlier deliveries, choose one visual parent and name the other inputs in the implementation point that uses them. List each feature once. Check that this order is possible and that completing a parent never requires implementing its children.

## 2. Open with MASTER

Start the document with `MASTER`. Write one or two sentences identifying the initial build, its target environment, and the artifacts in the first commit. Follow with a single copyable command block for the agreed shell. Include the project generator, explicit configuration options, directory change, and commands to add and fetch the selected dependencies. Respect the project's commit policy.

Place a two-column table after the commands. Include each direct library once, using its actual package name. Describe its job in **this project**. For example, one row in a Leme plan would read as follows.

| Library | Purpose |
| --- | --- |
| `rusqlite` | Stores project, worktree, and review records in a local SQLite file so Leme can recover them after a restart. |

Keep the first commit limited to the generated skeleton, dependency declarations, and relevant generated files such as a lockfile. Put the first working product behavior in a feature branch. Move directly from the library table to the feature tree. A project-specific convention earns a line only when it changes how to use this plan.

## 3. Write each feature from the developer's point of view

Use the branch name as a collapsible title. Begin with one concrete sentence about what works when the branch lands. Then describe the implementation point by point, using the following prompts where they apply.

1. **Trigger and inputs.** Name the actual command, shortcut, event, or user action. State which directory, record, configuration value, or approved input it uses.
2. **Behavior.** Describe the steps the program performs and the result the user can observe. For a CLI branch, specify which commands work by the end of this branch. Introduce each later command in the branch that implements it.
3. **Data.** Name the records, who writes and reads them, where they live, and why they must survive. For an integration, describe what crosses the boundary and which component owns the result.
4. **Material edge cases.** Specify the expected behavior on a repeated action, a missing input, or an interrupted operation when that case affects this feature.
5. **Completion check.** Give a reproducible action and expected result. Someone reviewing the parent should be able to run this check before starting a child.

Tailor the bullets to the feature. Omit status and prerequisite fields. Keep the tree focused on implementation; exclude GitFlow tutorials, unsupported estimates, and deferred features.

### Example of sufficient detail

Suppose a branch is responsible for making the current project identifiable from any worktree. A description such as “set up commands and SQLite” leaves both the command and the database without an observable purpose. An implementation brief could say:

- **Outcome.** Running `leme status` from either checkout identifies the same project and the current worktree.
- Resolve the main repository and the current checkout through Git. On first use, record the project ID and main checkout path in a SQLite file outside disposable worktrees. On later runs, reuse the existing record.
- Print the project ID and current worktree path. Keep planning notes in Notion. The local record lets the CLI identify the project even when Notion is unavailable.
- **Verify.** Run the command from two worktrees, then repeat after restarting the CLI. Expect one persistent project ID, the path of each current checkout, and one project record in SQLite.

## 4. Publish and verify

For Notion, name the feature-tree page `Feature report` and place it inside a page named `Git` at the root of the project's teamspace or designated project home (`Leme` for this project). Resolve the project location from the supplied source pages or the user's chosen destination. Reuse the project's existing `Git` page; create it there only if it is missing. Create `Feature report` as a child of `Git`, or update the matching existing report while preserving its page ID and links. Do not create a duplicate or default to Private. An explicit destination supplied by the user takes precedence.

The vision and architecture page is named `Project Summary` and stays at the project root, alongside `Git` and `Kanban`. Reuse it as the source specification when provided; this skill does not create another summary page. The commit-plan page is named `Commit breakdown` and belongs alongside `Feature report` inside `Git`.

For Notion, use real toggle blocks with child toggles inside their parent. For a standalone Markdown tree, use nested `<details>` and `<summary>` elements if the target renderer supports them. Place a link to the source specification once. When revising an existing tree, preserve its destination and stable references.

Compare the saved result with the branch map. Check the branch names, nesting, cross-branch inputs, bootstrap commands, and library table. Expand a parent and a grandchild to verify their content. Report the saved location and any unresolved decision that materially affects execution.
