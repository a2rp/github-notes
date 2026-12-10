# Use Accessible and Inclusive GitHub Workflows

## Goals

Make repositories easier for more people to use, write welcoming contribution guidance, and use GitHub features to reduce barriers in collaboration.

## Accessibility starts with the content

A repository often communicates through its README, issues, pull requests, release notes, and project board. Use clear headings, descriptive link text, meaningful image alt text, and plain language. Do not rely on color alone to communicate status. For example, write “Build failed” beside a red icon rather than using only a red circle.

Use headings in a logical order and avoid using heading styles only to make text larger. Write link labels that explain where they go, such as “Read the installation guide” instead of “click here.” Add alt text that conveys an image's purpose; for a decorative image, use empty alt text in HTML so screen readers can skip it.

## Make collaboration welcoming

A CONTRIBUTING.md file can explain how to propose a change, run tests, report bugs, and request help. A code of conduct explains expected behavior and how concerns are handled. Keep instructions current, respectful, and specific enough that a new contributor can follow them.

Use issue forms and pull request templates to gather relevant context without overwhelming contributors. Ask only for information needed to reproduce a bug or review a change. Offer a way to report sensitive security issues privately rather than directing people to public issues.

## Inclusive workflow examples

- Use labels with text names and do not rely on color as the only signal.
- Include clear reproduction steps and expected versus actual behavior in bug reports.
- Allow contributors to ask questions and explain unfamiliar terms in documentation.
- Avoid unnecessary jargon and explain repository-specific vocabulary.
- State the response time the maintainers can realistically meet.
- Offer smaller tasks for newcomers without labeling people as incapable.
- Ensure screenshots and diagrams have descriptions and remain readable at zoom.

GitHub's interface changes over time, but the underlying practice remains: ask what barriers people encounter, respond constructively, and improve the process.

## Exercises

1. Why should a status label not communicate meaning only through color?
2. What makes a link label more accessible?
3. What should a contribution guide explain?
4. Why should a project not promise faster responses than maintainers can provide?

## Challenge

Review one README and one issue template. Improve a vague link, add alt text or a text equivalent for a key image, clarify one confusing instruction, and remove a field from the issue form that is not needed to triage the report.

### Sample answer

Replace “click here” with a descriptive destination name, add a concise image description, rewrite the confusing step in plain language, and keep only fields necessary to reproduce or classify the issue. Confirm the changes still make sense when read without visual styling.

## Answers

1. People who cannot distinguish the color, use a screen reader, or view a monochrome display may miss the meaning.
2. It names the destination or purpose so readers understand it out of context.
3. How to set up the project, make and test a change, submit it, and ask for help.
4. An unrealistic promise erodes trust. Clear, achievable expectations are more respectful to contributors.

## Further reading

- [GitHub Docs: About READMEs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)
- [GitHub Docs: Creating a code of conduct](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/adding-a-code-of-conduct-to-your-project)
- [W3C: Web Content Accessibility Guidelines](https://www.w3.org/WAI/standards-guidelines/wcag/)
