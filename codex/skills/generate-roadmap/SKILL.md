---
name: generate-roadmap
description: Initialize a concise, business-oriented project roadmap from repository, documentation, and project-workspace context. Use when a project needs an executive roadmap with goals, phased outcomes, metrics, risks, dependencies, resources, governance, assumptions, and leadership decisions.
---

# Generate a business roadmap

Create a shareable roadmap for the project. The roadmap is a business document: it explains why the project matters, what outcomes come next, how progress will be judged, and what leadership must decide. It is not a feature dump, implementation plan, commit plan, or Kanban board.

## Gather context first

Inspect the available project context before writing:

- The repository, contributor instructions, README, product docs, changelog, and current implementation state.
- The project workspace's `Summary`, `Stack`, `Feature Plan`, `Merged`, `PR Audits`, and `Kanban` pages when available.
- Existing feature plans, merged work, active work, blockers, review status, and known dependencies.
- Existing metrics, users, customers, deadlines, team information, and budget evidence.

Use facts from the project rather than asking the user to repeat them. If a critical fact is missing, make the smallest reasonable assumption, mark it clearly in an **Assumptions to confirm** list and in the risks/assumptions table, and continue. Never present an estimate as an actual. Mark estimates with `(est.)`.

## Separate the documents

Keep the business roadmap separate from the feature roadmap and implementation workflow:

- `Roadmap` contains the business roadmap and links to or attaches the feature roadmap.
- `Feature Plan` contains only one-line feature checklist items. Each item links to its own implementation-plan page.
- A feature implementation-plan page contains `TLDR`, `Requirements` (scope, out of scope, decisions, context), and numbered `Step validation` with each step's natural response or expected result.
- A red asterisk icon means the implementation plan is not in Kanban yet. A blue asterisk icon means it is in Kanban.
- Once an implementation plan is accepted, create its commit Kanban directly from the required implementation steps. Do not create a separate commit-plan document unless the user explicitly asks for one.
- `Merged` records merged feature plans or completed work. `PR Audits` keeps the review/audit workflow and links to the merged record. `Stack` records only the project's technology stack.

Do not repeat implementation context inside the business roadmap. Link to the feature plan or implementation page when more detail is needed.

## Roadmap output

Write a roughly two-page document with a one-paragraph executive summary at the top. Use plain language for executives and stakeholders, tables where they improve scanning, and the following structure in this order:

### Executive summary

One paragraph covering the project, the business problem, the intended outcome, the current phase, and the most important near-term decision.

### 1. Overview

- **Vision and business problem:** 2–3 sentences.
- **Top 1–3 business goals:** for each, provide a baseline, target, deadline, and the evidence or assumption behind it.
- **Current project state:** list what is done, in progress, and blocked. Give the overall rating—`On track`, `At risk`, or `Off track`—with one-line evidence-based reasoning.

### 2. Phases

Use 3–5 phases. For each phase include:

- Name and time window. Use quarters or months; do not use exact dates beyond the next six weeks.
- Objective stated as an outcome, not a feature list.
- Short key deliverables written as user or business value and tied to a goal.
- Success metrics with `baseline → target`.
- Exit criteria that must be true before the next phase begins.
- Owner or team, leaving it `TBD` when unknown.
- Dependencies on other phases, teams, vendors, or decisions.
- Confidence level: `High` for the current phase, lower for later phases unless evidence supports otherwise.

Be firm about the current phase. Keep later phases deliberately less specific so the roadmap does not pretend to know what discovery has not established.

### 3. Risks and assumptions

Use a table with exactly these concepts: item, type (`risk` or `assumption`), impact, likelihood, how it will be tested or mitigated, owner, and when the team will know. Put the riskiest assumptions in the earliest phases. Include an **Assumptions to confirm** subsection when any material fact was inferred.

### 4. Dependencies and critical path

Explain what blocks what. Identify the few items that would delay everything if they slip. Distinguish confirmed dependencies from assumptions.

### 5. Resources and budget

Include team size, key roles, and rough cost or capacity per phase when known. Use `TBD` when not known and `(est.)` for estimates. Do not invent named owners, budgets, or staffing commitments.

### 6. Not doing

List ideas deliberately out of scope for the roadmap period, with one short reason each. Move deliverables here if they do not support a stated business goal.

### 7. Governance

State the review cadence, who approves roadmap changes, how progress is reported, and where decisions are recorded. If not known, propose a lightweight default and mark it as an assumption.

End with **3–5 decisions or inputs needed from leadership**. Make each one actionable and explain what it unlocks or what delay it prevents.

## Quality rules

- Tie every deliverable to a business goal. Cut unsupported work or move it to `Not doing`.
- Use real project numbers when available; label every estimate `(est.)`.
- Prefer outcomes, user value, adoption, reliability, revenue, cost, risk reduction, or capacity over internal engineering activity.
- Keep internal jargon and implementation detail out unless it changes a business decision.
- Do not invent certainty, deadlines, metrics, owners, or budget.
- Do not silently convert a feature-plan item into a commitment. Preserve its current status and dependencies.
- Do not create a Kanban board, implementation plan, ticket, or code change unless the user explicitly asks for that next action.

## Save and update

When the user asks to initialize the roadmap in the project workspace, use the project's `Roadmap` page or the documented template teamspace structure. Preserve existing child pages and attachments, especially `Feature Plan`. Create or update only the roadmap content needed for the request.

When a project uses the `Template` teamspace, follow this page map:

`Summary` → executive project summary; `Roadmap` → this business roadmap plus the feature-plan attachment; `Feature Plan` → one-line linked checklist; feature pages → implementation plans; `Merged` → merged work; `Stack` → technology stack; `PR Audits` → audit records plus merged-work link; `Kanban` → commit board created after an implementation plan is accepted.

After saving, return the roadmap link and briefly list any assumptions, missing metrics, or leadership decisions that remain open.
