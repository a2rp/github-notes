# Use OpenID Connect for Cloud Deployments

## Goals

By the end of this chapter, you will understand how a GitHub Actions workflow can prove its identity to a cloud provider, how temporary credentials differ from stored access keys, and what a safe trust rule should check.

## The problem OIDC solves

A deployment workflow may need permission to upload a website, publish a package, or update a cloud service. A basic approach stores a long-lived cloud access key in a repository secret. That key can be copied, forgotten, or exposed by a workflow mistake. Rotating it is another task.

OpenID Connect (OIDC) gives the workflow a short-lived identity token. The cloud provider checks the token's claims against a trust policy. If the identity matches, the provider gives the job temporary credentials with the permissions of a chosen role. GitHub does not grant those cloud permissions itself; the cloud account owner configures them.

Think of it as a visitor badge: GitHub issues a badge saying which repository, branch, and workflow is running. The cloud provider checks the badge against its allow-list and then gives access for a limited task.

## The trust chain

1. A workflow job asks GitHub for an OIDC token.
2. GitHub signs a token with identity claims, such as repository, ref, environment, and workflow identity.
3. The cloud provider validates the signature and checks its trust policy.
4. If the claims match, the provider returns temporary role credentials.
5. The job uses those credentials, which expire after a short period.

The workflow needs the `id-token: write` permission to request a token. This permission means “may request an identity token”; it does not mean “may deploy to my cloud account.” Keep other workflow permissions narrow too.

~~~yaml
name: Deploy preview

on:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@v7
      # Add the cloud provider's official login action here.
      # Configure it to assume a limited deployment role.
      - run: echo "Deploy after cloud login succeeds"
~~~

This is a teaching skeleton, not a working cloud deployment: each provider has its own login action and role configuration. Follow the provider's current official instructions. Do not print the OIDC token or temporary credentials in logs.

## Design a narrow trust policy

Imagine the `a2rp/example-site` repository has a production environment. A useful policy should restrict access to the expected GitHub identity, repository, and deployment context. For example, a trust policy can be designed to require the repository `a2rp/example-site` and the environment `production`. If deployment should only happen from `main`, restrict the ref or configure the environment's deployment branch rules as well.

Avoid a broad rule such as “trust any repository in GitHub.” A public repository can be created by anyone, and an overly broad identity match could let an unrelated workflow request your role.

Use separate roles for separate jobs. A test job generally needs no cloud credentials. A preview deployment can use a limited preview role, while a production deployment should be gated by a protected environment and use only the permissions needed to publish the release.

## Debugging checklist

- Confirm the job, rather than only the workflow, has the required `id-token: write` permission.
- Check the exact repository, branch or tag, environment, and workflow identity in the cloud trust policy.
- Check that the cloud role allows only the required actions on the intended resources.
- Use a protected GitHub environment for production approvals and secrets.
- Test with a low-privilege role and inspect provider-side authentication logs.
- Do not add `id-token: write` to every job by habit; grant it only to the job that logs in.

## Exercises

1. In your own words, what does GitHub provide, and what does the cloud provider provide?
2. Does `id-token: write` by itself permit a job to delete a cloud database?
3. Name three claims or deployment details that a cloud trust policy can restrict.
4. Why should a unit-test job usually have no OIDC permission?

## Challenge

Plan a production deployment for one repository. Write down the allowed repository, branch, environment, cloud role, and two protections you would add. Explain how you would keep a test job from using that role.

### Sample answer

- Allow only `a2rp/example-site` and its `production` environment; require `main` as the deployment branch.
- The cloud trust policy accepts only the matching repository and environment identity.
- The role can upload the built site to the one production bucket, but cannot manage users or create other cloud resources.
- Require a reviewer for the protected production environment, and keep the deployment role separate from test and preview roles.
- Give `id-token: write` only to the deployment job. The unit-test job gets read-only repository access and no cloud login step.

## Answers

1. GitHub issues a signed identity token for the workflow. The cloud provider verifies the token, applies its trust policy, and may return temporary credentials for a cloud role.
2. No. The provider must trust the workflow identity, and the assumed role must explicitly have database deletion permission. A well-scoped deployment role should not have it.
3. Repository, branch or tag/ref, environment, workflow identity, or organization.
4. The test job has no reason to access cloud resources. Removing OIDC access reduces the impact of a compromised dependency or workflow step.

## Further reading

- [GitHub Docs: OpenID Connect](https://docs.github.com/en/actions/concepts/security/openid-connect)
- [GitHub Docs: Configuring OpenID Connect in cloud providers](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-cloud-providers)
- [GitHub Docs: Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use)
