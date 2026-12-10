# Apply GitHub Best Practices and Capstone

## Goals

Bring repository, collaboration, automation, and security practices together in one maintainable project. Use the capstone checklist to review your own repository.

## A sustainable repository routine

A healthy repository has a clear purpose, useful README, license where appropriate, contribution guidance, and current security contact. Keep commits focused, use branches for changes, and review pull requests before merging. Automate repeatable checks, but keep workflows understandable and limited to the permissions they need.

For dependencies, use lockfiles and review automated updates. For security, protect secrets, enable available scanning, review access, and plan how vulnerability reports are handled. For releases, use clear versions and notes. For maintenance, document when the project is inactive, how to migrate, or where a successor lives.

Best practices depend on the project. A small tutorial repository does not need the same release machinery as a large production service. Begin with simple controls that solve real problems and add complexity only when the team can maintain it.

## Capstone: build a small open-source project

Choose a tiny project such as a static site, command-line greeting tool, or sample API. Complete these milestones:

1. Create a repository with a meaningful name and public or private visibility that fits the content.
2. Write a README with purpose, prerequisites, setup, use, examples, and contribution guidance.
3. Add a license that matches your intended reuse.
4. Make a focused feature on a branch and open a pull request with a useful description.
5. Add at least one automated check and require it before merging if collaborators are involved.
6. Add dependency update configuration appropriate to the ecosystem.
7. Document how to report a security issue; do not include live credentials in examples.
8. Create a versioned release with a short changelog.
9. Review repository permissions and remove unused access.
10. Ask a beginner to follow the README and revise any unclear step.

## Final review checklist

- Can a new reader understand what the project does in under a minute?
- Are setup commands reproducible and tested?
- Do examples avoid secrets and personal data?
- Are tests meaningful and automatically run?
- Are production credentials separate from test workflows?
- Are reviews, branch rules, and release steps appropriate to the team size?
- Are important links, issue templates, and security contacts current?
- Can you restore or transfer the project if needed?
- Is the repository still maintained, or should its status be updated?

## Exercises

1. Name two things that belong in a useful README.
2. Why should a workflow receive only the permissions it needs?
3. Why is a project license important?
4. What should you do when a project is no longer maintained?

## Challenge

Complete the capstone for a small project. Ask one person unfamiliar with the repository to install and run it using only the README. Record where they get stuck, fix those instructions, and make a release after checks pass. Include a brief note about what you chose not to automate yet and why.

### Sample answer

A static site is a manageable capstone. The README lists prerequisites, local preview steps, and deployment behavior. A branch and pull request demonstrate review; CI checks formatting and build output. A license and security policy explain reuse and reporting. A release points to a tested commit. The project avoids complex deployment automation until there is a real need and someone able to maintain it.

## Answers

1. The project purpose, setup instructions, usage examples, requirements, license, and contribution or support guidance are all useful.
2. Least privilege limits the damage a compromised or incorrect step can cause.
3. It tells others what they may legally do with the code and sets reuse expectations.
4. Clearly mark its status, provide migration or successor information when available, and consider archiving it after preserving what users need.

## Further reading

- [GitHub Docs: About repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories)
- [GitHub Docs: About releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)
- [GitHub Docs: Best practices for repositories](https://docs.github.com/en/repositories)
