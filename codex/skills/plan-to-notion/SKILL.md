---
name: plan-to-notion
description: Create a detailed, evidence-backed project or feature plan in Notion, with outcomes, requirements, boundaries, decisions, assumptions, acceptance criteria, risks, and open questions for later grilling.
---

# Plan to Notion

This skill can be used in any collaboration mode. Follow the active mode's permissions; when publishing is prohibited, provide the draft without publishing.

Receive the destination teamspace name from the user. If it is missing or ambiguous, ask before publishing.

## Discovery before drafting

Inspect the repository, project documentation, existing Notion context, and supplied conversation context before drafting. Extract the project's actual goals, current state, constraints, existing decisions, dependencies, and known risks.

Do not stop merely because a critical fact is missing. Make a reasonable, clearly labeled assumption and add it to the plan's assumptions-to-confirm subsection. Do not turn an assumption into a decision or commitment.

Do not create implementation tasks, a commit Kanban, or detailed commit pages unless the user explicitly requests them. This skill creates the plan that can later be completed through grilling and then decomposed into implementation work.

## Required plan shape

Deliver the plan through the Notion integration. When the user specifies an existing page, update that page and preserve its title and location. Otherwise deliver a page titled `Project Summary` directly at the root of the named teamspace, reusing an existing project summary when present. Do not place it in Private or inside `Git` unless the user explicitly requests that location.

Use the following structure, adapting section names only when the project genuinely needs a different one:

1. **TLDR**

   State the mission of the plan, the intended outcome, and the main constraint in a few sentences.

2. **User Outcome**

   Describe what the user or developer will be able to do when the work is complete. When the work has a meaningful sequence, show it as a concise processing pipeline followed by outcome statements.

3. **Context**

   Explain the existing system, relevant prior decisions, and why this plan exists. Add a short **Assumptions to confirm** subsection containing only assumptions that materially affect the plan.

4. **Requirements**

   Include functional and non-functional requirements. Requirements must be observable or testable where possible.

5. **Scope**

   Explain in paragraphs what this plan covers. Use bullets only when a short list materially improves clarity.

6. **Out of Scope**

   Explain in paragraphs what this plan deliberately does not cover and why. Preserve explicit boundaries instead of silently expanding the work.

7. **Decisions and Invariants**

   Record settled rules, safety constraints, protected behavior, and non-negotiable properties. Put related policy here instead of creating separate policy sections.

8. **Change Classification**

   Add a table only when the work needs explicit change-to-action rules, such as schema changes, migration outcomes, statuses, or conflict handling. Use columns that describe the actual domain rather than generic placeholders.

9. **Other**

   Put feature-specific material here, such as a proposed CLI contract, data format, interaction model, or rollout notes. For CLI plans, use the actual commands as the table columns or entries; do not use a generic `Command` column. Put explanatory notes below the table as paragraphs, not as a second layer of generic metadata.

10. **Implementation Expectations**

    Describe the expected implementation shape at a high level, including an estimated range of reviewable commits when the context supports one and what those commits should accomplish. Do not duplicate detailed commit steps; those belong in a later Kanban or implementation workflow.

11. **Acceptance Criteria**

    Use observable checkboxes. Cover the main requirements, safety behavior, validation, and important boundaries.

12. **Risks**

    Describe the material risks and their mitigations. Keep the focus on risks that could change the design, damage data, or invalidate the outcome.

13. **Open Decisions**

    End with the unresolved decisions that should be answered in later grilling sessions. Include plenty of concrete, decision-shaped questions when the plan is intentionally early. Each question should explain the choice, its consequence, and a recommended answer, but do not force the user to answer before publishing the initial plan.

The initial plan should contain relatively few assumptions and a deliberately substantial Open Decisions section. This is intentional: the plan is the starting point for grilling, not a claim that every design choice has already been settled.

Preserve the user's language unless they request another language. Use plain language and retain the project's actual terminology.

## Publishing and verification

Publish only after the plan has been drafted from the available evidence. Verify the saved page's title, teamspace, parent location, and key sections, then open the saved page in the Notion panel and return its link.

Follow the active mode's tool permissions. If they prohibit publishing to Notion, explain that the plan has not been saved and provide the draft for publication when permitted.
