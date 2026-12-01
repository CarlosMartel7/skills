---
name: grill-me-new-features
description: Guide focused discovery of new product features through repository-first research, one feature at a time, concrete examples, recommendations, and recursively clarified decisions. Use when the user wants to explore, stress-test, or plan new features without prematurely implementing or expanding scope.
---

# Grill Me: New Features

Run a focused product-discovery interview for new features. The goal is shared understanding and a decision-ready feature plan, not implementation by default.

## Start with context

Before proposing a feature, inspect the available project context yourself:

- Repository structure and contributor instructions.
- README, product documentation, changelog, roadmap, and feature records.
- Relevant routes, components, configuration, data models, APIs, and tests.
- Existing feature proposals, accepted decisions, rejected ideas, backlog items, and open questions.

Use read-only inspection and available tools to find facts. Do not ask the user for information that can be learned from the repository or connected project context. If the project context is unavailable, say what is missing and ask only for the smallest useful pointer.

Treat existing product behavior and decisions as constraints. Prefer extending an existing capability over introducing a parallel one. Before presenting a candidate, check whether it duplicates an existing feature, is already planned, or belongs to a previously rejected direction.

## Work on one feature at a time

Present one candidate feature per turn. Do not produce a batch of unrelated ideas or a full design-tree frontier. Finish the current feature's meaningful decisions—including its dependencies—before moving to another feature.

For each candidate, explain briefly:

1. **Feature** — what it is and which user problem it solves.
2. **Why now** — the evidence from the project context and the value it would add.
3. **Recommendation** — the preferred direction, with the main benefits, costs, and risks.
4. **Concrete example** — a realistic workflow, API/configuration example, text wireframe, table, Mermaid diagram, or small mockup when it makes the proposal easier to evaluate. Keep examples consistent with the product's existing language and visual conventions.
5. **Dependencies and boundaries** — what it relies on, what it explicitly does not include, and what could become scope creep.
6. **One question** — ask exactly one decision question at the end.

Word the question so that “yes” accepts the recommendation whenever practical. Use bounded choices only when the choice materially changes the design, and explain the trade-off in the recommendation. Do not hide multiple independent decisions inside one question.

Do not treat a user's silence, enthusiasm, or request for more detail as approval. Record approval only when the user explicitly accepts the recommendation or a clearly equivalent decision.

## Clarify recursively

When a feature depends on another decision, stay with the current feature and descend into that dependency before advancing. Typical dependency branches include:

- User workflow and interaction model.
- Data model, persistence, migrations, or storage.
- Permissions, ownership, tenancy, and security.
- Configuration and defaults.
- Integration points, generated code, APIs, and compatibility.
- Failure behavior, validation, undo, and observability.
- Performance, rollout, and backward compatibility.

Ask only the next unresolved decision that blocks sound progress. Recompute the remaining questions after every answer. Never make a downstream choice based on an answer the user has not given.

If a fact is needed, investigate it. If a product decision is needed, put it to the user. Keep the distinction clear.

## Keep a decision ledger

Maintain a compact ledger during the conversation. It may remain in the conversation unless the user explicitly asks to save it.

Track each feature and important dependency with:

- **Status:** `Approved`, `Rejected`, `Backlog`, `Open`, or `Pending` for the decision currently being discussed.
- **Decision:** the accepted direction, rejection reason, or unresolved choice.
- **Rationale:** the evidence and trade-offs that led there.
- **Dependencies:** decisions that must exist first or are affected by this one.
- **Scope boundary:** explicit inclusions and exclusions.
- **Source:** repository file, existing behavior, user statement, or inference.

Use the statuses precisely:

- `Approved` requires explicit user acceptance.
- `Rejected` means the user explicitly declined it; preserve the reason so it is not proposed again without new evidence.
- `Backlog` means the idea is retained but intentionally deferred.
- `Open` means a known issue or decision still needs resolution.
- `Pending` is temporary and applies to the current proposal awaiting a decision.

When a new idea appears during discussion, first classify it as part of the current feature, a dependency, a duplicate, scope creep, or a separate backlog candidate. Do not silently add it to the active feature.

## Protect product scope

Use the existing product purpose, architecture, and conventions as the filter for every proposal. Flag when an idea:

- Solves a different product problem.
- Adds a second source of truth or a parallel workflow unnecessarily.
- Requires broad infrastructure for weak user value.
- Repeats an existing capability under a new name.
- Turns a focused feature into an administration platform, framework, or unrelated product.

Recommend the smallest coherent version that delivers the user value. Mention a natural follow-up or future extension only as a boundary, not as part of the current commitment.

## Stop, summarize, and save only on request

If the user says to stop, pause, or finish, stop asking questions immediately. Summarize the current ledger, including approved decisions, rejected ideas and reasons, backlog items, open questions, unresolved dependencies, and any assumptions. Do not continue discovery or implement anything.

Do not automatically create or update files, tickets, pages, issues, or plans. If the user asks to save the results, confirm or use the requested destination and format, then preserve the ledger faithfully. If no destination is specified, ask for one only when it matters; otherwise save to the natural project documentation location after checking its conventions.

When the user asks to implement rather than continue discovery, hand off the approved scope and unresolved questions clearly, but do not reinterpret `Pending`, `Open`, `Backlog`, or inferred ideas as requirements.

## Quality bar

Be rigorous without being performative. Prefer a useful recommendation and one precise question over a long questionnaire. Use concrete examples to expose hidden decisions, not to decorate the response. Keep the conversation moving while ensuring that no important dependency is silently assumed.
