# Use .gitignore Files

## Goals

Keep generated files, local configuration, and secrets out of Git using clear ignore rules.

## How ignore rules work

A .gitignore file lists path patterns that Git should ignore when they are not already tracked. A line with a folder name can ignore that folder; an asterisk matches many characters. Rules can be placed at the repository root or in subfolders.

Example:

~~~gitignore
node_modules/
dist/
.env
*.log
!.env.example
~~~

This ignores installed packages, generated build output, local environment secrets, and log files, but allows an example environment file. Put placeholders in .env.example and keep real values in your local .env.

An ignore rule does not remove a file that was already committed. If a secret was committed, revoke it first. Then remove it from tracking and, if needed, clean it from history. Simply adding it to .gitignore is not enough.

Example check: create a file named notes.log, add a matching rule, and run git status. It should not appear as an untracked change. Use patterns carefully because a broad rule can hide files you meant to commit.

## Exercises

1. What does the pattern *.log match?
2. Does .gitignore untrack a file already committed?
3. Which environment file is usually safe to commit: a real .env or a placeholder .env.example?

## Challenge

Write ignore rules for a Node project that excludes node_modules, build output, log files, and local secrets but keeps the example configuration.

## Answers

1. Files whose names end in .log.
2. No. It only affects untracked files; tracked files need a separate untracking action.
3. A placeholder .env.example, after checking that it contains no secrets.

## Further reading

[GitHub Docs: Ignoring files](https://docs.github.com/en/get-started/git-basics/ignoring-files)
