# Use OpenID Connect for Cloud Deployments

## Goals

Understand how GitHub Actions can exchange a short-lived identity token for cloud access instead of storing a long-lived cloud key.

## OIDC in plain language

OpenID Connect (OIDC) lets a workflow prove its identity to a cloud provider. The provider checks claims such as repository, branch, environment, and workflow, then issues temporary credentials when its trust policy matches. This reduces the need to keep a permanent cloud key in GitHub secrets.

A job that requests a GitHub OIDC token needs the id-token: write permission. This permission allows token issuance; it does not itself grant access to cloud resources. The cloud provider still needs a narrowly scoped trust policy and role.

Example permission:

~~~yaml
permissions:
  contents: read
  id-token: write
~~~

Then use the cloud provider's official authentication action and restrict its trust policy to the intended repository and deployment environment. Test with a non-production role first. Do not use broad wildcard trust rules.

## Exercises

1. What does OIDC replace in many cloud deployment setups?
2. Does id-token: write alone grant permission to modify cloud resources?
3. Name two identity claims a cloud trust rule can restrict.

## Challenge

Design a trust policy in words that permits only the production environment of one repository to assume a deployment role.

## Answers

1. Long-lived cloud credentials stored as static repository secrets.
2. No. The cloud provider must trust the workflow identity and grant the role appropriate permissions.
3. Repository, branch, environment, workflow, or organization.

## Further reading

[GitHub Docs: OpenID Connect](https://docs.github.com/en/actions/reference/security/oidc)
[GitHub Docs: Configuring OIDC in cloud providers](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-cloud-providers)
