# Idea Reality MCP Setup for Claude Code

Pre-build project validation against five real-time data sources.

## What It Does

Idea Reality MCP validates project ideas before you write code. It scans GitHub repositories, Hacker News discussions, npm packages, PyPI packages, and Product Hunt launches, then returns a reality signal from 0 to 100 indicating how saturated the space is.

Source: https://github.com/mnemox-ai/idea-reality-mcp

## Prerequisites

- Python 3.11 or higher (verified: 3.14.3)
- uv package manager (verified: 0.10.2)
- Claude Code installed
- GitHub PAT recommended for higher rate limits (30 requests/min vs 10 unauthenticated)

## Installation Steps

### Step 1: Verify the Package Runs

```
uvx idea-reality-mcp
```

The MCP server should start on stdio. Press Ctrl+C to stop after confirming.

### Step 2: Add to Claude Code

Replace the token value with your actual ghp_ string. The same PAT used for the GitHub MCP server works here.

```
claude mcp add-json idea-reality '{"type": "stdio", "command": "uvx", "args": ["idea-reality-mcp"], "env": {"GITHUB_TOKEN": "ghp_YOUR_ACTUAL_TOKEN"}}'
```

### Step 3: Verify Connection

```
claude mcp list
```

Expected output:

```
idea-reality: uvx idea-reality-mcp - Connected
```

## Two Operating Modes

Quick Mode (default): Searches GitHub and Hacker News only. Faster results.
Scoring weights: GitHub repos 60%, stars 20%, HN mentions 20%

Deep Mode: Searches all five sources in parallel (GitHub, Hacker News, npm, PyPI, Product Hunt).
Scoring weights: GitHub 25%, stars 10%, HN 15%, npm 20%, PyPI 15%, Product Hunt 15%
Requires a PRODUCTHUNT_TOKEN in the env configuration for Product Hunt data.

## Usage Examples

Launch Claude Code and type prompts directly:

Quick mode:
```
Reality check: an open source feature flag service with a visual dashboard
```

Deep mode:
```
Do a deep reality check on this idea: a browser extension that auto-formats citations in Google Docs
```

Combining with GitHub MCP:
```
Reality check a YAML schema validator with auto-fix suggestions. If the signal is below 40, create a new GitHub repo called yaml-doctor and set up the project.
```

## Output Fields

reality_signal: 0 to 100 composite score. 0 means no existing implementations found. 100 means fully saturated.
duplicate_likelihood: Probability estimate that this exact idea has been built.
evidence[]: Array of findings from each data source with links and metrics.
top_similars[]: Ranked list of most similar existing projects.
pivot_hints[]: Differentiation suggestions based on gaps in the existing landscape.

## Test Result

Test query: "Reality check: a CLI tool for DNS propagation monitoring"

Result: reality_signal 37, duplicate_likelihood medium. Identified 5 direct GitHub competitors (dug, dnsyo, dnspropagation, dns-check, dns-propagation-checker) plus established web tools (whatsmydns.net, dnschecker.org). Provided differentiation angles including continuous watch mode, CI/CD integration, multi-record correlation, alerting/webhooks, and historical tracking.

## Adding Product Hunt (Optional)

To enable deep mode with Product Hunt scanning:

1. Go to https://www.producthunt.com/v2/oauth/applications
2. Create an application (any name, http://localhost as redirect URI)
3. Copy the Developer Token
4. Remove and re-add the server with both tokens:

```
claude mcp remove idea-reality
claude mcp add-json idea-reality '{"type": "stdio", "command": "uvx", "args": ["idea-reality-mcp"], "env": {"GITHUB_TOKEN": "ghp_YOUR_TOKEN", "PRODUCTHUNT_TOKEN": "YOUR_PH_TOKEN"}}'
```

## Troubleshooting

If the server fails to connect:
- Run uvx idea-reality-mcp manually to confirm the package works
- Verify uv is installed: uv --version
- Verify Python 3.11+: python3 --version

If GitHub rate limit errors appear:
- Add a GITHUB_TOKEN to the env configuration
- A classic PAT with public_repo scope is sufficient

If results are low quality or irrelevant:
- Provide longer, more specific idea descriptions
- The keyword extraction uses Claude Haiku 4.5 for optimal queries
- Falls back to dictionary pipeline if LLM is unavailable
