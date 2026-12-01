---
name: pr-develop
description: Push the current branch and open a detailed pull request into develop, explaining every commit. Use when the user types /pr-develop or asks for a detailed PR to develop.
---

# PR to develop

1. Check that the worktree is clean. If it isn't, ask before committing anything.
2. Push the branch (never force-push).
3. Open a PR into `develop` with `gh pr create`. If the branch already has an open PR, update
   its description instead.
4. In the description, explain every commit in order: what it changes, in which files, and why.
   Read each commit's diff rather than relying on its message. End with the real results of the
   build and tests, and any known limits.
5. No co-author lines or agent attribution. Never merge.
6. Give the user the PR link.
