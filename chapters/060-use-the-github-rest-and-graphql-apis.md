# Use the GitHub REST and GraphQL APIs

## Goals

Learn when to use REST or GraphQL, make a safe authenticated request, handle pagination and rate limits, and avoid exposing tokens.

## What an API is

An API lets a program ask GitHub for information or request an action. REST organizes operations around URLs and HTTP methods. GraphQL lets a client request a selected shape of related data in one query. Use REST when an endpoint directly matches your task or when an SDK already supports it. Use GraphQL when you need a tailored set of related fields and are comfortable with its query model.

Read-only requests may not need authentication for public data, but authenticated requests have higher limits and can access private or write operations depending on token permissions. Use the smallest token permission necessary and never paste a token into source code.

## Make a REST request with GitHub CLI

The CLI can handle authentication without manually copying a token into a command:
+
~~~powershell
gh api repos/a2rp/github-notes
~~~
+
For a pull request list:
+
~~~powershell
gh api repos/a2rp/github-notes/pulls --jq '.[].title'
~~~
+
For a write operation, first read the endpoint documentation and verify the HTTP method, required fields, and token permission. A successful request can change real repository data.

## A simple GraphQL query

The GraphQL endpoint accepts a query document. This example asks for repository metadata:
+
~~~graphql
query {
  repository(owner: "a2rp", name: "github-notes") {
    name
    description
    url
    stargazerCount
  }
}
~~~
+
Use a GraphQL client or the GitHub CLI's GraphQL command. Request only the fields needed. GraphQL has query cost limits and does not remove the need to handle pagination when a connection contains many records.

## Pagination, errors, and rate limits

Many list endpoints return only one page at a time. Follow the endpoint's pagination instructions rather than assuming the first response contains every issue, commit, or repository. Stop when there is no next page.

Handle HTTP errors explicitly: 401 usually means authentication is missing or invalid; 403 can mean insufficient permission, a policy restriction, or rate limiting; 404 can mean the resource is missing or not visible to the current identity. Inspect response headers and error messages, but do not print secrets.

Cache read-only responses only when acceptable, and respect rate limits. For scripts, add retry delays for temporary failures, but avoid retrying an invalid request forever. Use webhooks for event-driven updates instead of repeatedly polling when appropriate.

## Exercises

1. When might GraphQL be useful compared with several REST requests?
2. Why should a script account for pagination?
3. What should you check when an API request returns 403?
4. Why is a token in a committed source file dangerous?

## Challenge

Write a read-only script plan that lists open issues for a repository. Include authentication choice, pagination, safe output handling, and what to do after a rate-limit response.

### Sample answer

Use GitHub CLI or a narrowly scoped token through a secure credential store; call the issues list endpoint and request each page until the API says there are no more results. Print only issue numbers and titles. On a rate limit, respect the reset or retry guidance and wait instead of sending rapid repeat calls.

## Answers

1. When one tailored request can fetch related fields and reduce unnecessary data transfer.
2. An endpoint may return only a subset per response; without pagination, records are silently missed.
3. Check token permissions, repository visibility, organization policy, and rate-limit or secondary-limit information.
4. Anyone who can read the file may use the token until it is revoked, and Git history can retain it.

## Further reading

- [GitHub Docs: REST API](https://docs.github.com/en/rest)
- [GitHub Docs: GraphQL API](https://docs.github.com/en/graphql)
- [GitHub Docs: Rate limits](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)
