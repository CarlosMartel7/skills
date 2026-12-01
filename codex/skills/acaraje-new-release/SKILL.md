---
name: acaraje-new-release
description: Cut an authorized Acarajé release by selecting the version, pushing the bump to develop, merging the release PR into master, and publishing a GitHub release with notes.
---

# Acarajé release

1. Identify the Acarajé checkout before making changes. Verify its GitHub remote is `CarlosMartel7/acaraje`, then read `AGENTS.md` and `skills/versioning.md` from that checkout. Confirm the default branch, current release branches, and remote tips. Acarajé uses `develop` for integration and `master` for releases. Fetch remote state and check for an existing release PR, version bump, tag, or release before writing. Resume a matching in-progress release when its version and commit can be verified. Preserve unrelated changes.
2. Compare `origin/master..origin/develop` with the latest published release and inspect behavior changes, including runtime requirements for generated panels. Choose the highest applicable SemVer bump under the versioning policy. Explain the selected bump and its reason. Run the repository build and test suite. Draft release notes from the actual diff, including migration or runtime requirements and verification limits.
3. On `develop`, use `npm version <version> --no-git-tag-version`. Check that the manifest and lockfile agree. Commit the version files with `chore(release): vX.Y.Z`, then push to `origin/develop` without force. Open or reuse the `develop` → `master` PR. State the version, bump rationale, and verification in the PR body.
4. Review the PR and submit approval if GitHub permits the authenticated reviewer to approve it. GitHub does not allow authors to approve their own PRs. Honor required checks, reviews, and branch rules. If a separate approval is required, hand off the PR link to an eligible reviewer. Once the PR is eligible, merge using the repository's supported strategy and record the exact merge SHA.
5. Verify the merged version on `master`. Create or verify the `vX.Y.Z` tag at the merge SHA, then publish the GitHub release with the prepared notes. If a tag or release of that name already exists, verify its target and state before continuing. Treat npm publication as a separate operation when explicitly requested.
6. Verify the published release, tag target, and merged PR. Return the version, links, and check results. If a write, review, or check is blocked, report the last completed step and preserve the prepared work for resumption.
