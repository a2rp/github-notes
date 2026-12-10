# Secure GitHub Actions Workflows

## Goals

Recognize common workflow risks, reduce job permissions, use trusted actions carefully, and avoid exposing secrets to untrusted code.

## Begin with least privilege

Every workflow job receives a GITHUB_TOKEN. Its permissions determine what that job can do in the repository. Start with a small default, then grant extra access only to the job that needs it.

~~~yaml
permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: npm ci
      - run: npm test
~~~

If a release job must publish a release, grant it the required write permission there instead of making every job writable. For cloud identity, grant id-token: write only to the deployment job. Permission to request an OIDC token is different from permission to modify cloud resources; the cloud role must also be narrowly configured.

## Treat workflow code as privileged code

An action can read files available to its job, access the job token within its permissions, and may be able to read secrets passed to it. Review third-party actions before use. Prefer maintained actions from trusted publishers, pin to a full commit SHA when you need the strongest reference stability, and update pins through a reviewed process. A version tag is easier to read but can move.

Avoid passing secrets on command lines, printing them, or writing them into artifacts. GitHub masks many secret values in logs, but masking is not a substitute for keeping secrets out of output. Avoid exposing deployment secrets to workflows that run code from an untrusted fork.

## Beware of privileged pull request workflows

The pull_request_target trigger runs in the context of the base repository and can receive elevated token permissions or secrets. If it checks out and executes code from an untrusted pull request, that code may act with the base repository's privileges. Do not run pull-request scripts or install pull-request dependencies in a privileged workflow. Use the standard pull_request trigger for ordinary build and test jobs where possible, and keep any privileged labeling or commenting workflow separate from untrusted code execution.

## Separate jobs by trust

For example, run tests without secrets, then require a protected environment before deploying:

~~~yaml
jobs:
  test:
    permissions:
      contents: read
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: ./scripts/test.sh

  deploy:
    needs: test
    environment: production
    permissions:
      contents: read
      id-token: write
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: echo "Use the cloud provider's official OIDC action here"
~~~

Configure the production environment with appropriate reviewers and deployment branch rules. The placeholder does not deploy by itself; the provider login and deploy commands must be configured for your platform.

## Practical review checklist

- Set explicit permissions; start with read-only access.
- Give write permissions and secrets only to the job that needs them.
- Review action source, publisher, maintenance, and permissions.
- Avoid executing untrusted pull request code in a privileged workflow.
- Pin actions to reviewed immutable references when practical, and keep them updated.
- Use environment protection for production, and prefer short-lived OIDC credentials where supported.
- Validate inputs before putting them into shell commands. Quote shell variables and avoid evaluating untrusted text as code.
- Keep generated logs and artifacts free of credentials and personal data.

## Exercises

1. What is the security benefit of declaring contents: read?
2. Why can pull_request_target become dangerous when combined with checking out and running fork code?
3. A test job does not publish code. Does it need contents: write?
4. Is id-token: write itself a cloud access policy?

## Challenge

Review a workflow that grants write-all, exposes a deployment secret to a test job, and runs shell scripts from a forked pull request. List three changes that reduce risk.

### Sample answer

Replace broad permissions with contents: read; remove the deployment secret from the test job and move deployment to a separate protected environment; run fork tests under the unprivileged pull_request trigger and never execute fork code in a privileged pull_request_target job.

## Answers

1. It limits the token to reading repository contents, so a compromised step has fewer repository actions available.
2. The workflow runs with base-repository context, and untrusted code could use permissions or secrets available to that context.
3. No. Read-only permission is sufficient for checkout and tests unless the job has a specific reviewed need to write.
4. No. It permits token issuance. The cloud provider's trust policy and role permissions determine whether and what cloud access is granted.

## Further reading

- [GitHub Docs: Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use)
- [GitHub Docs: Automatic token authentication](https://docs.github.com/en/actions/how-tos/security-for-github-actions/security-guides/automatic-token-authentication)
- [GitHub Docs: Security hardening for GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)
