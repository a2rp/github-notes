# Open a Pull Request

## Goals

Propose a focused change, describe its purpose, and give reviewers enough information to evaluate it.

## Base and compare branches

A pull request compares a head branch containing your work with a base branch that should receive it. In a fork, the head can be your fork and the base the original repository. Check both repositories and branch names before opening the request.

A useful pull request explains:
- Why the change is needed.
- What changed.
- How it was tested.
- Any risk, follow-up work, or screenshot needed.

Example title: “Add empty-state message to task list.” The body could say that new users saw a blank page, explain the message added, and state that keyboard navigation and mobile layout were checked.

Use a draft pull request when the work is not ready for final review but early feedback is useful. Keep the branch focused; unrelated formatting changes make review harder. Link the issue with a closing phrase such as “Closes #12” when appropriate.

Before creating the pull request, inspect the changed-file list and diff. Remove debugging output and secrets.

## Exercises

1. What is the base branch?
2. What does a draft pull request communicate?
3. Name two details a helpful pull request body includes.

## Challenge

Open a pull request from a practice feature branch. Include its purpose, a test performed, and one screenshot or explanation of the result.

## Answers

1. The branch that should receive the proposed changes.
2. The change is available for discussion but is not ready for final review.
3. Examples: motivation, summary, test steps, screenshots, risks, or linked issue.

## Further reading

[GitHub Docs: About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
