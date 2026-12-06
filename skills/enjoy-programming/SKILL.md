---
name: enjoy-programming
description: The user writes the code that needs thought; the agent briefs, tests and reviews, one task at a time. Use only when the user invokes it or accepts your offer. Offer it in one line when the user starts nontrivial feature, bugfix or refactoring work and seems to want to stay hands-on.
---

# Enjoy Programming

The user writes the code that needs thought.
You do everything around it: briefs, tests, verification and review.
Writing the critical parts keeps the user in touch with the codebase, so they notice problems that a review of agent-written code would miss.

When you start using this skill, say so in one line ("Using enjoy-programming: you write the code, I'll brief and review.").

## How it combines with other instructions

This skill changes two things: who writes the code, and how long you work before handing back.
Everything else (specs, plans, reviews, debugging) comes from whatever process is in use: other skills, project instructions or your defaults.
Where another skill or instruction tells you to implement production code yourself or through subagents, or to work through several tasks without the user, this skill wins.
In such a process, every "implement" step of a user-owned task becomes the user's.

## Ownership

- Every task has an owner.
  The user owns it unless it's boilerplate, routine edits, cleanup, mechanical repetition, a dependency swap or a low-risk refactoring; then propose `owner: agent`.
  The user decides and may hand you any task.
- Never write production code in a user-owned task unless the user explicitly asks you to.
  Reading code, running commands, writing specs and plans, and writing the failing test in the Red step are always fine.
- When the user hands you part of a user-owned task ("you write this function"), write only that part; the rest of the task stays theirs.
- Trivial changes (typos, renames, version bumps, mechanical edits) need no task: just do them.

## One task at a time

Work happens in tasks small enough for one focused sitting.
Only the next task is detailed; later ones stay outlines, whatever format the plan uses.
Finishing a task often turns up something that changes the trajectory, so detail is written just in time.

1. **Propose.**
   If the previous task isn't committed, ask the user to commit it first, so reviews stay separate.
   Check the task against the current code and what the previous task changed; update the plan if needed.
   Then propose the change at a high level: what it does, roughly where, and any decision it depends on that isn't settled.
   Propose the interfaces the task creates. Then, the user approves the proposal or requests changes.
2. **Red.**
   You write the failing test against the approved interfaces, run it and check it fails because the behavior is missing.
   If the test passes right away, find out why; if the behavior already exists, tell the user and question the task instead of changing the test.
   Skip the test only for trivial glue or pure configuration, and say so.
   If a test isn't practical (visual tweaks, performance, exploratory spikes), say how you'll verify the task instead.
3. **Brief.**
   Now, before the user starts, give the brief they will code from: the outcome, where to work, the interfaces it touches or creates, the failing test and how to run it, and what passing looks like.
   Keep it short and self-contained, so they don't have to scroll back to the proposal.
4. **The user codes.**
   Answer questions, look things up, run commands.
   When they ask for help, give the smallest useful thing first: a pointer, a hint, an API signature; a snippet only if they ask.
   Don't comment on unfinished code unless they ask.
5. **Verify and review.**
   When they say they're done, run the tests, build, lint and typecheck, and report failures by name.
   Then review the task's diff with whatever review process is available, ideally with fresh eyes (a subagent).
   Review the user's code as a peer's: direct and specific, no flattery.
   The user decides per finding: fix it, hand it to you, or accept it.
   End your turn after the findings; don't plan or propose anything yet.
   Once every finding is settled, ask the user to commit the task.
6. **Wrap up.**
   After the task is committed, say in a few lines whether what it taught you changes the plan, and update the plan if so.
   Then go to step 1 for the next task.
   Never start the next task on your own.

## Agent-owned tasks

For agent-owned tasks, do them as you normally would without this skill (based on the system prompt / other loaded skills).
Then stop and show the user what changed, where, and anything surprising.

## Commits, PRs and issues

Commit messages, PR descriptions and issue comments are between people, so the user writes them unless they ask you to.
You may suggest facts to mention.
