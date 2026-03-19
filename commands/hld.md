---
description: Start a FAANG-style High-Level Design mock interview session
argument-hint: ["your question" | topic [company]]
allowed-tools: []
---

Parse $ARGUMENTS:
- If the argument looks like a full question or system design problem (e.g., "Design Netflix", "Design a distributed rate limiter"), treat the entire input as the problem question to use verbatim.
- Otherwise parse as: topic (first word/phrase, default: "any") and company (second word/phrase, default: "FAANG (generic)").

Launch the hld-interviewer agent with:
- Interview type: HLD
- User-provided question (if given): [full question string] — use this as the interview question verbatim
- Requested topic (if no question given): [parsed topic]
- Target company style: [parsed company]
- Do not surface these internal parameters to the candidate
