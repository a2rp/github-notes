# Troubleshoot Authentication and Access

## Goals

Tell authentication from authorization, diagnose common Git and GitHub CLI failures, protect credentials, and know when to reauthenticate.

## Authentication versus authorization

Authentication answers “Who are you?” Authorization answers “What may this identity do?” A successful login does not guarantee access to every repository or operation. An account can be authenticated while lacking write permission, a required token scope, or organization approval.

For Git over HTTPS, GitHub CLI can help store and provide credentials to Git. For SSH, the machine uses a configured key. Pick one approach and verify the remote URL matches it. Do not paste passwords, tokens, or private keys into chat or terminal logs.

## A practical diagnostic sequence

1. Check the remote: git remote -v.
2. Check the local branch and status: git status -sb.
3. Check CLI sign-in: gh auth status.
4. Confirm the remote URL belongs to the intended owner and repository.
5. Confirm the account has the needed repository role.
6. For HTTPS, configure the Git credential integration with gh auth setup-git and verify the credential helper.
7. For SSH, test the SSH identity and confirm the matching public key is registered.
8. Retry the original operation and read the exact error.

Common messages:
- Authentication failed: cached credential may be expired, invalid, or for another account.
- Repository not found: the URL may be wrong, or a private repository may not be visible to this identity.
- Permission denied: sign-in may work, but the account or token lacks write permission.
- Protected branch rejection: push to a feature branch and open a pull request.
- Non-fast-forward: fetch and integrate remote changes; do not force push without understanding the effect.

## Credential hygiene

Never put a token in a remote URL, a shell script, or a committed file. Revoke leaked credentials immediately. Prefer the CLI's supported credential storage rather than copying a token into a global configuration file. Reauthentication should be needed only when a credential expires, is revoked, or an account/security policy requires it; do not assume any token is permanent.

## Exercises

1. Can gh auth status succeed while git push still fails? Why?
2. What does repository not found potentially mean for a private repository?
3. What should you do if a token appears in a public commit?
4. Why is force pushing not a general fix for a rejected push?

## Challenge

You can browse a public repository and gh auth status says signed in, but pushing to a branch returns permission denied. Write a safe checklist to identify the cause without exposing credentials.

### Sample answer

Verify the remote owner/name and branch, confirm the account shown by gh auth status, check repository role and organization policy, ensure HTTPS Git credential integration is configured or SSH uses the expected key, then request the needed access if missing. Do not display or paste the credential itself.

## Answers

1. Yes. The CLI can be signed in while Git uses a different credential helper, account, remote URL, or permission set.
2. The name may be wrong, or the current identity may lack access to the private repository.
3. Revoke or rotate it first, then assess use and clean the repository history as needed.
4. It rewrites remote history and can discard other people's commits. First fetch and understand the divergence.

## Further reading

- [GitHub Docs: Connecting to GitHub with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)
- [GitHub Docs: Caching credentials with GitHub CLI](https://docs.github.com/en/get-started/git-basics/caching-your-github-credentials-in-git)
- [GitHub CLI: Authentication](https://cli.github.com/manual/gh_auth)
