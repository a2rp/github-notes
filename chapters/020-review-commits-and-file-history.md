# Review Commits and File History

## Goals

Use commit history to understand what changed, when it changed, and where a line came from.

## Reading history

A commit is a recorded change with an author, time, message, and unique identifier. The Commits view lists repository history. Opening a commit shows its changed files and a diff: removed lines and added lines. A file's history helps answer how its contents changed. Blame view associates lines with the commit that last changed them; it is a clue, not a complete explanation of intent.

Example investigation:
1. A setup command stopped working.
2. Open the README history.
3. Find the commit that changed the command.
4. Read the full commit diff and nearby discussion.
5. Test the behavior before deciding whether to revert.

A revert creates a new commit that applies an inverse change. It preserves shared history. Rewriting or deleting history is different and can disrupt collaborators, so do not force-push shared branches without coordination.

Commit messages should say what changed and why when the reason is not obvious. Small focused commits are easier to review than one giant commit.

## Exercises

1. What does a commit diff show?
2. Does blame prove why a line was written?
3. What is the advantage of reverting instead of removing a shared commit?

## Challenge

In a practice repository, find the commit that added one line to a file. Summarize its change and write a possible follow-up commit message.

## Answers

1. Lines removed and added by the commit.
2. No. It identifies the commit associated with a line, but context and discussion explain intent.
3. Revert adds a new inverse change while keeping the shared history intact.

## Further reading

[GitHub Docs: Viewing commit history](https://docs.github.com/en/repositories/committing-changes-to-your-project/viewing-and-comparing-commits)
