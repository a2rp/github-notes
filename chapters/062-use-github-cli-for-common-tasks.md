# Use GitHub CLI for Common Tasks

## Goals

Install and authenticate GitHub CLI, use gh for everyday repository work, inspect workflow runs, and avoid confusing local Git commands with GitHub account actions.

## What gh does

Git is the version control tool that records local commits and communicates with remotes. GitHub CLI, whose command is gh, adds commands for working with GitHub repositories, issues, pull requests, releases, Actions, and the API. It uses your configured authentication rather than requiring you to paste a token into every command.

Check installation and account status:

~~~powershell
gh --version
gh auth status
~~~

To authenticate on a new computer, run gh auth login and follow the supported browser or token flow. Set up Git credentials with gh auth setup-git when you want Git over HTTPS to use the CLI's credential integration. Authentication has an expiry and scope; confirm status if a command fails instead of repeatedly creating credentials.

## Everyday commands

Clone a repository, create a branch, and open a pull request:

~~~powershell
gh repo clone OWNER/REPOSITORY
git switch -c docs/update-guide
git add README.md
git commit -m "Improve setup guide"
git push -u origin docs/update-guide
gh pr create --fill
~~~

List issues or view a pull request:

~~~powershell
gh issue list --repo OWNER/REPOSITORY
gh pr view 42 --repo OWNER/REPOSITORY
~~~

Inspect the latest workflow run:

~~~powershell
gh run list --repo OWNER/REPOSITORY
gh run view RUN_ID --repo OWNER/REPOSITORY
~~~

Replace placeholders with real names and identifiers. Before creating, closing, merging, or publishing anything, inspect what the command will affect. Some commands modify remote state immediately.

## Use the API and help safely

The gh api command can call REST endpoints without exposing a token on the command line. Start with a read-only request and consult gh help api or endpoint documentation for syntax. Use --jq to select fields when appropriate. Treat values returned from a remote issue or pull request as untrusted text; do not execute them as shell code.

Use gh help, gh pr --help, or gh api --help to discover options. CLI behavior can change, so the installed command's help and official documentation are the best references for that version.

## Troubleshooting

If gh auth status reports no active account, authenticate using gh auth login. If Git push fails while gh works, run gh auth setup-git and check the configured remote URL and credential helper. If access is denied, verify repository permission and the token's requested scopes or fine-grained permissions. Never paste authentication output into a public issue because it may contain sensitive details.

## Exercises

1. What is the difference between git and gh?
2. Which command shows whether gh has an active authenticated account?
3. Does gh pr create only change local files?
4. Why should you inspect an API result before using its text in a shell command?

## Challenge

Use gh to find the latest failed workflow run in a test repository. View the run details and logs, identify one failure, and draft a branch and pull request to fix it. Review the diff before merging.

### Sample answer

List runs with gh run list, choose the failed run ID, then inspect it with gh run view RUN_ID. Reproduce or fix the underlying issue locally, commit to a feature branch, push, and create a pull request. Do not merge until checks and review are complete.

## Answers

1. Git manages version history and remote transport; gh provides GitHub-specific operations such as pull requests, issues, releases, and API calls.
2. gh auth status.
3. No. It creates a pull request on GitHub, which is a remote change.
4. Remote text can contain unexpected or malicious shell syntax. Treat it as data and quote it rather than evaluating it.

## Further reading

- [GitHub CLI manual](https://cli.github.com/manual/)
- [GitHub Docs: GitHub CLI](https://docs.github.com/en/github-cli)
- [GitHub CLI authentication](https://cli.github.com/manual/gh_auth_login)
