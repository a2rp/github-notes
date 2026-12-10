# Store Workflow Artifacts and Cache Dependencies

## Goals

Choose between an artifact and a cache, then share build outputs between jobs without storing secrets.

## Artifact or cache?

An artifact is an output from a workflow run, such as a compiled app, test report, or screenshot. It can be downloaded or passed to another job. A cache stores reusable inputs such as downloaded dependencies so a later run can be faster.

Use an artifact when a person or later job needs the result. Use a cache when a future run can safely reuse downloaded files and rebuild the result. A cache is an optimization, not a permanent backup. Artifacts have retention settings and should not contain credentials or confidential data.

Example upload step:

~~~yaml
- name: Save test report
  uses: actions/upload-artifact@v7.0.2
  with:
    name: test-report
    path: reports/
~~~

To retrieve it in another job, use the matching download-artifact action and artifact name. Keep cache keys specific to lockfiles and platform where needed. Be cautious with caches shared between trusted and untrusted workflows; cached files can affect later jobs.

## Exercises

1. Which is better for a downloadable test report: artifact or cache?
2. Is a dependency cache a backup?
3. What should never be put in an artifact?

## Challenge

Design a workflow that builds a site, uploads the build directory as an artifact, and makes it available to a review job.

## Answers

1. An artifact.
2. No. It is temporary reusable data and can be evicted or expire.
3. Secrets, tokens, private keys, and confidential data.

## Further reading

[GitHub Docs: Storing workflow data as artifacts](https://docs.github.com/en/actions/using-workflows/storing-workflow-data-as-artifacts)
[GitHub Docs: Dependency caching](https://docs.github.com/en/actions/using-workflows/caching-dependencies-to-speed-up-workflows)
[Upload Artifact releases](https://github.com/actions/upload-artifact/releases)
[Download Artifact releases](https://github.com/actions/download-artifact/releases)
