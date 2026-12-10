# Fork Repositories and Sync Upstream

## Goals

Create your own copy of a repository and bring changes from the source project into your fork.

## Fork workflow

A fork is a GitHub-hosted copy under your account or organization. It lets you experiment or propose changes without write access to the original. In a typical setup, origin points to your fork and upstream points to the source project.

Example local setup:

~~~powershell
git remote -v
git remote add upstream https://github.com/SOURCE/PROJECT.git
git fetch upstream
git switch main
git merge upstream/main
git push origin main
~~~

Use the source project's actual default branch; it may not be named main. Before syncing, commit or stash local changes and confirm you are on the intended branch. Review the merge and resolve conflicts carefully.

When you contribute, push a feature branch to your fork and open a pull request from that branch to the original repository. Read contribution instructions first.

## Exercises

1. In this workflow, what does origin usually name?
2. What does upstream usually name?
3. Why fetch before merging?

## Challenge

Fork a public practice repository, clone your fork, add upstream, and verify both remotes without pushing a change to the source project.

## Answers

1. Your fork.
2. The original project.
3. Fetch updates remote-tracking information so you can inspect what changed before integrating it.

## Further reading

[GitHub Docs: Fork a repository](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/about-forks)
