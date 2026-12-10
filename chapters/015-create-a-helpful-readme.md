# Create a Helpful README

## Goals

Write a README that lets a new visitor understand, install, use, and evaluate a project.

## A practical structure

Start with the project name and a one-sentence purpose. Add what the project does, a screenshot or demo when useful, prerequisites, setup steps, usage examples, tests, known limitations, contribution guidance, and license. Keep instructions accurate by trying them from a clean clone.

Example outline:

~~~markdown
# Weather Dashboard
A small app that shows current weather for a searched city.

## Run locally
1. Install Node.js.
2. Copy the example environment file.
3. Add your own weather API key locally.
4. Run npm install and npm run dev.

## License
MIT
~~~

Never put a real API key in the README. Explain how the learner obtains and stores it safely. Use headings in order, descriptive link text, and alt text for informative images. If a step is optional, label it clearly.

A README can use Markdown: headings start with #, lists use hyphens or numbers, links use [text](URL), and inline code marks commands. Preview the rendered page before publishing.

## Exercises

1. What three questions should the top of a README answer?
2. Why test setup steps from a clean clone?
3. Should a real API key appear in a usage example?

## Challenge

Write a README for a small calculator with purpose, setup, one usage example, testing instructions, and license.

## Answers

1. What is the project? Who is it for? How do I start?
2. It catches missing steps and undocumented local files.
3. No. Use a placeholder and explain safe local configuration.

## Further reading

[GitHub Docs: About READMEs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)
