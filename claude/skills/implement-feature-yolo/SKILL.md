---
name: implement-feature-yolo
description: Implement every remaining step of a feature autonomously, using its Notion feature plan page (Roadmap → Feature Plan) and its Kanban cards (Kanban → Board). Plan the commits yourself (a step is not a commit) and commit as each step is finished, without asking for approval. Publishes no review page; the feature is reviewed later in its pull request. Use when the feature's plan page has a blue asterisk icon and the user wants the whole feature done in one run.
---

# Implement Feature (YOLO)

A feature's plan lives on its own page under `Roadmap → Feature Plan`. Its implementation steps are cards on the Kanban board (`Kanban → Board`). A card is one step, **not** one commit: most steps become one commit, but some need several, and you decide the commit split. This skill works through all of the feature's remaining cards in order without stopping for approval. For each card it implements the step, verifies it, commits it in one or more commits, updates the card, and moves on to the next card.

This is the autonomous version of `implement-feature-step`. It differs in two ways: it doesn't wait for the user (it decides, commits, and keeps going), and it **publishes no review** in Notion. Review pages belong only to `implement-feature-step`, where the user follows each step. A feature built by this skill is reviewed when its pull request is opened, so its commits and the final summary must explain themselves. Everything else (the Notion structure, the icon check, step order, test policy) stays the same.

## Ground rules

- If the feature page doesn't have a blue asterisk icon, don't start (see "Check the feature's icon first").
- Don't ask the user for approval or acceptance at any point. Make the reasonable decision, record it (see 3.4), and continue.
- Work through the cards in `Step order`, and decide the commits yourself (see "Commit separation"). Commits never mix work from non-consecutive cards and never run ahead of the card order.
- Commit locally only. Never push, force-push, open a PR, merge, rebase, amend, or rewrite history.
- Never skip hooks (`--no-verify`) or disable checks to get a commit through.
- Work with the existing Notion pages, database, and stage names. Don't create replacements or change the schema.
- Write to Notion only to update the feature's cards. Never create or edit review pages.
- After every Notion write, read it back to confirm it was saved.
- Keep going by default. Unfinished work already in the worktree is not a reason to stop: finish it and commit it (see "Adopt uncommitted work"). If a situation isn't listed in "When to stop", make the reasonable decision, record it, and continue.
- Stop only for the reasons listed in "When to stop". Stopping is not asking: record why, report it, and end the run.

## 1. Identify the branch, project and feature

### Inputs

The user may give a branch name and the project's teamspace, in plain text or in this format:

```text
Branch[[feature/example]] | Teamspace[[Leme]]
```

They may also give direct links to the feature plan page or the `Board`.

If the conversation has already made the project clear, reuse it. Otherwise, work it out from the repository and the linked project pages. If you still can't tell which project, branch or feature is meant, stop (see "When to stop"); don't guess.

### Repository state

Read the repository instructions, then check the current branch, worktree location, HEAD, and any staged, unstaged, and untracked changes.

- **No branch given:** use the checked-out branch.
- **Branch given, but a different one is checked out:** use that branch's existing worktree. Don't switch the user's current checkout. If there's no worktree for it, stop.
- **Detached HEAD and no branch given:** stop.
- **The worktree has uncommitted changes:** don't stop. Note them, and sort them once you've read the cards (see "Adopt uncommitted work").

Record the starting HEAD so the final summary can list every commit this run made.

### Find the feature plan page

The Notion hierarchy is:

```text
<project teamspace>
├── Roadmap                  (business roadmap; general context)
│   └── Feature Plan         (the list of features to implement)
│       └── <feature page>   (one page per feature: its full plan)
└── Kanban
    └── Board                (the database of step cards)
```

Find the branch's feature page among the children of `Feature Plan`. Use a link the user gave; otherwise match the branch to the feature (for example `feature/update-schema` ↔ `Update Schema`), using the `Feature Plan` list, the page titles, and the `Feature`, `Branch` and `Source plan` properties of the board's cards. If more than one page could match, or none does, stop.

### Check the feature's icon first

Fetch the feature page and read its icon before anything else. The icon is an asterisk whose colour gives the feature's status:

- **Blue asterisk** (`asterisk_blue`): the feature's Kanban cards exist and cover every step needed to finish it. Continue.
- **Red asterisk** (`asterisk_red`): the feature has no Kanban cards yet. **Don't start the run.** Don't read the board, change any card, or touch the code. Tell the user that the feature has no Kanban cards yet, link the feature page, and ask them to create its Kanban board before implementing it. This is the one case where the skill ends by asking the user for something.
- **Any other icon, or none:** stop, and report the icon you found.

### Read the feature plan

Read the whole feature page: TLDR, user outcome, requirements, scope and out of scope, decisions and invariants, acceptance criteria, risks, and open decisions. This page is the main source of truth for what the feature must do. Use `Roadmap` only for general context. Where the page lists open decisions for the implementing agent, settle them using the repository's conventions and record each one (see 3.4).

### Board

The board is the existing database under `Kanban → Board`. Fetch its data source and property schema before querying or updating it, and take the stage names from the schema.

## 2. Build the queue

### Find the feature's cards

Query the database records directly, paginating as needed. Select the cards that belong to this feature by an exact match: a `Source plan` that links to the feature page, or an exact `Feature` or `Branch` value, depending on what the board fills in. Don't match on card titles or partial names, and don't rely on board views, which can hide records. If those properties disagree about which cards belong to the feature, stop.

If the icon is blue but no cards are found, don't create any; stop and report that the icon and the board disagree.

### Check for work already underway

Look at all of the feature's cards in every stage before starting:

- **Ready to start:** not started, unless the worktree holds changes for it; then adopt them.
- **In progress:** another run may have started this card. If the worktree holds its uncommitted changes, adopt them. If it doesn't, treat the card as not started and include it in the queue. If its status says another agent is working on it right now, stop.
- **Review:** usually left by `implement-feature-step`, which stops for the user to commit. Check whether the step's work is already committed on the branch (look for commits matching the card, or the commits suggested in its review report, in `git log` since the branch diverged). If it is, treat the card as done. If it isn't and the worktree holds its changes, adopt them. If it isn't and the changes are nowhere to be found, put the card back in the queue and implement it again.
- **Awaiting approval:** check that its commits exist on the branch (from `Commit SHA` or `git log`). If they do, it's done; if they don't, handle it like a `Review` card.
- **Approved:** done.

### Adopt uncommitted work

Committing a card's finished work is this skill's job, even if an earlier run or the user wrote it. Match each uncommitted file to a card, using the card's body, any review report `implement-feature-step` left for it (including its suggested commits), and the file's contents:

- **Belongs to a card that isn't committed yet:** add that card to the queue at its `Step order` position and mark it as adopted. Handle it in order, so earlier cards are committed first.
- **Unrelated to every remaining card:** leave it out of every commit and list it in the final summary. Don't discard or change it.
- **Can't be separated:** stop only if a file mixes changes for non-consecutive cards or for unrelated work, or if an unrelated change touches a file a remaining card must edit.

For an adopted card, keep the existing work and skip any part of 3.2 that's already done. Run the card's verification and the required checks, finish or fix what's missing within the card's scope, then continue from 3.3. Record the adoption as a decision.

### Order the queue

The queue is every remaining `Ready to start` card (plus any cards resumed above), sorted by the numeric value of `Step order`, not `Plan order`, the title, or alphabetical order. If step orders are missing or duplicated so the order isn't clear, stop.

Check each card's `Depends on` relations and recorded blockers. A dependency counts as done if it's approved, already committed on the branch, or committed earlier in this run. A card whose dependency isn't in one of those states, or that has an unresolved blocker, stops the run when its turn comes.

If the queue is empty, report whether the feature is fully done or waiting on the user, and end the run. Don't recreate cards.

## Commit separation

Cards are steps, so you decide the commits:

- **Default:** one commit per card.
- **Split a card** into several commits when it holds changes that can be reviewed, reverted or tested on their own (for example a refactor that prepares the ground, then the behaviour that uses it).
- **Combine consecutive cards** into one commit only when a card can't stand on its own: its change would leave the project broken, or be meaningless, without the next card's change. Never combine non-consecutive cards, and never combine just to save commits.
- Every commit must leave the project building and its required checks passing.
- Decide the split for each card when you read it (3.1), revise it if the implementation shows a better boundary, and record every split or combination as a decision.

## 3. Work through the queue

Repeat these steps for each card in order. Finish one card completely (committed, recorded, card moved) before starting the next. When two cards share a commit, implement both before committing, then update both cards.

### 3.1 Read the card

Fetch the card's full page body. Compare its scope with the feature plan and the actual code, including what earlier commits in this run changed. Decide the card's commit split.

If the card and the code or the feature plan disagree, choose the approach that best matches the feature plan and the card's intent, and record the decision and why. Only stop if fixing the disagreement would change what the feature does for its users, or would require work that belongs to another card.

### 3.2 Implement

Move the card to `In progress` and confirm it was saved, including a card adopted from a later stage. Then implement only this card. Respect the project's test policy and the step boundaries: an implementation card doesn't take on work from a later test card, and a test card doesn't turn into an unrelated refactor.

Run the verification that matters for this change, plus the project's required checks (build, type-check, lint, tests). Record each command and its actual result.

If something fails, fix it within the card's scope and run the checks again. If you still can't get the required checks to pass after a reasonable effort, stop.

### 3.3 Commit

For each commit planned for this card:

1. Review the diff for this commit. Make sure it contains only the work planned for it: no debug code, stray files, or changes that belong to another card or another of this card's commits.
2. Stage the commit's files by path (or by hunk, when one file holds changes for two of this card's commits). Don't use `git add -A` or `git add .`, so nothing unexpected (secrets, local config, build output) gets in. If an untracked file looks like it shouldn't be committed, leave it out and record it.
3. Write the commit message using the repository's convention (check `git log --oneline -20` and the repository instructions; default to Conventional Commits). Base the subject on what this commit does, which may be narrower than the card title. Since no review page explains the commit, add a short body whenever the reason for the change, or a decision made without asking, isn't obvious from the subject and the diff.
4. Commit. If a hook fails, fix the problem and commit again; a failed hook means no commit was made, so this is a new attempt, not an amend.
5. Confirm the commit exists and record its SHA.

After the card's last commit, confirm the worktree holds nothing beyond files you deliberately left out.

### 3.4 Record the step

Don't write anything to Notion here. Keep this step's notes for the final summary (section 4): each commit's SHA and subject; the verification commands and their actual results; and the decisions made without asking, including the commit split, open decisions settled, and plan/code mismatches. Write them down as you go, so nothing is lost if the run stops later.

### 3.5 Update the card

1. Set the card's commit SHAs (in its `Commit SHA` property when the board has one, otherwise in the card body), listing every commit for the card in order, and keep the card's implementation plan.
2. Move the card to `Awaiting approval` (or `Review` if the board has no such stage) and confirm it was saved. Never mark it `Approved`; that's the user's decision.

If a Notion write fails or times out, read the card back before retrying. If you still can't update the card, don't undo the commits: record what isn't synced and stop.

Then continue with the next card.

## When to stop

Stop the run, without asking for anything, when:

- the project, branch, worktree, or feature page can't be determined
- the feature page's icon is not a blue asterisk (for a red asterisk, ask the user to create the Kanban board, as described above)
- the icon is blue but the board has no cards for the feature, or the card properties disagree about which cards belong to it
- uncommitted changes can't be separated from a card's work (see "Adopt uncommitted work")
- the step order is unclear, or a card's dependency or blocker isn't resolved
- required checks still fail after a reasonable effort to fix them within scope
- fixing a plan/code disagreement would change what the feature does or require another card's work
- another agent is actively working on the branch
- Notion can't be updated, so a card can't be kept in sync with its commits

When you stop:

1. Leave the current step's uncommitted changes in the worktree. Don't commit work that fails its checks, and don't discard it.
2. Record the reason in the card's `Blocked` and `Blocker` properties when the board has them, and leave the card in `In progress`. (Skip this when the run stopped before touching any card.)
3. Keep every commit already made in this run.

## 4. Final summary

When the queue is finished or the run stops, give the user, in the terminal:

- every commit made in this run (short SHA and subject), grouped by step in order, with each step's card link
- the feature's state: all steps done, or which card it stopped at and why
- the decisions made without asking (including any split or combined commits and open decisions settled), and any gaps in verification
- any uncommitted changes left in the worktree

Then end the run. Don't publish a review, don't push, and don't start anything beyond the feature's cards.
