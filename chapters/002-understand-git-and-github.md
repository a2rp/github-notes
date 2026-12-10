# Understand Git and GitHub

## Goals

Explain the difference between Git and GitHub, and describe how a local change reaches a hosted repository.

## The two tools

Git is a version control system. It records snapshots of files and helps people compare, branch, and combine changes. Git runs on your computer and can work without an internet connection.

GitHub is a hosting and collaboration service for Git repositories. It adds a website, accounts, access permissions, pull requests, issues, discussions, automation, and other project tools. Git and GitHub work together, but they are not the same product.

Think of a local project as your working copy. A commit records a selected change in Git. A remote repository is another copy hosted on GitHub. Push sends your commits to that remote; pull brings remote changes into your local copy.

Example:

~~~text
edit file -> git add -> git commit -> git push -> GitHub
~~~

The GitHub website can also edit a file and create a commit, but the same underlying idea applies: a recorded change is added to repository history.

## A common misunderstanding

Deleting a file from your computer is not the same as deleting it from GitHub. Until you commit and push the deletion, the remote history is unchanged. Similarly, a GitHub repository is not automatically a backup if you never push local commits.

## Exercises

1. Which tool records commits: Git or GitHub?
2. What does pushing do?
3. Is a pull request a Git command?

## Challenge

Explain this workflow to a friend using the terms local copy, commit, remote, and push.

## Answers

1. Git records commits.
2. Push uploads local commits to a remote repository such as GitHub.
3. No. A pull request is a GitHub collaboration feature for proposing and discussing changes; Git supplies the branch and commits.

## Further reading

[GitHub Docs: About Git](https://docs.github.com/en/get-started/using-git/about-git)
