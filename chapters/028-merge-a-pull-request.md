# Merge a Pull Request

## Goals

Choose an appropriate merge method and check that a pull request is ready before merging.

## Before merging

Confirm the pull request targets the intended base branch. Review approvals, required checks, open conversations, and the final diff. Merge only when you have permission and the repository's contribution rules are satisfied.

Common merge methods:
- Merge commit keeps the branch commits and adds a merge commit.
- Squash and merge combines the pull request's changes into one commit on the base branch.
- Rebase and merge places commits onto the base branch without a merge commit.

The repository may disable some methods. Teams should choose a consistent approach because history shape affects how changes are traced and reverted.

Example: a pull request with many small “fix typo” commits may be squashed to create one clear main-branch commit. A long-lived feature branch may use a merge commit to preserve its history. Follow the project's policy rather than choosing by habit.

After merging, delete the feature branch if it is no longer needed, then update your local default branch. Check that the merged feature behaves as expected.

## Exercises

1. Which method combines a pull request into one commit?
2. What should you verify before merging?
3. Is deleting the feature branch the same as deleting the merged changes?

## Challenge

Compare the three merge methods in a practice repository. Choose one for a pull request with several small commits and explain why.

## Answers

1. Squash and merge.
2. Correct base, approvals, required checks, resolved discussions, and final changes.
3. No. The branch name can be deleted while the merged commit remains in history.

## Further reading

[GitHub Docs: About pull request merges](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges)
