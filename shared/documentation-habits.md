# Documentation habits

The docs are how an AI with no memory, or a new mentor, picks a project up
cold. These are the habits that kept ours useful across dozens of sessions.
Tell your AI to follow them from the first day; retrofitting is miserable.

## Three kinds of file

| Kind | What it holds | When it is read |
|---|---|---|
| The context file (one per repo, plus one for the whole workspace) | What the project is, how it deploys, the gotchas, the never-rules, and pointers to everything else | Every session, automatically |
| Feature docs (one per feature) | How a feature works and why it works that way, with a table of contents | On demand, when touching that feature |
| The backlog and the implemented log | What is left to do; what shipped and what was decided | On demand, at the start and end of a task |

Keep the always-loaded file short and navigational. Everything that loads
every session costs every session.

## Keep context lean

- Push how-it-works detail into feature docs and leave a one-line pointer.
- Give every doc headers and a table of contents so an agent can read one
  section, not the file.
- Split docs past a few hundred lines. (A spec written by an expensive model
  for a cheaper one to build from is the exception: keep it one coherent file.)
- Never delete something essential to hit a line count. If the baseline has
  to grow, say so and let the human decide.

## The backlog and the implemented log

Two folders side by side, and the split is the whole point:

- **Backlog: only work that is not done.** One file per item; an index with
  one row per open item saying what is left.
- **Implemented: only work that is done.** The build record: what shipped,
  when, what was decided and why. An index with one row per shipped item,
  newest first.

The rules that keep it true (we learned them after finding half of every
backlog was finished work and nobody could tell what was left):

1. A backlog file never says "done" or "shipped" in its title. If it does, it
   is in the wrong folder.
2. When an item finishes, move its file to implemented in the same task, with
   a "shipped" line saying how it was verified, and fix every link to it.
3. When only part finishes, split it: the build record moves, the open work
   stays under a name that says what is left.
4. Small leftovers go in one shared "small follow-ups" file, not ten files.
5. A database migration that is written but not run is open work. It goes in
   the backlog, not in a parenthetical inside a shipped item. Deployed code
   waiting on a database step is the failure that bites in front of students.
6. The implemented log is history. Never revive a row; open a new backlog item.
7. A status line is a claim, not evidence. Verify with git, a live query, or
   the migration log before acting on it.

Whenever work surfaces a follow-up you are not doing now, write it into the
backlog in the same task. A follow-up that lives only in the conversation is
lost when the session ends.

## Never write git state into a doc

"Uncommitted", "unpushed", "pending push", "committed locally": `git status`
answers these in one second and is never wrong. Writing them down can only
make them wrong later, and it always does. Never write a commit message that
asserts its own push, either; it is authored before the push and becomes a lie
in permanent history if the push fails.

Database and deploy state is not visible from the repo, so it may be
recorded, but only as a dated verification that says how it was checked:
"migration 6 ran, verified on this date by reading the new table." "Not yet
run," written at authoring time and never revisited, was false in every
instance we audited.

## Docs hold no code

Nothing under the docs folder is imported, executed, or used as a test
fixture, and no build step reads it. Code blocks in docs are illustrations.
The moment something depends on one, it moves into the source tree and the
doc links to it. This is what lets a docs-only change skip the test suite
safely.

## Update the doc in the same task

When you change code or a convention, update the relevant doc before you call
the task done. This is the single instruction that keeps everything above
true, and it goes in the context file where the AI reads it every session.
