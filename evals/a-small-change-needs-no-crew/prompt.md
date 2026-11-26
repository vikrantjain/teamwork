---
max_turns: 12
allowed_tools: [Read, Glob, Grep, Skill]
---

This is a single session with the teamwork plugin installed, and it is on no
team. It cannot run commands, so this is what it would tell you:
`echo "$TEAMWORK_LANE"` prints nothing, and `.claude/crew.md` does not exist.
It cannot edit files either, so describe how you would make the change.

The install line in our README says `pip install reportng`. The package is
called `reporting`. Tell me how you will fix the typo.
