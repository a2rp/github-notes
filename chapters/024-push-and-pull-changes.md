# Push and Pull Changes

## Goals

Send local commits to GitHub and bring remote changes into your local branch safely.

## The three commands

git fetch downloads information about remote commits without merging it into your current branch. git pull fetches and integrates changes into the current branch. git push sends local commits to a remote branch when permissions and history allow it.

Example:

~~~powershell
git status
git pull
git push origin main
~~~

Before pushing, confirm the repository and branch with git remote -v and git branch --show-current. A push can fail if the remote has commits you do not have, if you lack permission, or if branch rules reject the change. Read the error rather than repeating the same command.

If push says the branch is behind, fetch or pull and review the resulting changes. If an authentication prompt appears repeatedly, check the configured credential manager and saved account instead of putting a token in the remote URL.

## Exercises

1. Which command downloads remote updates without integrating them?
2. Which command sends commits to GitHub?
3. Name two reasons a push can fail.

## Challenge

Make a commit in a practice repository, push it, then edit a different file on GitHub. Fetch and inspect the new remote commit before integrating it.

## Answers

1. git fetch.
2. git push.
3. Examples: insufficient permission, remote history is ahead, authentication failure, or protected-branch rules.

## Further reading

[GitHub Docs: Pushing commits to a remote repository](https://docs.github.com/en/get-started/using-git/pushing-commits-to-a-remote-repository)
