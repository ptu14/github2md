---
name: github2md
description: Convert any GitHub issue or PR URL into clean Markdown ready for AI prompts. Use when the user pastes a GitHub issue/PR link or asks to fetch context from GitHub.
---

# github2md

Convert a GitHub issue or pull request into clean Markdown — ready to paste into an AI prompt.

## Usage

When the user provides a GitHub issue or PR URL, fetch the raw Markdown from the API endpoint:

`https://www.github2md.com/api/{owner}/{repo}/issues/{number}`
`https://www.github2md.com/api/{owner}/{repo}/pull/{number}`

For example:
- `https://github.com/owner/repo/issues/123` → fetch `https://www.github2md.com/api/owner/repo/issues/123`
- `https://github.com/owner/repo/pull/456` → fetch `https://www.github2md.com/api/owner/repo/pull/456`

The API returns plain text Markdown. Fetch the URL and return the content to the user.