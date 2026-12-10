# Use Matrices and Reusable Workflows

## Goals

Run the same job across several configurations and share workflow logic safely.

## Matrix strategy

A matrix expands one job into multiple runs using combinations of values. This is useful for testing supported runtime versions or operating systems.

~~~yaml
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest]
    node: [22, 24]
runs-on: ${{ matrix.os }}
steps:
  - run: echo "Test Node ${{ matrix.node }}"
~~~

This creates four job combinations. Add include or exclude rules when not every combination is valid. Large matrices consume more runner time, so test only supported combinations. Use fail-fast settings deliberately; a failure may cancel other combinations.

A reusable workflow is a workflow called by another workflow. The called workflow must declare workflow_call. Reuse centralizes common jobs, but inputs, secrets, permissions, and outputs must be passed intentionally. Do not assume a called workflow automatically receives every secret.

## Exercises

1. How many runs does the sample matrix create?
2. When would you exclude a matrix combination?
3. Why use a reusable workflow?

## Challenge

Design a matrix for tests on two operating systems and two supported runtime versions. State the four combinations and one case you might exclude.

## Answers

1. Four.
2. When a runtime or platform combination is unsupported or redundant.
3. It reduces duplication and helps teams share reviewed workflow logic.

## Further reading

[GitHub Docs: Running variations of jobs](https://docs.github.com/en/actions/using-jobs/using-a-matrix-for-your-jobs)
[GitHub Docs: Reusing workflows](https://docs.github.com/en/actions/sharing-automations/reusing-workflows)
