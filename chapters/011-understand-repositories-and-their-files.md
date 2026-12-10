# Understand Repositories and Their Files

## Goals

Describe what a repository contains and identify the role of its common files and sections.

## A repository is more than a folder

A GitHub repository holds project files and their version history. It also provides collaboration areas such as Issues, Pull requests, Actions, and Settings. The main branch is often the default branch, but a repository can have many branches.

Typical project files:
- README.md explains the purpose and how to use the project.
- LICENSE states the permissions and conditions for reuse.
- .gitignore tells Git which untracked files to leave out.
- Source files contain the program or documents.
- A workflow under .github/workflows can automate checks.

The history records commits. A branch is a named line of work that can change independently before merging. Repository settings control visibility, collaborators, and branch rules.

Example: a beginner web project could contain index.html, styles.css, README.md, and LICENSE. The browser renders the HTML and CSS; GitHub stores and displays their history. Add build output or secrets only if they belong in version control—generated files and credentials usually should not be committed.

## Exercises

1. Which file explains how to get started?
2. Where are GitHub Actions workflow files usually stored?
3. Is a branch a separate repository?

## Challenge

Sketch a repository for a small calculator project. List five files or directories and explain the role of each.

## Answers

1. README.md.
2. Inside .github/workflows.
3. No. A branch is a separate line of history inside the same repository.

## Further reading

[GitHub Docs: About repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories)
