# Use Actions, Steps, and Marketplace Actions

## Goals

Read action references, pass inputs, and assess third-party actions before using them.

## Steps and actions

A step in a job either runs a shell command with run or invokes an action with uses. Actions can be published in another repository, defined locally, or packaged for a runtime. The with section passes documented inputs.

~~~yaml
steps:
  - name: Check out source
    uses: actions/checkout@v7.0.1
  - name: Print a message
    run: echo "The source is ready"
~~~

The checkout action places repository files in the runner workspace. Action tags can move as maintainers publish updates. For sensitive workflows, review action source and pin to a verified full commit SHA; if using a version tag, keep it updated and monitor security advisories.

Before adding a Marketplace action, inspect its maintainer, source, permissions, inputs, release history, and dependency behavior. Do not pass secrets to actions that do not need them. Prefer a small, well-reviewed action over a large collection of unknown actions.

## Exercises

1. When do you use run instead of uses?
2. What does with provide?
3. Why review an action's source and permissions?

## Challenge

Find an official action needed for a workflow. Record its purpose, required inputs, latest supported version, and whether it needs a token.

## Answers

1. Use run for shell commands executed by the runner.
2. It supplies inputs to an action.
3. An action runs code in your workflow context and may access files, tokens, or secrets available to the job.

## Further reading

[GitHub Docs: Finding and customizing actions](https://docs.github.com/en/actions/learn-github-actions/finding-and-customizing-actions)
[actions/checkout releases](https://github.com/actions/checkout/releases)
