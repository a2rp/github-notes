# Store Workflow Artifacts and Cache Dependencies

## Goals

Learn the difference between a workflow artifact and a dependency cache, upload a build result, pass files between jobs, and choose what should never be cached.

## Artifact or cache?

Both features store files for a workflow, but they solve different problems.

- An **artifact** is an output created by a run that you want to inspect, download, or pass to another job. Examples: a compiled website, test report, screenshots, or a release bundle.
- A **cache** is reusable input that can make later runs faster. Examples: downloaded npm packages or a package manager's local cache.

If a cache is missing, the job should still be able to download dependencies and succeed. If a required build output is missing, the artifact upload/download step should make that failure visible. Never use a cache as the only copy of a release or user data.

## Upload a build artifact

This example builds a static site and uploads the generated dist directory. Use action versions supported by your GitHub.com or GitHub Enterprise Server installation; action major versions change over time.

~~~yaml
name: Build site

on:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-artifact@v7
        with:
          name: site-build
          path: dist/
          if-no-files-found: error
          retention-days: 7
~~~

The path is relative to the workspace. The error setting catches a misspelled path or a build that did not create the expected directory. A shorter retention period is often appropriate for temporary CI outputs.

To pass the build to another job, make the consumer depend on the producer and download the named artifact:

~~~yaml
  deploy-preview:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: site-build
          path: ./site
      - run: ls -la ./site
~~~

The artifact survives the build job ending, but it is scoped to the workflow run and subject to retention and storage limits. Do not assume a different workflow run can find it automatically.

## Cache dependencies

With a package manager cache, the setup action can often configure caching for you. For npm, the previous example uses cache: npm; it caches npm's download cache, not the node_modules directory. The lockfile helps determine when a useful cache can be restored.

For a manual cache, use a key that changes when dependency inputs change:

~~~yaml
- uses: actions/cache@v6
  with:
    path: ~/.npm
    key: npm-Linux-package-lock-v1
    restore-keys: |
      npm-Linux-
~~~

In a real workflow, add the operating system and a hash of package-lock.json to the key. The exact cache path depends on the package manager and runner. A cache hit is an optimization, not proof that your source code is correct. Continue running installation and tests in a clean, reproducible way.

## Security and common mistakes

- Never store passwords, API keys, signing keys, or private customer data in an artifact or cache.
- Treat downloaded artifacts and restored caches as inputs that need validation.
- Do not use a cache as the only copy of a release or as a substitute for a versioned release.
- Do not use a key that never changes when the dependency lockfile changes.
- Avoid uploading the whole workspace when only dist/ or a test report is needed.
- For untrusted pull requests, be careful about which workflow can write caches that privileged workflows later restore.

## Exercises

1. You want testers to download a ZIP built by CI. Should it be an artifact or a cache?
2. You want to reduce repeated downloads of npm packages. Should it be an artifact or a cache?
3. Why should a cache key include a hash of the dependency lockfile?
4. Why is it unsafe to place an API token in a cache?

## Challenge

Update a simple Node workflow so it installs from the lockfile, builds dist/, uploads the directory as site-build, and fails if dist/ is missing. Then describe one reason you might choose a shorter artifact retention period.

### Sample answer

Use npm ci, run npm run build, then upload dist/ with an artifact action using name site-build, path dist/, and if-no-files-found: error. Keep the artifact only for the period reviewers need it, such as seven days, to avoid retaining disposable outputs unnecessarily.

## Answers

1. An artifact, because the build result is meant to be downloaded after the run.
2. A cache, because dependencies are reusable inputs that can be downloaded again if the cache misses.
3. The lockfile records dependency versions. Its hash changes when dependency inputs change, causing a new cache key rather than reusing an unrelated cache.
4. Other workflows may be able to read restored cache contents. A token could be exposed, and caches are not secret stores.

## Further reading

- [GitHub Docs: Workflow artifacts](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts)
- [GitHub Docs: Dependency caching](https://docs.github.com/en/actions/concepts/workflows-and-actions/dependency-caching)
- [GitHub Docs: Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use)
