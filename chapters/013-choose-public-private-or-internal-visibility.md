# Choose Public, Private, or Internal Visibility

## Goals

Choose repository visibility intentionally and understand who can read the repository.

## Visibility choices

A public repository can be viewed by anyone on the internet. People may clone or fork it, so assume its files and history are public. A private repository is limited to you and people or teams you grant access to. Internal visibility is available for repositories owned by eligible GitHub Enterprise organizations and makes the repository available within that enterprise.

Changing a repository from private to public can expose its current content and history. Removing a secret from the latest version does not erase it from old commits or copies others already made. If a secret leaks, revoke it first and follow GitHub's sensitive-data cleanup guidance.

Examples:
- A tutorial with examples and no private data may be public.
- An unfinished client project with confidential data should remain private and use restricted collaborators.
- An enterprise-wide internal tool may use internal visibility if the organization allows it.

Before making code public, inspect the full history, issues, workflow logs, and files for credentials or personal data. A public license is also important because visibility alone does not grant broad reuse permissions.

## Exercises

1. Who can view a public repository?
2. Who can view a private repository?
3. If an API key was committed and then deleted, is the key safe to keep using?

## Challenge

For three example projects, choose a visibility and write one reason and one check you would do before sharing.

## Answers

1. Anyone on the internet.
2. The owner and people or teams granted access, subject to organization policies.
3. No. Revoke or rotate it immediately; deletion from the latest files does not invalidate the leaked key.

## Further reading

[GitHub Docs: About repositories and visibility](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories)
