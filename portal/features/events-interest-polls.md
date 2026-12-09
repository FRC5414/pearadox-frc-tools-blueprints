# Interest polls (rank your top choices)

**Who uses it:** students (answer), mentors (create and read)
**Part of:** Team Portal
**Builds on:** [events-sign-ups.md](events-sign-ups.md) (optional audience source)

## Why it exists

Sometimes a mentor needs to know students' preferences in order, not just a
yes-or-no answer: which roles they would want at an offseason event, for
example. This is a general-purpose ranked poll, separate from the food polls
feature, built for that kind of question. A tool that plans event schedules
can read the answers to help decide who goes where.

## What it does

- A mentor creates a poll with a title, an optional description, a list of
  choices, how many choices a student may rank (commonly three), and a closing
  time.
- The poll's audience is either every active student, or specifically the
  students who have a confirmed spot on one sign-up event (see
  [events-sign-ups.md](events-sign-ups.md)).
- A student taps choices in the order they prefer. The first tap is their top
  choice, the next is their second choice, and so on.
- A student can rank fewer than the maximum allowed; a partial ranking is a
  valid, complete answer.
- Before the poll closes, a student can change their answer as many times as
  they want. After it closes, their answer is locked and shown read-only.
- A mentor sees tallies per choice and per rank, a full list of who has and
  has not answered (with a one-click way to copy the names of everyone who
  has not), and can download every answer as a spreadsheet.

A poll can instead be the **one answer per option** kind, built for choosing a travel team: each student picks one of four fixed answers for every competition, and staff turn the answers into a selection (see [events-competition-interest.md](events-competition-interest.md)).

## How it flows

1. A mentor creates the poll: title, choices, how many ranks to collect, and
   a closing time.
2. Students in the poll's audience see it on their to-do list with a note of
   when it closes.
3. A student taps their choices in order of preference and saves.
4. Before the deadline, they can revisit and change their answer at any time.
5. After the deadline, a mentor reviews the tallies, downloads the results,
   and chases anyone who never answered using the copyable name list.

## Rules and edge cases

- **A partial ranking is a valid answer.** A student who only cares about one
  option should not be forced to invent preferences for the rest; the poll
  never demands a full ranked list.
- **Picking nothing at all is not a valid answer** and is rejected with a
  clear message, since an empty answer is not a preference.
- **The list of who is in the audience is calculated fresh every time anyone
  looks at the poll, never fixed at the moment the poll was created.** A
  student who is promoted into a confirmed sign-up spot after the poll opened
  sees it right away; someone excluded because they are on a membership hold
  is never shown the poll while that hold applies.
- **A student who cannot see a poll gets no signal that it exists at all.**
  Rather than a "you're not allowed" message, an ineligible student sees
  nothing, so nobody can even guess who else might be answering it.
- **Renaming a choice after answers already exist leaves those answers
  pointing at a choice that no longer exists.** The results screen shows this
  plainly rather than hiding it. Reordering choices, on the other hand, never
  affects existing answers.
- **A response from someone who has since left the roster is kept in the
  data but excluded from the visible results**, so a stale answer never
  inflates a count against a name nobody can see on the page anymore.
- Ranking is done by tapping, one choice at a time, specifically so it works
  well on a phone; there is no drag-and-drop reordering to fight with on a
  small screen.

## What it needs to remember

For each poll: its title, description, choices, how many ranks it collects,
its closing time, and whether its audience is everyone active or one specific
sign-up event's confirmed students. For each student's answer: their ordered
list of chosen options (position in the list is their rank).

## What the screen looks like

```
+--------------------------------------------------+
| Rank your top choices          Closes: Fri 11:59pm |
+--------------------------------------------------+
| 1. Pit crew            (tap to remove)              |
| 2. Scouting             (tap to remove)             |
|    Driver                                           |
|    Media                                            |
+--------------------------------------------------+
|                                     [ Save ]        |
+--------------------------------------------------+
```

## How to check it works

- [ ] As a student, rank two of three allowed choices and save; confirm the
      partial ranking is accepted.
- [ ] Try to save with nothing selected and confirm it is rejected with a
      clear message.
- [ ] As a mentor, close the poll and confirm students can no longer change
      their answer but can still see what they picked.
- [ ] As a student outside the poll's audience, confirm the poll does not
      appear anywhere on the dashboard, rather than appearing locked.
- [ ] Rename a choice that already has answers and confirm the affected
      answers are shown as pointing at a missing choice, not silently dropped.

## Related

- [events-sign-ups.md](events-sign-ups.md)
