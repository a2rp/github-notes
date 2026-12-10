# Find Projects with GitHub Search

## Goals

Search repositories and work items efficiently, then judge whether a result is relevant and trustworthy.

## Search basics

Start with a few distinctive words, then narrow by result type. GitHub search supports qualifiers: for example, repository searches can use language or topic filters, and issue searches can filter by state, label, author, or repository. Qualifiers are written as part of the query.

Examples:
- Search repositories: **accessibility language:javascript**
- Search open issues in one repository: **repo:OWNER/REPO is:issue is:open**
- Search issues with a label: **repo:OWNER/REPO label:bug is:open**

Replace OWNER and REPO with real values. A search result is only a lead, not proof that code is safe or maintained. Check the project description, README, license, recent activity, issue responses, releases, and security information before reusing code.

Search also helps locate your own work. If you remember a word from an issue title, search in the repository and filter to issues. For code, confirm that the result is in the correct branch and file.

## Exercises

1. What qualifier limits a search to a particular repository?
2. How can you search only open issues?
3. Name two checks to make before adopting a repository.

## Challenge

Find an actively maintained repository about a topic you are learning. Record its language, license, last meaningful update, and one open issue.

## Answers

1. Use **repo:OWNER/REPO**.
2. Add **is:issue is:open**.
3. Examples: inspect the license, recent activity, README, security notices, or maintainer responses.

## Further reading

[GitHub Docs: Searching on GitHub](https://docs.github.com/en/search-github)
