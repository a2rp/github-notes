# Publish a Site with GitHub Pages

## Goals

Understand GitHub Pages, publish a simple static site from a repository, and choose between branch publishing and a GitHub Actions build.

## What Pages hosts

GitHub Pages publishes static files such as HTML, CSS, JavaScript, images, and generated documentation. It does not run a server-side application such as a database-backed API. Build dynamic content before deployment or host the backend on a separate service.

A project site commonly appears beneath the account's Pages domain with the repository name in its path. This can affect links: a root-relative URL such as /assets/app.css may point to the domain root rather than your project directory. Prefer links that work under the site's base path or configure your static-site generator's base URL.

## Publish a plain HTML site

Create index.html at the publishing source:

~~~html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>My learning site</title>
  </head>
  <body>
    <h1>Hello from GitHub Pages</h1>
    <p>This page is generated from a repository.</p>
  </body>
</html>
~~~

For a simple site, open the repository settings, choose Pages, select the branch and folder that contain the built files, then save. Push a change and watch the Pages deployment status. The site URL is shown in Pages settings after a successful publish. The exact settings labels may change.

## Build with GitHub Actions

A framework site needs a build step. A common flow is: check out the repository, install pinned dependencies, run tests and build, then deploy the generated output using the official Pages actions. Configure the repository's Pages source as GitHub Actions and give only the deploy job the Pages and identity permissions it needs.

~~~yaml
name: Build and deploy Pages

on:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: npm ci
      - run: npm test
      - run: npm run build
      # Upload the generated Pages artifact here using the official Pages action.

  deploy:
    needs: build
    permissions:
      pages: write
      id-token: write
    environment:
      name: github-pages
    runs-on: ubuntu-latest
    steps:
      # Download the Pages artifact and deploy it with official Pages actions.
      - run: echo "Add the official Pages upload and deploy steps"
~~~

This is a workflow outline; it intentionally leaves out action details because Pages action interfaces and supported runtimes can change. Follow the current GitHub Pages deployment guide and use the matching official actions. Ensure your build outputs to the expected directory.

## Troubleshooting

- A 404 often means deployment did not complete or the selected publishing folder lacks index.html.
- A blank page may indicate incorrect base paths, missing assets, or browser console errors.
- Check the Actions run and Pages deployment status before changing DNS or repository settings.
- Do not commit secrets into a static site. Anything published in the generated files is public.
- For a custom domain, configure it in Pages settings and follow the DNS instructions for your domain provider.

## Exercises

1. Can GitHub Pages directly run a Python web server that queries a database?
2. What is the purpose of index.html?
3. Why should a project site's static asset links account for the repository path?
4. Where would you check if a deployment failed?

## Challenge

Publish a one-page portfolio with a title, a short introduction, one image with useful alt text, and a navigation link. Verify the generated page loads on a narrow mobile viewport and that the browser finds all assets.

### Sample answer

Place index.html and its assets in the selected publishing source, configure Pages, and push. For a framework, build the static output and deploy it using the current official Pages workflow. Check Actions for deployment success, then test the published URL and paths.

## Answers

1. No. Pages serves static output; a server-side API needs a separate runtime or hosting service.
2. It is the default document browsers request for a directory.
3. Project sites may live below a repository subpath, so root-relative URLs can resolve to the wrong location.
4. The Actions run and the repository's Pages settings or deployment status.

## Further reading

- [GitHub Docs: About GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages)
- [GitHub Docs: Configuring a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [GitHub Docs: Using custom workflows with Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
