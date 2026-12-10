# Use Dev Containers for Consistent Environments

## Goals

Understand the purpose of a dev container, configure a reproducible project environment, and avoid unsafe setup commands and secret storage.

## Why define the environment?

A project may work on one developer's computer because it depends on an unrecorded compiler, system library, or tool version. A dev container describes the tools and setup needed for development. Compatible editors can build the container locally or in a hosted environment such as Codespaces.

A dev container is a development convenience, not a guarantee that production is identical. Production images, CI runners, and dev containers can use related configurations, but their roles differ. Keep the configuration understandable and test it when it changes.

## A small configuration

Place devcontainer.json under .devcontainer/:

~~~json
{
  "name": "Web app",
  "image": "mcr.microsoft.com/devcontainers/javascript-node:1-24-bookworm",
  "features": {},
  "forwardPorts": [3000],
  "postCreateCommand": "npm install",
  "customizations": {
    "vscode": {
      "extensions": ["dbaeumer.vscode-eslint"]
    }
  }
}
~~~

The image supplies a starting operating environment and toolchain. A feature can install reusable tools. The post-create command runs after the environment is created. Keep this step idempotent: running it again should not corrupt the environment. Prefer the project's lockfile-based command, such as npm ci, where the development workflow supports it.

You can also build from a Dockerfile when the project needs system packages or more control. Avoid downloading unverified scripts and executing them with administrator privileges as part of automatic setup.

## Keep configuration safe and maintainable

- Do not place API keys, passwords, or private tokens in the committed configuration.
- Pin or deliberately update base images and tools; document why special tools are needed.
- Keep extensions and features to the minimum useful set so setup remains quick.
- Forward only ports the project needs.
- Do not add personal editor settings that make the project hard for others to use.
- Review container setup scripts like code: they run commands on the developer machine or hosted environment.

For example, a setup command that deletes a user's home directory is dangerous, while a command that installs project dependencies is expected. Read scripts before starting an unfamiliar dev container.

## Troubleshooting

If the container fails to build, inspect the build output and verify that the image exists and is compatible with your architecture. If dependency installation fails, confirm the lockfile and network access. If the editor cannot connect to the app, verify the app binds to an address reachable through port forwarding and that the correct port is configured.

## Exercises

1. What problem does a dev container solve?
2. Why should automatic setup commands be idempotent?
3. Should credentials be committed in devcontainer.json?
4. When would you prefer a Dockerfile over only selecting an image?

## Challenge

Add a dev container to an existing project. Include only one required runtime, a dependency install command, one relevant editor extension, and the app's port. Ask a teammate to open it and record any missing setup steps.

### Sample answer

Choose a suitable maintained base image, add the lockfile-aware install command and needed port, and keep extensions minimal. The teammate's clean startup is the test: if they must run undocumented manual steps, improve the configuration or README.

## Answers

1. It documents and recreates a common set of development tools and setup steps.
2. The environment may be rebuilt. Repeating setup should leave it in a valid state rather than duplicate or damage changes.
3. No. Configuration is committed and may be visible to repository users. Use an appropriate secrets store.
4. When the environment needs custom OS packages, commands, or build stages beyond the selected image and features.

## Further reading

- [Dev Container specification](https://containers.dev/implementors/json_reference/)
- [GitHub Docs: Introduction to dev containers](https://docs.github.com/en/codespaces/setting-up-your-project-for-codespaces/introduction-to-dev-containers)
- [GitHub Docs: Adding a dev container configuration](https://docs.github.com/en/codespaces/setting-up-your-project-for-codespaces/setting-up-your-project-for-codespaces)
