# Connect Remotes and Forks

## Goals

Understand remotes, configure a local repository's GitHub connection, and distinguish an original repository from your fork.

## Remotes

A remote is a saved name and URL for another copy of a repository. The name origin commonly points to the repository you cloned or own. A remote named upstream commonly points to the original project when you are working from a fork.

Useful commands:

~~~powershell
git remote -v
git remote add origin https://github.com/OWNER/REPOSITORY.git
git remote add upstream https://github.com/ORIGINAL/REPOSITORY.git
~~~

Only add origin if it is not already configured. If the wrong URL is saved, inspect it before changing it. A remote is a pointer; adding one does not copy, commit, or push files.

In a fork workflow, origin is your copy and upstream is the source project. You push your feature branch to origin, then open a pull request with upstream as the base repository. Update from upstream only after checking the current branch and whether local work is committed.

## Exercises

1. What does origin usually point to?
2. In a fork workflow, what does upstream usually point to?
3. Does adding a remote push your changes?

## Challenge

In a practice repository, add a second remote named practice-source and verify both URLs with git remote -v.

## Answers

1. The repository you cloned or the copy you own.
2. The original project that you forked.
3. No. It only saves a remote name and URL.

## Further reading

[GitHub Docs: Managing remote repositories](https://docs.github.com/en/get-started/git-basics/managing-remote-repositories)
