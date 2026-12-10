# Create a Repository

## Goals

Create a repository with a clear name, appropriate visibility, and an initial file that explains its purpose.

## Before creating it

Choose a short name that communicates the project, such as recipe-book or weather-dashboard. Decide whether the contents should be public or private. Add a concise description. If you are starting directly on GitHub, adding a README makes the repository easy to understand. You can also choose a license and a .gitignore template.

If you already have a local project with commits, avoid creating a remote that has a separate first commit unless you know how to merge the histories. A simple approach is to create an empty remote, then connect and push the existing local repository.

Example with GitHub CLI from an existing local Git repository:

~~~powershell
gh repo create weather-dashboard --public --source=. --remote=origin
~~~

Use --private for private code. If you have not initialized the local directory, create the remote on GitHub first or initialize Git locally before using --source.

After creation, verify the repository URL, visibility, default branch, and first files. Do not upload passwords, API keys, or private data.

## Exercises

1. Suggest a clear repository name for a simple budget calculator.
2. Which flag makes the CLI-created repository private?
3. Why might an existing local repository need an empty remote?

## Challenge

Create a practice repository, add a one-sentence description, and write a README with project purpose and status.

## Answers

1. Example: budget-calculator.
2. --private.
3. A separate remote README commit may create a different history that must be merged with local commits.

## Further reading

[GitHub Docs: Creating a new repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository)
