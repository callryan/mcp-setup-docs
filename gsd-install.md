# GSD (Get Shit Done) Installation for Claude Code

Spec-driven development system for structured project execution.

## What It Does

GSD is a meta-prompting, context engineering, and spec-driven development system for Claude Code created by TACHES. It replaces ad-hoc prompting with a structured workflow: discuss, plan, execute, verify. Each phase gets input, research, clean execution, and human verification.

Source: https://github.com/gsd-build/get-shit-done
Latest version: v1.21.0 (as of February 2026)

## Prerequisites

- Node.js 18 or higher (verified: v25.6.1)
- Claude Code installed

## Installation

Global install (available across all projects):

```
npx get-shit-done-cc --claude --global
```

This installs GSD commands, agents, and hooks into ~/.claude/.

Local install (current project only):

```
npx get-shit-done-cc --claude --local
```

This installs into ./.claude/ in the current directory.

## Verification

Launch Claude Code:

```
claude
```

Type:

```
/gsd:help
```

All available GSD commands should display.

## Core Workflow

### New Project

```
/gsd:new-project
```

Walks through: describe what to build, research the domain, scope requirements, create roadmap. Each milestone follows the discuss, plan, execute, verify cycle.

### Quick Tasks

```
/gsd:quick
```

For bug fixes, small features, config changes, and one-off tasks. Faster path with atomic commits and state tracking.

### Milestones

```
/gsd:new-milestone
```

Starts the next version of an existing project. Same flow as new-project but for an existing codebase.

### Complete Milestone

```
/gsd:complete-milestone
```

Archives the milestone and tags the release.

## Key Commands

/gsd:new-project - start a new project with full flow
/gsd:quick - ad-hoc tasks without full planning
/gsd:new-milestone - next version of existing project
/gsd:complete-milestone - archive and tag release
/gsd:update - check for and install GSD updates
/gsd:help - display all available commands

## Updating

```
npx get-shit-done-cc@latest --claude --global
```

Or from inside Claude Code:

```
/gsd:update
```

## Uninstalling

```
npx get-shit-done-cc --claude --global --uninstall
```

This removes all GSD commands, agents, hooks, and settings while preserving other configurations.

## Multi-Runtime Support

GSD also supports OpenCode, Gemini CLI, and Codex:

```
npx get-shit-done-cc --opencode --global
npx get-shit-done-cc --gemini --global
npx get-shit-done-cc --codex --global
npx get-shit-done-cc --all --global
```
