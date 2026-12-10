# Manage Collaborators and Repository Permissions

## Goals

Invite the right people and grant only the access they need.

## Common repository roles

Read is for viewing and discussing. Triage can manage issues and pull requests without pushing code. Write can contribute code and manage many project tasks. Maintain supports repository maintenance without every administrative power. Admin can manage repository settings and access.

The exact abilities depend on repository type and organization policy. Prefer the least privilege that lets a person complete their work. For one documentation change, a pull request from a fork may be enough; granting admin is rarely necessary.

Example:
- A reader reviewing documentation needs Read.
- An issue coordinator may need Triage.
- A developer contributing code usually needs Write.
- A repository owner responsible for settings needs Admin.

Review collaborator access periodically. Remove access when a person or integration no longer needs it. Be careful when sharing private repositories, and never share your password or personal access token as a substitute for granting permissions.

## Exercises

1. Which role is designed to manage issues without pushing code?
2. What does least privilege mean?
3. Should a temporary reviewer automatically receive Admin access?

## Challenge

Assign roles for a three-person sample project: one maintainer, one developer, and one person who only triages issues. Explain each choice.

## Answers

1. Triage.
2. Give only the access needed for the task.
3. No. Give an appropriate lower role or use a pull request from a fork.

## Further reading

[GitHub Docs: Repository roles](https://docs.github.com/en/organizations/managing-access-to-your-organizations-repositories/repository-roles-for-an-organization)
