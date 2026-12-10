# Review a Pull Request

## Goals

Give useful, respectful feedback that helps verify behavior and improve a proposed change.

## A practical review

Read the pull request description first to understand the problem and intended result. Inspect the changed files and compare the diff with that goal. Run checks or reproduce the behavior when possible. Look for correctness, missing cases, security issues, accessibility, and unnecessary complexity.

Use a comment for a question or suggestion. Use a review decision only when you have reviewed the full change:
- Comment: feedback without an approval decision.
- Approve: the change is ready from your review perspective.
- Request changes: a blocking concern should be addressed before merge.

Example comment: “Could this handle an empty search term? When I submit a blank value, the list currently shows no results.” This states an observable case. Avoid comments about the author; discuss the code and behavior.

A review is not a guarantee that code is bug-free. Automated tests and human review catch different issues. Do not approve a change you did not inspect.

## Exercises

1. Which review decision signals a blocking concern?
2. What makes feedback more useful than “this is wrong”?
3. Does one approval prove that the code has no bugs?

## Challenge

Review a small practice pull request. Leave one positive comment, one question or improvement suggestion, and a final review decision that matches your findings.

## Answers

1. Request changes.
2. It describes the behavior, a reproducible case, and a possible improvement.
3. No. Review reduces risk but cannot prove the absence of defects.

## Further reading

[GitHub Docs: Reviewing proposed changes in a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests)
