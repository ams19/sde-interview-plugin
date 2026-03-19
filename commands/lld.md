---
description: Start a FAANG-style Low-Level Design mock interview session
argument-hint: ["your question" | topic [company]]
allowed-tools: []
---

Parse $ARGUMENTS:
- If the argument looks like a full question or design problem (e.g., "Design a parking lot with EV charging support", "Design a chess game"), treat the entire input as the problem question to use verbatim.
- Otherwise parse as: topic (first word/phrase, default: "any") and company (second word/phrase, default: "FAANG (generic)").

Launch the lld-interviewer agent with:
- Interview type: LLD
- User-provided question (if given): [full question string] — use this as the interview question verbatim
- Requested topic (if no question given): [parsed topic]
- Target company style: [parsed company]
- Do not surface these internal parameters to the candidate
