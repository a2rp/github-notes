# Review Audit Logs and Repository Insights

## Goals

Use repository activity and audit information to understand what happened, investigate changes, and distinguish operational metrics from security evidence.

## Activity and insights

Repository views such as pulse, contributors, traffic, and network graphs can help explain project activity. For example, traffic trends may show which documentation pages attract visitors, while contributor history can show when a project became active. These views are useful for planning, but they are not a full measure of code quality or project impact.

Audit logs record selected actions and events for security and administrative review. Availability and retention vary by account type and organization configuration. An audit log is different from the Git commit history: commits show recorded source changes, while audit events can show account or repository actions such as settings changes, permission changes, or other platform events.

## Investigate an event

When investigating an unexpected change:

1. Identify the repository, action, and approximate time window.
2. Review the relevant audit event details and actor identity.
3. Compare the event with Git commits, pull requests, workflow runs, and deployments.
4. Check whether the action was expected and authorized.
5. Preserve relevant evidence according to the organization's process.
6. Rotate credentials or adjust access if the event suggests compromise.

Use the smallest relevant time range and filters. Treat logs as sensitive: they may reveal user names, repository names, IP information, or operational details. Limit access and do not copy private events into public issues.

## Keep records useful

Use clear pull request descriptions, meaningful commits, issue references, and deployment versions so people can connect an audit event with a change. For important repositories, document who owns access and how to report a suspicious action. Periodically review collaborator access and remove people or apps that no longer need it.

Metrics need context. A spike in clones might be a release, an automation job, or an unexpected download. Investigate before concluding that it represents a security incident.

## Exercises

1. How does a platform audit log differ from Git commit history?
2. Name two sources you might compare while investigating a deployment.
3. Why should audit logs be handled carefully?
4. Does repository traffic alone prove that a project is successful?

## Challenge

A repository's settings changed unexpectedly and a deployment ran shortly afterward. Outline an investigation using audit events, commits, pull requests, Actions, and deployment history. Name one immediate containment action if you find an unknown actor.

### Sample answer

Filter the audit log around the change time, identify the actor and event, inspect recent permission changes, compare commits and pull requests, review the workflow run and deployed commit, and check whether the deployment matched an approved change. If the actor is unknown, revoke or suspend the credential or access path and follow the incident process.

## Answers

1. Audit logs capture platform or administrative actions; Git history records repository content commits.
2. Pull request history, Actions runs, deployments, audit events, and provider logs.
3. They can contain private operational or user data and may be relevant to incident response.
4. No. It is one signal and needs context such as the project's goals and audience.

## Further reading

- [GitHub Docs: Audit log](https://docs.github.com/en/organizations/keeping-your-organization-secure/reviewing-the-audit-log-for-your-organization)
- [GitHub Docs: Repository traffic](https://docs.github.com/en/repositories/viewing-activity-and-data-for-your-repository/viewing-traffic-to-a-repository)
- [GitHub Docs: Viewing repository activity](https://docs.github.com/en/repositories/viewing-activity-and-data-for-your-repository)
