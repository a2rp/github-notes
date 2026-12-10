# Manage Actions Secrets and Variables

## Goals

Store workflow credentials and configuration safely, and expose them only to the jobs that need them.

## Secrets and variables

A secret is sensitive information such as a deployment credential. A variable is non-sensitive configuration such as a deployment region or feature name. Secrets can be configured at repository, environment, or organization level, subject to policy and access.

Reference a secret only in the step that needs it. Do not print it, write it into an artifact, or place it in a command that may expose it in logs. Masking helps but is not a guarantee against every leak. Use short-lived credentials or OIDC when the service supports them.

Example:

~~~yaml
- name: Deploy
  env:
    DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
  run: ./deploy.sh
~~~

For untrusted fork pull requests, GitHub normally withholds repository secrets and restricts the token. Do not work around this by switching to a privileged trigger that checks out and runs untrusted code. Environments can require approval before protected deployment secrets are released.

## Exercises

1. Is a deployment region normally a secret or variable?
2. Should a secret be echoed for debugging?
3. Why can environment protection be useful?

## Challenge

Design a production deployment job with one sensitive credential, one public setting, and an approval requirement. State which is stored as a secret and which as a variable.

## Answers

1. Usually a variable, if it is not confidential.
2. No. Keep secrets out of logs, artifacts, and committed files.
3. It can require review before a job receives production access or secrets.

## Further reading

[GitHub Docs: Using secrets in GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions)
