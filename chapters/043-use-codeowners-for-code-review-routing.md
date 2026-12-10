# Use CODEOWNERS for Code Review Routing

## Goals

Route changes to the right reviewers with a CODEOWNERS file and understand what it does not enforce by itself.

## CODEOWNERS basics

A CODEOWNERS file maps path patterns to GitHub users or teams. Store it in the repository root, .github, or docs directory; GitHub uses the first valid file in its documented search order. Owners may be requested automatically when a pull request changes matching files.

Example:

~~~text
# Request the frontend team for web assets
/web/ @example-org/frontend
/docs/ @example-org/documentation
~~~

Replace example names with real usernames or teams that have access. Patterns are similar to .gitignore patterns, and order matters: the last matching pattern takes precedence. Check GitHub's current syntax documentation before relying on complex patterns.

A CODEOWNERS match requests review; it does not necessarily block merging by itself. To require approval, configure branch protection or a ruleset to require code-owner review. Keep ownership maintainable and ensure teams still have active members.

## Exercises

1. What does CODEOWNERS automate?
2. Does adding CODEOWNERS alone always block a merge?
3. What happens when more than one pattern matches a path?

## Challenge

Create a CODEOWNERS example for docs and source code. Explain which team should review a file under each directory.

## Answers

1. It identifies owners and can request their review for changed paths.
2. No. Required approval must be configured in branch rules or a ruleset.
3. The last matching pattern takes precedence according to the documented syntax.

## Further reading

[GitHub Docs: About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)
