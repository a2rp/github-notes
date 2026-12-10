# Configure Jobs, Runners, and Dependencies

## Goals

Understand how jobs run, choose a runner, and express dependencies between jobs.

## Jobs and runners

A workflow contains one or more jobs. Each job runs on a runner, such as a GitHub-hosted Ubuntu, Windows, or macOS machine, or a self-hosted runner that your organization manages. Steps in the same job share that job's workspace; separate jobs normally run independently and need artifacts or another transfer method to share files.

Jobs can run in parallel by default. Use needs to make one job wait for another.

~~~yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Run tests here"
  package:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - run: echo "Package only after tests pass"
~~~

If test fails, package is normally skipped because it depends on test. Use a self-hosted runner only when necessary; maintainers must patch it and protect it from untrusted workflows.

## Exercises

1. What setting chooses the machine type for a job?
2. What does needs: test do?
3. Can a job automatically read another job's local files?

## Challenge

Create a workflow with lint and test jobs that can run in parallel, then a package job that waits for both.

## Answers

1. runs-on.
2. It makes the job wait for the test job to succeed.
3. No. Separate jobs need an explicit artifact or another storage/transfer method.

## Further reading

[GitHub Docs: Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
[GitHub Docs: GitHub-hosted runners](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners)
