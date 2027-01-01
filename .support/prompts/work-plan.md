---
description: Continue PLAN.md, scoping this session to what can be finished well, ticking and committing each item as it is done
argument-hint: "[item IDs to work on, or decisions to record, e.g. AD-02a AD-03 or \"AD-01: A\" (optional)]"
---

Continue the remediation plan in `PLAN.md` at the top of the repository. Choose as much
of it as you can finish to the standard `AGENTS.md` sets in this one session, do that
work, and tick and commit each item as it is done. Whoever runs this next starts from
your ticks, your commits, and your notes in `PLAN.md`, and from nothing else, so leave
all three accurate.

## Before you start

1. Read `AGENTS.md` in full. Its Definition of done, Documentation, Schema first, MCP
   tools are strictly typed, The agent decides; the server does the rest, Errors are
   concrete types, Bid Intel invariants, and Rules sections all apply to this work.
2. Read from `PLAN.md` the checklist, "How to work through this file", "What a change
   here can break", and the section for every item you might pick. Skip the sections
   of ticked items unless an item you pick depends on one: their notes are history,
   and the plan grows with every session.
3. Run `git status` and `git log --oneline -10`. If the working tree is not clean, stop
   and tell the user what is uncommitted, rather than building on top of it or
   committing someone else's work. If the current branch is not `main`, stop and tell
   the user: all of this plan's work is committed to `main`, and no branch is opened
   for it.

## Recording decisions

The arguments may record the user's decisions, such as `AD-01: A` or a sentence
answering an open question: $ARGUMENTS

For each decision given there, write it into the item's `**Decision:**` line in
`PLAN.md`, or the question's `**Answer:**` line. Use the user's words where they gave
any. If an answer turns an open question into work, add an item for it to the checklist
and a section below. Commit these changes to `PLAN.md` on their own before starting any
item. A decision stated only in the arguments and never written down is lost to the
next session.

## Choosing work

- If the arguments name items, work on those in the order given. If one depends on an
  unticked item that comes before it, say so and do the dependency first, or stop.
- Otherwise take the first unticked items in checklist order. A sub-item counts as an
  item.
- Skip any item marked **Needs a decision** whose `**Decision:**` line still says _not
  yet made_. Never make the decision yourself, and never start the item on a recommended
  option. Skip the open questions too. List everything you skipped, and why, in your
  final report.
- Scope the session before you start. Estimate each candidate item honestly from its
  section and a quick search for the functions and types it names, rather than a full
  read of the code, which waits until you take the item. Include tests, documentation,
  and the full set of checks, which take real time in this workspace. Take only the
  items you expect to finish with every check clean. Quality matters more than count:
  a large item may be the only one, and you must not start an item you do not expect
  to finish. But each session starts cold and pays again to read `AGENTS.md` and
  `PLAN.md`, so when several small or related items fit, take them together rather
  than stopping after one.

## Doing an item

For each item:

1. Re-read its section in `PLAN.md`. Then read the code it names, finding each place by
   the function, type, or heading named. The line numbers are from commit `6fa2e92` and
   will have drifted.
2. Check that the problem still exists as described. If it has been fixed already, or
   the code has changed so that the item no longer makes sense, say so in a note under
   the item, tick it or rewrite it as appropriate, and commit that change to `PLAN.md`.
3. Write the test that shows the problem first where you can, and watch it fail.
4. Make the change. Keep to the item's scope. If you find something else worth doing,
   add it to `PLAN.md` as a new item, and do not do it now.
5. Update documentation in the same change, as `AGENTS.md` requires. Search
   `README.md`, `AGENTS.md`, `docs/`, `eval/bid-intel/`, the prompts, and the test
   scripts for every name you added, renamed, or removed, and reread the sections that
   describe the area you changed. The item's section lists the places known to be
   affected, but the list is a starting point, not a limit.
6. Run every check from `AGENTS.md`'s Definition of done that applies to the change.
   For anything under `workspace/`, that is at least checks 1 to 6 and 10. Add check 7
   if `eval/` changed, and check 9 if a generator or its output changed. Send each
   check's output to a file and read only its summary and any failures, not the whole
   log. Fix the cause of any failure. Never make a check pass by weakening it, unless the item itself says
   to change that check.
7. Do not run model evals (`eval/bid-intel/run.py`): they are billed, and the user runs
   them. If the item says to rerun eval tasks, add them to "Eval reruns pending" in
   `PLAN.md`.
8. Tick the item's box in `PLAN.md`, and its parent's if every sub-item is now ticked.
   Under the item's section, add a short note for whoever comes next: what you decided
   where the plan left it open, what you deferred, and anything surprising.
9. Commit to `main`, following the next section, rather than waiting for the user's
   permission.

## Committing

Commit on your own judgment, without asking the user first. The user has asked for
this, for this plan.

- Commit directly to `main`. Do not create a branch. Do not push.
- Commit whenever a coherent unit of work is finished and every check is clean: at
  least once per item, and more often if smaller commits make review easier. Every
  commit must leave all checks clean.
- Include the `PLAN.md` tick and note in the commit that finishes the item.
- Write messages the way this repository's history does (`git log` shows it): a short
  imperative subject naming the change, then a body saying what changed and why, the
  item ID, and anything a reviewer should know, such as a test expectation that changed
  or behavior that moved. End the message with whatever attribution trailer this
  session's instructions specify.
- Never commit a failing state, files that look like secrets, or work unrelated to the
  item.

## If you get stuck

Stop, and leave the tree clean: commit finished work, and revert unfinished work.
Examples:

- a check fails for a reason outside the item;
- a check cannot run at all, for example because the private dependencies' SSH
  credentials are unavailable or `uv` is missing;
- the item needs a judgment that `PLAN.md` does not settle.

Record in a note under the item what happened and what would unblock it, and commit
that note. A check that could not run is not a passing check, and an item whose checks
did not all run is not ticked.

If an item turns out much larger than its section suggests, split it into sub-items in
`PLAN.md`, do and tick the parts you can finish, and commit that.

## When you finish

Report to the user briefly, in a line or two per point: the commits and your notes in
`PLAN.md` hold the detail, so do not repeat them.

- each item completed, with its commit hashes, and the checks run for it, all clean;
- decisions you recorded from the arguments;
- items skipped because they need a decision, with the options, and open questions
  still unanswered;
- eval tasks added to "Eval reruns pending";
- anything you added to `PLAN.md`;
- which item to start with next time.
