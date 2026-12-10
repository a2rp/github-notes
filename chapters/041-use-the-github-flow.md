# Use the GitHub Flow

## Goals

Follow a repeatable path from an idea to a reviewed change on the default branch.

## The flow

GitHub Flow is a lightweight branch-based workflow:

1. Create an issue or otherwise state the problem.
2. Create a focused branch from the default branch.
3. Make and commit the change.
4. Push the branch and open a pull request.
5. Discuss, review, and run checks.
6. Merge when the project rules are satisfied.
7. Delete the finished branch and verify the result.

Example branch: fix/empty-search-message. The linked issue explains why the message is needed. The pull request shows the exact change and test steps. Automated checks run before merge.

Keep branches short-lived and pull requests small enough to review. If the work grows, split it into smaller steps or update the pull request description. A branch protects the default branch from unfinished work, but only review and checks help find problems.

## Exercises

1. Which branch should a new feature branch normally start from?
2. Where do review and automated checks happen?
3. What can you do after merge with the feature branch?

## Challenge

Use a practice repository to make a one-line documentation fix from a branch, open a pull request, review it, merge it, and delete the branch.

## Answers

1. The repository's default branch, unless the project has a different base policy.
2. In or around the pull request.
3. Delete it if it is no longer needed; the merged change remains in history.

## Further reading

[GitHub Docs: GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow)
