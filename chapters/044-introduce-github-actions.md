# Introduction to GitHub Actions

## Goals

Explain the main parts of an Actions workflow and identify a first useful automation.

## Workflow building blocks

A workflow is a YAML file stored in .github/workflows. It runs when a configured event occurs. A workflow contains jobs; each job runs on a runner and contains steps. A step can run a shell command or use an action maintained in a repository.

Example idea: on each pull request, check out the source, install dependencies, and run tests. If a test fails, the workflow reports failure so the team can fix the problem before merge.

Hosted runners are managed by GitHub. Self-hosted runners are machines you manage and secure. Use hosted runners for simple learning workflows. Never run untrusted code on a sensitive self-hosted runner unless you have designed strong isolation.

Actions can receive a repository-scoped token and secrets. Give workflows only the permissions they need. A workflow triggered by a pull request from an outside fork should not be given secrets that the contributor could expose.

## Exercises

1. What event can start a workflow?
2. What runs steps in a job?
3. Which is simpler for a first test workflow: hosted or self-hosted runner?

## Challenge

Sketch a workflow that runs when a pull request is opened and runs one test command. Identify its event, job, runner, and step.

## Answers

1. Examples: push, pull_request, schedule, or a manual workflow dispatch.
2. A runner.
3. A hosted runner is usually simpler to start with.

## Further reading

[GitHub Docs: Understanding GitHub Actions](https://docs.github.com/en/actions/about-github-actions/understanding-github-actions)
