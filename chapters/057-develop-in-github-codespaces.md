# Develop in GitHub Codespaces

## Goals

Create a cloud development environment, understand how it uses repository configuration, work safely with secrets, and know how to stop or remove a codespace.

## What a codespace is

A GitHub Codespace is a development environment hosted for a repository. It provides a configured machine, editor, terminal, and repository checkout so you can work without installing the full toolchain locally. A repository can describe its development setup with a dev container configuration, allowing teammates to start from similar tools and dependencies.

Codespaces use compute and storage. They are not the same thing as a permanent server or a place to store important files without committing them. Commit project work to Git, and stop or delete unused environments to manage usage.

## Create and use one

From a repository, choose the Codespaces creation option and select a branch or pull request. After the editor opens:

- Open the terminal and inspect the repository before running commands.
- Install dependencies using the project instructions.
- Run tests and the application.
- Forward a local web port when the application needs to be viewed in a browser.
- Commit and push changes through Git when they are ready.

A typical Node project might use npm install and npm run dev. Follow the actual README and lockfile; do not assume every repository uses npm or the same start command.

## Configure the environment

A .devcontainer/devcontainer.json file can declare a base image, features, extensions, forwarded ports, and setup commands. Prefer reproducible, well-understood setup scripts. Avoid putting secrets in the dev container file because it is committed to the repository and visible to everyone with repository access.

Store personal credentials in Codespaces secrets and only expose each secret to repositories that need it. Treat codespace terminals like any other machine with access to those secrets: code you run there could read them. Never paste a secret into a source file or commit it.

~~~json
{
  "name": "Learning environment",
  "image": "mcr.microsoft.com/devcontainers/javascript-node:1-24-bookworm",
  "forwardPorts": [3000],
  "postCreateCommand": "npm install"
}
~~~

This sample image is illustrative. Choose and maintain a base image that matches your project and current supported toolchain.

## Lifecycle and troubleshooting

Stop a codespace when you are finished for the day. Deleting a codespace removes its environment and any uncommitted, unpushed work inside it. Before deletion, check Git status and push or otherwise preserve changes.

If setup fails, check the dev container build log, the setup command output, and whether the repository's configuration matches its runtime. A setup script should be safe to rerun. If an extension or port is missing, update the configuration and rebuild the container.

## Exercises

1. Where should important source changes be saved so they survive codespace deletion?
2. Why should a secret not be placed in devcontainer.json?
3. What does forwarding port 3000 allow you to do?
4. What should you check before deleting a codespace?

## Challenge

Create or adapt a dev container definition for a small web project. Have it install dependencies and forward the app's development port. Start the app, verify it in the browser, commit a source change, push it, and then explain how you would safely stop the codespace.

### Sample answer

Define a project-appropriate image, run the documented dependency setup, and forward the application's port. Start the dev server, open the forwarded port, commit and push source changes, then stop the codespace from its lifecycle controls. Verify Git status is clean before deletion.

## Answers

1. Commit and push them to the repository, or preserve them elsewhere before removing the environment.
2. It is version-controlled configuration and may be exposed to repository users.
3. It makes a process listening inside the environment available through a browser-accessible forwarded URL.
4. Check Git status and confirm every needed change is committed or otherwise backed up.

## Further reading

- [GitHub Docs: About GitHub Codespaces](https://docs.github.com/en/codespaces/overview)
- [GitHub Docs: Creating a codespace](https://docs.github.com/en/codespaces/developing-in-a-codespace/creating-a-codespace-for-a-repository)
- [GitHub Docs: Managing Codespaces secrets](https://docs.github.com/en/codespaces/managing-your-codespaces/managing-your-account-specific-secrets-for-github-codespaces)
