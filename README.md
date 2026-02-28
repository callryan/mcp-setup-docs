# MCP Server Setup and Tool Configuration

Documentation for configuring MCP (Model Context Protocol) servers with Claude Code, OpenClaw automation platform integration attempts, and development tooling setup.

## What This Covers

1. GitHub MCP Server connected to Claude Code for repo management, issues, PRs, and code search
2. Idea Reality MCP connected to Claude Code for pre-build project validation against GitHub, Hacker News, npm, PyPI, and Product Hunt
3. Scrapling web scraper integrated with OpenClaw as a custom skill (MCP server approach failed due to schema validation)
4. GSD (Get Shit Done) spec-driven development system for Claude Code

## Environment

- Machine: Mac Mini
- OS: macOS
- Python: 3.14.3
- Node.js: v25.6.1
- uv: 0.10.2
- Claude Code: v2.1.63
- OpenClaw: 2026.2.26

## Documentation

- [GitHub MCP Setup](docs/github-mcp-setup.md) - Remote server connection with PAT authentication
- [Idea Reality MCP Setup](docs/idea-reality-mcp-setup.md) - Project validation tool via uvx
- [Scrapling OpenClaw Integration](docs/scrapling-openclaw-integration.md) - Custom skill approach after MCP server rejection
- [GSD Install](docs/gsd-install.md) - Get Shit Done development system for Claude Code

## Current MCP Server Status

| Server | Platform | Status |
|--------|----------|--------|
| GitHub MCP | Claude Code | Connected |
| Idea Reality MCP | Claude Code | Connected |
| Box | Claude Code | Connected |
| Google Calendar | Claude Code | Needs Authentication |
| Gmail | Claude Code | Needs Authentication |
| Scrapling | OpenClaw (custom skill) | Working |

## Key Lessons

OpenClaw 2026.2.26 has strict schema validation that rejects MCP server configuration keys (mcp_servers, mcp.servers, mcpServers) at all levels of openclaw.json. Custom skills provide a reliable alternative when MCP server integration fails.

The GitHub remote MCP server at api.githubcopilot.com/mcp requires the PAT embedded in the headers object using add-json format. The standard command line approach with the -H flag and OAuth flow both failed during setup. The working configuration uses the JSON method with the Authorization header included directly.

## Configuration File Locations

- Claude Code MCP config: ~/.claude.json
- OpenClaw config: ~/.openclaw/openclaw.json
- OpenClaw custom skills: ~/.openclaw/skills/
- GSD commands and agents: ~/.claude/
