# Use Labels, Milestones, and Issue Forms

## Goals

Organize issues with shared labels, group work into milestones, and collect consistent reports using forms.

## Organization tools

Labels categorize issues and pull requests. A small vocabulary is easier to maintain than dozens of overlapping labels. Examples: bug, documentation, good first issue, and needs reproduction. Agree on meanings so two people use a label consistently.

Milestones group work toward a release or goal. Add issues with a clear completion target, then review what remains. A milestone is not a substitute for assigning owners or defining acceptance criteria.

Issue forms can prompt reporters for reproducible information. Repository forms live under .github/ISSUE_TEMPLATE and use YAML configuration. A bug form might ask for steps, expected behavior, actual behavior, and environment. Do not require information that reporters cannot reasonably provide.

Example label set:
- bug: behavior is incorrect.
- enhancement: a useful new capability.
- help wanted: maintainers welcome contributions.

## Exercises

1. When would you use a milestone?
2. Why should label names have a shared meaning?
3. Name three fields for a bug-report form.

## Challenge

Design four labels and a bug issue form for a sample calculator project. State which information is required and which is optional.

## Answers

1. To group work toward a release, date, or project goal.
2. Consistent meaning makes filtering and reports useful.
3. Steps to reproduce, expected behavior, actual behavior, and environment are good choices.

## Further reading

[GitHub Docs: Managing labels](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/managing-labels)
[GitHub Docs: Issue forms](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/using-forms-of-automation)
