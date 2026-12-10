# Work with Branches

## Goals

Create a separate line of work, switch safely between branches, and publish a branch for collaboration.

## Why branches help

A branch lets you work on a feature or fix without changing the default branch immediately. Keep the branch focused and give it a descriptive name such as feature/search-filter or fix/mobile-menu.

~~~powershell
git switch -c feature/search-filter
git status
# edit and commit the feature
git push -u origin feature/search-filter
~~~

The first command creates and switches to a branch. The push command publishes it and sets the upstream tracking relationship. Later, git push can often infer the destination.

Before switching branches, check for uncommitted changes. Git may refuse to switch or may carry compatible changes with you. Do not assume a change belongs to the branch you just selected; use git status and git branch --show-current.

When finished, open a pull request to merge the branch. After merging, remove the old branch if it is no longer needed.

## Exercises

1. Why use a feature branch?
2. What does the -u option do on the first push?
3. Which command shows your current branch?

## Challenge

Create a branch named docs/update-installation, edit one documentation line, commit it, and push the branch.

## Answers

1. It isolates work so it can be tested and reviewed before merging.
2. It sets the upstream tracking branch.
3. git branch --show-current.

## Further reading

[GitHub Docs: About branches](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches)
