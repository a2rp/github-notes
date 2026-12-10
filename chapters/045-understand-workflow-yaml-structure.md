# Understand Workflow YAML Structure

## Goals

Read a workflow file and understand its name, triggers, permissions, jobs, and steps.

## A small workflow

~~~yaml
name: Basic check

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  greeting:
    runs-on: ubuntu-latest
    steps:
      - name: Say hello
        run: echo "Workflow started"
~~~

The name appears in the Actions interface. The on section lists events. permissions limits what the automatically provided token can do. jobs defines work; each job has a runner and steps. Steps run in order within that job. YAML indentation matters: use consistent spaces, not tabs.

For a real project, add a checkout step using a currently supported version of actions/checkout, then run project-specific setup and tests. Review actions before using them and prefer secure, maintained versions. The example above does not check out source because it only prints a message.

## Exercises

1. Which section defines trigger events?
2. What happens if YAML indentation is incorrect?
3. Why does the sample set contents to read?

## Challenge

Add a second step to the sample that prints a short success message after the first step. Keep indentation consistent and explain the order.

## Answers

1. on.
2. GitHub may reject the workflow or interpret its structure differently.
3. The workflow only needs to read repository contents; minimal permissions reduce risk.

## Further reading

[GitHub Docs: Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
[actions/checkout releases](https://github.com/actions/checkout/releases)
