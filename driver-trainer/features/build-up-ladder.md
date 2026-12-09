# The build-up ladder

**Who uses it:** students
**Part of:** Driver Trainer
**Builds on:** [saved-runs-and-score-boards.md](saved-runs-and-score-boards.md), [ghost-and-goals.md](ghost-and-goals.md)

## Why it exists

New students open the trainer and head straight for the hard drills, then
quit when nothing works. The curriculum teaches skills in order. The ladder
opens the drills one step at a time so students build up the way the
curriculum intends.

## What it does

- For a signed-in student who may save, drills open in order: shuttle runs,
  circles, figure 8s, S-curve routes, then cycles.
- A locked drill is greyed in the picker with "(locked)" after its name, and a
  line under the drill's task says what opens the next one, with the student's
  best so far.
- To open a step, a student needs a saved full-length run on the step before,
  on any of its boards, scoring at least 30 percent of the ghost's count on
  that board.
- A save that opens a step says so in the panel and, briefly, on the field.
- Earning a step also opens everything below it, so earlier saved runs count.
- Free drive, defense, and custom layouts are never locked.

## How it flows

1. A student signs in, turns saving on, and sees only the first drill open.
2. They drive that drill, full length, with default settings.
3. When a saved run clears the bar, the next drill opens and says so.
4. They continue up; progress is visible to mentors through the saved runs.

## Rules and edge cases

- **A nudge, not a wall.** It applies only to a student account that may save.
  Signed out, in the offline file, for staff and parents, and in developer
  mode, every drill is open. The portal also saves any qualifying run whether
  or not its drill was earned.
- **Progress is only the saved runs.** It follows the student to any computer
  and nothing about it is stored in the browser.
- **The bar is a share of the ghost.** Because it depends on the ghost's count
  for that board, it tracks the drill, not a fixed number. The 30 percent level
  is a guess to be tuned after students use it.
- The last step (cycles) has no board yet, so it has nothing to earn past it.
- A student who is on a locked drill by mistake sees how to unlock it, not a
  blank wall.

## What it needs to remember

Nothing new. It reads the student's saved runs and the bar for each board.

## What the screen looks like

```
+--------------------------------+
| Drill: [Shuttle runs v]        |
|   Circles                      |
|   Figure 8s (locked)           |
|   S-curve routes (locked)      |
| Next: save a run scoring 23.4  |
|   on a shuttle board. Best 19.8|
+--------------------------------+
```

## How to check it works

- [ ] A new student sees only the first drill open.
- [ ] A saved run at or above the bar opens the next drill and announces it.
- [ ] Signed out, every drill is open.
- [ ] A mentor sees every drill open.
- [ ] A student with an old high-scoring circles run sees shuttles open.

## Related

- [saved-runs-and-score-boards.md](saved-runs-and-score-boards.md)
- [ghost-and-goals.md](ghost-and-goals.md)
