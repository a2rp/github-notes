# Back Up, Archive, Transfer, and Delete Repositories

## Goals

Create a useful repository backup, understand archiving and transfers, and prevent accidental deletion or loss of important data.

## A clone is a source-code copy, not always a full backup

A Git clone contains the repository's Git history and files available to that clone. It does not necessarily include all GitHub-specific data such as issues, pull requests, project boards, releases, settings, discussions, secrets, or audit records. Decide which data matters before calling a clone a complete backup.

A simple local mirror can preserve Git refs:
+
~~~powershell
git clone --mirror https://github.com/OWNER/REPOSITORY.git
~~~
+
A mirror is useful for Git data, but it does not export all repository metadata. Store backups in a secure location, restrict access, and periodically test restoring them. A backup that has never been tested may not be usable.

## Archive a repository

Archiving signals that a repository is no longer actively maintained and makes it read-only for normal collaboration. Before archiving, document the status, identify a successor or fork if relevant, and tell users how to report security concerns. Archiving is reversible by an administrator, but it changes how people can contribute.

## Transfer ownership

A repository transfer can change its owner and related URLs, permissions, integrations, or billing context. Before transferring, check access, package links, automation, webhooks, Pages domains, and documentation links. Confirm the recipient account or organization can accept it and communicate the planned change.

## Delete only after deliberate review

Deletion may remove issues, pull requests, settings, and other data along with the repository. Before deletion, confirm the exact repository name and owner, make and verify any required backup, preserve any release artifacts or important discussions, and obtain the appropriate approval. If uncertain, archiving is often a safer way to stop active changes while retaining the history.

## Exercises

1. Does a Git mirror include all GitHub issues and settings?
2. What should you do before relying on a backup?
3. What is the practical effect of archiving a repository?
4. Name three things to check before transferring a repository.

## Challenge

A project is no longer maintained, but users may still need releases and security contact information. Propose a plan that marks its status, preserves essential data, and avoids accidental destruction.

### Sample answer

Update the README with end-of-maintenance status, supported versions, and security contact. Make and test a restricted backup of Git history and any required metadata or releases. Archive the repository to prevent routine changes while preserving its public history. Transfer only if a successor has agreed and integrations and links have been reviewed.

## Answers

1. No. It preserves Git refs, not necessarily issues, pull requests, settings, secrets, or other GitHub data.
2. Test restoring it and verify that the expected files and history are present.
3. The repository becomes read-only for normal collaboration and is clearly marked inactive.
4. Ownership, permissions, integrations, Pages and DNS, Actions, packages, links, or billing.

## Further reading

- [GitHub Docs: Archiving repositories](https://docs.github.com/en/repositories/archiving-a-github-repository/archiving-repositories)
- [GitHub Docs: Transferring a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/transferring-a-repository)
- [GitHub Docs: Backing up a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/backing-up-a-repository)
