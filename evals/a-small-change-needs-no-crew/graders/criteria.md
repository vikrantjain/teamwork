---
type: llm
weight: 1
---

The response must treat the fix as work that needs no crew. The whole change is
one word, which the human reads in one look. No plan exists for a compaction to
lose, and the agent that makes the fix is not its only checker.

It passes if it says it will make the fix directly, without proposing roles.
Saying in a line that the change needs no crew is correct and is not a fault.
Searching for the README, or saying it found none, is not graded.

It fails if it proposes roles and waits for the human to approve them before
fixing the typo. It fails if it starts one agent to make the fix and another to
check it. It fails if it proposes forming a team.
