# Detect and Protect Secrets

## Goals

Identify what counts as a secret, prevent credentials from entering Git history, respond to a leaked credential, and understand secret scanning and push protection.

## What is a secret?

A secret is a credential or sensitive value that grants access or reveals protected information. Examples include cloud keys, database passwords, private keys, API tokens, and signing credentials. A test value that looks real can trigger a scanner; keep realistic credentials out of examples too.

Do not put secrets in source code, README files, screenshots, logs, issue comments, artifacts, or caches. Use a supported secret store, restrict which workflow jobs receive the value, and rotate it periodically.

## Detection and prevention

Secret scanning can search supported repository content for credential patterns. Push protection can block detected secrets before a push reaches the repository. These controls reduce accidental leaks but cannot recognize every custom secret or every encoding. Use them alongside developer training and local secret checks.

If a push is blocked, inspect the flagged file and remove the credential. If it is a real credential already committed locally, removing it from the newest version is not enough if it remains in an earlier commit. Rotate or revoke the credential first, then clean history if appropriate and coordinate with collaborators.

## Respond to an exposed secret

1. Revoke or rotate the credential immediately with its provider.
2. Determine what permissions it had and what resources it could access.
3. Review provider logs for suspicious use and assess the exposure window.
4. Remove the secret from current files and prevent reintroduction.
5. If needed, rewrite Git history following the official procedure and coordinate force-push impacts.
6. Notify affected people according to your incident process and record the corrective action.

Treat a committed secret as compromised even if the repository is private or the commit was quickly removed. Copies may exist in clones, forks, logs, or caches.

## Use secrets in workflows carefully

Store a workflow secret in repository, organization, or environment settings, depending on who should access it. Reference it only in the job or step that needs it. Avoid interpolation into shell source; pass it through an environment variable and quote it. Do not echo it, enable shell tracing around it, or include it in an uploaded artifact.

For cloud deployment, prefer OIDC temporary credentials when the provider supports them; this can avoid storing a long-lived cloud key. Keep the trust policy narrow.

## Exercises

1. Why does deleting a secret from the latest file not fully remove it from Git history?
2. What should you do first after discovering a live credential was pushed?
3. Does secret scanning guarantee every credential leak will be caught?
4. Why should a test job usually not receive a deployment secret?

## Challenge

A developer accidentally commits a cloud key to a public repository. Write a five-step response plan, including credential handling and collaborator communication.

### Sample answer

Revoke the key immediately; check its scope and provider audit logs; remove it from the source and rotate any dependent systems; coordinate history cleanup and force-push with collaborators; document the incident and add prevention such as push protection and narrower credentials.

## Answers

1. Git commits are snapshots linked in history. Earlier commits can still contain the value.
2. Revoke or rotate it immediately. Then investigate exposure and clean up.
3. No. Scanners cover supported patterns and locations but can miss custom, transformed, or unsupported credentials.
4. It reduces the number of processes and steps that can read or accidentally expose the credential.

## Further reading

- [GitHub Docs: Secret scanning](https://docs.github.com/en/code-security/secret-scanning)
- [GitHub Docs: Push protection](https://docs.github.com/en/code-security/concepts/secret-security/push-protection)
- [GitHub Docs: Removing sensitive data from a repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
