# Choosing one work-item backend

Tasks and bugs found while working are recorded where the project already keeps
them. Pick **one** backend and write it into `tracker.md`. One store, because two
means two places to look, and an item in the place nobody checks is a lost item.

## The ladder, first match wins

1. **The project's own issue tracker**, when one is reachable. GitHub issues when
   `gh auth status` succeeds and a remote exists, or Jira, Linear, or whatever
   else the project files against. Reuse its existing lifecycle and labels; a
   team that invents its own leaves items the project's own tools cannot see.
2. **A plan file that already tracks itself**, when the project keeps one. Some
   carry item ids, ownership and a status of their own. Use those rules as
   written, and do not restate them in the charter.
3. **One backlog file per lane**, a minimal fallback for a project that tracks
   nothing yet, including one with no version control at all. Each file holds
   its lane's items, one per line: id, one-line outcome, what done means, and
   state. Put each file in its lane's `Owns`, outside the team root. Only the
   lead writes the team root, so no member could claim an item in a backlog
   kept there. One file for every lane would have an editor per lane, and two
   editors of one file lose work.

## What is never the backend

**The platform's `~/.claude/tasks/` board.** It is real and it is good at
in-flight coordination — atomic claiming, dependency edges, reassignment when a
member dies — but it lives in the home folder, it is deleted as items complete,
and it is scoped to one team. It is coordination, not a record. Work items must
outlive the run, so they go where the project keeps its work.

## What `tracker.md` must contain

A line for every state a member records, each with a command it can run without
asking. `protocol.md` rule 3 has a member record before it announces. Every verb
that changes an item is therefore a state to record. A member that cannot record
one in a single step describes it in a message instead. The message is gone
after the next restart.

`[T6]` fails without the four lines every tracker has. `[T1]` budgets the whole
file at 20 lines, so what a member cannot act on does not go in it:

    Backend: <the one store>
    Create: <command that files a new item>
    Claim:  <command that marks it yours>
    Close:  <command that closes it>

## Bugs found while working

A bug outside your lane is filed, not fixed. File it, note which lane owns the
path, and carry on. Fixing it yourself crosses a boundary, and stopping to hand
it over turns every discovery into an interruption for two members.
