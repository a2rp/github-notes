# Publish and Consume GitHub Packages

## Goals

Understand package registries, publish a package from a workflow, authenticate to install packages, and avoid leaking credentials.

## What GitHub Packages does

GitHub Packages hosts versioned software packages alongside source code. Depending on the ecosystem, it can store container images, npm packages, Maven artifacts, NuGet packages, Ruby gems, and other supported formats. A package version is a releaseable output; it is different from a workflow cache, which is only an optimization.

Before publishing, decide whether the package should be public or private, who can read it, how versions are chosen, and which repository owns the publishing workflow. Package visibility and access rules may differ by registry and account plan, so verify the current registry documentation.

## Publish through Actions

A publishing workflow normally checks out source, builds and tests it, authenticates to the registry, and publishes a version. For a container image, a workflow needs narrowly scoped package permissions. The example below shows the shape, not every registry-specific login option:

~~~yaml
permissions:
  contents: read
  packages: write

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: echo "Build and test the package"
      - run: echo "Authenticate and publish with the registry's official instructions"
~~~

Give packages: write only to the publishing job. Use the repository's GITHUB_TOKEN when the registry and package access configuration support it. For packages that need a separate credential, use a narrowly scoped secret, rotate it, and never print it. Do not publish arbitrary pull request code with write credentials.

## Versioning and consumption

Give each release a meaningful immutable version, such as 1.2.0, and publish again under a new version rather than replacing an existing version unpredictably. Consumers should pin a version or a deliberate range according to their release policy. For container deployments, consider pinning an image digest when exact content matters.

A package may need to be linked to its source repository or explicitly granted repository access. If installation returns unauthorized, check the package visibility, access settings, owner or namespace, registry URL, token scope, and whether the workflow or developer account has read permission.

## Exercises

1. How is a package different from a dependency cache?
2. Which job should receive packages: write?
3. Why should a production release have a distinct version?
4. A colleague gets an unauthorized error while installing a private package. Name two things to check.

## Challenge

Design a workflow for publishing a container package after tests pass. State its minimum token permissions, how you will choose the version, and how a consumer will authenticate.

### Sample answer

Run build and tests first with contents: read. Publish in a separate job with contents: read and packages: write, and only after tests pass. Use a unique release tag or version, configure the package to grant the intended consumer access, and use the supported GitHub token or a least-privilege credential without printing it.

## Answers

1. A package is a versioned deliverable intended to be installed or deployed. A cache is disposable reusable data intended to speed up a workflow.
2. Only the package publishing job.
3. Consumers can identify, pin, audit, and roll back to a known release.
4. Check visibility and package access, token scopes, owner/namespace, registry URL, and repository association.

## Further reading

- [GitHub Docs: Introduction to GitHub Packages](https://docs.github.com/en/packages/learn-github-packages/introduction-to-github-packages)
- [GitHub Docs: Configuring a package's access control and visibility](https://docs.github.com/en/packages/learn-github-packages/configuring-a-packages-access-control-and-visibility)
- [GitHub Docs: Publishing packages with GitHub Actions](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
