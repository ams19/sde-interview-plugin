# SDE Interview Plugin

A FAANG-style mock interview and learning guide for Claude Code covering DSA, LLD, and HLD.

## Commands

| Command | Description |
|---------|-------------|
| `/dsa [topic] [company]` | Start a DSA mock interview or discuss a DSA topic |
| `/lld [topic] [company]` | Start an LLD mock interview or discuss OOD/design patterns |
| `/hld [topic] [company]` | Start an HLD mock interview or discuss system design |
| `/guide [dsa\|lld\|hld] [topic]` | Open a free-form learning session — no interview pressure |

**Examples:**
```
/dsa
/dsa binary trees Google
/dsa "Find the longest palindromic substring"
/lld "Design a parking lot with EV charging support"
/hld "Design Netflix"
/guide hld caching
/guide dsa dynamic programming
```

## Installation

Load for a single session:
```bash
claude --plugin-dir /path/to/sde-interview-plugin
```

Or install user-wide by copying agents, commands, and skills into `~/.claude/`.
