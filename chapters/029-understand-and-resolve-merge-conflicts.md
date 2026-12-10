# Understand and Resolve Merge Conflicts

## Goals

Recognize a conflict, combine the intended changes, and verify the result before continuing.

## Why conflicts happen

A conflict occurs when Git cannot safely combine changes automatically, often because two branches changed overlapping lines. A conflict is not a failure of Git; it is a request for a person to decide what the final content should be.

Conflict markers in a text file look like this:

~~~text
<<<<<<< current branch
Welcome to the project.
=======
Welcome to our learning project.
>>>>>>> incoming branch
~~~

Edit the file so only the intended final text remains. Remove every marker, then review the whole file; blindly choosing “ours” or “theirs” can discard valid work. Run tests and inspect the diff after resolving.

On a feature branch, one local workflow is to fetch and merge the base branch, resolve conflicts, then push the updated branch. Alternatively, GitHub can resolve simple text conflicts in the browser. If you rebase a branch that is already shared, coordinate with collaborators before updating the remote history.

## Exercises

1. What do conflict markers indicate?
2. Should markers remain in the final file?
3. What should you do after resolving a conflict?

## Challenge

In a practice repository, have two branches change the same sentence differently. Merge one into the other, resolve the conflict by combining both useful ideas, then run a check.

## Answers

1. Git needs a person to decide how overlapping changes should be combined.
2. No. Remove all markers and keep only the intended content.
3. Inspect the diff, run relevant tests, and then commit the resolution.

## Further reading

[GitHub Docs: About merge conflicts](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/addressing-merge-conflicts/about-merge-conflicts)
