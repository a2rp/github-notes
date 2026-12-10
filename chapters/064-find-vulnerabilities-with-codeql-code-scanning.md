# Find Vulnerabilities with CodeQL Code Scanning

## Goals

Understand static analysis and CodeQL, choose default or advanced setup, review alerts, and distinguish a finding from a confirmed exploit.

## What code scanning does

Code scanning analyzes source code to find patterns associated with security vulnerabilities and coding errors. CodeQL represents code as data and runs queries to identify flows and patterns that may be unsafe. A finding is an alert to investigate, not an automatic proof that an attacker can exploit the code in your production environment.

The scan may identify a source, such as user input, and a sink, such as a database query. Review the path and understand whether validation or safe APIs break the dangerous flow.

## Choose a setup

GitHub offers default and advanced setup for CodeQL. Default setup is the easiest way to begin for supported repositories and languages. It detects supported languages and manages a standard configuration. Advanced setup provides a workflow file when you need custom triggers, build steps, query suites, or matrix behavior. Avoid enabling both in conflicting ways; review which configuration is active.

For default setup, a repository administrator can use the code scanning settings and select the default option when the repository and plan are eligible. For advanced setup, use GitHub's generated workflow as a starting point, then review language build requirements, permissions, and triggers. Workflow action versions and supported languages change, so follow the current official configuration guide.

A simplified advanced workflow has these logical phases:
+
~~~yaml
name: CodeQL

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: "30 4 * * 1"

permissions:
  contents: read
  security-events: write

jobs:
  analyze:
    # Use the current official CodeQL workflow template and actions.
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: echo "Initialize CodeQL, build if required, analyze, and upload results"
~~~
+
This outline shows triggers and the purpose of permissions. It is not a complete CodeQL workflow; use the generated official template rather than copying an incomplete example into production.

## Triage an alert

Read the alert description, severity, affected file, and data-flow path. Check whether the code path is reachable and whether existing validation changes the risk. Fix the root cause with a safe API or validation, add a regression test when possible, and confirm the alert closes after the new scan. If the result is a false positive, record the technical reason and use the supported dismissal process with a clear explanation.

Prioritize exploitable and high-impact findings, but do not ignore repeated lower-severity patterns. Establish ownership and response expectations so alerts do not remain unreviewed.

## Exercises

1. What does a CodeQL alert tell you, and what does it not prove?
2. When might advanced setup be useful over default setup?
3. Why is a data-flow path valuable when triaging a finding?
4. What should a false-positive dismissal include?

## Challenge

Pick a code scanning alert in a sample project. Trace the input to the reported operation, identify the risk, propose a safe fix, and describe a regression test. If no alert exists, create a small deliberately unsafe example in a private local practice project and analyze it without publishing vulnerable code.

### Sample answer

Trace the untrusted source and the sensitive sink. Replace unsafe string construction with a parameterized API or validate input at the correct boundary. Add a test showing malicious-looking input is handled as data, then rerun the scan and verify the alert is resolved.

## Answers

1. It reports a code pattern that may be risky and provides evidence to review. It does not prove that the application is deployed, reachable, or exploitable.
2. When custom build steps, query suites, triggers, or language configuration are necessary.
3. It shows how data may travel from an input to a dangerous operation and helps identify where to fix the issue.
4. A specific explanation of why the reported path is not a vulnerability in this code, with supporting context.

## Further reading

- [GitHub Docs: Code scanning](https://docs.github.com/en/code-security/code-scanning)
- [GitHub Docs: Default setup](https://docs.github.com/en/code-security/how-tos/find-and-fix-code-vulnerabilities/configure-code-scanning/configure-code-scanning)
- [GitHub Docs: Advanced setup](https://docs.github.com/en/code-security/how-tos/find-and-fix-code-vulnerabilities/configure-code-scanning/configuring-advanced-setup-for-code-scanning)
