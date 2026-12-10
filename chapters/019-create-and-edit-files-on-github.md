# Create and Edit Files on GitHub

## Goals

Make a small change through the GitHub website and choose whether to commit directly or propose a branch.

## Editing in the browser

From a repository's Code view, open a file and choose the edit control. You can change text in the browser, preview Markdown, then enter a clear commit message. For a simple personal repository, you may commit directly to the default branch. For shared work, create a branch and open a pull request so someone can review the change first.

Example commit message: “Clarify installation steps in README.” It describes the result, unlike “update” or “stuff.”

To add a file, use the repository's Add file control. Create folders by including a slash in a filename, such as docs/setup.md. Git does not store empty directories, so a folder appears only when it contains a file.

Before committing, check the target branch, filename, and diff. Never edit a file containing a secret into a public repository. For large changes, use a local editor where you can run formatting and tests.

## Exercises

1. How can you create a subfolder while adding a file in the browser?
2. When is a pull request a safer choice than committing directly?
3. Why review the diff before committing?

## Challenge

On a practice branch, add docs/first-steps.md with three setup instructions. Commit it with a descriptive message, then open a pull request.

## Answers

1. Use a slash in the filename, such as docs/first-steps.md.
2. When collaborators should review or test the change before it reaches the default branch.
3. It helps catch unintended text, wrong files, or accidental secrets.

## Further reading

[GitHub Docs: Adding a file to a repository](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)
