# Configure Default Branch and Repository Settings

## Goals

Identify important repository settings and make changes deliberately.

## Default branch and settings

The default branch is the branch GitHub opens by default and uses as the base for many repository actions. New repositories commonly use main, but existing projects may use another name. If you rename a default branch, check local clones, open pull requests, automation, deployment settings, and documentation.

Repository settings also control visibility, merge options, features, access, and protections. Make one change at a time and record its purpose. A setting that affects collaborators should be announced before it is changed.

Example: a solo practice repository may have main as its default branch and allow simple pull request merges. A team repository may require review and automated checks before changes reach the protected branch; branch rules are covered later.

Before changing visibility or deleting a repository, read the confirmation text and make a backup if needed. Do not grant broad admin permission just to let someone edit one file.

## Exercises

1. What branch does GitHub usually open first?
2. Name two things to check after renaming the default branch.
3. What is a safer access grant for a person who only needs to contribute code: write or admin?

## Challenge

Inspect a practice repository's General and Branches settings. Write down the default branch and two features that are enabled.

## Answers

1. The repository's default branch.
2. Examples: local clones, open pull requests, workflows, and deployment configuration.
3. Write access is usually more appropriate; use the least privilege that supports the task.

## Further reading

[GitHub Docs: Managing repository settings](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings)
