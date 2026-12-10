# Automate Dependency Updates with Dependabot

## Goals

Understand Dependabot alerts and version updates, configure a basic update schedule, review generated pull requests, and handle conflicts safely.

## Alerts and update pull requests

Dependabot features help maintain the software supply chain. Security alerts tell you that a dependency may be vulnerable. Security updates can propose a change intended to fix a vulnerable dependency. Version updates propose routine upgrades on a schedule. An alert is not proof that your application is exploitable, and a version update is not automatically safe; review its changelog and run your tests.

## Configure version updates

Create .github/dependabot.yml on the default branch. This example checks npm packages and GitHub Actions references weekly:

~~~yaml
version: 2
updates:
  - package-ecosystem: npm
    directory: /
    schedule:
      interval: weekly
    open-pull-requests-limit: 5

  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
~~~

The directory identifies where the dependency manifest or lockfile lives. For a monorepo, create an entry for each relevant directory. Supported ecosystem names and configuration options are documented by GitHub; use the exact spelling from the current reference.

## Review a Dependabot pull request

Read the summary and release notes. Check which direct or transitive dependencies changed, whether the lockfile diff is expected, and whether the package publisher and source are trustworthy. Run unit tests, integration tests, and security checks. If checks fail, determine whether your code relies on changed behavior instead of merging to clear the queue.

Group updates only when you can still review and roll back them clearly. A large group may reduce pull-request noise but makes it harder to identify which change caused a regression. Use update limits to prevent an unmanageable backlog.

## Security updates are different

Security updates may be configured separately from version update schedules. Enable repository security features as appropriate, and respond to critical vulnerabilities promptly. If there is no safe fix, document compensating controls, risk owner, and a review date rather than silently ignoring the alert.

Do not configure automatic merging of all dependency pull requests without conditions. If you use auto-merge, require successful checks and keep dependency scopes and test coverage appropriate.

## Exercises

1. What is the difference between an alert and a version update?
2. Where does dependabot.yml belong?
3. Why should generated dependency pull requests still be reviewed?
4. What trade-off does grouping many updates create?

## Challenge

Add npm and GitHub Actions update entries to a repository. Open a sample update pull request or inspect one, verify tests, check the lockfile diff, and write a short review decision.

### Sample answer

Put version: 2 and an updates list in .github/dependabot.yml on the default branch. Set each ecosystem's directory and interval, then review the resulting updates as ordinary code changes. Merge only after expected dependency changes and project checks are understood.

## Answers

1. An alert identifies a known vulnerability. A version update proposes a newer version, which may or may not address a security issue.
2. At .github/dependabot.yml or .github/dependabot.yaml in the repository's default branch.
3. Updates can change behavior, introduce incompatibilities, or interact with application assumptions.
4. Grouping reduces noise but makes individual changes harder to attribute and revert.

## Further reading

- [GitHub Docs: About Dependabot](https://docs.github.com/en/code-security/dependabot)
- [GitHub Docs: Configure version updates](https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/secure-your-dependencies/configure-version-updates)
- [GitHub Docs: Dependabot configuration options](https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/configuration-options-for-the-dependabot.yml-file)
