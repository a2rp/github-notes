# Protect Branches with Rulesets and Reviews

## Goals

Understand branch protection, create a sensible review process, require checks before merging, and explain how rulesets apply.

## Why protect the default branch?

If anyone can push directly to the default branch, an accidental or unreviewed change can immediately become the shared project state. Protection rules encourage changes to arrive through reviewed pull requests and require important checks to pass.

Typical protections include requiring a pull request, one or more approvals, status checks, resolved review conversations, signed commits, linear history, and preventing force pushes or deletion. Choose rules that improve safety without making routine work impossible.

## Rulesets and branch protection

Rulesets are named groups of rules that target branches or tags. Multiple rulesets can apply to the same branch, and their requirements combine. Traditional branch protection rules are also available. Before changing settings, inspect existing rules so you do not accidentally create conflicting or impossible requirements.

For a small project, a practical starting point for main might require pull requests, one approval, passing CI, and no force pushes. For a solo learning project, strict approval requirements can block your own work; choose a requirement that matches the team and use a documented bypass only when appropriate.

## Review a pull request

A reviewer should understand the goal, inspect the changed files and tests, ask focused questions, and distinguish blocking defects from suggestions. The author should respond to review comments and resolve conversations only after the concern is addressed. A green check means configured automation passed; it does not replace human judgment.

Use CODEOWNERS when certain paths need review from responsible maintainers. Keep the file's patterns accurate and verify that the designated owners can actually review.

## Example merge policy

A balanced policy for a small team could be:

- Direct pushes to main are restricted.
- Pull requests need one approval from another collaborator.
- Unit tests and lint checks must pass.
- All review conversations must be resolved.
- Force pushes and branch deletion are blocked.
- Repository administrators can bypass only for documented emergency recovery.

The precise settings live in repository settings or rulesets and may vary by plan. Test protection on a practice branch before applying broad organization-wide policies.

## Exercises

1. Why require a pull request for the default branch?
2. What does a required status check confirm, and what does it not confirm?
3. What can happen when two rulesets target the same branch?
4. Why might a solo project use different review rules from a large team?

## Challenge

Design branch rules for a three-person project. Include review count, checks, force-push policy, and an emergency bypass rule. Explain how you would avoid blocking normal contributions.

### Sample answer

Require a pull request and one approval, require CI checks and resolved conversations, and block force pushes and deletion. Give an admin a documented emergency bypass for recovery but require a follow-up review. Ensure contributors know how to request reviews and that checks are reliable.

## Answers

1. It creates a review point and allows checks to run before changes become shared default-branch history.
2. It confirms the configured automation completed successfully for that commit. It does not prove the code is correct, secure, or well-designed.
3. Their rules combine; conflicting rules may produce the most restrictive effective requirements.
4. A solo contributor cannot approve their own work as an independent reviewer, while a team can provide peer review.

## Further reading

- [GitHub Docs: About rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets)
- [GitHub Docs: Available rules for rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets)
- [GitHub Docs: About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
