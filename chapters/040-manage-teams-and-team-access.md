# Manage Teams and Team Access

## Goals

Use teams to organize organization members and give groups predictable repository access.

## Teams

A team is a group of organization members. Teams can have a purpose, maintainers, and access to selected repositories. Instead of granting the same access to many people one by one, give a team the permission it needs and add the appropriate people to that team.

Example team structure:
- frontend: Write access to the web app repository.
- documentation: Write access to docs and Read access to the app.
- support-triage: Triage access to issue-heavy repositories.

Keep teams small enough that membership and responsibility are clear. Review membership when roles change. Avoid putting everyone in an all-powerful team just to make permissions easy.

Team mentions can notify the group in issues and pull requests. Use them only when the whole team needs the conversation.

## Exercises

1. Why grant access to a team rather than repeatedly to individuals?
2. Which role fits a team that organizes issues but does not change code?
3. What should happen when a teammate changes roles?

## Challenge

Design three teams for a sample product and assign each team access to two repositories. Use the least privilege that still lets them work.

## Answers

1. It centralizes permission management and makes responsibility easier to understand.
2. Triage.
3. Review team membership and repository access, then update them to match the new role.

## Further reading

[GitHub Docs: About teams](https://docs.github.com/en/organizations/organizing-members-into-teams/about-teams)
