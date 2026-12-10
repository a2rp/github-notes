# Trigger Workflows with Events

## Goals

Choose when a workflow should run and avoid running expensive or sensitive work on the wrong event.

## Common triggers

A workflow can run on events such as push, pull_request, issues, release, schedule, or workflow_dispatch. Filters narrow an event to selected branches, paths, or activity types.

Example:

~~~yaml
on:
  pull_request:
    branches: [main]
  workflow_dispatch:
~~~

This runs for pull requests targeting main and can also be started manually from the Actions interface when the workflow supports manual dispatch.

A push filter checks commits reaching a branch. A pull_request filter checks proposed changes against a base branch. Scheduled workflows use cron syntax and run with timing rules documented by GitHub; do not use a schedule for urgent real-time work. Some events, including schedule, have default-branch requirements.

Be cautious with pull_request_target and workflow_run. These can run with access to the base repository's token or secrets while processing activity involving untrusted code. Do not check out and execute fork code in a privileged workflow unless you fully understand the security model.

## Exercises

1. Which trigger is useful for a manual run?
2. What does branches: [main] limit in the example?
3. Why can privileged pull request triggers be risky?

## Challenge

Design a workflow that runs on pull requests to main and can be manually started. Name one task it should perform.

## Answers

1. workflow_dispatch.
2. It limits matching pull requests to those targeting main.
3. Untrusted code could potentially access privileged tokens, secrets, or runner resources if the workflow is designed unsafely.

## Further reading

[GitHub Docs: Events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)
[GitHub Docs: Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
