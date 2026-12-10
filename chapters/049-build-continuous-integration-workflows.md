# Build Continuous Integration Workflows

## Goals

Create a simple continuous integration (CI) workflow that installs project dependencies and runs tests on proposed changes.

## Example: Node project

Save this as .github/workflows/ci.yml. It assumes package.json and package-lock.json exist and the project defines an npm test script.

~~~yaml
name: Node CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7.0.1
      - uses: actions/setup-node@v7.1.0
        with:
          node-version: 24
      - run: npm ci
      - run: npm test
~~~

CI repeats checks on a clean runner so failures are visible to contributors. If your project uses another language, use its supported setup action and documented install and test commands. Lockfiles make dependency installation more repeatable.

A green workflow means the configured checks passed; it does not prove the entire project is correct. Add tests for important behavior and keep workflows fast enough that people run them.

## Exercises

1. Why run tests on pull requests?
2. What file does npm ci normally need for repeatable installs?
3. Does a green test prove there are no bugs?

## Challenge

Adapt the workflow for a small project with a lint command. Add a lint step before tests and explain what each check catches.

## Answers

1. It catches problems before proposed changes merge.
2. package-lock.json.
3. No. It means only that configured checks passed; tests may not cover every behavior.

## Further reading

[GitHub Docs: Building and testing your code](https://docs.github.com/en/actions/automating-builds-and-tests)
[actions/setup-node](https://github.com/actions/setup-node)
