# github2md

Convert any GitHub issue or PR into clean Markdown — ready for AI prompts.

## Install

```
npx skills add ptu14/github2md
```

## How it works

Paste any GitHub issue or PR URL and the agent will fetch clean Markdown from the API.

### For humans

Replace `github.com` with `www.github2md.com` in any issue or PR URL:

- `www.github2md.com/owner/repo/issues/123`
- `www.github2md.com/owner/repo/pull/456`

### For AI agents (raw API)

Fetch raw Markdown as plain text:

```
https://www.github2md.com/api/owner/repo/issues/123
https://www.github2md.com/api/owner/repo/pull/456
```
