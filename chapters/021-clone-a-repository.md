# Clone a Repository

## Goals

Copy a GitHub repository to your computer and identify the files and history that come with it.

## Clone versus download

Cloning creates a local Git repository connected to the GitHub remote. It includes the committed files and history needed for normal Git work. Downloading a ZIP gives you files but not the usual Git history or remote configuration.

Example:

~~~powershell
git clone https://github.com/OWNER/REPOSITORY.git
cd REPOSITORY
git status
git remote -v
~~~

Replace OWNER and REPOSITORY with the actual account and repository. The clone command normally creates a folder named after the repository. Use a different folder name only when you need it.

For a private repository, your account must have access and Git must authenticate. For a public repository, you can clone without write access, but you still need permission to push. A fork is commonly used when you want to propose changes to a repository you do not control.

After cloning, read the README before running scripts. Inspect package commands and dependencies first, especially in unfamiliar projects.

## Exercises

1. What does a clone preserve that a ZIP download does not normally include?
2. Does cloning a public repository automatically give you permission to push?
3. What command checks the current repository state?

## Challenge

Clone a small public practice repository, inspect its README, and confirm that its origin remote points to the expected URL.

## Answers

1. Git history and repository configuration such as the remote.
2. No. You need write access or must contribute through a fork and pull request.
3. git status.

## Further reading

[GitHub Docs: Cloning a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)
