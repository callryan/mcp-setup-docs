# GitHub MCP Server Setup for Claude Code

Remote server connection using PAT authentication.

## Prerequisites

- Node.js 18 or higher (verified: v25.6.1)
- Claude Code installed via Homebrew
- GitHub Personal Access Token (classic) with repo scope

## PAT Requirements

Minimum scope: repo (full control of private repositories)

Optional scopes for additional functionality:
- read:org (organization membership)
- read:user (user profile data)
- workflow (GitHub Actions interaction)

Create or manage tokens at: https://github.com/settings/tokens

A token with no expiration date persists until manually deleted. Tokens with expiration dates require rotation before they expire.

## Installation Steps

### Step 1: Add the MCP Server

The working configuration uses the add-json method with the PAT embedded directly in the headers object. Replace the token value with your actual ghp_ string.

```
claude mcp add-json github '{"type": "http", "url": "https://api.githubcopilot.com/mcp/", "headers": {"Authorization": "Bearer ghp_YOUR_ACTUAL_TOKEN"}}'
```

### Step 2: Verify Connection

```
claude mcp list
```

Expected output:

```
github: https://api.githubcopilot.com/mcp/ (HTTP) - Connected
```

### Step 3: Test Inside Claude Code

Launch Claude Code:

```
claude
```

Type a test prompt:

```
List my GitHub repositories
```

Claude Code will use the MCP tools (Get my user profile, Search repositories) to retrieve your repos.

## What Did Not Work

These approaches were attempted and failed during setup:

1. Standard command line with -H flag:
```
claude mcp add --transport http --scope user github https://api.githubcopilot.com/mcp -H "Authorization: Bearer TOKEN"
```
Result: Failed to connect

2. OAuth flow (no PAT in headers, authenticate via /mcp command):
```
claude mcp add --transport http --scope user github https://api.githubcopilot.com/mcp/
```
Result: Failed to connect, OAuth authentication did not trigger

3. URL without trailing slash:
```
https://api.githubcopilot.com/mcp
```
Result: Failed to connect

The add-json method with the trailing slash on the URL and the PAT in the headers object is the configuration that works.

## Available Operations

Once connected, these operations are available through natural language in Claude Code:

Repository management: list repos, read files, search code, view commits
Issue tracking: create issues, list open issues, comment on issues
Pull requests: list PRs, review code changes, create PRs
GitHub Actions: view workflow runs, check build status
Code search: search across repositories for specific content

## Managing the Server

View configuration:
```
claude mcp list
```

Remove the server:
```
claude mcp remove github
```

Update PAT (remove and re-add):
```
claude mcp remove github
claude mcp add-json github '{"type": "http", "url": "https://api.githubcopilot.com/mcp/", "headers": {"Authorization": "Bearer ghp_NEW_TOKEN"}}'
```

## Troubleshooting

If claude mcp list shows "Failed to connect":
- Verify the PAT is valid and not expired
- Confirm the PAT has the repo scope
- Check that the URL includes the trailing slash
- Use the add-json format, not the command line -H flag approach

If Claude Code returns API Error 401:
- This is a Claude Code session authentication issue, not a GitHub MCP issue
- Run /login inside Claude Code to re-authenticate your Anthropic account
- Select "Claude account with subscription" for Claude Max

If Claude Code uses gh CLI instead of MCP tools:
- The MCP tools are still available. Claude Code sometimes tries gh first
- If gh is not authenticated, it falls back to MCP tools automatically
