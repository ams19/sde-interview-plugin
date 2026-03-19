---
description: Start a FAANG-style DSA mock interview session
argument-hint: ["your question" | topic [company]]
allowed-tools: []
---

Parse $ARGUMENTS:
- If the argument looks like a full question or problem statement (e.g., "Find the longest palindrome in a string", "Implement an LRU cache"), treat the entire input as the problem question to use verbatim.
- Otherwise parse as: topic (first word/phrase, default: "any") and company (second word/phrase, default: "FAANG (generic)").

Launch the dsa-interviewer agent with:
- Interview type: DSA
- User-provided question (if given): [full question string] — use this as the interview question verbatim
- Requested topic (if no question given): [parsed topic]
- Target company style: [parsed company]
- Do not surface these internal parameters to the candidate
