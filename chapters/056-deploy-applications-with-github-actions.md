# Deploy Applications with GitHub Actions

## Goals

Build a safe deployment pipeline, separate testing from release, use environments for approvals, and understand how rollback fits into deployment planning.

## A deployment pipeline in stages

A workflow should prove a change is ready before it affects users. A common sequence is:

1. Check out the exact commit.
2. Install dependencies reproducibly.
3. Run linting, tests, and a production build.
4. Create a versioned artifact.
5. Deploy the same artifact to a preview or staging environment.
6. Run a smoke test.
7. Promote the verified artifact to production after approval.

Building once and promoting the same artifact avoids differences between what was tested and what was released. Keep deployment commands and credentials specific to the target platform.

## Protect production with an environment

GitHub environments can hold environment-specific secrets and variables, record deployments, and apply protection rules such as required reviewers or allowed deployment branches. Create an environment such as production and reference it from the deployment job.

~~~yaml
jobs:
  test:
    permissions:
      contents: read
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: npm ci
      - run: npm test
      - run: npm run build

  deploy-production:
    needs: test
    environment: production
    permissions:
      contents: read
      id-token: write
    runs-on: ubuntu-latest
    steps:
      - run: echo "Authenticate with the hosting provider and deploy the verified build"
~~~

This is a structure example, not a complete deploy command. Configure the environment in repository settings and add your provider's supported authentication and deployment steps. Prefer OIDC temporary credentials when supported; limit the cloud role to the deployment target.

## Make deployment observable and recoverable

Give deployments clear names, attach a commit or release version, and record the URL or service revision. A smoke test might request a health endpoint or load the home page and check for a successful response. Do not print credentials or sensitive response bodies in logs.

Plan rollback before the first production deployment. Options include redeploying a known-good artifact, using a platform's revision rollback, or reverting a change and deploying again. Database changes may need a forward-compatible migration plan because reverting application code alone might not undo a schema change.

Use concurrency controls when overlapping deployments could race. For example, you may cancel outdated preview runs while ensuring production deploys are serialized. Choose the policy carefully: automatically canceling a production deployment halfway through could leave a service inconsistent.

## Exercises

1. Why should tests and deployment run in separate jobs?
2. What protection can a production environment provide?
3. Why is it useful to promote the same artifact that was tested?
4. Name one thing a smoke test can verify after deployment.

## Challenge

Sketch a pipeline for a small web application. Include tests, a staging deployment, a smoke test, a production approval, and one rollback method. State which job gets deployment credentials.

### Sample answer

The test job gets read-only repository access and builds an artifact. A staging job deploys that artifact and checks a health URL. A production job depends on staging, references the protected production environment, and receives OIDC permission only for the provider login. The platform's previous stable revision can be restored if the smoke check or user monitoring detects a problem.

## Answers

1. Separation limits access: test code can run without production secrets, while deploy permissions are reserved for a reviewed job.
2. It can require a reviewer, limit deployment branches, and provide environment-specific secrets and deployment records.
3. It ensures production receives the exact output that passed validation, rather than a new untested build.
4. The health endpoint returns success, the home page loads, or a key user flow works.

## Further reading

- [GitHub Docs: Deployments and environments](https://docs.github.com/en/actions/concepts/workflows-and-actions/deployment-environments)
- [GitHub Docs: Reviewing deployments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/review-deployments)
- [GitHub Docs: OpenID Connect](https://docs.github.com/en/actions/concepts/security/openid-connect)
