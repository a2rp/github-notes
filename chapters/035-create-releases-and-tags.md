# Create Releases and Tags

## Goals

Mark a stable project version and publish release notes that help users upgrade.

## Tags and releases

A Git tag names a particular commit, often to mark a version such as v1.2.0. A GitHub release is a page built around a tag; it can include notes and downloadable assets. A tag identifies the source snapshot, while a release communicates what users should know about that snapshot.

Before publishing, run the tests, confirm the target commit, check the version, and review changes since the previous release. Release notes should summarize new features, fixes, breaking changes, and upgrade instructions. If a release is experimental, mark it as a prerelease.

Example semantic version:
- 2.4.1: a patch release for compatible fixes.
- 2.5.0: a minor release with compatible features.
- 3.0.0: a major version that may include breaking changes.

This pattern is a convention; follow the project's own versioning policy. Do not upload binaries you cannot verify or that contain private data.

## Exercises

1. What does a Git tag identify?
2. What additional information can a GitHub release provide?
3. Which version number would commonly change for a backward-incompatible release?

## Challenge

Draft release notes for version 1.1.0 with one feature, one fix, and one upgrade note.

## Answers

1. A particular commit.
2. User-facing notes and downloadable assets.
3. The major version, such as changing 1.x to 2.0.0, under semantic-versioning conventions.

## Further reading

[GitHub Docs: About releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)
