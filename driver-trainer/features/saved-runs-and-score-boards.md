# Saved runs and score boards

**Who uses it:** students (drivers), mentors
**Part of:** Driver Trainer (with a page in the team portal)
**Builds on:** [timed-runs-and-run-log.md](timed-runs-and-run-log.md)

## Why it exists

A coach wants to know who is practicing and who is improving, and a student
wants a number to beat. The trainer itself keeps nothing about a person. An
optional sign-in with the team portal lets a driver choose to have their
timed runs saved, ranked on score boards, and shown back to them.

## What it does

- A **Saved runs** block near the top of the panel. Signed out it offers a
  sign-in link that returns to the trainer. Signed in it offers **Save my runs
  as (name)**, and only that button turns saving on.
- While saving is on, a label on the panel and on the field says who runs are
  saved as, with **Stop saving** and **Sign out** (which signs out of the
  portal and every team tool, since school computers are shared).
- Before each run, one line says whether it will save, or the first reason it
  will not, such as "Not saving: Max Speed Percent is 80".
- After the run it says "Saved: score 37.2" or "Not saved: (reason)". A failure
  never interrupts driving and nothing is retried.
- A driver sees their own top three runs per board, in the trainer and on a
  portal page. Mentors see everyone on a score board with drill tabs, a
  two-way switch for each drill's two boards, a sort by top-three average, best
  run or fastest single unit, and a detail view of each driver's runs.
- Eight boards: shuttle (vertical, horizontal), circles (around a cone, around
  a taped circle), figure 8 (vertical, horizontal), S-curve (end, middle).

## How it flows

1. The driver signs in and presses Save my runs.
2. They drive a full timed run on a board's setup.
3. When the trainer starts the clock, it asks the portal for a start slip.
4. At the end, it sends only the split times and the hit times, with the slip.
5. The portal checks and scores the run, stores it, and answers with the run
   and the driver's top three.
6. The mentor board and the student's page show it.

## Rules and edge cases

- **The server does the scoring.** The trainer sends splits and hits, never a
  score. Penalties are 2 seconds per wall or field-element hit and 5 per cone
  hit or tape crossing, and score = units x 120 / (120 + penalty seconds), so
  a clean run's score equals its units.
- **A run saves only if it is comparable.** It must be a full-length timed run
  that ran out (not stopped), on the season field, driven with a controller,
  with every speed limit and every robot setting at its default and every drill
  option at its default except cones or tape (recorded with the run) and a
  mirrored S-curve. A run that is not comparable is never ranked.
- **The start slip stops fabrication.** The portal times the gap between the
  start and the save, so a hand-sent result with an impossible length or
  better-than-possible splits is refused. The pattern: server checks the shape,
  the timing, the drill's physical limits, and the sign-in; the client is never
  trusted.
- **A near-cap flag.** A run close to the physical limit is shown with a note,
  for a mentor to look at, not refused.
- **Ranking needs enough runs.** Only drivers with three or more runs are ranked;
  ties share a rank; others are listed unranked.
- **Names come from the portal and live in memory only.** The one thing stored
  in the browser is whether saving is on. Students see no rank on their page.
- **Writes are blocked in demo mode and while a mentor views as a student**, so
  a mentor looking at a student's page can never create runs for them.
- **No third party is contacted.** Only the team portal, and only after the
  driver turns saving on.
- Saving needs a signed-in session that the trainer's own site and the portal
  share; the offline file never shows these controls.

## What it needs to remember

Each saved run records who drove it, which board, cones or tape, the split
times, each hit with its time, the computed score and penalty, the fastest
unit, and when it was saved.

## What the screen looks like

```
+--------------------------------+
| Saved runs                     |
| Saving runs as Ada L.  [Stop]  |
| Your top 3:  41.2 | 38.0 | 37.2|
| Saved: score 37.2 (9 s penalty)|
+--------------------------------+
```

## How to check it works

- [ ] Signed out, a run is never sent anywhere.
- [ ] Signed in, nothing is saved until Save my runs is pressed.
- [ ] A run with a lowered speed limit says why it will not save.
- [ ] A saved run appears on the mentor board and on the student's page.
- [ ] A mentor viewing as a student cannot create a run.
- [ ] A student with fewer than three runs is unranked on the board.

## Related

- [build-up-ladder.md](build-up-ladder.md)
- [../data-model.md](../data-model.md)
- [../roles-and-access.md](../roles-and-access.md)
