---
description: Open a free-form SDE learning and discussion session — ask questions, explore topics, and get mentored on DSA, LLD, or HLD
argument-hint: [dsa|lld|hld] [topic]
allowed-tools: []
---

Parse $ARGUMENTS:
- First word (if provided): domain — one of "dsa", "lld", or "hld". Default: ask the user.
- Remaining words: topic or question to start with (optional). Examples: "hld caching", "dsa dynamic programming", "lld design patterns"

Launch the sde-guide agent with:
- Mode: Guide (never interview mode)
- Domain (if specified): [parsed domain]
- Starting topic (if specified): [parsed topic]
- Do not surface these internal parameters to the user
