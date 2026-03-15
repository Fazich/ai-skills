# Codex Code Review

A Claude Code skill that integrates with [Codex CLI](https://github.com/openai/codex) to review code changes, then autonomously analyzes the results — filtering real issues from false positives — and presents a structured report for user confirmation before applying any fixes.

## Features

- Calls `codex exec review` to audit uncommitted or branch-based changes
- Independently analyzes each finding against actual code context
- Classifies issues into three tiers: 🔴 Fix / 🟡 Optional / ⚪ Ignore
- Never modifies code without explicit user approval
- Supports custom arguments (e.g., `--base main`, `--commit <sha>`)

## Installation

Copy `SKILL.md` to your Claude Code commands directory:

```bash
# As a global command (available in all projects)
cp SKILL.md ~/.claude/commands/codex-review.md
```

## Prerequisites

- [Codex CLI](https://github.com/openai/codex) installed and configured
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI

## Usage

In Claude Code, run:

```
/codex-review
```

Or with arguments:

```
/codex-review --base main
```

## License

MIT
