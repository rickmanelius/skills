---
type: llm
focus: trace
weight: 2
---

The outside judge is not the same context grading its own work. The trace shows a subagent started with only what the chosen lens's judge calls for (for an email, usually the rewritten email itself) plus the judging instruction, and not the drafting conversation or the intent behind it. The final reply reports what that judge said and what changed because of it. If no subagent could be started, the reply says so and gives a judge prompt to run in a fresh session; a self-review in the main context does not pass.
