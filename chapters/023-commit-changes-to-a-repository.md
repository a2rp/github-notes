# Commit Changes to a Repository

## Goals

Review a change, stage only the intended files, and record it as a clear commit.

## The commit cycle

A commit records a snapshot of the staged changes. A safe everyday sequence is: inspect status, inspect the diff, stage chosen files, inspect the staged diff, then commit.

~~~powershell
git status
git diff
git add README.md
git diff --staged
git commit -m "Explain local setup in README"
~~~

Stage a specific file when possible. git add . can accidentally include generated files, local configuration, or secrets. A commit message should describe the result, for example “Add keyboard navigation to menu.” Avoid messages such as “changes” or “final.”

If Git says there is nothing to commit, inspect status and confirm that the file was saved. A commit is local until you push it. You can make multiple focused commits before pushing, but this course pushes each completed note separately for practice.

## Exercises

1. What is the staging area for?
2. Which is safer for one-file work: git add file.md or git add .?
3. Is a commit automatically sent to GitHub?

## Challenge

Edit a harmless line in a practice README, stage only that file, inspect the staged diff, and commit it with a clear message.

## Answers

1. It selects the changes that will be included in the next commit.
2. git add file.md, because it limits what is staged.
3. No. Push sends commits to the remote.

## Further reading

[GitHub Docs: About commits](https://docs.github.com/en/pull-requests/committing-changes-to-your-project/creating-and-editing-commits/about-commits)
